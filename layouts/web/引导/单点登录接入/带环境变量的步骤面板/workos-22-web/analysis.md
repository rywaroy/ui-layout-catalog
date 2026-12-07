# Single Sign-On

WorkOS Web，web，截图 22。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/14fc491c-68f3-410e-b573-55520c722cc8.webp)

## 用途与归类

复制环境配置并按顺序完成单点登录接入。引导 → 单点登录接入 → 带环境变量的步骤面板。

## 布局顺序

左侧应用导航与纵向内容区 → 步骤 → 代码 → 操作

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 步骤 | Customize WorkOS / Integrate your application / Add WorkOS to your application / Complete your integration | 页面信息或操作 | 编号步骤沿阅读方向纵排 |
| 代码 | WORKOS_CLIENT_ID=example | 页面信息或操作 | 结构化示例独立显示在内容容器内 |
| 操作 | Continue · Skip this step | 页面信息或操作 | 主操作单独分组 |

## 可复用细节

编号步骤沿阅读方向纵排。结构化示例独立显示在内容容器内。主操作单独分组。

## 待验证

账户资料、组织标识、密钥及事件数据用示例替代。页面以静态结构表现，接入和数据变更行为待验证。
