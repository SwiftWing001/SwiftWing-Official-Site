# SwiftWing 产品与开发文档中心

本仓库是 SwiftWing 五套公开文档的统一入口，负责产品选型、能力介绍、使用路径和文档导航。具体接线、参数、飞行步骤、固件与代码说明继续在各自独立手册中维护。

## 本地预览

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m mkdocs serve
```

默认访问地址：`http://127.0.0.1:8000/`

## 发布前检查

```powershell
.\.venv\Scripts\python.exe -m mkdocs build --strict
```

推送到 `master` 后，`.github/workflows/docs-pages.yml` 会自动构建并发布 GitHub Pages。仓库的 Pages Source 需要设置为 **GitHub Actions**。

## 内容维护边界

- 本仓库维护：产品定位、型号对比、学习路径、文档入口和支持信息。
- 独立手册维护：开箱、接线、飞控设置、飞行操作、开发命令、维护与故障排查。
- `docs/` 与 `mkdocs.yml` 是源码。
- `site/` 和 `site-preview/` 是可重新生成的构建产物，不应提交。
- 产品参数只有在对应手册确认后才能写入本入口，避免多个仓库出现冲突数据。
