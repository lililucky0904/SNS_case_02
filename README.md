# SNS 动态审核台 · GitHub Pages 部署说明

## 目录结构

```
.
├── index.html      # 网站首页（所有 CSS/JS 已内联）
├── .nojekyll       # 告诉 GitHub Pages 不要用 Jekyll 处理
└── README.md       # 本说明
```

## 部署步骤

1. 在 GitHub 新建一个仓库（public 或 private 均可，Private 需要 GitHub Pages 付费计划）。
2. 把本目录里的 `index.html` 和 `.nojekyll` 上传到仓库**根目录**。
   - 如果使用 `docs/` 目录发布，就把这两个文件放到 `docs/` 下。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 里选择：
   - Source: **Deploy from a branch**
   - Branch: **main**（或你的默认分支）
   - Folder: **/ (root)**（如果放在 docs 下则选 **/docs**）
5. 点击 **Save**，等待 1–2 分钟。
6. 页面顶部会显示访问地址，通常是：
   `https://<你的用户名>.github.io/<仓库名>/`

## 注意事项

- 页面是纯静态单文件，不依赖 Node、后端或数据库。
- 图片使用原始 OSS 外链，访问者需要能正常访问该 OSS 域名。
- 初审 / 二审标签保存在访问者自己的浏览器 localStorage 中，不同人之间的标注互不影响。
- 首次打开会自动写入预置标签；之后手动修改会保存在本机浏览器。
- 如果以后更新了 `index.html`，重新上传覆盖即可，GitHub Pages 会自动更新。
