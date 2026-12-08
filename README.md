# gausszhou.github.io

> Create Something Interesting

Gauss Zhou 的个人主页与工具导航站，基于 [VitePress](https://vitepress.dev/) 构建，通过 GitHub Pages 发布。

- 线上地址：<https://gausszhou.github.io/>
- 知识库站点：<https://www.gausszhou.top/>

## 技术栈

- [VitePress](https://vitepress.dev/) 1.6.x（静态站点生成）
- [pnpm](https://pnpm.io/) 11（依赖管理，版本由 `packageManager` 字段固定）
- [adm-zip](https://github.com/cthackers/adm-zip)（构建产物打包）

## 目录结构

```
.
├── docs/                     # 站点源文件
│   ├── index.md              # 首页（VitePress home 布局）
│   └── .vitepress/
│       ├── config.mts        # 站点配置
│       ├── navbar.ts         # 导航栏配置（当前未启用）
│       └── sidebar.ts        # 自动生成侧边栏（当前未启用）
├── scripts/compress.js       # 将 dist 打包为带版本号/时间戳的 zip
├── shells/gh-pages.sh        # 手动构建并强推 gh-pages 的脚本
├── .github/workflows/deploy.yml  # CI：构建并在 main 上自动部署
├── package.json
└── pnpm-lock.yaml            # 锁定的依赖版本
```

## 本地开发

要求 Node.js >= 18（CI 使用 22），并安装 pnpm 11。

```bash
pnpm install        # 安装依赖（严格按 lockfile）
pnpm dev            # 启动开发服务器（--host）
pnpm build          # 构建静态站点到 dist/
pnpm preview        # 预览构建结果
pnpm zip            # 将 dist/ 打包为 <name>_v<version>_<时间>.zip
```

## 部署

### 自动部署（推荐）

推送到 `main` 后，GitHub Actions（`.github/workflows/deploy.yml`）会自动：

1. 使用 `pnpm install --frozen-lockfile` 安装依赖
2. 执行 `pnpm build`
3. 将 `dist/` 发布到 `gh-pages` 分支，由 GitHub Pages 托管

Pull Request 只执行构建校验，不会部署；也可以在 Actions 页面手动触发 `workflow_dispatch`。

### 手动部署

```bash
sh shells/gh-pages.sh
```

脚本会删除旧 `dist`、安装依赖、构建，并在 `dist` 内初始化仓库后强制推送到 `origin gh-pages`。

## 首页内容维护

首页内容位于 `docs/index.md`：

- `hero.actions`：主推项目入口（litegraph、litegui、heatmap、Vue 拖拽组件等）
- `features`：在线工具导航卡片，指向 `gausszhou.github.io` 下部署的各个工具站点

新增工具时，在 `features` 中追加：

```yaml
- icon: 🛠️
  title: Tool Name
  details: 工具简介
  link: https://gausszhou.github.io/tool-name/
```

## License

个人站点，未单独声明开源许可证。
