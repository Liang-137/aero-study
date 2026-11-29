# 航概 · 随身练习

可在手机浏览器打开并添加到主屏幕的静态刷题网页。

当前公开网址：https://aero-study-mobile-1129.liangjiahao0326.chatgpt.site

## 上传 GitHub 并启用 GitHub Pages

1. 在 GitHub 新建 Public 仓库，例如 aero-study。
2. 将此文件所在目录的内容上传到仓库根目录，包含 .github/、dist/、tests/、package.json 和 README.md。根目录应能直接看到 dist 文件夹。
3. 打开仓库 Settings → Pages，将 Source 设为 GitHub Actions。
4. 打开 Actions，选择 Deploy GitHub Pages，点 Run workflow；向 main 或 master 分支提交更新也会自动部署。
5. 等工作流完成，在 Settings → Pages 或部署结果中打开网址。项目站点通常为 https://你的用户名.github.io/仓库名/ 。

若首次上传时因 Pages 尚未启用而失败，完成第 3 步后重新运行工作流即可。
只发布 dist/，不需要服务器、数据库或安装依赖。

官方部署说明：https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages

## 手机使用

安卓：Chrome 或 Edge → 菜单 → 安装应用/添加到主屏幕。
iPhone：Safari → 分享 → 添加到主屏幕。
微信内置浏览器中请先选择“在浏览器打开”。
首次联网等待“离线题库已准备好”，之后可在同一浏览器离线练习；清除缓存后需重新联网。

## 功能与数据

1,110 道纯文字单选、多选题，35 道看图题保留 31 幅独立配图。支持章节顺练、全书随机、随机 100 题、错题、收藏、进度续练以及记录备份和恢复。答对自动下一题，答错显示正确答案并加入错题集。随机测验从 1,090 道有答案的题中不重复抽取，每题 1 分；第六章 20 题暂无答案，仅自查。

题库由用户提供的 PDF 转为文字并修正异常，未逐字人工校对全部内容，答案沿用提供的参考答案图。

进度、错题、收藏仅保存在当前设备当前浏览器，不上传 GitHub，也不跨设备同步。迁移至 GitHub Pages 后，旧网址的记录不会自动共享，可先在旧站备份，再在新站恢复。小程序旧记录不自动迁入。

## 开发

- dist/：全部网页文件及资源。
- .github/workflows/deploy-pages.yml：GitHub Pages 自动部署。
- tests/core.cjs：核心逻辑与题库完整性测试。

核心测试：node tests/core.cjs
本地预览：python -m http.server 18876 --directory dist

支持 GitHub Pages 的仓库子路径，离线缓存按路径隔离。没有绑定 Sites 或 OpenAI 服务，不含站点凭据。
