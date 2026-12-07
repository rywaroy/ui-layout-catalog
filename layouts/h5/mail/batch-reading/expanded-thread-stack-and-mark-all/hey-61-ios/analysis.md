# 集中阅读：正文堆栈和批量标记

HEY，iOS App，截图 61。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/e3d2d463-5ca2-4095-974a-8720438666de.webp)

## 用途与归类

连续查看来自多个线程的已聚合邮件。mail → batch-reading → expanded-thread-stack-and-mark-all。

## 布局顺序

题头 → 邮件堆栈 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 题头 | Read Together、返回 | 确认集中阅读模式 | 不展示单封操作栏 |
| 邮件堆栈 | 各主题、发件人、展开正文及查看更多 | 连续阅读 | 多封完整结构堆叠 |
| 底部 | Mark all as seen | 一并更新阅读状态 | 在序列之后 |

## 可复用细节

62 滚到下一封和底部 Mark all as seen。

## 待验证

截图之外的发信、同步、保存与通知行为待验证。预览不包含原始身份数据。
