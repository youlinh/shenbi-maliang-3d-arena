# 神笔马良 · 立体擂台

[在线游玩](https://youlinh.github.io/shenbi-maliang-3d-arena/) · [星光游戏屋](https://youlinh.github.io/#catalog)

画出自己的英雄，给它取名、配招，和 20 位原有英雄一起参加四对四擂台赛。

## 开始玩

- **自创角色**　用手指或鼠标画几笔，点「唤醒本体」。游戏会根据轮廓和颜色猜出角色。猜错时，在「它像什么」里写上「蓝色飞龙」等提示。拖动角色可以转身。
- **发明大招**　组合招式、打法和附加效果，点「试招」预览，再点「上阵」。自创角色的血量最高 100 万，每次大招的总伤害最高 20 万。
- **选将绘画**　先点队伍中的位置，再从图鉴里挑英雄。切换到「对手」也能给电脑选将。
- **直接开战**　点对手集中攻击，点亮起的招式释放大招，也可以打开自动放招和两倍速。90 秒后先比存活人数，再比剩余血量比例之和。

## 离线游玩

下载 [单文件游戏](https://raw.githubusercontent.com/youlinh/shenbi-maliang-3d-arena/main/dist/index.html)，用浏览器打开。画作、阵容和设置保存在当前浏览器中。原站、GitHub Pages 和本地文件的存档各自独立。

## 发布

游戏的页面、脚本和图片都在 `dist/index.html` 中，无需安装依赖或构建。GitHub Pages 从 `gh-pages` 分支的根目录发布。更新时，先在 `main` 提交并推送，再执行 `git subtree push --prefix=dist origin gh-pages`。
