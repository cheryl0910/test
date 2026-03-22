# Spec Kit 规范驱动开发

## 快速开始

### 核心命令（通过 Claude Code 使用）

| 命令 | 用途 |
|------|------|
| `/speckit.spec` | 创建规范文件 |
| `/speckit.plan` | 创建实现计划 |
| `/speckit.checklist` | 创建检查清单 |
| `/speckit.tasks` | 查看任务状态 |
| `/speckit.test` | 生成测试代码 |
| `/speckit.verify` | 验证实现 |
| `/speckit.pr` | 创建 PR 描述 |

### 工作流步骤

1. **写规范** → `specs/` 目录下的 `.md` 文件
2. **做计划** → `plans/` 目录下的 `.md` 文件
3. **建检查清单** → 确保覆盖所有场景
4. **开发** → 按 plan 写代码
5. **测试** → 运行测试验证
6. **完成** → 更新 tasks.md

## 目录结构

```
project/
├── specs/          # 规范文档
├── plans/          # 实现计划
├── tasks.md        # 任务追踪
└── CLAUDE.md       # 本文件
```
