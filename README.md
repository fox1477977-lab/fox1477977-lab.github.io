# fox1477977-lab.github.io

基于 **[Gmeek](https://github.com/Meekdai/Gmeek)** 搭建的个人博客仓库，用于记录项目分享、硬件调试复盘与日常随笔。

## 启用与日常写作说明

> 首次完成全局构建后，Gmeek 会自动将本 `README.md` 更新为博客文章索引页。

1. **开启 GitHub Pages**（仅首次需要）：
   进入本仓库 **Settings → Pages → Build and deployment → Source**，选择 **GitHub Actions**。
2. **首次全局构建**：
   进入仓库 **Actions → build Gmeek → Run workflow** 手动触发一次全局生成，生成 `docs/` 页面与索引。
3. **日常写文章**：
   直接在仓库的 **Issues** 页面点击 **New issue**，写好标题与 Markdown 正文，**务必添加至少一个 Label（如 `项目分享`、`复盘随笔`）**，提交后 GitHub Actions 会自动构建并发布到 https://fox1477977-lab.github.io 。
