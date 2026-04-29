# Obsidian-To-Web

<p>
  <a aria-label="GitHub commit activity" href="https://github.com/profxi111/obsidian-to-web/commits/master" title="GitHub commit activity">
    <img src="https://img.shields.io/github/commit-activity/m/profxi111/obsidian-to-web?style=for-the-badge"/>
  </a>
  <a aria-label="GitHub contributors" href="https://github.com/profxi111/obsidian-to-web/graphs/contributors" title="GitHub contributors">
    <img src="https://img.shields.io/github/contributors/profxi111/obsidian-to-web?color=orange&style=for-the-badge"/>
  </a>
  <a aria-label="Build status" href="#" title="Build status">
    <img src="https://img.shields.io/github/deployments/profxi111/obsidian-to-web/Production?logo=Vercel&style=for-the-badge"/>
  </a>
  <a aria-label="Powered by Vercel" href="https://vercel.com?utm_source=Craigary&utm_campaign=oss" title="Powered by Vercel">
    <img src="https://www.datocms-assets.com/31049/1618983297-powered-by-vercel.svg" height="28"/>
  </a>
</p>

[English](./README_EN.md)

---

一个基于 NotionNext 改造的静态博客系统，支持 **Notion** 和 **本地 Obsidian** 两种数据源模式。

## 核心特性

- **双数据源支持**：可选择使用 Notion API 或本地 Obsidian 仓库作为内容来源
- **本地优先**：无需依赖 Notion 服务，本地 Obsidian 仓库即可部署博客
- **静态导出**：支持完全静态导出，部署到任何静态托管服务
- **多主题支持**：内置多种精美主题，可一键切换
- **无需科学上网**：使用本地模式时，不依赖 Notion API

## 两种使用模式

### 模式一：Notion 模式

使用 Notion 作为内容管理和数据库，通过 Notion API 获取文章数据。

- 适合习惯在 Notion 中写作的用户
- 需要 Notion API 连接
- 支持多语言、多站点

### 模式二：本地 Obsidian 模式

直接使用本地 Obsidian 仓库作为内容来源，无需 Notion 账号和 API。

- 完全本地化，数据自主可控
- 利用 Obsidian 强大的笔记功能
- 无需科学上网访问 Notion
- 适合技术爱好者和隐私敏感用户

## 快速开始

### 环境要求

- Node.js >= 20
- Git

### 安装

```bash
# 克隆项目
git clone https://github.com/profxi111/obsidian-to-web.git

# 进入目录
cd obsidian-to-web

# 安装依赖
npm install
```

### 配置

复制 `.env.example` 为 `.env`，根据您的需求进行配置：

```bash
cp .env.example .env
```

### 启动开发服务器

```bash
npm run dev
```

访问 http://localhost:3000 查看博客。

### 构建部署

```bash
npm run build
```

## 部署到 Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/profxi111/obsidian-to-web)

## 预览效果

在线演示：https://preview.tangly1024.com/ ，点击左下角挂件可以切换主题。

| Next | Medium | Hexo | Fukasawa |
| -- | -- | -- | -- |
| <img src='./docs/theme-next.png' width='300'/> | <img src='./docs/theme-medium.png' width='300'/> | <img src='./docs/theme-hexo.png' width='300'/> | <img src='./docs/theme-fukasawa.png' width='300'/> |

## 项目结构

```
obsidian-to-web/
├── components/          # React 组件
├── conf/               # 配置文件目录
├── lib/                # 核心库
│   ├── cache/          # 缓存管理
│   ├── db/             # 数据获取层
│   ├── plugins/        # 插件系统
│   ├── site/           # 站点服务
│   └── utils/          # 工具函数
├── pages/              # Next.js 页面
├── public/             # 静态资源
├── scripts/            # 脚本工具
├── styles/             # 全局样式
└── themes/             # 主题目录
```

## 技术栈

- **框架**: [Next.js](https://nextjs.org)
- **样式**: [Tailwind CSS](https://www.tailwindcss.cn/)
- **渲染**: [React-notion-x](https://github.com/NotionX/react-notion-x)
- **评论**: [Twikoo](https://github.com/imaegoo/twikoo), [Giscus](https://giscus.app/zh-CN), [Gitalk](https://gitalk.github.io), [Cusdis](https://cusdis.com), [Utterances](https://utteranc.es)
- **图标**: [Fontawesome](https://fontawesome.com/v6/icons/)

## 致谢

- 感谢 [Craig Hart](https://github.com/craigary) 发起的 Nobelium 项目
- 感谢 [NotionNext](https://github.com/tangly1024/NotionNext) 团队的开源工作

## License

The MIT License.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=profxi111/obsidian-to-web&type=Date)](https://star-history.com/#profxi111/obsidian-to-web&Date)
