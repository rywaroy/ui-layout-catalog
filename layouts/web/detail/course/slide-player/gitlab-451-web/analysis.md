# 课件与音频播放页

GitLab，web，截图 451。Web 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/7da258f3-53cd-4d21-a3bf-7ee817b0f3a7.webp)

## 用途与归类

按课程章节阅读课件并切换幻灯片。detail → course → slide-player。

## 布局顺序

左栏 → 课程头部 → 播放区 → 课件正文

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 左栏 | Lessons、Introduction to TeamOps、About TeamOps | 切换课程章节 | 与播放区并列 |
| 课程头部 | Introduction to TeamOps / About TeamOps、进度条、Previous Page | 定位课程进度 | 位于课件上方 |
| 播放区 | Playing Audio、Prev、Slide 2 of 7、Next Slide | 切换页面和播放 | 顶部控制栏 |
| 课件正文 | TeamOps、右侧正文、页码索引 | 浏览幻灯片和说明 | 说明与画布并排 |

## 可复用细节

以上区块可作为布局骨架，操作入口按各区块所列顺序布置。

## 待验证

仅依据截图记录可见状态，后续交互与响应式行为待验证。
