# Packlet Agent Skills

[English](README.md) | [简体中文](README.zh-CN.md)

用于通过 Packlet 将本地 Agent Skill 提交到锦囊的官方 Agent Skills。

## 可用 Skill

| Skill | 用途 |
| --- | --- |
| [`packlet-publisher`](skills/packlet-publisher/SKILL.md) | 根据 1–20 个本地 Agent Skill 创建或更新锦囊审核草稿。 |

## 安装

使用标准 Agent Skills 安装器安装 Publisher Skill：

```bash
npx skills add packlet-ai/skills@packlet-publisher -g -y
```

安装后的 Skill 通过 `npx` 调用最新的 `@packlet-ai/cli`，仓库和 Skill 目录不包含 CLI 副本。

## 提交流程

编码 Agent 根据 Publisher Skill 执行以下操作：

1. 选择 1–20 个 Skill 的准确 `SKILL.md` 路径。
2. 从当前 CLI 版本读取 Proposal Schema。
3. 仅将所选 Skill 的目录子树打包为本地 Bundle。
4. 请求创建者批准绑定目标 Workspace 的设备授权。
5. 创建新的锦囊审核草稿，或替换已有的更新草稿。
6. 返回普通的锦囊审核页面 URL。

Publisher Skill 和 CLI 没有发布锦囊的权限。创建者只能在锦囊审核页面中发布锦囊。

## 安全边界

- Publisher Session 仅包含草稿权限，并保存在项目和已安装 Skill 目录之外。
- CLI 排除 Git 元数据，并拒绝符号链接、路径越界、归档限制违规和高置信度凭证。
- 锦囊服务端会在创建草稿前重新校验上传内容。
- CLI 向标准输出写入结构化结果，不会输出 Publisher Session Token。

提交草稿前应检查所选文件。本地 Bundle 包含所选 Skill 的完整目录子树，包括脚本、参考资料和资源文件。

## 环境要求

- Node.js 20 或更高版本
- 支持 Agent Skills 的 Agent 环境
- 对目标 Workspace 具有管理权限的锦囊账号

## 仓库结构

```text
skills/
└── packlet-publisher/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

## 问题反馈

安装或提交流程问题可通过 [GitHub Issues](https://github.com/packlet-ai/skills/issues) 提交。

## 许可证

[MIT](LICENSE)
