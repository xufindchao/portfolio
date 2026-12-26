# portfolio

室内设计师个人作品集网站源码，部署在 GitHub Pages。

## 结构

- `index.html` — 单页站点：设计项目 / 摄影 / 文字 / 关于
- `styles.css` — 样式

## 修改内容

直接编辑 `index.html`：
- 把「徐某某」换成你的名字；把 `you@example.com` 换成常用邮箱；
- 三个设计项目卡片：改文字，把 `.thumb-1/2/3` 的背景换成自己的封面图（可在 `assets/` 放图后改成 `background: url(assets/xxx.jpg) center/cover;`）；
- 摄影区 `.ph-1..4` 同理换成照片；
- 文章列表填上公众号文章标题和链接。

## 启用 GitHub Pages

仓库 Settings → Pages → Build and deployment：Source 选 **Deploy from a branch**，Branch 选 `main` 和 `/ (root)`，保存后等待 1-2 分钟即可通过 `https://xufindchao.github.io/portfolio/` 访问。

如后续要换自定义域名，在 Pages 设置里填写即可。
