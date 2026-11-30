# 🎄 Christmas Piano Advent Tree / 圣诞钢琴日历树

A hand-gesture Christmas web game: gather the stars into a tree with your fists, watch the tree play the Jingle Bells chorus and open days 1–6, then play the verse ("Dashing through the snow…") across both pianos to open days 7–12. Finally, pinch the gifts under the pianos and hang them on the tree.

用手势玩的圣诞网页小游戏：双手握拳把星光聚成圣诞树，树先弹《铃儿响叮当》副歌、打开第 1–6 天；你再接着弹主歌（左右两架钢琴都要用），打开第 7–12 天。最后用拇指和食指捏住钢琴下的礼物，挂到圣诞树上。

**Play / 试玩：** https://yllld8848lilyang.github.io/xmas-piano-tree/

- Open in Chrome on a computer and allow the camera. / 请用电脑 Chrome 打开，并允许摄像头。
- Hand tracking uses MediaPipe Hands (loaded online). / 手势识别使用在线加载的 MediaPipe Hands。
- No camera? Mouse and keyboard work too. / 没有摄像头也可以用鼠标和键盘玩。
- Use your own photos: click **📷 Use my photos** (top right) or drop images onto the page. They stay in your browser and are not uploaded; days without a photo keep the defaults. / 右上角「📷 换成我的照片」或把图片拖进页面即可换成自己的照片，只在你的浏览器里使用、不会上传；不足 12 张的天数用默认照片。

Single-file app: everything is in `index.html`.

## For the developer / 开发者说明

- Default calendar photos are `photos/p01.jpg` … `p12.jpg` for days 1–12 (web-size copies, no EXIF). After replacing them, bump `PHOTO_VER` in `index.html` so browsers reload them. (`p13`–`p20` are spare and not used.)
- 默认日历照片是 `photos/p01–p12`，对应第 1–12 天。换照片后把 `index.html` 里的 `PHOTO_VER` 改个数字，浏览器才会重新加载。（`p13–p20` 是备用的，游戏里不用。）
