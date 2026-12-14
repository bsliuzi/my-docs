# my-docs

开源软件开发课程实验七的MkDocs静态文档项目，使用GitHub Actions自动构建并部署到GitHub Pages。

- 文档源文件：`docs/`（Markdown）
- 站点配置：`mkdocs.yml`
- 自动部署工作流：`.github/workflows/deploy.yml`
- 部署分支：`gh-pages`（由工作流自动生成，请勿手工修改）

网站地址：https://你的GitHub用户名.github.io/my-docs/

## 本地预览

```bash
python -m pip install mkdocs-material
mkdocs serve
```

浏览器访问 http://127.0.0.1:8000 预览站点；`mkdocs build` 生成静态文件到 `site/` 目录。
