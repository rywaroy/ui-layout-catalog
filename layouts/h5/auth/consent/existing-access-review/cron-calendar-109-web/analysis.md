# 已有授权的信任确认

Cron Calendar，web，截图 109。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7a3415ef-6e0a-47fe-b28f-959e6ac6e85f.webp)

## 用途与归类

核对服务已获授权并选择继续或取消。auth → consent → existing-access-review。

## 布局顺序

浏览栏 → 主提示 → 说明与操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 浏览栏 | 认证站点、取消 | 定位授权服务 | 在正文之前 |
| 主提示 | Cron wants additional access、账号、already has some access | 检查已有授权 | 信息卡紧接账号 |
| 说明与操作 | Make sure you trust Cron、隐私、Cancel、Continue | 理解数据共享并做决定 | 两项并排 |

## 可复用细节

主体承载已有访问提示，底部提供明确决定。

## 待验证

截图外的日历同步、保存和授权结果待验证。
