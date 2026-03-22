# 西安文旅官网（Hugo）

这是一个基于 **Hugo** 构建的西安文旅官方网站示例，包含：

- 官网首页（品牌介绍 + 热门推荐 + 服务入口）
- 栏目页：热门景点、地道美食、推荐路线、文旅资讯
- GitHub Pages 自动部署（GitHub Actions）

## 本地开发

1. 安装 Hugo（extended 版本优先）  
2. 运行开发服务器：

```bash
hugo server -D
```

浏览器访问 `http://localhost:1313/`。

## 构建静态文件

```bash
hugo --gc --minify
```

构建产物位于 `public/`。

## GitHub Pages 配置说明

仓库内已包含工作流：`.github/workflows/hugo-gh-pages.yml`  
推送到 `main`（或当前分支）后会自动构建并发布到 Pages。

如需正式上线，请在 `hugo.toml` 中将 `baseURL` 修改为你的真实地址，例如：

```toml
baseURL = "https://<github-username>.github.io/<repo-name>/"
```
