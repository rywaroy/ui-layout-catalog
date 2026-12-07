# 页面布局案例库

从 [map.json](map.json) 选择 Web 或 H5。各 map 的路径均相对于仓库根目录。

1. 在 `types` 中选择页面类型，沿 `map` 读取用途。
2. 在 `purposes` 中按用户任务选择用途。小分支直接列出 `variants`，大分支沿 `map` 读取。
3. 在 `variants` 中比较任务、主区组织和分栏关系。读取所选案例的 `analysis` 和 `html`。

分页入口的 `top` 是常见选项，`pages` 按标签范围列出完整目录。相近中英文类型可以分别进入对照。路径有空格或中文时按 URL 路径段编码。使用 GitHub Contents API 或 raw 文件接口读取，整次选型沿用同一个提交版本。
