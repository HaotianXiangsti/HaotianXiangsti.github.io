# Haotian Xiang — personal website

Static site based on [Jon Barron's website template](https://github.com/jonbarron/jonbarron.github.io). No build step: `index.html` + `stylesheet.css` + `images/`.

## 部署到 GitHub Pages

1. 在 GitHub 新建一个 **public** 仓库，名字必须是 `<你的GitHub用户名>.github.io`。
2. 把本文件夹里的所有文件（包括隐藏文件 `.nojekyll`）上传到仓库根目录：网页上 *Add file → Upload files* 直接拖进去，或者用 git：
   ```bash
   git init && git add -A && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<用户名>/<用户名>.github.io.git
   git push -u origin main
   ```
3. 仓库 *Settings → Pages*：Source 选 *Deploy from a branch*，Branch 选 `main` / `(root)`，保存。
4. 一两分钟后打开 `https://<用户名>.github.io` 即可。

## 常改的地方

| 要改什么 | 在哪里 |
|---|---|
| 头像 | 替换 `images/profile.jpg`（正方形，会被裁成圆形） |
| CV | 同名覆盖 `data/Haotian_Xiang_CV.pdf` |
| GitHub 链接 | `index.html` 里 LinkedIn 后面那行注释，填上用户名后去掉注释 |
| News | `index.html` 里 `<ul class="news-list">` 下的 `<li>` |
| 加一篇代表作 | 复制一个 `<article class="paper">…</article>` 块改内容；加 `highlighted` 会变成黄色底 |
| 论文缩略图 | 放到 `images/`，建议 480×320（3:2），显示为 240×160 |
| 完整论文列表 | `id="publications"` 下面的 `<ul class="pub-list">` |

本地预览：直接双击 `index.html` 用浏览器打开即可。
