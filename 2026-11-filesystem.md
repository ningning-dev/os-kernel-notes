<p align="center"><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/hero.svg" alt="2026.11 FILE SYSTEMS" width="560"></p>

# 文件系统：从 VFS 路径解析到 ext4 延迟分配与持久化

> **基准假设**：本笔记的页面载体为 GitHub 仓库 Markdown（原生 Mermaid，图片由同仓库 GitHub Pages 托管），内核以 Linux 6.6 LTS 的 `v6.6` 源码为准，架构取 x86_64 通用配置。

> [!IMPORTANT]
> **一句话主线**：<mark>VFS 用 `super_block`、`inode`、`dentry`、`file` 把“文件”抽象成统一接口；ext4 把这些对象落到磁盘块、inode、extent 和日志上；page cache 让读写先发生在内存中，`writeback` 与 `fsync` 才决定数据何时、以什么顺序到达稳定存储</mark>。

| <img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-concept.svg" alt="概念定义"> | <img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-mechanism.svg" alt="原理机制"> | <img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-source.svg" alt="实现源码"> | <img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-exam.svg" alt="考点问答"> |
| :---: | :---: | :---: | :---: |
| VFS 对象、inode、dentry、page cache | 路径解析、缓冲写、回写、日志 | `fs/namei.c`、`mm/filemap.c`、`fs/ext4/inode.c`、`fs/ext4/fsync.c` | `write` 不落盘、fsync、崩溃一致性 |

## 目录

