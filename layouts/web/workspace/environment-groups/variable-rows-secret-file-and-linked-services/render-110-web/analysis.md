# 环境变量、配置文件与已关联服务

Render，web，截图 110。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/f23e74d7-0471-4a10-ad93-f3c74ac62141.webp)

## 用途与归类

维护环境组配置，同时检查关联服务。workspace → environment-groups → variable-rows-secret-file-and-linked-services。

## 布局顺序

页首 → 主体 → 下部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 页首 | Environment Group、组名 | 识别环境组 | 独立于目录页 |
| 主体 | Environment Variables、键值行、添加、Secret Files | 查看并维护变量及配置文件 | 每组单独呈现，值可遮盖 |
| 下部 | Linked Services、删除等操作 | 核对关联影响 | 组内关系在配置后 |

## 可复用细节

105 为同一环境组的创建配置，106 是文件录入弹窗。

## 待验证

配置提交、构建状态、权限和计费需在产品中核实。
