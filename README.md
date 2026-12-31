# 操作系统 kernel 平时作业 · Linux 6.6 LTS

<p>
  <img src="https://ningning-dev.github.io/os-kernel-notes/assets/process/badge-concept.svg" alt="进程管理"> 
  <img src="https://ningning-dev.github.io/os-kernel-notes/assets/memory/badge-mechanism.svg" alt="虚拟存储"> 
  <img src="https://ningning-dev.github.io/os-kernel-notes/assets/fs/badge-structure.svg" alt="文件系统">
</p>

本仓库包含三篇面向操作系统课程的 kernel 学习笔记，按 2026 年 9 月、10 月、11 月三个主题组织。三篇笔记统一以 **Linux 6.6 LTS（`v6.6` 源码，x86_64 通用配置）** 为基准，采用 GitHub 原生 Markdown 渲染：Mermaid 图示、彩色提示块、仓库内 SVG 徽章与代码截图。

| 月份 | 主题 | 重点 |
| :---: | :--- | :--- |
| 2026.09 | [进程管理：从 task_struct 生命周期到 EEVDF 调度与上下文切换](2026-09-process.md) | 进程/线程、fork/exec/wait、调度类、EEVDF、上下文切换 |
| 2026.10 | [虚拟存储：从 mm_struct 到缺页处理与页回收](2026-10-memory.md) | 地址翻译、VMA、缺页、COW、伙伴系统、LRU 回收 |
| 2026.11 | [文件系统：从 VFS 路径解析到 ext4 延迟分配与持久化](2026-11-filesystem.md) | VFS 对象、page cache、writeback、extent、JBD2、fsync |

每篇的结构一致：**概念定义 → 原理机制 → 核心数据结构与算法 → 实现路径与源码要点 → 实例与代码走查 → 常见误区与对比 → 可能的考点与问答题 → 小结**。

> 阅读建议：先看每篇开头的“一句话主线”和速览表，再按目录跳转到源码路径。图中的源码片段以 Linux 6.6 LTS 为准；色彩与提示块仅用于区分层次，不改变技术结论。
