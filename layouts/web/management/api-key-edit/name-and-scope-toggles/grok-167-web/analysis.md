# 密钥名称及端点、模型权限编辑

Grok，web，截图 167。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f0d3cdb6-ba80-411a-bf82-f28b94b740bc.webp)

## 用途与归类

修改名称及访问范围。management → api-key-edit → name-and-scope-toggles。

## 布局顺序

标题与名称 → 权限区

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 标题与名称 | Edit API key、Go back、Name | 定位对象并改名 | 标题与返回分开 |
| 权限区 | Bundle of endpoints、Bundle of models、Save | 配置权限和保存 | 两个权限块纵向堆叠 |

## 可复用细节

每类权限独立一组说明和开关，保存位于表单右下。

## 待验证

截图之外的提交、流式更新与响应式行为待验证。
