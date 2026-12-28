# ember-site

《余烬》三部曲官网 · CYRENE（独立站点，不依赖主站）

线上地址：https://slildisn.github.io/ember-site/ （首次需在仓库设置里开启 Pages）

## 文件

- `index.html` — 整站单文件，68,254 字节，md5 `d77a2edc105091f1e219afe19b80b640`，零构建、零依赖。

## 发布流程

1. **首次开启（只需一次）**：Settings → Pages → Source 选 `Deploy from a branch` → 分支 `main` → 目录 `/ (root)` → Save。等 1 分钟左右访问线上地址就能看到。
2. **日常更新**：直接改根目录 `index.html` 并提交到 `main`，Pages 会自动重新发布，不需要构建、不需要手动部署。
3. **备用通道**：若把 Source 改成 `GitHub Actions`，可手动 Run 仓库里的 `deploy` 工作流（`.github/workflows/deploy.yml`）发布同样内容。

## 注意

- 页面截图走 raw.githubusercontent.com 外链，需联网才会显示。
- 站点不收集数据、不需要账号。
