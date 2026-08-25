# 贡献指南

感谢你对 UTP Skill 的关注！我们欢迎各种形式的贡献。

## 如何贡献

### 报告问题

- 使用 [Issue 模板](https://github.com/utp-b2b/utp-skill/issues/new/choose) 提交 Bug 或建议
- 提交前请先搜索是否已有相似 Issue

### 提交代码

1. Fork 本仓库
2. 创建功能分支：`git checkout -b feature/your-feature`
3. 提交改动：`git commit -m "feat: add your feature"`
4. 推送分支：`git push origin feature/your-feature`
5. 创建 Pull Request

### 分支命名规范

- `feature/xxx` — 新功能
- `fix/xxx` — Bug 修复
- `docs/xxx` — 文档更新
- `refactor/xxx` — 重构

### Commit Message 规范

采用 [Conventional Commits](https://www.conventionalcommits.org/) 格式：

```
<type>(<scope>): <description>

[optional body]
```

常用 type：
- `feat` — 新功能
- `fix` — Bug 修复
- `docs` — 文档
- `refactor` — 重构
- `chore` — 构建/工具变动

scope 可选值：`skill`、`cli`、`docs`

### 开发流程

1. 在本地安装 `utp` CLI
2. 修改 `SKILL.md` 中的意图映射或交互规范
3. 在 Claude Code 中加载 Skill 并验证交互流程
4. 确保完整的购物流程（搜索→加购→下单）能正常运行

## 代码审查

所有 PR 需要至少一位 maintainer 审查通过后才能合并。审查关注点：

- 功能正确性：Skill 意图识别是否准确
- 兼容性：是否影响现有命令映射
- 文档同步：SKILL.md / README 是否同步更新

## 行为准则

请参阅 [Code of Conduct](./CODE_OF_CONDUCT.md)。我们致力于提供一个友善、包容的协作环境。

## 联系我们

- GitHub Discussions：一般性讨论
- Issue：Bug 报告和功能建议

再次感谢你的贡献！
