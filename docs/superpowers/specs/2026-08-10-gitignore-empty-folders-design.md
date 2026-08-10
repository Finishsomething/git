# Git 忽略规则与空目录保留设计

## 目标

- 保留仓库中现有的空目录 `git-test`。
- 避免提交环境变量、日志、临时文件以及常见操作系统和编辑器生成文件。
- 在技术栈尚未确定时，不加入可能误排除源码或构建输入的语言专属规则。

## 方案

在 `git-test` 中添加空的 `.gitkeep` 文件，使 Git 可以跟踪该目录。更新仓库根目录的 `.gitignore`，加入以下保守规则：

- `.env` 和 `.env.*`，但允许提交 `.env.example`。
- `*.log`、`tmp/`、`temp/` 和 `.cache/`。
- `.DS_Store`、`Thumbs.db`、`.idea/` 和 `.vscode/`。

## 边界

- 不创建新的业务目录。
- 不修改或删除 `.env`。
- 不加入 Node.js、Python、Java 等技术栈专属规则。
- 只为当前存在的空目录添加占位文件；未来新增的空目录需要同样添加 `.gitkeep`。

## 验证

- `git check-ignore -v .env` 应显示 `.env` 被忽略。
- `git check-ignore -v .env.example` 应返回未被忽略。
- `git status --short` 应显示 `.gitignore`、`git-test/.gitkeep` 和本设计文档，不显示 `.env`。
