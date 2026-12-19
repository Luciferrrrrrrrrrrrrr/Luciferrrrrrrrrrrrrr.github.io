# 林喜煌的个人主页

站点地址：<https://luciferrrrrrrrrrrrrr.github.io/>

基于 **GitHub Pages + Jekyll（Chirpy 主题）** 搭建，通过 `.github/workflows/jekyll.yml` 在推送到 `main` 分支后自动构建部署。

## 内容结构

- `_config.yml`：站点标题、副标题、SEO 描述、社交信息、头像（`assets/config/avatar.jpg`）
- `_tabs/about.md`：「关于我」页面，含教育背景、研究方向、科研成果、教学实践、荣誉与联系方式
- `_posts/2026-12-19-cv.md`：置顶的完整个人简历（Curriculum Vitae），含影像记录
- `assets/img/`：压缩后的照片资源

更新内容后执行 `git add` / `git commit` / `git push`，等待 GitHub Actions 完成即可生效。

Chirpy 主题仓库：[cotes2020/jekyll-theme-chirpy](https://github.com/cotes2020/jekyll-theme-chirpy/)
