# 飞8 vs 飞马 🦄

一首童谣做成的小游戏：

> 飞八分钱干飞马，干的飞马笑哈哈。
> 不知飞八在哪里，飞马已经把碧玺。

## 玩法

- 移动「飞8」接飞马掉落的 **分钱🪙（+8）** 和 **碧玺💎（+20）**
- 拿到碧玺后 **5 秒内必须「干」到飞马** → 进入狂暴模式，可随便干飞马（每次 +15）
- 没拿到碧玺就干飞马 → 直接结束「碧都没玺也敢干？」
- 拿到碧玺却 5 秒没干到 → 结束「碧都玺了不敢干？」
- 满 **258 分** 触发彩蛋「恭喜你已经干爽飞马」

## 操作

- 鼠标 / 手指拖动（触屏角色自动上移，不会被手指挡住）
- 键盘方向键或 WASD

## 本地游玩

直接双击 `index.html` 用浏览器打开即可。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个仓库（例如 `feiba-game`，设为 Public）
2. 推送代码：
   ```bash
   git remote add origin https://github.com/你的用户名/feiba-game.git
   git push -u origin main
   ```
3. 仓库 **Settings → Pages → Source** 选 `Deploy from a branch`，分支选 `main`，目录 `/ (root)`，点 **Save**
4. 等 1 分钟左右，访问 `https://你的用户名.github.io/feiba-game/`
