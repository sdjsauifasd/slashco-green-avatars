# SlashCoGMod 绿模远程名单（GitHub Pages 方案）

本仓库用于给 VRChat 世界 `SlashCoGMod` 的「商店旁全员统一绿模」提供可随时在线热更新的模型名单。

## 1 分钟部署步骤（纯网页操作，不用命令行）

1. 登录 [GitHub](https://github.com) → 点右上角 `+` → **New repository**：
   - **Repository name**：例如 `slashco-green-avatars`
   - 必须选 **Public（公开）** → 点 **Create repository**。
2. 点 **uploading an existing file**，把本文件夹里的全部 4 个文件（`green_avatars.txt`、`index.html`、`.nojekyll`、`README.md`）拖进去 → 点 **Commit changes**。
3. 进入仓库顶部 **Settings → Pages**：
   - **Source** 选 `Deploy from a branch`
   - **Branch** 选 `main` / `/ (root)` → 点 **Save**。
4. 等待约 1 分钟，刷新 Pages 页面即可看到生成的网址，例如：
   - 预览页：`https://<你的GitHub用户名>.github.io/slashco-green-avatars/`
   - **给 VRChat 世界填的远程名单 URL**：
     `https://<你的GitHub用户名>.github.io/slashco-green-avatars/green_avatars.txt`

> 为什么推荐 `*.github.io` 而不是直接填第三方图床/网盘？
> 因为 **`*.github.io` 在 VRChat `VRCStringDownloader` 官方信任白名单内**，玩家进图无需勾选“允许不受信任的 URL”也能 100% 稳定拉取！

## 日常如何修改随机绿模列表？

- 随时在电脑或手机打开 GitHub 仓库 → 点开 `green_avatars.txt` → 点右上角铅笔（Edit）→ 增删 `avtr_...` 行 → **Commit changes**。
- 1~2 分钟后，VRChat 大厅里点商店旁面板的 **「刷新 GitHub 名单」** 即可立刻生效，**完全不需要重新打开 Unity 或重新上传世界**。
