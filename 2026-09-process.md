<p align="center"><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/hero.svg" alt="2026.09 PROCESS MANAGEMENT" width="560"></p>

# 进程管理：从 task_struct 生命周期到 EEVDF 调度与上下文切换

> **基准假设**：本笔记的页面载体为 GitHub 仓库 Markdown（原生 Mermaid，图片由同仓库 GitHub Pages 托管），内核以 Linux 6.6 LTS 的 `v6.6` 源码为准，架构取 x86_64 通用配置。

> [!IMPORTANT]
> **一句话主线**：<mark>Linux 的“进程”和“线程”在内核里都落在一个 `task_struct` 上</mark>；差别不在名字，而在 `clone()` 传入的共享标志。进程管理要回答三个问题：**任务怎样被创建和消亡（fork / exec / wait）、谁获得 CPU（调度类与 EEVDF）、CPU 怎样换手（上下文切换）**。

| <img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-concept.svg" alt="概念定义"> | <img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-mechanism.svg" alt="原理机制"> | <img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-source.svg" alt="实现源码"> | <img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-exam.svg" alt="考点问答"> |
| :---: | :---: | :---: | :---: |
| `task_struct` 是 Linux 的进程/线程控制块 | 创建靠复制，切换靠调度 | `kernel/fork.c`、`kernel/sched/fair.c`、`kernel/sched/core.c` | 生命周期、EEVDF 选任务、切换步骤 |

## 目录

