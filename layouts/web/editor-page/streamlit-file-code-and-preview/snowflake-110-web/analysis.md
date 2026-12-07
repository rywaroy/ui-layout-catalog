# Streamlit App Editor

Snowflake，web，截图 110。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/c536034d-27d6-42bb-af8d-e298027603c0.webp)

## 用途与归类

在文件树中编辑代码并查看应用实时预览。editor-page → streamlit-file-code-and-preview。

## 布局顺序

文件 → 代码 → 应用预览

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 文件 | Files、Packages、Git、文件清单 | 切换文件或管理环境 | 左栏 |
| 代码 | Python 编辑区、Run | 编写及运行 | 中栏 |
| 应用预览 | 标题、滑杆、柱图 | 预览与交互 | 右栏 |

## 可复用细节

文件树、源码和渲染预览构成三个并排区域，预览控制保留在应用内。

## 待验证

截图支持可见结构。权限、运行状态、计费和跳转行为待验证。
