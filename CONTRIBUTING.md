# 贡献指南（Tanox 组织默认）

感谢你愿意改进 Tanox 下的项目。本文件作为组织级默认生效，具体仓库如果有自己的 `CONTRIBUTING.md`，以仓库内的为准。

## 提交前请确认

1. 仓库默认分支为 `main`；不要新建 `master` 分支。
2. 锁文件（`package-lock.json` / `bun.lock` / `Cargo.lock` / `pnpm-lock.yaml`）必须入库。
3. IDE 与本地状态目录（`.codebuddy/`、`.workbuddy/`、`.trae/`、`.idea/`、`.vscode/` 中的本地配置）不要提交。
4. 二进制大文件（图片、视频、字体、安装包）走 Git LFS 或存到 Release，单文件不要超过 10MB。
5. 不要提交任何密钥、`.env` 实体文件；需要演示时用 `.env.example`。

## 分支与提交

- 从 `main` 切出功能分支：`feat/短描述`、`fix/短描述`、`docs/短描述`。
- 提交信息采用 Conventional Commits：`feat: ...`、`fix: ...`、`chore: ...`、`docs: ...`。
- 一个 PR 只做一件事，描述里说清“为什么改”与“怎么验证”。

## PR 自检

- [ ] 本地能跑通的命令已跑（测试 / lint / 构建）
- [ ] 新增行为有对应测试或明确说明不测的原因
- [ ] 涉及用户可见变更的，已同步 `CHANGELOG.md` 与 README
- [ ] 无新增敏感信息、无大文件直接入库

## 质量基线

- 代码风格跟随仓库已有配置（ESLint / Prettier / rustfmt），不要引入第二套。
- 命名与目录结构保持一致，不要为一个功能开两套并行实现。
- 文档与代码不一致时，以代码为准并同步修文档。

## 报告问题

安全类问题请走 `SECURITY.md` 的私密渠道，不要开公开 Issue。功能缺陷与需求请用 Issue 模板。
