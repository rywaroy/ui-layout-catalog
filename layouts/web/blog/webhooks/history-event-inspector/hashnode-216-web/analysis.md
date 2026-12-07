# Webhooks history

Hashnode，web，截图 216。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9ff30dc6-0907-47f5-bb60-8bea11de4abe.webp)

## 用途与归类

查看事件交付状态和响应摘要。博客 → 集成事件核对 → 事件列表及响应面板。

## 布局顺序

提醒 → 摘要 → 列表 ｜ 分组 → 摘要 → 代码块

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 提醒 | Webhook requests are processed asynchronously | 截图可见 | 在所在栏按材料顺序排列 |
| 摘要 | URL and events | 截图可见 | 在所在栏按材料顺序排列 |
| 列表 | Event and status / Event and timestamp | 截图可见 | 在所在栏按材料顺序排列 |
| 分组 | Response | 截图可见 | 在所在栏按材料顺序排列 |
| 摘要 | Status code | 截图可见 | 在所在栏按材料顺序排列 |
| 代码块 | Redacted response headers | 截图可见 | 示例在独立等宽区展示 |

## 可复用细节

主栏和辅助栏并列。左侧是后台设置导航。

## 待验证

固定方式和交互待验证。示例省略真实访客、邮箱、令牌及接口数据。
