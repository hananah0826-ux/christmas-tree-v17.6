# christmas-tree-v17.6

Grand Luxury Tree v17.6.5 — Three.js + MediaPipe Hands 手势控制圣诞树。

- 源仓库：Hwescon/christmas-tree-v17.6
- 入口：`index.html`（分片加载器）
- 页面原文被拆成 114 个 base64 分片，存放在 `data/ch001.b64.txt` … `data/ch114.b64.txt`，由 `index.html` 在浏览器端按序解码、拼装并执行。

## 开启 GitHub Pages

仓库 → Settings → Pages → Source 选择 `Deploy from a branch`，分支 `main`，目录 `/ (root)`，保存后等待发布。

发布地址：https://hananah0826-ux.github.io/christmas-tree-v17.6/
