# API Keys

WorkOS Web，web，截图 171。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/22a297c0-75b0-423a-aa44-4a71b1c319e8.webp)

## 用途与归类

查询环境凭据和创建日期。设置 → 环境API凭据 → 环境摘要和密钥表。

## 布局顺序

左侧应用导航与纵向内容区 → 卡片 → 表格 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 卡片 | Staging · Client ID · Environment | 页面信息或操作 | 纵排卡片各自拥有边界 |
| 表格 | Name,Secret key,Created,Expiration / Example key,Masked,Example date,Never | 页面信息或操作 | 数据按统一列轴对齐 |
| 操作 | Create key | 页面信息或操作 | 主操作单独分组 |

## 可复用细节

纵排卡片各自拥有边界。数据按统一列轴对齐。主操作单独分组。

## 待验证

账户资料、组织标识、密钥及事件数据用示例替代。页面以静态结构表现，接入和数据变更行为待验证。