- [1 概念定义：进程、线程与任务](#1-概念定义进程线程与任务)
- [2 原理机制：创建、调度、切换](#2-原理机制创建调度切换)
- [3 核心数据结构与算法](#3-核心数据结构与算法)
- [4 实现路径与源码要点](#4-实现路径与源码要点)
- [5 实例与代码走查](#5-实例与代码走查)
- [6 常见误区与对比](#6-常见误区与对比)
- [7 可能的考点与问答题](#7-可能的考点与问答题)
- [8 小结](#8-小结)

## 1 概念定义：进程、线程与任务

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-concept.svg" alt="概念定义" height="28"></p>

### 1.1 进程与线程：资源边界和执行流

**进程**是操作系统进行资源分配、保护和隔离的基本单位；**线程**是 CPU 调度的基本单位。一个进程可以包含多个线程：它们共享地址空间、文件描述符表、信号处理表等资源，但各自拥有独立的执行上下文（寄存器、栈、调度状态）。

| 维度 | 进程 | 线程 | Linux 中的落点 |
| :--- | :--- | :--- | :--- |
| 地址空间 | 独立 | 同一进程内的线程共享 | `mm_struct`，由 `CLONE_VM` 决定是否共享 |
| 打开文件表 | 通常独立 | 同进程线程通常共享 | `files_struct`，由 `CLONE_FILES` 决定 |
| 信号处理 | 独立 | 同进程线程共享处理表 | `sighand_struct`，`CLONE_SIGHAND` |
| 调度单位 | 是 | 是 | 每个线程都有自己的 `task_struct` |
| 典型创建 | `fork()` | `pthread_create()` → `clone()` | `fork()` 与 `clone()` 最终都进入 `kernel_clone()` |

> [!NOTE]
> “Linux 不区分进程和线程”的说法只说对了一半。**内核用同一个结构体 `task_struct` 描述二者**，但通过“共享哪些资源”仍然实现了进程/线程的语义差异。考试如果只写“Linux 中用 task_struct 表示进程”会丢掉线程与 clone 标志这一层。

Linux 中常说的 **任务（task）** 就是被调度器管理的一个执行流。`task_struct` 既是传统意义上的 PCB（进程控制块），也承担了线程控制块（TCB）的角色；`mm_struct`、`files_struct`、`sighand_struct` 等则把“共享资源”从任务对象里拆了出来，这使线程的实现非常自然。

### 1.2 task_struct 里究竟有什么

可以先把 `task_struct` 记成“五组信息”：

1. **身份与关系**：`pid`、`tgid`、`real_parent`、`parent`、`children`、`sibling`、`comm`。
2. **执行上下文**：`thread_info`、`stack`、`thread`（架构相关寄存器现场）、`__state`（`TASK_*` 状态）。
3. **调度信息**：`prio`、`static_prio`、`sched_class`、`se`、`rt`、`dl`、`on_rq`。
4. **资源指针**：`mm`、`active_mm`、`files`、`fs`、`nsproxy`、`signal`、`sighand`。
5. **管理字段**：`usage` 引用计数、`flags`、`exit_state`、`exit_code`、各种锁与链表节点。

内核用 `current` 宏找到“当前 CPU 上正在运行的任务”。在 x86_64 的常见配置下，当前任务指针放在 per-CPU 变量中，`current_thread_info()` 再从任务或内核栈得到 `thread_info`；具体实现随 `CONFIG_THREAD_INFO_IN_TASK` 等配置变化，但“每个任务有独立的内核栈和调度实体”这一点不变。

> [!TIP]
> 调试时最常用的两条线索是：<br>
> ① `ps -eLo pid,tid,psr,stat,comm` 看线程（LWP）与 CPU；<br>
> ② `/proc/<pid>/status` 看 `Threads`、`voluntary_ctxt_switches`、`nonvoluntary_ctxt_switches`。

### 1.3 进程与线程的 Linux 判定：看 clone 标志

`copy_process()` 开头会检查一组必须满足的组合条件。例如：

```c
/* kernel/fork.c（v6.6，节选 + 注释） */
if ((clone_flags & CLONE_THREAD) && !(clone_flags & CLONE_SIGHAND))
    return ERR_PTR(-EINVAL);

if ((clone_flags & CLONE_SIGHAND) && !(clone_flags & CLONE_VM))
    return ERR_PTR(-EINVAL);
```

这两条检查说明了 Linux 线程模型的“硬约束”：**线程组必须共享信号处理表，而共享信号处理表又必须共享地址空间**。因此 `CLONE_THREAD`、`CLONE_SIGHAND`、`CLONE_VM` 不是随意拼装的选项，而是有依赖关系的。

| clone 标志 | 含义 | 对“进程/线程”的影响 |
| :--- | :--- | :--- |
| `CLONE_VM` | 共享 `mm_struct`（同一虚拟地址空间） | 有它才可能是线程 |
| `CLONE_FILES` | 共享文件描述符表 | 线程通常共享 |
| `CLONE_FS` | 共享根目录、当前工作目录、umask | 线程通常共享 |
| `CLONE_SIGHAND` | 共享信号处理函数表 | 线程组的必要条件 |
| `CLONE_THREAD` | 加入同一个线程组，共享 `tgid` 和 `signal_struct` | 创建线程的关键 |
| `CLONE_VFORK` | 父进程阻塞到子进程 `exec` 或退出 | 专用于 `vfork()` 的创建语义 |

`fork()` 创建一个“什么都不共享”的子进程；`vfork()` 则让子进程暂时共享父进程的地址空间，并挂起父进程直到子进程 `exec` 或退出；`pthread_create()` 最终使用 `clone()`/`clone3()`，携带 `CLONE_VM`、`CLONE_FILES`、`CLONE_FS`、`CLONE_SIGHAND`、`CLONE_THREAD` 等标志。

## 2 原理机制：创建、调度、切换

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-mechanism.svg" alt="原理机制" height="28"></p>

### 2.1 生命周期：就绪、运行、睡眠与僵尸

Linux 中 `TASK_RUNNING` 既表示“正在 CPU 上运行”，也表示“已就绪、在运行队列中等待 CPU”。真正区分“运行中”和“就绪”的是任务是否在某个 CPU 的 `rq->curr` 上，而不是一个单独的 `TASK_READY` 状态。

```mermaid
flowchart LR
  NEW["新建<br/>dup_task_struct()"] --> READY["就绪 / 运行 TASK_RUNNING<br/>在 runqueue 中"]
  READY -->|"schedule() 选中"| RUN["运行<br/>rq->curr"]
  RUN -->|"时间片耗尽 / 被抢占"| READY
  RUN -->|"等待 I/O、锁或信号"| SLEEP["睡眠 TASK_INTERRUPTIBLE<br/>或 TASK_UNINTERRUPTIBLE"]
  SLEEP -->|"wake_up_process()"| READY
  RUN -->|"do_exit()"| ZOMBIE["僵尸 EXIT_ZOMBIE<br/>保留退出码"]
  ZOMBIE -->|"父进程 wait()"| DEAD["终止<br/>release_task()"]
  NEW -.->|"fork 复制父任务"| READY

  classDef ready fill:#ddf4ff,stroke:#0969da,color:#0550ae,stroke-width:1.5px
  classDef run fill:#fbefff,stroke:#8250df,color:#6639ba,stroke-width:1.5px
  classDef sleep fill:#fff8c5,stroke:#bf8700,color:#7d4e00,stroke-width:1.5px
  classDef zombie fill:#ffebe9,stroke:#cf222e,color:#a40e26,stroke-width:1.5px
  class READY ready
  class RUN run
  class SLEEP sleep
  class ZOMBIE zombie
```

几个容易被忽略的细节：

- **睡眠分可中断与不可中断**：`TASK_INTERRUPTIBLE` 可被信号唤醒，常见于等待锁、等待 IO 完成；`TASK_UNINTERRUPTIBLE` 不响应普通信号，内核用它保护不能被打断的等待序列。`TASK_KILLABLE` 是“可被致命信号打断的不可中断睡眠”，常被误写成“D 状态一定不能被 kill”。
- **僵尸不是“没退出”**：`do_exit()` 已经释放了用户地址空间（`exit_mm()`）和文件表（`exit_files()`）等资源，但任务仍保留退出码和供父进程查询的状态。父进程 `wait()` 之后 `release_task()` 才会回收 `task_struct` 和 PID。
- **孤儿进程不是僵尸**：父进程先退出，子进程会被“转交”给 init 或最近的 subreaper，由新的父进程负责回收。它仍然可以继续运行，只是父进程指针发生了变化。
- **线程组退出有组语义**：一个线程调用 `exit()` 只结束该线程；整个线程组退出时，组长会以线程组为单位向父进程报告。阅读 `EXIT_ZOMBIE`、`EXIT_DEAD` 时要把“任务退出”和“进程退出”分开看。

### 2.2 fork：复制一个任务，再让调度器决定谁先跑

`fork()`、`clone()`、`clone3()` 都是 `kernel_clone()` 的不同入口。`kernel_clone()` 完成参数检查和追踪事件选择后，调用 `copy_process()` 构造新任务，最后通过 `wake_up_new_task()` 把新任务放上运行队列。

```mermaid
sequenceDiagram
  autonumber
  participant U as 用户态
  participant K as kernel_clone()
  participant C as copy_process()
  participant S as 调度器
  U->>K: fork() / clone()
  K->>C: copy_process(args)
  C->>C: dup_task_struct()<br/>分配 task_struct 与内核栈，复制父任务
  C->>C: copy_creds() / sched_fork()<br/>初始化调度实体与优先级
  C->>C: copy_files / copy_fs / copy_mm<br/>按 clone_flags 复制或共享资源
  C->>C: copy_sighand / copy_signal<br/>信号处理与线程组
  C->>C: copy_thread() + alloc_pid()<br/>设置返回现场，分配 PID
  C-->>K: 返回新 task_struct
  K->>S: wake_up_new_task(p)
  Note over S: 子进程何时运行由调度器决定；<br/>父进程不保证先于子进程
  S-->>U: 父进程返回 child PID；子进程返回 0
```

**为什么 fork 会“返回两次”？** 父进程在 `kernel_clone()` 里拿到子进程 PID 后返回；子进程不是从函数调用的普通路径返回，而是由 `copy_thread()` 构造好的内核栈现场，经 `ret_from_fork_asm` → `ret_from_fork` 回到用户态。子进程的返回寄存器被设置为 0，所以用户态看到 `fork() == 0`；父进程看到的是正整数 PID。

`copy_process()` 的关键步骤（去掉错误处理、审计与安全钩子后）可以压缩成：

```c
/* kernel/fork.c（v6.6，节选并加注释；真实代码含大量回滚路径） */
p = dup_task_struct(current, node);        /* 复制 task_struct、分配内核栈 */
retval = copy_creds(p, clone_flags);       /* 凭据：通常共享或复制 */
/* ... 省略资源限制、审计、安全模块初始化 ... */
retval = sched_fork(clone_flags, p);       /* 初始化调度实体，子任务先置 TASK_NEW */

retval = copy_files(clone_flags, p, args->no_files); /* files_struct */
retval = copy_fs(clone_flags, p);          /* root / cwd / umask */
retval = copy_sighand(clone_flags, p);     /* 信号处理表 */
retval = copy_signal(clone_flags, p);      /* 线程组共享的 signal_struct */
retval = copy_mm(clone_flags, p);          /* 地址空间：共享或复制 VMA/页表 */
retval = copy_namespaces(clone_flags, p);  /* PID、mount 等命名空间 */
retval = copy_io(clone_flags, p);          /* io_context */
retval = copy_thread(p, args);             /* x86 寄存器与内核栈返回现场 */
pid = alloc_pid(p->nsproxy->pid_ns_for_children, ...);
/* ... 设置 pid/tgid、父子关系，初始化信号与统计 ... */
wake_up_new_task(p);                       /* 放入运行队列，准备参与调度 */
```

> [!WARNING]
> `copy_mm()` 在 `CLONE_VM` 时只是共享 `mm_struct` 并增加引用，不会复制页表；普通 `fork()` 则复制 VMA 和页表项，并把可写私有页标成只读，靠 **写时复制（COW）** 延迟真正的物理页复制。COW 的缺页处理在 10 月笔记中详细展开——本月的“进程创建”和 10 月的“缺页异常”在这里正好衔接。

### 2.3 exec：换程序，不换任务

`execve()` 不是“创建一个新进程”，而是**让当前任务换成另一个程序映像**。成功时它改变地址空间、代码段、数据段、堆栈、参数和环境变量；失败时返回 `-1`，原来的程序继续运行。`execve()` 成功不返回。

```c
/* fs/exec.c（v6.6，节选） */
SYSCALL_DEFINE3(execve,
        const char __user *, filename,
        const char __user *const __user *, argv,
        const char __user *const __user *, envp)
{
    return do_execve(getname(filename), argv, envp);
}
```

调用链可以压缩为：

`execve()` → `do_execve()` → `do_execveat_common()` → 读取文件头、构造 `linux_binprm` → `bprm_execve()` → `exec_binprm()` → `search_binary_handler()` → ELF 的 `load_elf_binary()` → `begin_new_exec()` → `exec_mmap()`。

`begin_new_exec()` 在真正切换地址空间前完成权限、信号和线程组相关处理；`exec_mmap()` 用新的 `mm` 替换旧的 `mm`。这一步之后，原来的程序已经没有“回去”的路径了。

| exec 保留的内容 | exec 替换或按规则处理的内容 |
| :--- | :--- |
| PID、TGID、父进程关系 | 地址空间与 `mm_struct` |
| 进程组、会话、部分文件描述符 | 已打开文件：默认保留，带 `FD_CLOEXEC` 的关闭 |
| 某些调度属性 | 捕获的信号处理函数恢复默认；`SIG_IGN` 等按 POSIX 规则处理 |
| 用户/组身份（非 setuid 时） | 栈、堆、代码段、数据段、`argv`/`envp` |

> [!IMPORTANT]
> `fork()` 与 `exec()` 的分工是操作系统设计的经典组合：<mark>fork 负责“复制一个执行流”，exec 负责“把执行流换成新程序”</mark>。shell 执行外部命令时通常先 `fork`，子进程再 `execve`，父进程 `waitpid`。如果子进程在 fork 后没有 exec，也可以继续执行父进程代码，这就是 fork 的双重返回语义带来的能力。

### 2.4 exit 与 wait：为什么要有僵尸

`do_exit()` 是任务主动或被动结束的统一出口。它保存 `exit_code`，调用 `exit_mm()`、`exit_files()`、`exit_fs()` 等释放资源，再调用 `exit_notify()` 通知父进程，最后进入不可返回的调度路径。`exit_notify()` 把正常子进程标为 `EXIT_ZOMBIE`；对线程组中的非组长线程或设置了自动回收的情况，可能直接走到 `EXIT_DEAD`。

父进程通过 `wait4()`/`waitpid()` 收集子进程状态。内核路径是：

`wait4()` → `kernel_wait4()` → `do_wait()` → `wait_consider_task()` → 找到已退出的子任务，复制退出状态 → `release_task()` 回收。

为什么不能“子进程一退就立刻删掉所有东西”？因为父进程需要拿到退出码，也需要知道它是正常退出还是被信号杀死；如果父进程还没来得及 `wait()`，就必须把这部分最小状态保留下来。这也是**僵尸进程会占用 PID 和 `task_struct` 等内核资源、但通常不占大量用户内存**的原因。

### 2.5 调度：谁获得 CPU

Linux 不是用一套“时间片轮转”应付所有任务，而是用**调度类（scheduling class）**做分层。每个任务通过 `sched_class` 指向自己的调度类；`pick_next_task()` 从最高优先级的类开始，找到可运行任务。Linux 6.6 的调度类顺序可以记成：

```mermaid
flowchart LR
  STOP["stop_sched_class<br/>最高优先级、迁移/停止等特殊任务"] --> DL["dl_sched_class<br/>SCHED_DEADLINE"]
  DL --> RT["rt_sched_class<br/>SCHED_FIFO / SCHED_RR"]
  RT --> FAIR["fair_sched_class<br/>SCHED_NORMAL / SCHED_BATCH"]
  FAIR --> IDLE["idle_sched_class<br/>idle 线程"]
  classDef top fill:#ffebe9,stroke:#cf222e,color:#a40e26
  classDef mid fill:#fff8c5,stroke:#bf8700,color:#7d4e00
  classDef fair fill:#ddf4ff,stroke:#0969da,color:#0550ae
  classDef idle fill:#eaeef2,stroke:#6e7781,color:#424a53
  class STOP,DL top
  class RT mid
  class FAIR fair
  class IDLE idle
```

普通进程（`SCHED_NORMAL`）走 `fair_sched_class`。实时进程走 RT 类，按固定优先级；`SCHED_DEADLINE` 走 DL 类，按运行时间/截止时间约束。调度类的顺序解释了为什么“实时任务一就绪就能抢在普通任务前面”：不是 fair 类让着它，而是 `pick_next_task()` 的类顺序保证先处理更高优先级的类。

#### 2.5.1 权重、vruntime 与 nice

`nice` 值不是直接的“优先级数字越大越高”。`nice` 越大，权重越小，CPU 份额越低。`sched_prio_to_weight[]` 把 nice 映射为权重，常用的近似值：

| nice | 权重 | 相对 nice 0 的 CPU 份额（两任务竞争时） |
| :---: | :---: | :---: |
| -5 | 3121 | 75.3% |
| 0 | 1024 | 50.0% |
| 5 | 335 | 24.7% |
| 10 | 110 | 9.7% |

如果任务 `i` 的权重是 `w_i`，在理想比例共享下它与 nice 0 任务竞争时应获得 `w_i / (w_i + 1024)` 的 CPU 时间。`nice 5` 任务大约拿到 `335 / (335 + 1024) ≈ 24.7%`，而不是“比 nice 0 低 5%”。

虚拟运行时间的基本思想是：

```text
vruntime_i += Δexec × (NICE_0_LOAD / w_i)
```

也就是**权重越大的任务，同样的真实执行时间折算成越少的虚拟时间**。`update_curr()` 在任务被换下或计费点更新 `vruntime`，并维护 `cfs_rq->min_vruntime`；`calc_delta_fair(delta_exec, se)` 完成权重折算。

#### 2.5.2 Linux 6.6 的关键变化：fair 类使用 EEVDF

> [!CAUTION]
> **不要只背“CFS 从红黑树里选 vruntime 最小的任务”就上考场。** Linux 6.6 的 `fair_sched_class` 在 CFS 基础设施之上启用了 **EEVDF（Earliest Eligible Virtual Deadline First）**：`pick_next_entity()` 最终调用 `pick_eevdf()`，而不是旧版 CFS 的“取最左结点”。答题时可以先写“CFS 框架”，但源码结论必须写 EEVDF，否则与 6.6 源码不符。

6.6 的 `struct sched_entity` 中有 `vruntime`、`deadline`、`min_deadline`、`slice`、`vlag` 等字段。EEVDF 的选择标准是：

1. **eligibility（资格）**：任务是否“被欠了服务”。源码把 lag 定义为加权服务量差，`entity_eligible()` 用 `avg_vruntime` 与实体的 `vruntime` 做加权比较；直观地说，`lag >= 0` 的任务才有资格先运行。
2. **virtual deadline（虚拟截止时间）**：在合格任务中，选择虚拟截止时间最早者。`update_deadline()` 的核心形式是 `se->deadline = se->vruntime + calc_delta_fair(se->slice, se)`；`slice` 来源于 `sysctl_sched_base_slice`，并受权重影响。
3. **增强红黑树**：树按 `vruntime` 排序，但每个结点维护子树最小 `min_deadline`，因此可以在 `O(log n)` 内剪枝寻找“合格且最早截止”的任务；`pick_eevdf()` 就是这棵树上的搜索。

```mermaid
flowchart TD
  A["CPU 的运行队列 rq / cfs_rq"] --> B{"当前实体或候选实体<br/>lag ≥ 0？"}
  B -->|"否"| C["本轮不选<br/>在树中继续找合格子树"]
  B -->|"是"| D["候选集合：被欠服务的实体"]
  C --> D
  D --> E["按增强红黑树查找<br/>min_deadline 最小的子树"]
  E --> F["pick_eevdf() 选出实体"]
  F --> G["context_switch() 换到新任务"]
  classDef q fill:#fff8c5,stroke:#bf8700,color:#7d4e00
  classDef a fill:#ddf4ff,stroke:#0969da,color:#0550ae
  classDef s fill:#fbefff,stroke:#8250df,color:#6639ba
  class B q
  class A,D,E a
  class F,G s
```

> [!TIP]
> 复习时可以把“CFS 的 vruntime 记账”和“EEVDF 的资格/截止时间选择”分开记：**记账仍是权重折算，选择已经变成 lag + virtual deadline**。`sched_class` 仍叫 `fair_sched_class`，源码文件仍是 `kernel/sched/fair.c`，所以旧资料与 6.6 源码并不矛盾，只是选择策略升级了。

#### 2.5.3 抢占与调度点

“需要调度”不等于“立刻切换”。内核通常在下列位置设置 `TIF_NEED_RESCHED`，然后在安全的调度点调用 `schedule()`：

- **时钟 tick**：`scheduler_tick()` → 当前调度类的 `task_tick()`；fair 类的 `task_tick_fair()` 会更新运行时间、推进 deadline，必要时 `resched_curr()`。
- **唤醒**：`wake_up_new_task()` 或 `try_to_wake_up()` 把任务放入运行队列；`check_preempt_wakeup()` 判断新唤醒者是否应该抢占当前任务。
- **主动阻塞**：等待 IO、锁、信号时，任务设置自己的状态并调用 `schedule()`，这是“自愿切换”。
- **返回用户态或内核抢占点**：`TIF_NEED_RESCHED` 被检查后进入 `schedule()`；具体是否能在内核态抢占取决于 `CONFIG_PREEMPT_*` 配置。

`schedule()` 的骨架是：关中断、拿 `rq` 锁、把 `prev`（若在睡眠）出队、`pick_next_task()` 选 `next`、调用 `context_switch()`。`__schedule()` 还会处理 `prev` 的状态、`nvcsw/nivcsw` 计数、RCU 和抢占计数等细节。

### 2.6 上下文切换：保存寄存器之前，先换地址空间

上下文切换要保存/恢复的不只是通用寄存器：

- 内核栈指针、返回地址、通用寄存器；
- 浮点/SIMD、TLS（`FS`/`GS`）等架构状态；
- 页表基址 `CR3` 与 TLB/PCID 相关状态；
- 调度统计、内存屏障、RCU 状态、`rq->curr` 等软件状态。

x86_64 上，`switch_to` 宏最终进入 `__switch_to_asm`（`arch/x86/entry/entry_64.S`）。汇编先保存 callee-saved 寄存器，把当前 `rsp` 写入 `prev->thread.sp`，再从 `next->thread.sp` 装载栈指针并恢复寄存器，最后进入 C 的 `__switch_to()` 处理 FPU、TLS、`FSGSBASE` 等架构相关状态。

`context_switch()`（`kernel/sched/core.c`）的层次更清楚：

```c
/* kernel/sched/core.c（v6.6，节选 + 注释） */
prepare_task_switch(rq, prev, next);
/* next 有 mm 时切换地址空间；内核线程没有 mm，走 lazy TLB 逻辑 */
switch_mm_irqs_off(prev->active_mm, next->mm, next);
/* 真正切换寄存器现场与内核栈 */
switch_to(prev, next, prev);
return finish_task_switch(prev);
```

为什么先 `switch_mm`、再 `switch_to` 还能正确执行？因为内核地址空间在各进程的页表里通常有公共映射，内核代码执行不依赖当前用户地址空间的具体用户页；切换到 next 的 `CR3` 后，内核仍能继续运行到 `switch_to`。真正需要 `next->mm` 的用户态代码，要等返回用户态之后才会访问。

内核线程（`kthread`）没有自己的 `mm`，但可能借用前一个用户任务的 `mm` 作为 `active_mm`，这就是 **lazy TLB**：避免每次进入内核线程都立即销毁/重建地址空间，降低切换成本。

## 3 核心数据结构与算法

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-structure.svg" alt="结构算法" height="28"></p>

### 3.1 任务对象与调度对象

```c
/* include/linux/sched.h（v6.6，节选 + 注释） */
struct task_struct {
    struct thread_info thread_info;  /* 常放在首位，便于快速取 thread_info */
    unsigned int __state;            /* TASK_RUNNING / TASK_INTERRUPTIBLE ... */
    void *stack;                     /* 内核栈 */
    refcount_t usage;                /* 引用计数 */
    unsigned int flags;              /* PF_* */

    int prio, static_prio, normal_prio;
    struct sched_entity se;          /* fair 类的调度实体 */
    struct sched_rt_entity rt;       /* RT 类 */
    struct sched_dl_entity dl;       /* DL 类 */
    const struct sched_class *sched_class;

    struct mm_struct *mm;            /* 用户地址空间；内核线程为 NULL */
    struct mm_struct *active_mm;     /* 当前借用的地址空间（lazy TLB） */
    struct files_struct *files;
    struct fs_struct *fs;
    struct signal_struct *signal;
    struct sighand_struct *sighand;
    struct nsproxy *nsproxy;

    pid_t pid;                       /* 任务 ID */
    pid_t tgid;                      /* 线程组 ID，getpid() 返回它 */
    struct task_struct __rcu *real_parent, *parent;
    struct list_head children, sibling;
    /* ... */
};
```

| 结构 | 作用 | 关键点 |
| :--- | :--- | :--- |
| `task_struct` | 任务控制块 | 每个任务都有；包含调度类、资源指针和状态 |
| `sched_entity` | fair 调度的实体 | `load`、`run_node`、`vruntime`、`deadline`、`min_deadline` |
| `cfs_rq` | per-CPU 的 fair 运行队列 | `tasks_timeline` 红黑树、`curr`、`min_vruntime`、`avg_vruntime` |
| `rq` | 每个 CPU 的运行队列 | `curr`、`cfs`、`rt`、`dl`、`nr_running`、时钟 |
| `sched_class` | 调度类的虚函数表 | `enqueue_task`、`pick_next_task`、`task_tick`、`task_fork` 等 |

Linux **没有一个全局“进程表”数组**。任务是分散在内核对象和数据结构中的：`task_struct` 由 slab 分配，任务通过父子链表、PID 查找结构、per-CPU 运行队列等组织起来。考试里说“进程表”通常是教材抽象；说“Linux 的 `task_struct` 是 PCB”更贴近源码。

### 3.2 sched_class：用函数指针实现调度策略多态

`struct sched_class` 把调度器做成了“策略对象”：

```c
/* kernel/sched/sched.h（v6.6，节选） */
struct sched_class {
    void (*enqueue_task)(struct rq *rq, struct task_struct *p, int flags);
    void (*dequeue_task)(struct rq *rq, struct task_struct *p, int flags);
    void (*check_preempt_curr)(struct rq *rq, struct task_struct *p, int flags);
    struct task_struct *(*pick_next_task)(struct rq *rq);
    void (*task_tick)(struct rq *rq, struct task_struct *p, int queued);
    void (*task_fork)(struct task_struct *p);
    void (*update_curr)(struct rq *rq);
    /* ... */
};
```

`fair_sched_class`（`kernel/sched/fair.c`）把这些钩子绑定到 `enqueue_task_fair`、`pick_next_task`、`task_tick_fair`、`task_fork_fair` 等函数。内核遍历调度类时按链接器段中的顺序走 `for_each_class()`，因此增加一种策略不需要在调度器主路径里写一堆 `if/else`。

### 3.3 选任务算法：EEVDF 的 O(log n) 搜索

把 6.6 的 EEVDF 压缩成教学伪代码（**忽略组调度、锁、`vlag` 与边界条件，不能直接编译进内核**）：

```c
/* 教学伪代码：pick_eevdf() 的核心思想 */
se = pick_eevdf(rq->cfs);
    /* 若当前实体合格且处于 RUN_TO_PARITY，可继续运行 */
    if (curr && curr->on_rq && entity_eligible(rq->cfs, curr) &&
        curr->vlag == curr->deadline)
        return curr;

    /* 在按 vruntime 排序的红黑树中搜索：
       只进入存在合格实体的子树；
       利用 min_deadline 剪枝，找合格且 deadline 最小的实体 */
    node = rq->cfs.tasks_timeline.rb_root.rb_node;
    while (node) {
        se = __node_2_se(node);         /* rb_node → sched_entity */
        if (!entity_eligible(rq->cfs, se))
            node = node->rb_left;       /* 实体按 vruntime 有序 */
        else {
            best = min_deadline(best, se);
            node = pick_next_subtree(node);
        }
    }
    return best;
```

真实代码中 `__pick_eevdf()` 通过左右子树的 `min_deadline` 判断候选区间，避免遍历整棵树；这也是 `struct sched_entity` 中 `min_deadline` 字段存在的意义。`entity_eligible()` 用加权平均 `avg_vruntime` 判断资格，避免浮点除法带来的精度问题。

### 3.4 复杂度与代价

| 操作 | 主要开销 | 说明 |
| :--- | :--- | :--- |
| `fork()` | 复制 `task_struct`、内核栈、页表/VMA；按标志决定共享 | 物理页通常靠 COW 延迟复制 |
| `execve()` | 解析 ELF、建立新映射、装入程序 | 成功不返回；失败保留旧映像 |
| 入队/出队 | 红黑树 `O(log n)`，组调度还要乘层级 | 唤醒和睡眠路径的热点 |
| 选任务 | 树搜索 `O(log n)`；`min_deadline` 剪枝 | `pick_eevdf()` |
| 上下文切换 | 寄存器/栈 + `switch_mm` + TLB/缓存影响 | 直接成本与间接成本都不可忽略 |
| `wait()` | 遍历子进程/等待队列 | 取决于子进程数量和等待事件 |

TLB 与缓存的影响是“间接成本”：换了地址空间后，旧地址的 TLB 项和 cache line 可能失效；即使硬件切换只要几十纳秒，缓存冷启动也可能让下一次访存明显变慢。这就是为什么“线程切换通常比进程切换轻”——线程共享地址空间，进程切换还要换 `CR3` 并处理 TLB。

## 4 实现路径与源码要点

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-source.svg" alt="实现源码" height="28"></p>

### 4.1 源码地图

| 功能 | 文件 | 关键函数/结构 |
| :--- | :--- | :--- |
| 任务描述 | `include/linux/sched.h` | `struct task_struct`、`struct sched_entity` |
| 创建任务 | `kernel/fork.c` | `kernel_clone()`、`copy_process()`、`dup_task_struct()`、`copy_mm()` |
| 执行程序 | `fs/exec.c`、`fs/binfmt_elf.c` | `do_execveat_common()`、`bprm_execve()`、`load_elf_binary()` |
| 退出与回收 | `kernel/exit.c` | `do_exit()`、`exit_notify()`、`wait_consider_task()`、`release_task()` |
| 调度核心 | `kernel/sched/core.c` | `__schedule()`、`context_switch()`、`schedule()` |
| fair/EEVDF | `kernel/sched/fair.c` | `update_curr()`、`update_deadline()`、`pick_eevdf()`、`task_tick_fair()` |
| 调度类接口 | `kernel/sched/sched.h` | `struct sched_class`、`struct rq`、`struct cfs_rq` |
| x86 创建现场 | `arch/x86/kernel/process.c` | `copy_thread()`、`ret_from_fork()` |
| x86 切换 | `arch/x86/entry/entry_64.S`、`arch/x86/kernel/process_64.c` | `__switch_to_asm`、`__switch_to` |

### 4.2 创建路径：从 syscall 到新任务

```text
fork()/vfork()/clone()/clone3()
        │
        ▼
kernel_clone(args)  [kernel/fork.c]
        │  copy_process()
        ├─ dup_task_struct()        ← 分配 task_struct + 内核栈
        ├─ copy_creds()
        ├─ sched_fork()             ← 初始化调度实体，子任务先为 TASK_NEW
        ├─ copy_files()/copy_fs()
        ├─ copy_sighand()/copy_signal()
        ├─ copy_mm()                ← 共享或复制地址空间
        ├─ copy_namespaces()/copy_io()
        ├─ copy_thread()            ← 设置子进程返回现场
        ├─ alloc_pid()              ← 分配 PID（含 PID namespace）
        └─ ... 设置父子关系、统计、信号 ...
        │
        ▼
wake_up_new_task(p)  → 选择 CPU、入队、检查是否抢占
```

`dup_task_struct()` 里有三个值得注意的动作：从 slab 分配 `task_struct`、分配新的内核栈、复制父任务的架构状态；它不会复制用户内存。`copy_process()` 中的每个 `copy_*` 都可能失败，真实代码使用 `goto bad_fork_*` 做分层回滚，所以阅读时不要把“顺序”误当成“没有失败路径”。

`copy_thread()` 在 x86_64 上设置子任务的内核栈返回地址和 `thread.sp` 等，使子任务第一次被调度时能从 `ret_from_fork_asm` → `ret_from_fork` 进入用户态。这个“人造返回现场”是理解 fork 双重返回的关键。

`wake_up_new_task()` 会在获得 `rq` 锁后调用调度类的 `select_task_rq` 选择 CPU，再 `activate_task` 入队；如果新任务应抢占当前任务，会设置 `TIF_NEED_RESCHED`，但不一定立即在当前 CPU 上切换。

### 4.3 调度路径：从计费到选任务

1. **运行计费**：`update_curr()` 用 `rq_clock_task()` 取得任务实际运行时间，更新 `sum_exec_runtime` 和 `vruntime`，再更新 `deadline`、`min_vruntime`。
2. **tick 触发**：时钟中断进入 `scheduler_tick()`，调用当前任务的 `sched_class->task_tick()`；fair 类的 `task_tick_fair()` 遍历组调度层级，调用 `entity_tick()`。
3. **设置重调度标志**：`update_deadline()` 在时间片耗尽且队列中不止一个任务时调用 `resched_curr()`，设置 `TIF_NEED_RESCHED`。
4. **主调度器**：`schedule()` → `__schedule()`，关闭中断、拿 `rq` 锁、选 `next`、调用 `context_switch()`。
5. **切换与收尾**：`context_switch()` 切换地址空间和寄存器，`finish_task_switch()` 做统计、释放旧任务引用、处理 `mmdrop_lazy_tlb` 等。

> [!NOTE]
> `TIF_NEED_RESCHED` 是 per-task 的 thread-info 标志，不是“全局开关”。每个 CPU 只关心自己当前任务的标志；唤醒路径也可能通过 IPI 让目标 CPU 重新调度。把“调度”理解成“某个全局变量被置位”会丢失 SMP 下的关键细节。

### 4.4 x86_64 上下文切换：汇编与 C 的接力

```asm
# arch/x86/entry/entry_64.S（v6.6，节选 + 注释）
__switch_to_asm:
    pushq %rbp
    pushq %rbx
    pushq %r12
    pushq %r13
    pushq %r14
    pushq %r15

    movq %rsp, TASK_threadsp(%rdi)  /* prev->thread.sp = 当前栈 */
    movq TASK_threadsp(%rsi), %rsp  /* 切到 next 的内核栈 */

    popq %r15
    popq %r14
    popq %r13
    popq %r12
    popq %rbx
    popq %rbp
    jmp __switch_to                /* C 代码处理 FPU/TLS 等 */
```

> 说明：上面的助记符用于突出“保存/恢复 callee-saved 寄存器与栈指针”的主干；不同编译器与内核配置下寄存器列表、宏展开和汇编细节可能不同，源码中应以 `arch/x86/entry/entry_64.S` 的实际定义为准。

这段汇编完成后，`__switch_to()` 处理 `thread_struct` 中的架构状态，包括 `FS`/`GS`、`FSGSBASE`、FPU 等。`finish_task_switch()` 最后完成切换的收尾，例如释放 `prev` 的引用、调用 `mmdrop()` 或 `mmdrop_lazy_tlb()`、唤醒 `vfork` 等待者等。

### 4.5 源码截图

<p align="center"><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/code-sched.png" alt="Linux 6.6 sched_entity 与 EEVDF 计费源码截图" width="920"></p>

<p align="center"><sub>图 1　Linux 6.6 调度实体与 EEVDF 计费逻辑（源码节选，注释为教学补充）</sub></p>

这张截图把 `sched_entity` 中与选择直接相关的字段和 `update_curr()`/`update_deadline()` 的核心语句放在了一起。阅读时抓住两条线：

- `vruntime += calc_delta_fair(delta_exec, curr)`：**时间记账**，权重越高，vruntime 增长越慢。
- `deadline = vruntime + calc_delta_fair(slice, se)`：**请求完成时间**，下一次选任务时用 `min_deadline` 查找最早截止的合格实体。

## 5 实例与代码走查

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-example.svg" alt="实例走查" height="28"></p>

### 5.1 用户态实例：fork → exec → wait

```c
/* fork_exec_wait.c — 用最少的系统调用串起本月主线 */
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(void)
{
    printf("parent: before fork, pid=%d\n", getpid());
    fflush(stdout);              /* fork 会复制 stdio 缓冲，先刷新避免父子重复输出 */
    pid_t pid = fork();

    if (pid < 0) {
        perror("fork");
        return 1;
    }
    if (pid == 0) {
        /* 子进程：fork 返回 0；随后 exec 换程序，不换 PID */
        printf("child: pid=%d, ppid=%d\n", getpid(), getppid());
        execlp("sh", "sh", "-c",
               "echo \"exec: same pid=$$, new image, name=$0\"", "exec-demo", (char *)NULL);
        perror("execlp");
        _exit(127);          /* exec 失败：用 _exit 避免刷新父进程的 stdio 缓冲 */
    }

    /* 父进程：fork 返回子进程 PID，waitpid 等待并回收 */
    int status;
    if (waitpid(pid, &status, 0) < 0) {
        perror("waitpid");
        return 1;
    }
    if (WIFEXITED(status))
        printf("parent: child %d exited with %d\n", pid, WEXITSTATUS(status));
    else if (WIFSIGNALED(status))
        printf("parent: child %d killed by signal %d\n", pid, WTERMSIG(status));
    return 0;
}
```

可能的输出（**父子进程的打印顺序不保证**，取决于调度器）：

```text
parent: before fork, pid=4120
child: pid=4121, ppid=4120
exec: same pid=4121, new image, name=exec-demo
parent: child 4121 exited with 0
```

逐行对应内核路径：

| 用户态代码 | 内核做了什么 |
| :--- | :--- |
| `fork()` | `kernel_clone()` → `copy_process()`：复制 `task_struct`/内核栈，按默认 fork 语义复制 mm、files、fs、sighand；子进程尚未运行 |
| 子进程 `printf()` | 子进程从 `ret_from_fork_asm`/`ret_from_fork` 返回用户态，`fork()` 返回 0；此时父子进程各自打印，输出顺序由调度决定 |
| `execlp("sh", ...)` | `execve()` 成功不返回：`begin_new_exec()` 更换 mm、装入 `/bin/sh`，PID 仍是 4121 |
| 父进程 `waitpid()` | `wait4()` → `do_wait()` 等待；子进程 `exit_group()` 后父进程拿到状态；随后 `release_task()` 回收 |
| `WIFEXITED`/`WEXITSTATUS` | 读取 `exit_code` 编码后的退出状态，不直接读内核结构 |

> [!WARNING]
> 子进程在 `exec` 失败后应使用 `_exit()` 而不是 `exit()`：`exit()` 会刷新 stdio 缓冲，可能把父进程已经缓冲的输出再打印一次。这个小坑在“进程创建”实验里非常常见。

### 5.2 一个可验证的调度直觉：nice 与份额

假设只有 A、B 两个 CPU 密集型任务，A 为 nice 0（权重 1024），B 为 nice 5（权重 335），都没有 IO、都不睡眠。忽略调度开销和迁移，长期看：

```text
A 的 CPU 份额 ≈ 1024 / (1024 + 335) ≈ 75.3%
B 的 CPU 份额 ≈  335 / (1024 + 335) ≈ 24.7%
```

如果一次观测窗口内 A 真实执行了 12 ms，那么按权重折算：

```text
A: Δvruntime = 12 ms × 1024 / 1024 = 12.0 ms
B: Δvruntime = 12 ms × 1024 / 335  ≈ 36.7 ms
```

所以 B 的虚拟时间涨得更快，会更快到达 deadline/被判定为不再被欠服务，从而得到更少的实际 CPU。这解释了“nice 是相对权重，不是硬优先级”。

> [!TIP]
> 观测命令：`chrt -p <pid>` 看调度策略，`taskset -pc <pid>` 看 CPU 亲和性，`/proc/<pid>/sched` 看 `vruntime`、`nr_switches` 等字段（字段名和可读性随内核配置变化）。不要把 `ps` 的 `PR` 列与 nice 混为一谈。

## 6 常见误区与对比

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-pitfall.svg" alt="误区对比" height="28"></p>

| 常见说法 | 为什么不准确 | 正确理解 |
| :--- | :--- | :--- |
| “Linux 进程和线程是两套内核对象” | 内核只有一种任务描述结构 | 都用 `task_struct`；由 `clone` 标志决定共享资源 |
| “fork 会立刻复制父进程的全部物理内存” | 现代 Linux 使用 COW，页表项被标只读 | 复制 VMA/页表，物理页在首次写入时才复制 |
| “父进程肯定先于子进程运行” | `wake_up_new_task()` 之后由调度器决定 | 父子执行顺序不确定；`vfork()` 才保证父进程阻塞 |
| “vfork 就是带 COW 的 fork” | `vfork` 共享父进程地址空间，且父进程睡眠到子进程 exec/退出 | `CLONE_VM + CLONE_VFORK`，不是 COW |
| “子进程 exit 后所有资源马上消失” | 父进程还没 wait 时需要退出码 | 用户地址空间/文件等已释放，但 `task_struct`、PID 等保留为僵尸 |
| “僵尸进程占用大量内存” | 它主要保留内核任务结构和少量状态，不保留用户地址空间 | 仍会消耗内核对象/PID，需 wait 或调整父进程 |
| “CFS 永远选 vruntime 最小的任务” | 6.6 的 fair 类已使用 EEVDF 选择 | CFS 框架 + lag 资格 + virtual deadline 选择 |
| “nice 越大优先级越高” | nice 增大，权重下降 | nice 越小，CPU 份额权重越高 |
| “上下文切换只保存通用寄存器” | 还涉及栈、架构状态、地址空间和 TLB | 进程切换有 `switch_mm`；线程切换通常共享 mm |
| “fork 后父子共享文件描述符表” | 默认复制 `files_struct`，但共享打开文件描述 | fd 表独立，`file` 对象和文件偏移通常共享；`CLONE_FILES` 才共享 fd 表 |
| “内核线程和用户线程完全一样” | 内核线程没有用户 `mm` | 内核线程 `mm == NULL`，通过 `active_mm` 借用地址空间 |

**对比：fork、vfork、clone、exec**

| 操作 | 新任务？ | 地址空间 | 父子关系/返回 | 典型用途 |
| :--- | :---: | :--- | :--- | :--- |
| `fork()` | 是 | 复制 VMA/页表，物理页 COW | 父子都返回；子返回 0 | 新进程 |
| `vfork()` | 是 | 共享父进程 mm，父进程阻塞 | 子先运行 | 紧接 exec 的极简创建 |
| `clone()` | 是 | 由标志决定共享/复制 | 新任务执行指定函数，返回 tid/pid | 线程、容器、命名空间 |
| `execve()` | 否 | 替换为新的程序映像 | 原任务继续（PID 不变），成功不返回 | 装载新程序 |

## 7 可能的考点与问答题

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-exam.svg" alt="考点问答" height="28"></p>

> [!IMPORTANT]
> 下面是“能拿分”的答题骨架，不是死记答案。每题先给结论，再补路径/条件，最后用一句“为什么这样设计”收尾。

### Q1 简述 fork、exec、wait 的关系，并说明为什么 fork 返回两次。

`fork()` 复制父任务，返回两次：父进程得到子 PID，子进程得到 0。子进程的返回现场由 `copy_thread()` 构造，第一次被调度时从 `ret_from_fork_asm`/`ret_from_fork` 回到用户态，寄存器中的返回值是 0。`exec()` 不创建任务，而是用新程序映像替换当前任务的地址空间和用户态上下文，成功不返回；PID 保留。父进程用 `wait()`/`waitpid()` 收集子进程退出状态并让内核回收其 `task_struct`。这样设计的核心是：**创建（复制执行流）、换程序、回收状态三件事解耦**，shell 才能灵活地先做重定向、再 exec，父进程也能可靠地知道子进程结果。

### Q2 Linux 为什么能用 task_struct 同时表示进程和线程？线程的独立性体现在哪？

因为“任务”是可被调度的执行流，而资源归属可以由指针和引用计数拆分。每个任务都有 `task_struct`、内核栈、调度实体、寄存器现场；线程共享 `mm_struct`、`files_struct`、`sighand_struct` 等，通过 `clone` 的 `CLONE_VM`、`CLONE_FILES`、`CLONE_SIGHAND`、`CLONE_THREAD` 实现。线程的独立性体现在各自的内核栈、寄存器/TLB 状态、调度状态和 `pid`（TID）；共享性体现在地址空间、打开文件、信号处理表等。`tgid` 把同一线程组关联起来，`getpid()` 返回 `tgid`。

### Q3 给定 nice 值，如何计算长期 CPU 份额？为什么 vruntime 能体现权重？

权重来自 `sched_prio_to_weight[]`。如果只有两个总是可运行的任务，权重分别为 `w1`、`w2`，长期 CPU 份额约为 `w1/(w1+w2)` 与 `w2/(w1+w2)`。例如 nice 0（1024）与 nice 5（335）竞争，份额约为 75.3% 和 24.7%。`vruntime` 的增量是 `Δexec × (1024/w_i)`，所以权重大的任务虚拟时间增长慢，在相同的虚拟时间内能获得更多真实执行时间，这正好把“CPU 份额按权重分配”编码进了调度器。

### Q4 描述一次进程上下文切换的主要步骤，并区分自愿切换与非自愿切换。

自愿切换：任务因等待 IO/锁/信号主动设置状态并调用 `schedule()`，`__schedule()` 把它出队；非自愿切换：时间片耗尽或被更高优先级/更早 deadline 的任务抢占，`TIF_NEED_RESCHED` 被置位后在调度点进入 `schedule()`。主要步骤：保护/关中断并拿 `rq` 锁 → 更新时钟和运行时间 → 处理 `prev` 状态和出队（若睡眠）→ `pick_next_task()` 选 `next` → `context_switch()`：切换地址空间（`switch_mm`）、切换寄存器与内核栈（`switch_to`）→ `finish_task_switch()` 收尾。自愿/非自愿次数可从 `/proc/<pid>/status` 的 `voluntary_ctxt_switches` 与 `nonvoluntary_ctxt_switches` 观察。

### Q5 为什么进程切换比线程切换“重”？线程切换还需要切换页表吗？

线程共享同一 `mm_struct`，切换时 `prev->mm == next->mm`，通常无需真正更换地址空间（`switch_mm` 可在同一 mm 上快速返回），TLB 中用户地址的翻译仍然有效；进程切换要切换到另一个 `mm_struct`、更换 `CR3` 相关状态，并处理 TLB/PCID、缓存局部性等问题。实时上仍要保存/恢复寄存器、内核栈、FPU/TLS 等，所以“轻”是相对的，不是零成本。内核线程由于没有用户 `mm`，通过 lazy TLB 借用 `active_mm`，这也是一种降低切换成本的折中。

### Q6 父进程不调用 wait 会怎样？僵尸进程和孤儿进程有什么区别？

父进程不 wait，已退出子进程会保持 `EXIT_ZOMBIE`，占用 `task_struct`、PID 和退出码等资源；大量僵尸可能耗尽 PID 或内核内存，最终使系统无法创建新进程。僵尸是“已退出但未被回收”的任务；孤儿是“父进程先退出、被 init/subreaper 接管”的任务，孤儿仍可运行，之后由新父进程回收。常见处理是父进程安装 `SIGCHLD` 处理器并 wait，或使用 `waitpid(-1, ..., WNOHANG)` 循环；守护进程可用 double-fork 让子进程被 init 接管。

### Q7 6.6 的 fair 调度与教材中的 CFS 有什么区别？如果只写“取最小 vruntime”会怎样？

6.6 的 fair 类仍使用 `cfs_rq`、红黑树、`vruntime` 和权重记账，但选择策略已切换为 EEVDF：先判断实体是否有资格（lag >= 0），再在合格实体中选虚拟截止时间最早者；红黑树通过 `min_deadline` 增强，以 O(log n) 完成查找。只写“取最小 vruntime”描述的是旧版 CFS 的选择直觉，不能解释 6.6 的 `pick_eevdf()`、`deadline`、`min_deadline` 等字段。答题时可写：“CFS 框架 + EEVDF 选择策略；`vruntime` 负责服务记账，`lag` 决定资格，`deadline` 决定优先顺序。”

### Q8 实时任务为什么不会被 CFS “饿死”？调度类顺序如何体现？

实时任务（`SCHED_FIFO`/`SCHED_RR`）属于 `rt_sched_class`，`SCHED_DEADLINE` 属于 `dl_sched_class`，它们都排在 `fair_sched_class` 之前。`pick_next_task()` 从最高调度类开始，只在前面的类没有可运行任务时才进入 fair 类，因此实时任务就绪时可以优先运行。这也意味着实时任务配置不当可能长期压制普通任务，所以实时优先级和 CPU 带宽需要谨慎配置；CFS 的权重公平只约束 fair 类内部，不等于全局“绝对公平”。

## 8 小结

<p><img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-concept.svg" alt="概念定义" height="28"></p>

> [!NOTE]
> **把这一页压缩成一张脑图**：`task_struct` 是“任务身份证 + 调度资料 + 资源指针”；`fork` 复制/共享资源并让子任务从 `ret_from_fork_asm`/`ret_from_fork` 返回；`exec` 换掉地址空间但不换 PID；`wait` 负责回收；`fair_sched_class` 用 CFS 框架和 EEVDF 选择任务；`context_switch` 用 `switch_mm` + `switch_to` 完成换手。

- [ ] 能画出进程/线程的资源共享关系，并解释 `CLONE_VM`、`CLONE_FILES`、`CLONE_THREAD` 的作用。
- [ ] 能说清 fork 为什么返回两次，以及 `copy_thread()` 在其中做什么。
- [ ] 能区分僵尸、孤儿、线程组中非组长线程的退出行为。
- [ ] 能写出 `vruntime` 的权重折算公式，并解释 nice 如何影响 CPU 份额。
- [ ] 能解释 EEVDF 的 eligibility 与 virtual deadline，不把 6.6 等同于旧 CFS。
- [ ] 能复述 `__schedule()` → `context_switch()` → `switch_to()` 的主线，并说明 `switch_mm` 的位置。
- [ ] 能解释为什么线程切换通常比进程切换轻，以及 lazy TLB 的用途。

**最后检查一遍**：进程管理不是“背几个系统调用”，而是 **任务对象（task_struct）+ 资源共享（clone flags）+ 调度选择（scheduler class/EEVDF）+ 切换与回收（context switch/exit/wait）** 四件事的闭环。把这四件事串起来，答题时无论问 fork、调度还是上下文切换，都能落到同一条主线上。
