# AI playlist preview

Spotify iOS，iOS App，截图 312。H5 参考，覆盖截图可见区域。[原图](https://design.aroyna.com/resources/9a6572d9-cc8f-4353-bd17-2760d0b416cd.webp)

## 用途与归类

审核生成曲目，继续优化或创建歌单。Playlist → AI → GeneratedReview。

## 布局顺序

标题 → 曲目 → 正文 → 字段 → 底部

| 区块及位置 | 可见文案或字段 | 操作或状态 | 区块关系 |
| --- | --- | --- | --- |
| 曲目 | Sample track A,Sample artist / Sample track B,Sample artist / Sample track C,Sample artist | 识别作品、作者和内容类型 | 封面缩略位与两级文本逐行对齐 |
| 正文 | Recommendation note | 阅读说明 | 按阅读顺序显示在对应操作之前或之后 |
| 字段 | Refine the playlist | 输入或查找信息 | 字段标签和输入区纵向相接 |
| 底部 | Create | 继续、提交或分享 | 主要操作集中在底部 |

## 可复用细节

封面缩略位与两级文本逐行对齐。按阅读顺序显示在对应操作之前或之后。字段标签和输入区纵向相接。主要操作集中在底部。

## 待验证

HTML 使用静态封面、歌词结构、短片、账号和播放数据示意。账号及密码字段留空，播放、关注、分享、生成和购买动作待验证。