- [1 概念定义：文件系统、VFS 与 ext4](#1-概念定义文件系统vfs-与-ext4)
- [2 原理机制：路径、读写、回写、持久化](#2-原理机制路径读写回写持久化)
- [3 核心数据结构与算法](#3-核心数据结构与算法)
- [4 实现路径与源码要点](#4-实现路径与源码要点)
- [5 实例与代码走查](#5-实例与代码走查)
- [6 常见误区与对比](#6-常见误区与对比)
- [7 可能的考点与问答题](#7-可能的考点与问答题)
- [8 小结](#8-小结)

## 1 概念定义：文件系统、VFS 与 ext4

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-concept.svg" alt="概念定义" height="28"></p>

### 1.1 文件系统解决什么问题

文件系统至少要解决五件事：**命名**（把路径解析到对象）、**持久化**（把数据保存到非易失介质）、**空间管理**（分配/回收块和 inode）、**保护与共享**（权限、多进程打开、硬链接/软链接）、**崩溃恢复**（掉电或内核崩溃后尽量恢复一致性）。VFS 提供统一的接口，ext4 负责具体的磁盘布局和算法，page cache 负责数据缓存，JBD2 负责 ext4 的日志事务。

“文件”在 Linux 中不只是“有内容的普通文件”：目录、符号链接、设备节点、管道、socket 都通过 VFS 暴露相应的对象和操作。`open()` 得到的是一个**打开文件描述**（`struct file`），它可以指向普通文件，也可以指向目录或设备；读写语义由具体的 `file_operations` 决定。

| 对象 | 它是什么 | 生命周期与关键点 |
| :--- | :--- | :--- |
| `super_block` | 一个文件系统实例 | 每个文件系统实例一个；同一文件系统的多个挂载可共享；包含 `s_type`、`s_root`、`s_op`、`s_fs_info` |
| `inode` | 文件的元数据对象 | 每个文件/目录一个；拥有 inode 号、权限、大小、时间、数据映射、`i_op/i_fop` |
| `dentry` | 目录项（路径名到 inode 的缓存） | 内存对象，可正可负；有 `d_name`、`d_parent`、`d_inode` |
| `file` | 一次“打开”的上下文 | `open()` 创建；包含 `f_path`、`f_pos`、`f_flags`、`f_op`、`f_mapping` |
| `address_space` | inode 的页缓存视图 | 拥有 `i_pages`（XArray）、`i_mmap`、`a_ops` |
| `file_operations` | 文件操作函数表 | `read_iter`、`write_iter`、`open`、`mmap`、`fsync` 等 |

> [!NOTE]
> 教材里的“目录项”常指磁盘目录里的一项“名字 → inode 号”；Linux 的 `dentry` 是**内存缓存对象**，除了正面命中，还可能是“negative dentry”（名字不存在）。不要把 `struct dentry` 和磁盘上的 `ext4_dir_entry_2` 当成同一个东西。

### 1.2 从路径到数据：一条对象链

```mermaid
flowchart LR
  T["task_struct<br/>files"] --> FS["files_struct<br/>fdtable"]
  FS --> FD["fd 表项<br/>fd[3]"]
  FD --> F["struct file<br/>f_pos / f_flags / f_op"]
  F --> D["struct dentry<br/>d_name / d_parent"]
  D --> I["struct inode<br/>i_ino / i_size / i_op / i_fop"]
  I --> M["address_space<br/>i_pages (XArray)"]
  M --> P["page cache folios<br/>文件数据页"]
  I --> S["super_block<br/>文件系统实例"]
  D --> NEG["negative dentry<br/>d_inode = NULL（名字不存在）"]
  classDef proc fill:#ddf4ff,stroke:#0969da,color:#0550ae
  classDef vfs fill:#fbefff,stroke:#8250df,color:#6639ba
  classDef data fill:#dafbe1,stroke:#1a7f37,color:#116329
  classDef neg fill:#ffebe9,stroke:#cf222e,color:#a40e26
  class T,FS,FD,F,D,I,S vfs
  class P data
  class NEG neg
```

这条链可以回答很多问题：

- **fd 是什么？** 进程 `fdtable` 中的下标，指向 `struct file`；`close(fd)` 移除 fd 表项并减少 `file` 引用。
- **`fork()` 后父子共享什么？** 默认复制 `files_struct`（fd 表），但父子 fd 指向同一个 `struct file`，因此**文件偏移 `f_pos` 通常共享**；各自再 `open()` 则得到不同的 `struct file`。
- **`inode` 和 `file` 有什么区别？** inode 是文件的持久元数据；`file` 是一次打开的上下文，记录当前偏移、打开标志、`f_op` 等。
- **为什么可以有多个路径指向同一文件？** 硬链接让多个目录项指向同一个 inode；软链接则是一个保存路径字符串的独立文件。

### 1.3 ext4 的磁盘布局：块组、inode 与数据块

ext4 把文件系统划分为若干**块组（block group）**，常见布局是：超级块、块组描述符表、块位图、inode 位图、inode 表、数据块。一个文件系统可以有多个备份超级块；`sparse_super` 等特性会减少备份数量。

```mermaid
flowchart LR
  G0["块组 0"] --> SB["超级块<br/>总大小、块大小、inode 数"]
  G0 --> GDT["块组描述符表<br/>各块组位图/inode表位置"]
  G0 --> BBM["块位图<br/>哪些数据块已用"]
  G0 --> IBM["inode 位图<br/>哪些 inode 已用"]
  G0 --> IT["inode 表<br/>每个 inode 的元数据"]
  G0 --> DB["数据块<br/>目录项、文件内容、间接块"]
  IT --> I0["inode 7<br/>mode/size/links/extents"]
  I0 --> DB
  classDef meta fill:#fff8c5,stroke:#bf8700,color:#7d4e00
  classDef data fill:#dafbe1,stroke:#1a7f37,color:#116329
  class SB,GDT,BBM,IBM,IT,I0 meta
  class DB data
```

- **inode 号**先定位到块组，再定位到 inode 表中的槽位；inode 本身保存权限、大小、时间、链接数、数据块映射等。
- 目录也是文件：目录的数据块里存放“名字 + inode 号 + 文件类型 + 长度”等目录项（`ext4_dir_entry_2`）；小目录线性扫描，大目录可使用 **htree** 哈希树加速查找。
- **extent** 是 ext4 的主流派数据映射方式：用“逻辑块范围 → 物理块范围”的区间代替逐个块指针，减少元数据并支持大文件。
- **延迟分配（delalloc）**：写入 page cache 时先不分配物理块，等到回写时再批量分配，以便形成连续 extent、减少碎片；代价是崩溃时可能丢失尚未回写的数据。

### 1.4 日志：一致性而不是“永不丢数据”

ext4 使用 **JBD2**（Journal Block Device 2）记录事务。要区分两种“日志”：

1. **ext4 的文件系统日志**：记录元数据（以及可选的数据）事务，用于崩溃后重放，保证文件系统结构一致。
2. **应用自己的日志**：例如数据库 WAL；它和 ext4 日志不是同一层，应用仍需 `fsync` 与事务协议保证自己的持久性。

ext4 常见的数据模式：

| 模式 | 日志记录什么 | 崩溃后的典型结果 | 性能/安全性 |
| :--- | :--- | :--- | :--- |
| `data=ordered`（默认） | 只记元数据；数据块在元数据提交前写入最终位置 | 元数据一致；文件可能看到旧数据，但通常不会指向未初始化数据块 | 折中 |
| `data=writeback` | 只记元数据 | 元数据一致，但文件数据可能是旧内容或过期数据 | 较快，数据一致性弱 |
| `data=journal` | 数据和元数据都进日志 | 数据/元数据都可重放，崩溃一致性更强 | 较慢，写放大 |

> [!WARNING]
> **journal 不是备份，也不等于 `write()` 已经持久化。** 默认 `data=ordered` 下，回写/提交是按事务和写回策略发生的；普通 `write()` 成功只说明数据进了 page cache（以及内核内部的脏页记录）。要保证某个文件在掉电后仍可读，应用需要在关键边界调用 `fsync()`；新建文件还要考虑父目录的 `fsync()`。

## 2 原理机制：路径、读写、回写、持久化

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-mechanism.svg" alt="原理机制" height="28"></p>

### 2.1 打开文件：先解析路径，再创建打开上下文

`openat()` 的路径解析大致是：

```text
openat()
  └─ do_sys_openat2()          [fs/open.c]
       ├─ getname() / 复制用户路径
       ├─ do_filp_open()       [fs/namei.c]
       │    └─ path_openat()
       │         ├─ path_init()
       │         ├─ link_path_walk()
       │         │    └─ walk_component()
       │         │         ├─ lookup_fast()  → dcache 命中，RCU 快速路径
       │         │         └─ lookup_slow()  → 具体文件系统的 i_op->lookup
       │         ├─ open_last_lookups()      → 最后一项、O_CREAT、符号链接等
       │         └─ do_open()
       │              └─ vfs_open() → do_dentry_open()
       │                   ├─ 设置 file->f_op / f_mapping
       │                   └─ 调用 file->f_op->open()（如 ext4_file_open）
       └─ fd_install(fd, file)
```

```mermaid
flowchart TD
  A["openat(dfd, path, flags)"] --> B["do_sys_openat2()"]
  B --> C["do_filp_open()"]
  C --> D["path_openat()"]
  D --> E["link_path_walk() / walk_component()"]
  E --> F{"dcache 命中？"}
  F -->|"正命中"| G["lookup_fast()<br/>得到 dentry + inode"]
  F -->|"负命中"| H["返回 ENOENT<br/>避免重复慢速查找"]
  F -->|"未命中"| I["lookup_slow()<br/>dir->i_op->lookup()"]
  I --> J["ext4_lookup() → ext4_iget()<br/>读 inode，建立 dcache"]
  G --> K["open_last_lookups()<br/>处理 O_CREAT / 符号链接"]
  J --> K
  K --> L["do_open() → vfs_open()<br/>设置 f_op / f_mapping"]
  L --> M["file->f_op->open()"]
  M --> N["fd_install() 返回 fd"]
  classDef fast fill:#dafbe1,stroke:#1a7f37,color:#116329
  classDef slow fill:#fff8c5,stroke:#bf8700,color:#7d4e00
  classDef terminal fill:#ddf4ff,stroke:#0969da,color:#0550ae
  class G,H fast
  class I,J slow
  class A,N terminal
```

几个源码级细节：

- `do_filp_open()` 先尝试带 `LOOKUP_RCU` 的 **RCU-walk**：在 RCU 读侧临界区内查 dcache，不加普通锁；如果遇到并发修改/需要睡眠，会返回 `-ECHILD`，退回引用计数路径（ref-walk）重试。这让“热路径”非常快。
- `lookup_fast()` 从父 dentry 的子节点/哈希中查名字；`lookup_slow()` 调用具体文件系统的 `i_op->lookup`。ext4 的 `ext4_lookup()` 通过 `ext4_find_entry()` 查目录数据块，再 `ext4_iget()` 读取 inode。
- `do_dentry_open()` 设置 `file->f_op = inode->i_fop`、`file->f_mapping = inode->i_mapping`，并调用 `f_op->open`。因此 `open()` 就必须把路径解析到 inode，但**不读取文件内容**。
- `O_CREAT` 会在最后一项不存在时创建 inode 和目录项；负 dentry 可以让后续查找快速返回不存在，避免每次重走磁盘。
- `open()` 成功后，`file` 的 `f_pos` 初始为 0（或 `O_APPEND` 时按追加语义处理），后续 `read/write` 使用它。

### 2.2 读路径：page cache 命中就不进磁盘

```text
read(fd, buf, n)
  └─ ksys_read() → vfs_read()
       └─ new_sync_read() → file->f_op->read_iter()
            └─ ext4_file_read_iter()
                 └─ generic_file_read_iter()
                      └─ filemap_read()
                           ├─ filemap_get_pages() 查 page cache
                           ├─ 命中：copy_page_to_iter() 拷贝到用户缓冲区
                           └─ 未命中：read_folio()/readahead() 发起 IO
```

| 情况 | 内核行为 | 性能特征 |
| :--- | :--- | :--- |
| page cache 命中 | 从 folio 拷贝到用户缓冲，可能触发 major/minor fault？读路径不经过缺页 | 热读很快，无磁盘 IO |
| page cache 未命中 | `ext4_read_folio()` 提交读 IO，等待 folio uptodate | 受磁盘/网络存储延迟影响 |
| 顺序访问 | `page_cache_ra` 预读后续 folio | 提升吞吐、隐藏延迟 |
| `mmap` 文件访问 | 缺页时 `filemap_fault()`，进入 page cache/IO | 可能产生 major fault |
| `O_DIRECT` | 尽力绕过 page cache，直接提交块 IO | 降低拷贝/缓存污染，但受对齐和大小约束 |

`read()` 返回正数表示已经拷贝到用户缓冲区的字节数；它不等于“已经从磁盘读了多少字节”，page cache 命中时可能一次 IO 都没有。`readahead` 是启发式的，不是保证；随机读时可能无效甚至增加 IO。

### 2.3 写路径：`write()` 成功只保证“数据进了 page cache”

以 ext4 的缓冲写（buffered write）为例：

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户态 write()
  participant V as VFS / ext4
  participant P as page cache
  participant W as writeback / jbd2
  U->>V: sys_write(fd, buf, n)
  V->>V: 权限、文件偏移、O_APPEND 等检查
  V->>P: generic_perform_write()<br/>write_begin() 获取/分配 folio
  P-->>V: 返回 folio，拷贝 from_user
  V->>P: write_end() 标脏、更新 i_size
  V-->>U: 返回写入字节数（通常此时尚未落盘）
  Note over W: 之后由 dirty ratio / 周期 / fsync 触发
  W->>P: 找 dirty folio
  W->>V: ext4_writepages()<br/>分配 extent、组织 bio
  W->>W: 写数据 + jbd2 事务提交
  W->>P: 清除 dirty / writeback 状态
```

具体函数链：

```text
write(fd, buf, n)
  └─ ksys_write() → vfs_write()
       └─ new_sync_write() → file->f_op->write_iter()
            └─ ext4_file_write_iter()
                 └─ ext4_buffered_write_iter()   (缓冲写)
                      └─ generic_perform_write()
                           ├─ a_ops->write_begin() = ext4_da_write_begin()
                           ├─ copy_folio_from_iter_atomic() 拷贝用户数据
                           └─ a_ops->write_end() = ext4_da_write_end()
```

- `generic_perform_write()` 是通用的“按 page cache 写入”循环；它调用 inode 的 `address_space_operations` 的 `write_begin`/`write_end`。ext4 默认使用 `ext4_da_write_begin`/`ext4_da_write_end`，即 **delayed allocation** 路径。
- `ext4_da_write_begin()` 通过 `__filemap_get_folio(..., FGP_WRITEBEGIN, ...)` 获取/创建写入用的 folio；此时数据就在 page cache 中，物理磁盘块可以尚未分配。
- 块配额预留发生在 `write_begin` 路径：`ext4_da_get_block_prep()` → `ext4_da_map_blocks()` → `ext4_insert_delayed_block()` 中调用 `ext4_da_reserve_space()`。`ext4_da_write_end()` 负责更新 inode 大小、标记 folio/buffer 脏并处理 inode 元数据更新；真正的物理块分配仍发生在回写阶段。
- `write()` 返回后，数据处于 **dirty page cache**；内核会在合适的时机（脏页比例、周期回写、内存压力、`fsync` 等）触发回写。此时掉电可能丢失尚未回写的数据。

| 写入方式 | 数据路径 | 返回时的保证 |
| :--- | :--- | :--- |
| buffered write（默认） | 用户缓冲区 → page cache | 数据对后续读可见；不保证已到磁盘 |
| `O_SYNC` / `O_DSYNC` | 写入 + 等待同步完成 | 更强的一致性/持久化保证，性能差 |
| `O_DIRECT` | 用户缓冲区 → 块层 | 绕过 page cache；仍需 `fsync` 才能保证持久化 |
| `mmap` + 写 | 修改 page cache 页 | 需要 `msync`/`fsync` 等才能保证回写；普通 `munmap` 不等于持久化 |

> [!CAUTION]
> “`write()` 返回了 = 文件已经安全写入磁盘”是最常见、也最危险的错误。正确表述是：<mark>`write()` 成功通常只保证数据已复制进内核 page cache 并对后续读可见；持久化需要 `fsync()`/`fdatasync()` 等同步操作</mark>。在数据库、编辑器保存、配置更新等场景，必须明确自己的崩溃一致性边界。

### 2.4 回写（writeback）：脏页何时离开内存

page cache 的脏页不会无限堆积。Linux 用一组阈值控制回写：

- 每个 `address_space`/inode 的脏页会被挂在 writeback 相关结构上；`dirty` 与 `writeback` 是 folio/page cache 的两种状态。
- 后台 writeback 线程（`wb_workfn` 等）按 `dirty_background_ratio`/`dirty_background_bytes` 等阈值启动回写；当脏页比例达到更高的 `dirty_ratio`/`dirty_bytes` 时，写者会被 `balance_dirty_pages()` 节流。
- `ext4_writepages()` 把脏 folio 组织成 IO：为 delalloc 数据分配 extent（`ext4_map_blocks`/mballoc），再通过 bio 提交块层。
- 数据写与元数据提交之间有顺序约束；ext4 默认 `data=ordered` 会在提交元数据事务前把相关数据写到最终位置。
- IO 完成后清除 `writeback`，再清除 `dirty`；folio 仍留在 page cache，供后续命中。

```mermaid
stateDiagram-v2
  [*] --> Clean
  Clean --> Dirty: write()/dirty_folio()
  Dirty --> Writeback: 回写开始，folio 进入 writeback
  Writeback --> Clean: IO 完成，清除 dirty/writeback
  Writeback --> Dirty: 回写期间再次被写（重新标脏）
  Dirty --> Clean: 被 truncate/evict 等特殊路径
```

> [!NOTE]
> “脏页”是 page cache 中内容与磁盘不一致的页；“回写”是把脏页写入存储并等待完成的过程。`writeback` 本身也不是“用户 `write` 的同步等待”，除非调用者使用 `fsync`/`O_SYNC` 或触发了写者节流。

### 2.5 fsync：把“数据 + 元数据”推进到稳定存储

`fsync(fd)` 不是简单地“刷新这个文件的页面”：

- 它先把文件范围内脏数据写回并等待（`file_write_and_wait_range`）。
- 它要确保包含该 inode 元数据修改的日志事务已经提交（`ext4_fsync_journal` → 等待 `jbd2` 事务；带 fast commit 时可能走快速提交路径）。
- 如果硬件/挂载需要，它还要发设备缓存 flush（barrier/FUA/flush）。
- 新建文件的名字属于父目录的目录项与目录 inode，**对文件 fd 的 `fsync()` 不负责把父目录的目录项持久化**；需要 `open(parent, O_DIRECTORY)` 后 `fsync(parent_fd)`（或等价操作）。

```c
/* fs/ext4/fsync.c（v6.6，节选 + 注释） */
int ext4_sync_file(struct file *file, loff_t start, loff_t end, int datasync)
{
    int ret;
    struct inode *inode = file->f_mapping->host;

    /* 先把指定范围的数据回写并等待 */
    ret = file_write_and_wait_range(file, start, end);
    if (ret)
        goto out;

    /* 再等待包含 inode 元数据的 jbd2 事务提交 */
    ret = ext4_fsync_journal(inode, datasync, &needs_barrier);

    if (needs_barrier)
        ret = blkdev_issue_flush(inode->i_sb->s_bdev);  /* 清设备缓存 */
out:
    return ret;
}
```

`fdatasync` 与 `fsync` 的差别在于：`fdatasync` 主要保证文件数据及“取回数据所必需的元数据”（如文件大小），可减少某些时间戳等元数据的提交；`fsync` 要求更完整的元数据同步。二者都不是“备份”，也不保护你还没有写出的用户态数据。

> [!WARNING]
> 新建文件后只 `fsync(file_fd)`，掉电后可能**文件名不存在或目录项仍不可见**；这是“目录项在父目录中”的经典陷阱。正确顺序通常是：创建并写文件 → `fsync(file_fd)` → 关闭文件 → `fsync(parent_dir_fd)`。若还涉及 `rename`，要对 rename 后的文件及父目录做同步（具体协议取决于应用的一致性要求）。

### 2.6 ext4 延迟分配与 extent：写得快，回写时再决定物理布局

传统“写时立即分配块”的做法会在每次 `write()` 时更新 inode 的块映射，容易产生碎片和大量小 IO。ext4 的 delalloc 把分配推迟到回写：

1. `write()` 时，数据进入 page cache，内核为 inode 预留需要的数据块配额（reservation），但不立即写入磁盘块映射。
2. 回写时，`ext4_writepages()` 把相邻/连续的脏页合并为 extent 请求。
3. mballoc 从块位图/块组中分配连续物理块；`ext4_ext_map_blocks()` 把“逻辑块范围”映射为物理块范围。
4. 数据写入后，元数据通过 JBD2 事务提交，inode 的 extent 树更新。

因此 **delalloc 的收益是更好的连续性和吞吐，代价是异常掉电时可能丢失尚未分配/回写的数据**；`fsync`/`O_SYNC` 是为了给应用可控的持久化边界。

### 2.7 删除、硬链接与打开文件

- **`unlink(path)`**：删除目录项，inode 的 `i_nlink` 减 1；如果还有进程打开该文件，`struct file` 和 inode 仍被引用，**数据块不会立刻释放**，关闭最后一个引用后才可能回收。
- **硬链接**：多个目录项指向同一个 inode，`i_nlink` 增加；不能跨文件系统，因为 inode 号只在所属文件系统内有意义。
- **软链接**：独立的 inode，内容是目标路径字符串；查找时解析路径，可以跨文件系统，也可以指向不存在的目标（悬空链接）。
- **`rename()`**：同一文件系统内是目录项层面的原子替换；但“rename 返回”不等于“对掉电持久”，需要目录 `fsync` 等保证。
- **删除目录**：目录必须为空（除 `.`、`..`），否则 `ENOTEMPTY`；具体由 VFS 的 `rmdir` 与文件系统 `i_op->rmdir` 完成。

## 3 核心数据结构与算法

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-structure.svg" alt="结构算法" height="28"></p>

### 3.1 VFS 的四个核心对象

```c
/* include/linux/fs.h（v6.6，节选 + 注释） */
struct file {
    struct path f_path;          /* (vfsmount, dentry) */
    struct inode *f_inode;       /* 缓存的 inode */
    const struct file_operations *f_op;
    fmode_t f_mode;              /* 读/写模式 */
    loff_t f_pos;                /* 当前文件偏移（fd 共享的打开描述） */
    struct file_ra_state f_ra;   /* 预读状态 */
    struct address_space *f_mapping;
    atomic_long_t f_count;       /* 引用计数 */
    /* ... */
};

struct inode {
    umode_t i_mode;              /* 类型 + 权限 */
    unsigned int i_nlink;
    unsigned long i_ino;         /* inode 号 */
    struct super_block *i_sb;
    const struct inode_operations *i_op;
    const struct file_operations *i_fop; /* open 后提供给 file 的默认 f_op */
    struct address_space *i_mapping;
    loff_t i_size;
    atomic_t i_count;            /* 内存引用计数 */
    /* ... */
};

struct dentry {
    struct dentry *d_parent;     /* 父目录 dentry */
    struct qstr d_name;          /* 名字（含哈希/长度） */
    struct inode *d_inode;       /* NULL 表示 negative dentry */
    const struct dentry_operations *d_op;
    struct super_block *d_sb;
    struct lockref d_lockref;
    unsigned int d_flags;
    /* ... */
};
```

`file`、`dentry`、`inode` 的职责不能混：`file` 是“这次打开”，`dentry` 是“这个名字”，`inode` 是“这个对象本身”。一个 inode 可以被多个 dentry（硬链接）指向；一个 dentry 可以被多个 `file` 打开；不同 `file` 各自维护 `f_pos`。

### 3.2 操作函数表：VFS 的“多态”

| 表 | 主要回调 | 作用 |
| :--- | :--- | :--- |
| `file_operations` | `read_iter`、`write_iter`、`open`、`release`、`mmap`、`fsync` | 一次打开之后的文件操作 |
| `inode_operations` | `lookup`、`create`、`mkdir`、`unlink`、`rename`、`getattr` | 目录/命名空间相关操作 |
| `address_space_operations` | `read_folio`、`writepages`、`write_begin`、`write_end`、`dirty_folio` | page cache 与底层存储之间的数据交换 |
| `super_operations` | `alloc_inode`、`destroy_inode`、`sync_fs`、`statfs`、`remount_fs` | 文件系统实例级操作 |

ext4 的 `ext4_file_operations` 绑定 `ext4_file_read_iter`/`ext4_file_write_iter`/`fsync` 等；`ext4_aops` 绑定 `ext4_read_folio`、`ext4_writepages`、`ext4_write_begin`/`ext4_da_write_begin` 等。VFS 主路径只依赖这些函数指针，因此不同的本地文件系统、网络文件系统可以共享上层逻辑。

### 3.3 address_space 与 page cache

```c
/* include/linux/fs.h（v6.6，节选 + 注释） */
struct address_space {
    struct inode *host;              /* 所属 inode */
    struct xarray i_pages;           /* 页索引 → folio，支持 dirty/writeback 标签 */
    struct rw_semaphore invalidate_lock;
    gfp_t gfp_mask;
    unsigned long nrpages;           /* 缓存的页数 */
    pgoff_t writeback_index;         /* 回写起点 */
    const struct address_space_operations *a_ops;
    struct rb_root_cached i_mmap;    /* 文件映射的 VMA 反向映射 */
    /* ... */
};
```

- **索引键**：page cache 的索引是文件内的页索引 `pgoff = offset >> PAGE_SHIFT`，不是虚拟地址。同一个文件页被多个进程 mmap 时，物理页只有一份，映射到各自页表。
- **XArray**：Linux 6.6 用 XArray 替代旧的 radix tree 作为 page cache 的索引结构；为 folio 打上 `dirty`/`writeback` 标签，支持“批量找脏页/回写页”。
- **`i_mmap`**：记录哪些 VMA 映射了该文件的页，用于反向映射、`unmap_mapping_range()`、截断等操作。
- **`a_ops`**：读页、回写、写前准备的具体实现；ext4 的 `ext4_da_*` 就在这里接入。
- **`invalidate_lock`**：与 truncate/hole punch 等失效操作协调，避免与缺页/回写竞争。

### 3.4 ext4 inode 与 extent：从逻辑块到物理块

```c
/* fs/ext4/ext4.h（v6.6，节选 + 注释） */
struct ext4_inode {
    __le16 i_mode;
    __le16 i_uid;
    __le32 i_size_lo;
    __le32 i_atime, i_ctime, i_mtime;
    __le16 i_gid;
    __le16 i_links_count;
    __le32 i_blocks_lo;
    __le32 i_flags;
    __le32 i_block[EXT4_N_BLOCKS]; /* 60 字节：extent 树根或旧式块指针 */
    __le32 i_size_high;
    /* ... */
};
```

```c
/* fs/ext4/ext4_extents.h（v6.6，节选 + 注释） */
struct ext4_extent_header {
    __le16 eh_magic;      /* 0xf30a */
    __le16 eh_entries;    /* 有效项数 */
    __le16 eh_max;        /* 容量 */
    __le16 eh_depth;      /* 0=叶子；>0=还有索引层 */
    __le32 eh_generation;
};

struct ext4_extent_idx {
    __le32 ei_block;      /* 该索引覆盖的起始逻辑块 */
    __le32 ei_leaf_lo;
    __le16 ei_leaf_hi;
    __u16 ei_unused;
};

struct ext4_extent {
    __le32 ee_block;      /* 起始逻辑块 */
    __le16 ee_len;        /* 覆盖块数 */
    __le16 ee_start_hi;
    __le32 ee_start_lo;   /* 起始物理块 */
};
```

extent 树的根放在 inode 的 `i_block[15]` 所对应的 60 字节里：一个 12 字节的 header 加上最多 4 个 extent/索引项（12 字节/项）；当文件更大时，树向下增长，叶子块存 `ext4_extent`，索引块存 `ext4_extent_idx`。查找逻辑块 `lblk` 时，从根开始按 `ei_block` 做二分/线性选择子块，直到 `eh_depth == 0`，再用叶子 extent 的 `ee_block` 找到物理块。复杂度大约是 **O(树高 × 每层查找成本)**，树高最多 5 层（`EXT4_MAX_EXTENT_DEPTH` 为 5）。

### 3.5 路径查找算法（VFS 层）

```c
/* 教学伪代码：忽略挂载点、符号链接循环、RCU 重试等细节 */
struct dentry *walk_component(struct nameidata *nd, struct qstr *name)
{
    struct dentry *dentry = lookup_fast(nd);   /* dcache 快速路径 */
    if (IS_ERR(dentry)) {
        dentry = lookup_slow(name, nd->path.dentry);
        if (IS_ERR(dentry))
            return dentry;
    }
    if (!d_inode(dentry)) {                    /* negative dentry */
        return ERR_PTR(-ENOENT);
    }
    return dentry;
}
```

实际代码中，`link_path_walk()` 逐段处理路径；遇到 `/`、`.`、`..`、符号链接、挂载点会分别处理；`open_last_lookups()` 处理最后一段的 `O_CREAT`、`O_EXCL`、`O_TRUNC` 等。路径遍历的长度受 `MAXSYMLINKS` 等限制，符号链接循环会返回 `ELOOP`。

### 3.6 ext4 目录查找：htree 与线性扫描

目录的数据块中保存 `ext4_dir_entry_2`（名字、inode 号、`rec_len`、文件类型等）。小目录逐块线性扫描；大目录可以启用 **htree**：目录项按名字哈希组织成类似 B 树的结构，`ext4_htree_fill_tree()`/`dx_probe()` 通过哈希选择叶块，减少扫描。`ext4_find_entry()` 先尝试 htree，失败/未启用时退回线性扫描。

> [!TIP]
> 面试/考试若问“文件系统如何加速路径查找”，回答要分两层：**dcache** 让重复路径查找不访问磁盘；**目录内部索引**（ext4 的 htree）让未命中的名字查找不必线性扫描整个目录。两者解决的问题不同。

## 4 实现路径与源码要点

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-source.svg" alt="实现源码" height="28"></p>

### 4.1 源码地图

| 功能 | 文件 | 关键函数/结构 |
| :--- | :--- | :--- |
| VFS 对象与接口 | `include/linux/fs.h`、`include/linux/dcache.h` | `file`、`inode`、`dentry`、`address_space`、`file_operations` |
| 打开与路径解析 | `fs/open.c`、`fs/namei.c` | `do_sys_openat2()`、`do_filp_open()`、`path_openat()`、`link_path_walk()`、`vfs_open()`、`do_dentry_open()` |
| 读/写系统调用 | `fs/read_write.c` | `ksys_read()`、`vfs_read()`、`ksys_write()`、`vfs_write()`、`new_sync_write()` |
| page cache | `mm/filemap.c` | `filemap_read()`、`filemap_get_pages()`、`filemap_fault()` |
| 回写 | `mm/page-writeback.c`、`fs/fs-writeback.c` | 脏页阈值、`balance_dirty_pages()`、writeback 工作线程 |
| ext4 文件操作 | `fs/ext4/file.c` | `ext4_file_read_iter()`、`ext4_file_write_iter()`、`ext4_buffered_write_iter()` |
| ext4 数据映射 | `fs/ext4/inode.c`、`fs/ext4/extents.c`、`fs/ext4/mballoc.c` | `ext4_da_write_begin()`、`ext4_writepages()`、`ext4_map_blocks()`、`ext4_ext_map_blocks()` |
| ext4 目录与 inode | `fs/ext4/namei.c` | `ext4_lookup()`、`ext4_find_entry()`、`ext4_htree_fill_tree()` |
| 日志与同步 | `fs/jbd2/`、`fs/ext4/fsync.c` | `jbd2_journal_start()`、`jbd2_journal_commit_transaction()`、`ext4_sync_file()` |
| 块缓存 | `fs/buffer.c` | `buffer_head`，块设备的元数据缓冲 |

### 4.2 一次 `open()` 的源码主线

```text
openat(dirfd, "dir/file", O_RDWR|O_CREAT, 0644)
  ├─ do_sys_openat2()
  │    ├─ getname()
  │    └─ do_filp_open()
  │         └─ path_openat()
  │              ├─ path_init()      设置根/当前目录
  │              ├─ link_path_walk() 逐级查找 dir
  │              │    └─ lookup_fast / lookup_slow
  │              ├─ open_last_lookups() 处理 file 与 O_CREAT
  │              └─ do_open()
  │                   └─ vfs_open()
  │                        └─ do_dentry_open()
  │                             ├─ file->f_op = inode->i_fop
  │                             ├─ file->f_mapping = inode->i_mapping
  │                             └─ file->f_op->open()
  └─ fd_install(fd, file)
```

`ext4_lookup()` 的主要路径：`ext4_find_entry()` 在目录里查名字 → 得到 inode 号 → `ext4_iget()` 读/构造内存 inode → 绑定 dentry。`ext4_create()` 则创建新 inode、写入目录项、更新目录 inode 的 mtime/size，并通过 JBD2 处理元数据。

### 4.3 一次缓冲写的源码主线

```text
write(fd, buf, n)
  └─ vfs_write()
       └─ new_sync_write()
            └─ ext4_file_write_iter()
                 ├─ 直接 IO 路径（O_DIRECT）→ ext4_dio_write_iter()
                 └─ 缓冲写路径 → ext4_buffered_write_iter()
                      ├─ inode_lock()
                      ├─ ext4_write_checks()
                      ├─ generic_perform_write()
                      │    ├─ ext4_da_write_begin()
                      │    ├─ copy_folio_from_iter_atomic()
                      │    └─ ext4_da_write_end()
                      └─ generic_write_sync()（若 O_SYNC）
```

`ext4_da_write_begin()` 的关键是“拿 folio 并准备写入”：`__filemap_get_folio(mapping, index, FGP_WRITEBEGIN, gfp)` 从 page cache 取/创建 folio，必要时等待回写完成；随后 `__block_write_begin()`/`ext4_block_write_begin()` 准备块映射，经 `ext4_da_get_block_prep()` → `ext4_da_map_blocks()` 在延迟映射路径中预留配额。`ext4_da_write_end()` 负责更新大小、标脏和必要的 inode 元数据更新。实际物理块分配发生在回写阶段，不在 `write()` 的同步路径上。

`ext4_writepages()` 的职责是回写脏页：遍历 page cache 的 dirty folios，调用 `ext4_map_blocks()` 为 delalloc 分配物理块，组装 bio，并通过 journal 保证元数据顺序。block 分配的核心是 `ext4_mb_new_blocks()`（mballoc）与 `ext4_ext_map_blocks()`（extent 映射）。

### 4.4 一次 `fsync()` 的源码主线

```text
fsync(fd)
  └─ vfs_fsync_range()
       └─ ext4_sync_file()
            ├─ file_write_and_wait_range()  // 写数据并等待
            ├─ ext4_fsync_journal()         // 等 jbd2 事务提交
            ├─ blkdev_issue_flush()         // 设备缓存 flush（按需）
            └─ 返回
```

`file_write_and_wait_range()` 会触发该文件范围 `a_ops->writepages`（ext4 下是 `ext4_writepages`）并等待 writeback 完成。`ext4_fsync_journal()` 根据 `datasync` 选择 `i_datasync_tid` 或 `i_sync_tid`，等待相应事务；在 6.6 中还要考虑 fast commit 与 barrier 的处理。`blkdev_issue_flush()` 通过块层把设备缓存的写清到介质；如果设备/挂载不使用 barrier，可能跳过。

### 4.5 崩溃一致性路径

| 操作顺序 | 已经保证 | 仍可能丢失 |
| :--- | :--- | :--- |
| `write()` 返回 | 数据在 page cache，对后续读可见 | 未回写的数据；掉电可能丢 |
| `fsync(file_fd)` 返回 | 文件数据和必要元数据、日志事务已同步（假定设备遵守 flush） | 新建文件的父目录项若未同步，名字可能不可见 |
| `fsync(parent_dir_fd)` 返回 | 目录项/目录 inode 变更持久化 | 更上层的目录层次若新建且未同步，仍可能丢失 |
| 只 `close(fd)` | 释放打开引用；page cache 仍可能存在脏页 | 不保证持久化；close 不是 fsync |
| `rename()` 返回 | 同一文件系统内的原子替换对后续操作可见 | 掉电后的持久性需要目录 fsync 等协议 |

### 4.6 源码截图

<p align="center"><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/code-fsync.png" alt="Linux 6.6 ext4 delayed allocation 与 fsync 源码截图" width="960"></p>

<p align="center"><sub>图 1　Linux 6.6 ext4 延迟分配写入准备与 fsync 顺序（源码节选，注释为教学补充）</sub></p>

截图上半部分对应 `ext4_da_write_begin()`：`__filemap_get_folio(..., FGP_WRITEBEGIN, ...)` 拿的是 page cache 的 folio，块映射准备可以延后。下半部分对应 `ext4_sync_file()`：**先把数据回写并等待，再等日志事务提交，最后按需清设备缓存**。把“write 返回”和“fsync 返回”分开理解，是这一章最重要的考点。

## 5 实例与代码走查

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-example.svg" alt="实例走查" height="28"></p>

### 5.1 一个最小持久化程序

```c
/* durable_write.c — write 与 fsync 的语义分界 */
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(void)
{
    const char *name = "durable.txt";
    const char *msg = "hello, ext4\n";

    int fd = open(name, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    /* 1. 写进 page cache；返回 6 不等于数据已在磁盘 */
    ssize_t n = write(fd, msg, strlen(msg));
    if (n != (ssize_t)strlen(msg)) {
        perror("write");
        return 1;
    }

    /* 2. 同步文件数据与必要元数据 */
    if (fsync(fd) != 0) {
        perror("fsync(file)");
        return 1;
    }
    close(fd);

    /* 3. 新建文件的目录项在父目录里；同步父目录 */
    int dfd = open(".", O_RDONLY | O_DIRECTORY);
    if (dfd < 0) {
        perror("open(dir)");
        return 1;
    }
    if (fsync(dfd) != 0) {
        perror("fsync(dir)");
        return 1;
    }
    close(dfd);

    printf("wrote and synced %zd bytes; directory entry durable\n", n);
    return 0;
}
```

程序发出的关键系统调用序列可以这样观察（`strace` 的地址、fd 号会变化，这里只列主干）：

```text
openat(AT_FDCWD, "durable.txt", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
write(3, "hello, ext4\n", 12)                                   = 12
fsync(3)                                                       = 0
close(3)                                                       = 0
openat(AT_FDCWD, ".", O_RDONLY|O_DIRECTORY)                    = 3
fsync(3)                                                       = 0
close(3)                                                       = 0
```

逐行看：

| 步骤 | 内核动作 | 掉电风险 |
| :--- | :--- | :--- |
| `open(O_CREAT)` | 解析路径、创建 inode/目录项、安装 `struct file` | 新目录项还在 page cache/日志中，未同步 |
| `write()` | 拷贝 12 字节到 page cache，标脏；返回 12 | 数据未落盘；掉电可能丢内容 |
| `fsync(fd)` | 回写数据、提交 inode 元数据事务、按需 flush 设备 | 文件内容/大小持久化；父目录项仍可能未同步 |
| `close(fd)` | 释放打开文件引用 | 不保证持久化 |
| `fsync(dirfd)` | 回写父目录数据/元数据事务 | 名字 `durable.txt` 对崩溃后可见性更强 |
| 崩溃恢复 | JBD2 重放已提交事务；未提交的数据可能丢失 | 根据模式，文件可能保留旧内容或不存在 |

> [!TIP]
> 如果文件已存在、只是覆盖内容，通常 `fsync(file_fd)` 就足够保证内容持久；但“新增文件名、rename、unlink、mkdir”等**目录项变更**要同步相应父目录。应用程序应该把“数据同步”和“命名空间变更同步”分开考虑。

### 5.2 一次写入的 page cache / extent 视图

假设一个新建文件依次写入 3 页、再追加 2 页，最终可能形成：

```text
逻辑块:   0     1     2     3     4
          └─────┬─────┘     └──┬──┘
              extent 0       extent 1
物理块:  0x1200 0x1201 0x1202 0x1300 0x1301
```

在 delalloc 期间，文件可能只有 page cache 脏页和块预留，没有最终 extent；回写时才由 mballoc 找到连续块并形成 extent。最终一个 extent 可以覆盖多个连续逻辑块/物理块，这正是 extent 相比“每块一个指针”的优势。

可用工具观察（输出随文件系统状态而变）：

```text
filefrag -v durable.txt        # 查看 extent 的 logical/physical 范围
stat durable.txt              # inode 号、大小、块数、时间戳
debugfs -R "stat <inode>" /dev/sdXN  # ext4 调试（需权限；生产环境慎用）
cat /proc/fs/ext4/sdXN/mb_groups  # 部分内核版本提供的 mballoc 统计
```

> [!NOTE]
> `filefrag` 看到的是“当前物理布局”，不是写入过程的日志；`stat` 的 `Blocks` 也不等于 page cache 中的脏页数量。理解这些工具时要区分“逻辑文件大小”“已分配物理块”“page cache 驻留页”三个概念。

## 6 常见误区与对比

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-pitfall.svg" alt="误区对比" height="28"></p>

| 常见说法 | 为什么不准确 | 正确理解 |
| :--- | :--- | :--- |
| “`write()` 返回 = 数据已写到磁盘” | 缓冲写只保证数据进 page cache | 持久化需 `fsync`/`fdatasync`/`O_SYNC` 等 |
| “`close()` 会刷盘” | close 只释放打开引用；脏页仍可能留在缓存 | 关闭不等于同步，需显式 fsync |
| “`fsync(file)` 就能保证新建文件的名字持久” | 目录项在父目录中 | 还需 `fsync` 父目录（或应用级协议） |
| “ext4 有日志，所以不会丢数据” | 日志主要保证元数据/事务一致性；默认不记录全部数据 | 崩溃后可能回滚到旧数据；应用仍需自己的持久化协议 |
| “`data=journal` 和 `data=ordered` 一样” | 前者数据和元数据都进日志；后者只记元数据并保证数据先写 | 安全性/性能不同，挂载选项可查 |
| “删除文件后空间马上释放” | 还有打开引用或硬链接时 inode/数据不能释放 | `i_nlink==0` 且最后一个引用关闭后才回收 |
| “硬链接是复制了一份文件” | 硬链接共享同一 inode | 修改任一路径影响同一 inode；跨文件系统不行 |
| “`dentry` 就是磁盘目录项” | dentry 是内存缓存对象，可为负 | 磁盘目录项是 `ext4_dir_entry_2`；dentry 缓存名字→inode |
| “page cache 和 buffer cache 是两套重复缓存” | 现代 Linux 的数据页缓存统一在 page cache | `buffer_head` 仍用于块/元数据缓冲，但不再另建一份文件数据缓存 |
| “`O_DIRECT` 就不需要 fsync” | 绕过 page cache 不等于写穿设备缓存 | O_DIRECT 是 IO 路径选择；持久化仍需 fsync/同步语义 |
| “`munmap` 会把 mmap 写的数据刷盘” | unmap 解除映射，不等价于 fsync | 需 `msync`/`fsync`；崩溃一致性要显式保证 |
| “`fsync` 一定只影响这个文件” | 它可能触发全局日志提交/设备 flush | 性能受同文件系统其他写者影响，不能假设完全隔离 |

**硬链接 vs 软链接：**

| 维度 | 硬链接 | 软链接 |
| :--- | :--- | :--- |
| 存储内容 | 目录项指向同一 inode | 独立 inode，内容是目标路径 |
| 跨文件系统 | 不可以 | 可以 |
| 目标删除后 | 只要还有其他链接，inode 仍可用 | 变成悬空链接 |
| `ls -l` 链接数 | `i_nlink` 增加 | 目标路径单独存放 |
| 权限/对象 | 同一对象 | 解析路径后访问目标 |

**`fsync` 与 `fdatasync`：**

| 维度 | `fsync` | `fdatasync`/`O_DSYNC` |
| :--- | :--- | :--- |
| 数据 | 同步 | 同步 |
| 元数据 | 需要取回数据/文件完整元数据 | 主要同步取回数据所必需的元数据 |
| 时间戳等 | 更完整 | 某些情况下可省略 |
| 典型用途 | 编辑器、配置、数据库 WAL | 对延迟敏感的日志/数据文件 |

## 7 可能的考点与问答题

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-exam.svg" alt="考点问答" height="28"></p>

> [!IMPORTANT]
> 本章最容易出综合题：**“write 成功但掉电丢数据”**、**“fsync 为什么还要目录 fsync”**、**“ext4 日志能保证什么”**、**“VFS 四个对象如何串起来”**。答题时先写结论，再画路径，最后补边界条件。

### Q1 VFS 的 `super_block`、`inode`、`dentry`、`file` 各是什么？它们如何关联？

`super_block` 是一个文件系统实例（同一文件系统可有多个挂载共享它）；`inode` 是文件对象及其元数据；`dentry` 是内存中的目录项/名字缓存，指向 inode，可为负；`file` 是一次打开的上下文，保存 `f_path`（dentry+挂载点）、`f_pos`、`f_flags`、`f_op`。关联链是：`task_struct.files → files_struct → fdtable → fd[] → struct file → dentry → inode → address_space → page cache`。一个 inode 可被多个 dentry（硬链接）指向；一个 dentry 可被多个 `file` 打开；不同 `file` 有自己的偏移（默认 fork 后共享打开文件描述）。

### Q2 描述 `open()` 的路径解析过程，dcache 在其中起什么作用？

`openat → do_sys_openat2 → do_filp_open → path_openat`。`path_openat` 先 `path_init`，再 `link_path_walk` 逐段查找；每段 `walk_component` 先 `lookup_fast` 查 dcache，未命中则 `lookup_slow → 目录 i_op->lookup`（ext4 的 `ext4_lookup`）。RCU-walk 以 `LOOKUP_RCU` 快速查 dcache，遇到并发/需睡眠返回 `-ECHILD` 后重试 ref-walk。热路径命中 dcache 时可避免磁盘目录读取；负 dentry 缓存“不存在”的结果。最后 `open_last_lookups`/`do_open → vfs_open → do_dentry_open` 设置 `file->f_op/f_mapping` 并调用 `file->f_op->open`。

### Q3 一次缓冲 `write()` 的完整路径是什么？为什么它不保证持久化？

`write → ksys_write → vfs_write → new_sync_write → ext4_file_write_iter → ext4_buffered_write_iter → generic_perform_write`。后者调用 `ext4_da_write_begin` 取/创建 page cache folio，`copy_folio_from_iter_atomic` 拷贝数据，再由 `ext4_da_write_end` 更新大小并标脏。返回时数据在 page cache 中标记为 dirty，尚未必写回磁盘；真正的回写由 writeback 机制或 `fsync`/`O_SYNC` 触发。因此掉电可能丢失未回写数据。

### Q4 `fsync`、`fdatasync`、目录 `fsync` 分别保证什么？为什么新建文件需要目录 `fsync`？

`fsync(fd)` 同步文件数据和完整元数据，并等待相关日志事务提交/设备 flush；`fdatasync` 同步数据与取回数据所需的元数据，可能省略某些非必要元数据；`fsync(dir_fd)` 同步目录内容与目录 inode，使新建/删除/重命名的**目录项变更**持久化。新文件的名字属于父目录的目录项，不在文件自己的 inode 内；只 `fsync(file_fd)` 不能保证崩溃后名字仍可找到，因此要同步父目录（若目录也是新创建的，逐级向内/向外同步，按应用协议处理）。

### Q5 ext4 延迟分配和 extent 的关系是什么？各自解决什么问题？

delalloc 是**时间维度**的优化：`write()` 时只把数据放进 page cache 并预留空间，回写时才分配物理块；这样可以把相邻写入合并成更大的连续分配，减少碎片/元数据更新。extent 是**空间表示**的优化：用 `(逻辑块起始, 长度, 物理块起始)` 的区间代替每块一个指针，减少 inode/间接块开销，支持大文件，也便于查找连续范围。两者通常配合：回写时 mballoc 分配连续块，把结果写成 extent 树。风险是未回写数据在掉电时可能丢失，需要 fsync 协议。

### Q6 比较 `data=ordered`、`data=writeback`、`data=journal`，崩溃后分别可能看到什么？

`ordered`（默认）：日志只记录元数据，但相关数据在元数据事务提交前写入最终位置；崩溃后元数据一致，文件可能看到旧数据，通常不会看到指向未初始化块的垃圾数据。`writeback`：只记元数据，数据可晚于元数据提交；崩溃后结构一致，但文件可能读到旧内容。`journal`：数据和元数据都先写入日志，重放后可恢复更强的一致性，代价是写放大和性能。三者都不是“数据不丢”的保证；应用仍需 fsync/事务。

### Q7 说明 page cache 中一个文件页从 `write()` 到回写完成的状态变化，以及脏页阈值的作用。

写入后 folio 标记为 dirty，仍在 page cache，后续读可命中；writeback 开始时标记 writeback，IO 完成后清除 dirty/writeback 回到 clean。若回写期间再次写入，会重新标脏，需要下一轮回写。脏页阈值包括后台回写阈值（启动 writeback）和更高同步阈值（写者被 `balance_dirty_pages()` 节流），把回写压力分摊到写入者，避免内存被脏页无限占用；`fsync` 则绕过“等待自然回写”，主动同步指定范围。

### Q8 为什么删除一个仍被打开的文件，磁盘空间没有立即释放？硬链接和软链接在这一点上有何不同？

`unlink` 删除目录项并把 inode 的 `i_nlink` 减 1；只要还有打开的 `struct file` 引用或其他硬链接，inode 和数据块就仍有引用，不能回收。等最后一个引用关闭（以及最后一个硬链接消失）后才释放。硬链接是多个目录项共享同一 inode，因此删一个路径不影响其他路径；软链接是独立文件，删除目标只让链接悬空，不改变目标 inode 的引用计数（除非路径解析时另有影响）。

### Q9 为什么说 page cache 既提升性能又带来一致性挑战？如何权衡？

提升性能：读命中避免磁盘 IO，写合并/延迟分配，mmap 共享页，readahead 提升吞吐；多个进程可共享同一文件页。挑战：内存中的修改与磁盘不同步，崩溃时可能丢失；回写顺序、元数据提交、设备缓存都可能影响可见性；脏页过多会变脏节流，页缓存与直接 IO 可能产生一致性/性能干扰。权衡手段：用 fsync 建立持久化边界、用 O_DIRECT 控制 IO 路径、根据负载调 dirty 参数、使用 journaling 保证结构一致性、对关键命名空间操作做目录同步。

### Q10 一个应用写日志文件：`write()` 成功、`fsync()` 成功，但掉电后新文件名不存在。可能的原因是什么？如何修复？

`fsync(file_fd)` 只保证文件数据和该 inode 的必要元数据，不保证父目录中的**目录项**持久化。新文件名是父目录的数据/inode 修改，可能仍在 page cache 或未提交事务中。修复：创建后先 `fsync(file_fd)`，再 `fsync(parent_dir_fd)`；如果目录也是新创建的，还要按层级同步；rename/备份文件切换同样需要同步相关目录。应用应使用成熟的“写临时文件 → fsync 文件 → rename → fsync 目录”协议。

### Q11 为什么 ext4 目录需要 htree？dcache 和 htree 解决的是同一个问题吗？

不是。dcache 解决“同一个路径重复查找”的热缓存问题，把名字→dentry 放在内存；htree 解决“dcache 未命中时，在一个大目录的磁盘数据块中找名字”的问题，用哈希索引减少线性扫描。二者层次不同：dcache 是 VFS 的内存缓存，htree 是 ext4 的目录内部索引；一个查找可能先过 dcache，未命中再走 ext4 htree。

## 8 小结

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-concept.svg" alt="概念定义" height="28"></p>

> [!NOTE]
> **把这一页压缩成一张脑图**：路径解析用 dcache + 文件系统 `lookup` 找到 inode；`open()` 创建 `file` 并绑定 `f_op`；读走 page cache/`a_ops->read_folio`；写进 page cache，ext4 用 delalloc 推迟块分配；回写时 `ext4_writepages` 分配 extent、写数据、通过 JBD2 提交元数据；`fsync` 用“数据回写 + 日志提交 + 设备 flush”给出持久化边界；新文件的名字还需父目录同步。

- [ ] 能画出 `files_struct → fdtable → file → dentry → inode → address_space` 的对象链。
- [ ] 能区分 inode、dentry、file、super_block 的职责，以及“一个 inode 多个 dentry”的含义。
- [ ] 能复述 `openat()` 的 VFS 路径解析，说明 RCU-walk、dcache、`lookup_slow` 的分工。
- [ ] 能写出 `write()` 到 page cache 与 `fsync()` 到磁盘的路径差异。
- [ ] 能解释 delalloc、extent、mballoc 的关系及各自解决的问题。
- [ ] 能区分 `data=ordered`、`data=writeback`、`data=journal` 的崩溃表现。
- [ ] 能说明 `fsync(file)` 与 `fsync(dir)` 的边界，解释新文件丢失的经典原因。
- [ ] 能解释 page cache 脏页回写、dirty ratio 与 `balance_dirty_pages` 的作用。
- [ ] 能比较硬链接、软链接、unlink 打开文件时的 inode/空间生命周期。

**最后检查一遍**：文件系统的核心是 **“名字（dentry）→ 对象（inode）→ 数据（page cache / extent）→ 持久化（writeback / jbd2 / fsync）”** 这条链。只要题目涉及 open、read、write、delete、fsync 或崩溃一致性，先把它放到这条链上定位，再补具体函数和边界条件，答案就会既完整又有层次。
