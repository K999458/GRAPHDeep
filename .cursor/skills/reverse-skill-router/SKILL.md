---
name: reverse-skill-router
description: Routes reverse engineering, APK/binary/JS analysis, authorized pentest, CTF, malware, firmware, and security-research tasks to the reverse-skill pack. Use when the user mentions 逆向, APK, Frida, IDA, Ghidra, CTF, 渗透, pentest, or security analysis.
---

# reverse-skill Cursor 入口

本仓库已安装 [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill)（VERSION `1.0.1`）。

**安装根目录（SKILL_ROOT）**：`.cursor/skills/reverse-skill/`

## 必须先读

1. `../reverse-skill/README_AI.md`（AI bootstrap）
2. `../reverse-skill/RULES.md`（行为链与授权门禁）
3. `../reverse-skill/skills/SKILL.md`（主路由）
4. `../reverse-skill/skills/MASTER-ROUTING.md`（快速梯子）
5. `../reverse-skill/skills/tool-index.md`（本机工具索引；若不存在则先刷新）

相对本文件的实际路径：

- 包根：`../reverse-skill/`
- 主控制器：`../reverse-skill/skills/SKILL.md`
- 路由矩阵：`../reverse-skill/skills/routing.md`
- 路由配置：`../reverse-skill/skills/config/routing.json`
- 工具索引：`../reverse-skill/skills/tool-index.md`

## Linux 首次 / 迁移后刷新索引

```bash
bash .cursor/skills/reverse-skill/skills/scripts/refresh-tool-index.sh
```

Linux 任务路由：

```bash
bash .cursor/skills/reverse-skill/skills/scripts/master-route.sh --hint "<task>"
```

案例初始化（对目标动手前必须完成授权门禁）：

```bash
bash .cursor/skills/reverse-skill/skills/scripts/case-init.sh --hint "<task>"
```

## 执行契约

1. 先路由，再动手。用 `master-route.sh` 或 `MASTER-ROUTING.md` 定 PRIMARY skill。
2. 对任何外部目标 ACT 前，`case-init` 的 `scope.md` 必须 `auth.status=granted`，并有合法 network profile 或 `offline-sample`。
3. 工具路径只认 `tool-index.md`，不要猜绝对路径。
4. 缺工具时按 `docs/platforms/linux.md` / `bootstrap-reverse.sh --list` 安装 **清单内能力**，不要猜测安装路径。
5. 本技能包仅用于授权安全研究、教学和自己拥有/已获书面授权的系统。未授权扫描、利用、绕过防护不在范围内。
