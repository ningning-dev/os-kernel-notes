# 格式验证2

<font color="#0969da">font蓝色</font> 与 <span style="color:#bc4c00">span橙色</span> 与 <b style="color:green">b绿色</b>。

<mark>黄色高亮</mark> 与 <kbd>Ctrl</kbd> 与 <ins>下划线</ins>。

> [!NOTE]
> 蓝色提示块。

> [!WARNING]
> 黄色警告块。

| <font color="#0969da"><b>概念</b></font> | <font color="#bc4c00"><b>机制</b></font> |
| --- | --- |
| 值1 | 值2 |

<table><thead><tr><th style="background:#0969da;color:#fff">HTML表头</th></tr></thead><tbody><tr><td>x</td></tr></tbody></table>

## 1 进程与线程：概念边界

<span style="display:inline-block;background:#0969da;color:#fff;border-radius:999px;padding:2px 10px">徽章</span>

```mermaid
flowchart LR
  A[进程] --> B[task_struct]
  B --> C[CFS]
```
