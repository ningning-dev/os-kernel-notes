# 格式验证

<span style="color:#0969da;font-weight:700">蓝色内联文字</span> 与 <span style="color:#bc4c00">橙色文字</span>。

> [!NOTE]
> 蓝色提示块。

> [!WARNING]
> 黄色警告块。

| 列A | 列B |
| --- | --- |
| 值1 | 值2 |

## 1 进程与线程：概念边界

<a id="test-anchor"></a>

```mermaid
flowchart LR
  A[进程] --> B[task_struct]
  B --> C[CFS]
```

```c
int main(void) { return 0; }
```
