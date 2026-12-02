# RepoFlow · GitHub 仓库文件管理器

RepoFlow 是一个单文件 HTML 网页应用，用于在浏览器中连接 GitHub，完成仓库创建、文件浏览、上传覆盖、文本在线编辑、README 预览以及仓库详情设置。项目使用原生 HTML、CSS 和 JavaScript 编写，无需安装构建工具或后端服务。

## 功能特性

- **仓库管理**：在个人账号下新建公开或私有仓库，可初始化 README。
- **文件浏览**：按目录浏览仓库内容，支持返回上级目录和目录导航。
- **文件上传**：支持多文件选择和拖拽上传，可覆盖同名文件。
- **在线编辑**：直接在浏览器中修改 UTF-8 文本文件，并填写提交说明后保存到 GitHub。
- **README 预览**：查看 README Markdown 预览，也可切换到源码模式。
- **仓库详情**：查看可见性、默认分支、主语言、仓库大小、Star、Fork、Issues、创建与更新时间等信息。
- **仓库设置**：修改仓库名称、描述、主页地址、私有/公开状态和默认分支。

## 界面预览

### 登录连接

![登录连接界面](screenshots/login.png)

### 文件管理

![文件管理界面](screenshots/files.png)

### README 预览

![README 预览界面](screenshots/readme.png)

### 详情与设置

![仓库详情与设置界面](screenshots/details.png)

## 快速开始

1. 下载或克隆本项目。
2. 使用 Chrome 或 Edge 打开 `index.html`。
3. 在 GitHub 生成 Personal Access Token：
   - 推荐使用 Classic Token，并勾选 `repo` 权限；
   - 若使用 Fine-grained Token，需要授予目标仓库的 Contents 读写权限，以及仓库设置所需的管理员权限。
4. 将 Token 粘贴到应用中并连接。

> Token 仅保存在当前页面内存中，不会写入浏览器本地存储；刷新或关闭页面后需要重新填写。

## 技术说明

- 原生 HTML / CSS / JavaScript，无框架、无构建步骤。
- 直接调用 GitHub REST API，不经过第三方后端服务。
- 单文件运行，复制到任意可静态访问的位置即可使用。

## 使用限制

- 当前版本面向个人账号仓库，默认操作仓库默认分支。
- 单文件上传上限为 20 MB。
- 在线编辑和 README 预览主要面向 1 MB 以内的 UTF-8 文本。
- 二进制文件、非 UTF-8 编码文件和超大文件建议在本地编辑器中修改。
- 修改仓库名称、可见性、默认分支等设置需要对应仓库的管理员权限。

## 项目结构

```text
RepoFlow-GitHub-App/
├── index.html              # 应用主文件
├── README.md               # 项目介绍
└── screenshots/            # README 预览截图
    ├── login.png
    ├── files.png
    ├── readme.png
    └── details.png
```

## 作者

zouhao2004
