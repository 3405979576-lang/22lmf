GitHub → Netlify 部署

把这个文件夹里的 index.html 和 netlify.toml 放进 GitHub 仓库根目录，然后提交并推送。
在 Netlify 里选择 Add new site → Import an existing project → GitHub，选择该仓库。
无需 Build command；Publish directory 使用 .（netlify.toml 已设置）。之后每次推送都会自动重新部署。

页面从 CDN 加载 Three.js，访客浏览 3D 模型时需要联网。
