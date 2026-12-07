# 按取消原因配置并排优惠卡

Churnkey，web，截图 87。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/804e1e6f-24d1-428a-9d3f-21f06da8f78c.webp)

## 用途与归类

为不同取消原因指定优惠类型及提示文案。retention → offer-rules → parallel-reason-to-offer-cards。

## 布局顺序

原因卡 → 优惠

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 原因卡 | Budget、Not Needed Right Now、Missing Features、Technical Issues | 定位触发条件 | 两列重复表单 |
| 优惠 | 类型、标题、富文本、现有券或暂停周期 | 为原因设置不同优惠 | 每卡内部按类型显示字段 |

## 可复用细节

86 是此视图的加载状态。

## 待验证

截图可确认结构，权限、发送、发布和数据统计行为待验证。
