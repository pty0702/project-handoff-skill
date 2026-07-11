---
name: project-handoff
description: "Use when the user says 'handoff' (the single most important trigger — saying this one word in a fresh project means 'create the empty HANDOFF.md skeleton now') or any of: '写handoff/更新handoff/交接/收尾/交付/打包项目/项目做完了/上下文快满了/换窗口继续/给下一个agent'. Two main uses: (1) create/update HANDOFF.md as a living doc from project day 0, (2) wrap final delivery with README + GitHub push. Produces HANDOFF.md detailed enough that a new Claude/opencode/mimo window can cold-start without asking any background question — every item must include concrete file paths, line numbers, function names, error text, commands. CLI-agnostic: works in claude-code, opencode, mimo-code, plain Hermes."
version: 2.0.0
author: 西塔
contact: ptyo7o2
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [handoff, continuity, documentation, github, readme, workflow, session-continuity]
    related_skills: [github-pr-workflow, github-repo-management, github-auth, plan, requesting-code-review, personal-idea-capture]
---

# Project Handoff · 持续可接手的项目交付

把"项目上下文跨 session 延续"标准化为一条流水线。无论你这次用的是 Claude Code、opencode、mimo-code 还是普通 Hermes，无论你在项目的哪个阶段——刚启动、调试中、做完一个里程碑、或者上下文快满了要换窗口——按本 skill 执行后产出的 HANDOFF.md 都必须让下一个 session 的 AI **零背景问题直接动手**。

## 最简用法（用户视角）

**只要说一句 `handoff`，AI 就会按本 skill 行动。** 不需要其他话。

| 用户说什么 | AI 做什么 |
|------------|-----------|
| **「handoff」**（新项目、空目录） | 创建 `HANDOFF.md` 空骨架（12 项 + Resume Prompt 模板），等用户填第 1 / 2 / 9 项 |
| **「handoff」**（已有项目、已有 HANDOFF.md） | 读取现有 HANDOFF.md，增量更新（追加第 3 / 6 / 7 项，改第 9 项，更新时间戳和变更日志） |
| **「handoff」**（项目刚做完） | 走 wrap-final 模式：HANDOFF.md 完整收尾 + 中文 README.md + commit + push + 更新 TODO.md |
| **「handoff」**（上下文快满了） | 走 wrap-mid 模式：完整生成 HANDOFF.md，Resume Prompt 写好待粘贴 |
| **新进展汇报**（「XX 模块做完了」「修了个 bug」「加了文件 Y」「测试通过了」「push 到 GitHub」） | **自动触发** update 模式：增量更新 HANDOFF.md；如果用户提到 push / commit，同步 commit README 和代码 |
| 「更新 handoff」「写 handoff」 | 显式 update 模式 |
| 「收尾」「交接」「项目做完了」 | 等价于「handoff」（alias） |

**关键原则**：用户说「handoff」一个词时，AI 必须**自主判断**当前是哪种场景并执行对应分支，不应该反问「您想创建还是更新」。判断依据：是否存在 `HANDOFF.md`、是否处于收尾阶段、上下文是否快满。**当用户汇报新进展（"XX 做完了""加了 Y""push 上去了"）时，AI 也必须自动调用本 skill**，不需要用户额外说"更新 handoff"。

## 何时使用

**强制触发的 4 种场景**：

| 场景 | 触发词 | 模式 |
|------|--------|------|
| A · 上下文快满了 | 「上下文快满了」「换窗口」「给下一个 agent」「接着上次干」 | `wrap-mid`（生成完整 handoff 准备换窗） |
| B · 完成一个阶段 | 「完成了 XX 模块」「这个 milestone 收尾」「更新一下 handoff」 | `update`（追加 + 重写当日片段） |
| C · 项目最终交付 | 「项目做完了」「收尾」「打包交付」「上传 GitHub」「写 README」 | `wrap-final`（HANDOFF + README + push + TODO） |
| D · 接手别人/未来的我 | 「读 HANDOFF 继续干」「上次做到哪了」「接着 handoff」 | `resume`（读 → 复述 → 干） |
| E · **新进展自动汇报**（自动触发） | 「XX 模块做完了」「修了个 bug」「加了文件 Y」「测试通过了」「加了个 API」 | `update`（**不需要用户明说，自动调用**） |
| F · **commit / push 时同步**（自动触发） | 用户主动 commit 或 push、或说「提交一下」「push 上去」 | `update + commit`（同步刷 README、commit 代码 + README；HANDOFF 不进 git） |

**关于自动触发**（E 和 F）：当用户汇报任何实质性进展时，AI 必须**主动**：
1. 读现有 `HANDOFF.md`，把新进展写入第 3 / 6 / 7 项
2. 改第 9 项（下一步）反映新状态
3. 改时间戳和变更日志
4. 如果用户提到 push/commit，或进展是「做完了」，**同步**更新 README.md 并 `git add . && git commit && git push`（**只 commit README 和代码，不 commit HANDOFF**）

**不要用于**：
- 还在探索需求阶段、代码都没写——先开 TODO 条目再说
- 单文件临时脚本（不值得建 HANDOFF）
- 已 wrap 过的同一个 commit（重复触发会污染 HANDOFF 历史）

## 核心原则（违反任何一条 = 重做）

1. **HANDOFF.md 是 LOCAL 文件，永远不 commit、不推 GitHub**。它可以包含凭据、密码、服务器账号、真实数据等敏感信息——因为它本身不进 git。公开仓库里只放 README.md 和代码。**这一点是硬约束**——违反 = 安全事故。
2. **HANDOFF 是给下一个 AI 看的，不是给人看的**。人看 README，下一个 AI 看 HANDOFF。两者分工互补，绝不重复。
3. **零背景问题 = 验收红线**。新窗口的 AI 读完 HANDOFF 必须能直接动手；如果它还会反问「这个项目是什么」「上次改到哪了」「报错是什么」，就是不合格——回去补具体细节。
4. **禁止泛泛总结**。**「已完成主要功能」「部分调试中」「基本可用」全部禁止**。每一条都要带：`文件名:行号` / `函数名` / `报错原文` / `命令` / `测试结果`。这是用户在提示词里点名要求的。
5. **失败方法必须留痕**（HANDOFF 第 7 项）。避免下一个 session 重复踩同一个坑——这是高 ROI 的一节，不能省。
6. **新窗口第一条提示词必须写进 HANDOFF**。HANDOFF 的最后一段必须是「Resume Prompt」——下一个 session 启动后第一句话就贴这个。**不允许把它单独丢在聊天里**（容易丢）。
7. **CLI 无关**。skill 内部只用 `git` / `gh` / 文件系统命令，不依赖任何 AI coding CLI 的内置 API——Claude Code / opencode / mimo / Hermes 都能直接跑。
8. **HANDOFF 是活文档**。每个阶段都要更新，不只是收尾写一次。每次更新保留旧版本日期，方便回溯。
9. **README 中文**（仅 wrap-final 模式）。这是用户偏好（见 USER PROFILE：默认中文）。README 与 HANDOFF 内容不重复：README 给陌生人，HANDOFF 给 AI。
9. **区分「登记 TODO」与「开始执行」**（用户红线）。当用户说「记到 todo / 帮我记一下 / 登记一下 / 待办」时，**只在 `C:\Users\pty07\TODO.md` 加条目 + 拓展块，不动手实现**。触发词 ≠ 授权执行；只有「开始做 / 继续做 / 启动 / 写一个 / 实现它」等明确动词才进入实现。已踩反例：把「想做 handoff skill」理解成「开始写 skill」直接落盘。补救动作：删 / 撤 skill 文件、把 TODO 条目放回「待办」段、留一句"现状：未开始"防重做。

---

## 流水线总览

```
                  ┌─────────────────────────────────┐
                  │  识别模式 (update / wrap-*)     │
                  └───────────────┬─────────────────┘
                                  ↓
                  ┌─────────────────────────────────┐
                  │  1. 盘点：git status / log / ls  │
                  │  2. 读现有 HANDOFF（如有）       │
                  │  3. 收集 12 项细节               │
                  └───────────────┬─────────────────┘
                                  ↓
                  ┌─────────────────────────────────┐
                  │  4. 写/更新 HANDOFF.md          │
                  │     12 项 + Resume Prompt        │
                  └───────────────┬─────────────────┘
                                  ↓
                  ┌─────────────────────────────────┐
                  │  5. 写中文 README.md（仅 wrap） │
                  │  6. git commit + push（仅 wrap） │
                  │  7. 更新 TODO.md                 │
                  └─────────────────────────────────┘
```

---

## 第 1 步 · 识别模式 + 盘点

```bash
# 当前仓库状态（必跑）
git status --short
git log --oneline -10
git remote -v

# 现有 HANDOFF（关键：先读再改，不要覆盖历史）
ls -la HANDOFF.md 2>/dev/null && echo "---" && cat HANDOFF.md
ls -la README.md  2>/dev/null && echo "---" && cat README.md

# 服务器相关（如果有）
command -v ssh >/dev/null && ssh -V 2>&1
```

识别信息：
- 项目类型（新仓库 / 已有仓库 / 跨多仓库）
- 当前模式（对照上方触发表）
- 是否有现有 HANDOFF——如果有，**增量更新**而不是整篇覆盖
- 是否有服务器（决定第 10 项要不要填）

---

## 第 2 步 · 收集 12 项细节（信息收集 checklist）

**强制要求**：每项都要具体到「文件名:行号 / 函数名 / 报错原文 / 命令」。收集时把 todo 标好，避免漏项。

```
[ ] 1. 项目目标（1-2 句话：做什么、给谁用、解决什么问题）
[ ] 2. 当前功能/修改需求（输入输出、验收标准）
[ ] 3. 已完成内容（按模块、注明测试状态、未完成写清卡在哪）
[ ] 4. 已修改/新增文件清单（路径 + 改动 + 函数/字段）
[ ] 5. 关键代码位置（文件:行号 + 干什么）
[ ] 6. 当前报错或未解决问题（报错原文 + 复现步骤 + 怀疑原因）
[ ] 7. 已尝试但失败的方法（做了什么 → 结果 → 是否回滚）   ← 高 ROI，不要省
[ ] 8. 当前配置（端口 / 接口 / 模型 / 环境变量 / .env 路径）
[ ] 9. 下一步执行计划（按优先级、可执行，不是"继续优化"）
[ ] 10. 服务器信息（连接方式 + 账号 + 路径 + 当前服务）   ← 涉及服务器时填
[ ] 11. Resume Prompt（新窗口第一条提示词，直接能贴）     ← 必须有
[ ] 12. 变更日志（每次更新追加日期 + 改了什么）           ← 活文档关键
```

**收集技巧**：
- **代码位置**：用 `grep -n` 或 IDE 的「转到行」找精确行号，不要写"大概在 XX 文件里"
- **报错原文**：直接从终端复制，别自己改写
- **失败方法**：哪怕是死胡同也要写，写明"X 方案尝试 → 报错 Y → 已 git revert"
- **服务器密码**：参考用户偏好——可以写明文到 HANDOFF（HANDOFF 本身就是本地文件，commit 前确认是否进 git）

---

## 第 3 步 · 写 HANDOFF.md

**路径**：`<项目根>/HANDOFF.md`

**骨架**（见 `templates/handoff.md` 完整版，下方是必须遵守的字段顺序）：

```markdown
# HANDOFF · 项目交接

> 给下一个 session 的 AI（Claude Code / opencode / mimo / future-me）。
> 人请看 README.md。本文件专为零背景问题接手而写。
>
> **Resume Prompt 在最后一段**——新窗口第一条消息直接贴它。

最后更新：YYYY-MM-DD HH:MM
模式：update | wrap-mid | wrap-final | resume

---

## 1. 项目目标
<1-2 句话>

## 2. 当前功能/修改需求
- 输入：<具体输入>
- 输出：<具体输出>
- 验收标准：<怎样算做完>

## 3. 已完成内容（按模块）

### 模块 A
- ✅ A.1（已测试）：<具体功能>，测试 `<命令>`，结果 `<输出>`
- ✅ A.2（已测试）：...
- 🚧 A.3（部分实现）：卡在 `<报错或缺失条件>`

### 模块 B
...

## 4. 已修改/新增文件清单

| 路径 | 操作 | 改动说明 |
|------|------|----------|
| `src/main.py:42` | 修改 | 新增 `def parse_input()` |
| `src/db.py` | 新增 | SQLite 连接封装 |
| `tests/test_smoke.py:18-35` | 修改 | 加了 3 个 case |

## 5. 关键代码位置

- `src/main.py:42` —— `parse_input()` 入口，参数是 X，返回 Y
- `src/db.py:78` —— `query()`，拼 SQL 在这
- `config.yaml:12` —— 加载配置的位置
- 入口命令：`python -m myproject --input foo`

## 6. 当前报错或未解决问题

### 报错 6.1
**原文**：
```
Traceback (most recent call last):
  File "src/main.py", line 88, in <module>
    result = parse(args)
TypeError: parse() missing 1 required positional argument: 'options'
```
**触发条件**：CLI 调用时不传 `--options` 时
**复现步骤**：
1. `python -m myproject --input foo`（不带 --options）
2. 见上面 traceback
**怀疑原因**：可能是 `argparse` 默认值没设；但 `parse()` 在 `src/parser.py:23` 里定义的签名是 `(input, options=None)`，看起来应该 OK，需要确认调用链

### 未解决问题 6.2
- XX 模块还没接入主流程
- YY 测试没跑（缺 `<依赖>`）

## 7. 已尝试但失败的方法（防止重蹈覆辙）

| # | 尝试 | 结果 | 是否回滚 |
|---|------|------|----------|
| 1 | 用 `subprocess.run` 调外部命令 | Windows 上 `shell=False` 时路径有空格报错 | 是，已改回纯 Python |
| 2 | 把 SQLite 换成 Postgres | Docker 起 PG 太重，deadline 不够 | 是，回滚到 SQLite |
| 3 | 用 `pandas.read_csv` 读大文件 | 4GB 文件 OOM | 是，改用 `csv` stdlib 流式读 |

## 8. 当前配置 / 端口 / 接口 / 模型 / 环境变量

- **本地端口**：`8000`（FastAPI 在 `http://127.0.0.1:8000`）
- **API endpoint**：`https://api.openai.com/v1/chat/completions`，模型 `gpt-4o-mini`
- **环境变量**（`.env`，路径 `./.env`，**不要 commit**）：
  - `OPENAI_API_KEY` —— 第三方 API
  - `DB_PATH` —— 默认 `./data.db`
  - `LOG_LEVEL` —— 默认 `INFO`
- **配置文件**：
  - `config.yaml` —— 应用配置（端口、超时）
  - `~/.config/opencode/opencode.json` —— AI 模型路由
- **关键命令**：
  - 启动：`uvicorn main:app --port 8000`
  - 测试：`pytest tests/ -v`

## 9. 下一步执行计划（按优先级）

1. **【高】修 6.1 报错**：在 `src/parser.py:23` 给 `options` 加默认值 `None` 或在 `src/main.py:88` 调用前补上
2. **【高】补 6.2 的 XX 模块接入**
3. **【中】把 test_smoke 的覆盖率从 60% 提到 85%**
4. **【低】优化 7.3 的 csv 读取性能**（不是阻塞，先跳过）

## 10. 服务器信息（如涉及）

- **连接方式**：SSH
- **主机**：`server.example.com`
- **端口**：`2222`（非默认 22）
- **用户名**：`pty07`
- **密码/密钥**：密钥路径 `~/.ssh/server_ed25519`（**不要 commit**）
- **系统**：`Ubuntu 22.04 LTS`
- **项目部署路径**：`/opt/myproject/`
- **配置文件**：
  - `/opt/myproject/.env`
  - `/etc/nginx/sites-enabled/myproject.conf`
  - `/opt/myproject/docker-compose.yml`
- **当前运行的服务**：
  - `myproject.service`（systemd），监听 `:8000`
  - `nginx`，监听 `:80/:443`，反代到 `:8000`
  - `postgres.service`，监听 `:5432`，仅本机
- **重启命令**：`ssh server 'sudo systemctl restart myproject'`
- **日志查看**：`ssh server 'journalctl -u myproject -f'`
- **防火墙注意**：开了 `:80/:443`、`:2222`，其他端口从外网不可达

## 11. Resume Prompt（新窗口第一条提示词）

```
请先阅读 ./HANDOFF.md 和项目代码，继续上次任务。

特别注意：
- 第 6 项的报错（已记录原文和复现步骤），不要从零复现
- 第 7 项是已失败的方案，**不要重蹈覆辙**
- 第 9 项是下一步计划，按优先级执行

具体任务：<这一轮要做的具体事，比如"修 6.1 的 TypeError"或"完成 9.3 的覆盖率提升">

完成本轮后请按 project-handoff skill 更新 HANDOFF.md 的"已完成内容"和"下一步执行计划"，并在最后贴一段新的 Resume Prompt。
```

## 12. 变更日志

- YYYY-MM-DD HH:MM · vN · <模式> · <本次改了什么>
  - 修了 X
  - 加了 Y
  - 下一步从 9.x 开始
- YYYY-MM-DD HH:MM · vN-1 · update · ...
```

---

## 第 4 步 · 写中文 README.md（仅 `wrap-final` 模式）

**路径**：`<项目根>/README.md`

骨架见 `templates/readme-zh.md`。

要点：
- 中文为主，技术词可保留英文
- 必须有：项目简介 / 快速开始 / 功能列表 / 配置 / 目录结构 / FAQ / 路线图 / 许可证
- 不要在 README 里贴大段代码，能链 examples/ 就链

---

## 第 5 步 · 提交 + 推送（仅 `wrap-final` 模式）

```bash
# 1. 检查 .gitignore 别把 .env / node_modules / __pycache__ / .venv 提交
#    【关键】HANDOFF.md 必须已经在 .gitignore 里（HANDOFF 是本地文档，不进 git）
cat .gitignore 2>/dev/null
grep -q '^HANDOFF\.md$' .gitignore 2>/dev/null || echo "HANDOFF.md" >> .gitignore

# 2. 加新文件——**注意：只加 README.md，不加 HANDOFF.md**
#    HANDOFF.md 永远不进 git（详见核心原则 1）
git add README.md
git status --short   # 确认 HANDOFF.md 不在 staged 里

# 3. 提交（docs: 前缀，因为只动文档；代码改动应该前面已 commit）
git commit -m "docs: 更新 README

🤖 Generated with Hermes Agent"

# 4. 推
git push origin HEAD

# 5. 验证远端真的收到
git log origin/$(git branch --show-current) --oneline -1
```

**关于 HANDOFF.md 与 git 的关系（重要！必读）**：

HANDOFF.md 是**本地文档**，**永远不进 git**。原因是它经常包含：
- 第 8 项：API key、数据库密码、JWT secret 等环境变量值
- 第 10 项：服务器 SSH 账号、密码、密钥路径、内网 IP
- 各种「只在本地有用、不能公开」的笔记

执行顺序：
1. AI 写完 HANDOFF.md 后**自动检查** `.gitignore`，如果没有 `HANDOFF.md` 就补上
2. `git add` 时**只加** README.md 和代码文件
3. `git status --short` 检查 staged 区**确认 HANDOFF.md 不在**
4. commit 后 push

如果用户明说「我要把 HANDOFF 一起推上去」（极少见，比如他想公开项目进度），才走 `git add HANDOFF.md`，但要**先警告**：HANDOFF 里所有凭据会暴露。

**新仓库初始化**（如果 `git remote -v` 为空）：

```bash
git init && git checkout -b main  # Windows git 默认 master，强制 main
gh repo create <name> --public --description "<中文>" --source=. --remote=origin
git push -u origin main
```

没有 `gh` 就退回 SSH：

```bash
git remote add origin git@github.com:<your-gh-user>/<name>.git
git push -u origin main
```

**用户说"先不要 push"**：跳过 `git push`，但仍 commit；在 HANDOFF 顶部加 `> ⚠️ 本次未推送远程，等用户确认`。

---

## 第 6 步 · 更新 TODO.md

`C:\Users\pty07\TODO.md` 是用户唯一 TODO 源（见 USER PROFILE 写入协议）。

**仅 `wrap-final` 模式需要更新**（移到「已完成」段）。其他模式（HANDOFF 持续更新）不更新 TODO——因为项目还没完。

```markdown
## 已完成

### N. <项目标题>（完成于 YYYY-MM-DD）
- 仓库：<github URL>
- 最后 commit：<short SHA + 标题>
- 交付物：HANDOFF.md（12 项）+ 中文 README.md 已就位
```

只追加不删除——已完成段是历史。

---

## 模板与参考文件

本 skill 附带：

**模板**（直接复制改写）：
- `templates/handoff.md` —— HANDOFF.md 完整骨架（12 项 + Resume Prompt + 变更日志 + 填写守则）
- `templates/readme-zh.md` —— 中文 README.md 骨架

**参考**（具体写法范本）：
- `references/failure-log-examples.md` —— 第 7 项「失败方法留痕」的三种典型范本（技术否决 / 调试方向 / 用户决策），含反面写法
- `references/zero-cold-start-checklist.md` ——「零背景问题接手」的逐项验证清单，含反例检测

生成时用模板做填空，参考文件指导写法（避免重蹈覆辙）。

---

## 常见坑（按踩过的排序）

1. **写"已完成主要功能"**——零信息量。必须写「A 模块：在 `src/foo.py:42` 实现 `bar()`，测试 `pytest tests/test_bar.py` 全绿」。这是用户最强调的红线。
2. **不写失败方法**（第 7 项）。觉得"反正没成功"就跳过——错。下一个 session 会重复踩。
3. **Resume Prompt 写在聊天里而不是 HANDOFF.md 里**。聊天会丢，文件不会。**Resume Prompt 必须作为 HANDOFF 的最后一段**。
4. **变更日志只写一行"今天更新"**。日志是活文档的核心，必须每次更新都追加一条。
5. **把 `.env` / 服务器密码 commit 了**。参考用户偏好——本地配置文件可以明文，但**别 commit**。commit 前 `git status --short` 检查。
6. **HANDOFF 写成散文 README**。HANDOFF 是结构化文档，最后一段必须是 Resume Prompt。
7. **commit 完才想起来 README 没写**。HANDOFF 和 README 一起 `git add`。
8. **远程 push 失败但假装成功**。`git push` 后立刻 `git log origin/<branch> --oneline -1` 确认远端 HEAD 真的是你的 commit。
9. **README 写完没在另一个 session 里验证**。如果有时间，开新 session 读一遍，看会不会反问——会反问就回去补具体细节。
10. **同一次会话里反复更新 HANDOFF 不写日期**。每次更新必须改「最后更新」时间戳，并在第 12 项变更日志追加。
11. **把"记到 TODO"理解成"开始做"**（用户两次叫停）。触发词优先级低于授权动词：「记 / 登记 / 待办 / 备忘」→ 只写条目不执行；「写 / 改 / 修 / 跑 / 继续做」→ 才动手。已踩：把「想做 handoff skill」直接 skill_manage create 并落盘；把用户后续「继续做吧」当真，方向对了但要警惕「先记着」类的微授权。

---

## CLI 无关性的保证

无论在哪个 AI coding CLI 里执行本 skill，命令都一样：

| CLI | 执行命令 | 备注 |
|-----|----------|------|
| Claude Code | 工具: `Bash` 直接执行 git/gh | 完全相同 |
| opencode | `terminal` 工具执行 | 完全相同 |
| mimo-code | `terminal` 工具执行 | 完全相同 |
| Hermes Agent | `terminal` 工具执行 | 完全相同 |

skill 内部**不调用**任何 CLI-specific API——不调 `claude --print`、不调 opencode TUI、不调 mimo 内置命令。只调 `git` / `gh` / 文件系统。

---

## 验证清单（每个项目完成 / 换窗口前都过一遍）

- [ ] `HANDOFF.md` 存在，包含全部 12 项
- [ ] 第 3 项「已完成」每条带 `文件:行号` 或具体路径
- [ ] 第 6 项「报错原文」是直接复制的，不是改写
- [ ] 第 7 项「失败方法」至少 1 条（没失败就写"暂无"）
- [ ] 第 10 项「服务器信息」如果没服务器就明确写「无」
- [ ] 第 11 项「Resume Prompt」独立成段，可直接复制粘贴
- [ ] 第 12 项「变更日志」有本次的条目
- [ ] `git status` 干净
- [ ] `.env` / 密码 / 密钥没被 commit（`git log -p | grep -iE "(password|secret|api_key|private_key)"` 检查）
- [ ] `git push` 成功；远端 HEAD 是自己的 commit
- [ ] （仅 wrap-final）`README.md` 中文，含快速开始 / FAQ / 许可证
- [ ] （仅 wrap-final）`C:\Users\pty07\TODO.md` 已更新
- [ ] （强烈推荐）开新 session 验证：下一个 AI 读完会不会反问？会反问就回去补具体细节
- [ ] （推荐）跑 `references/zero-cold-start-checklist.md` 末尾的 `verify-handoff.sh` 脚本，所有 ✅ 才算交接成功
- [ ] （执行前）确认用户授权动词等级：「记 / 登记」类只写条目不执行；「写 / 改 / 修」类才动手

---

## 一句话心法

> **HANDOFF 不是给"未来的我"读的散文，是给"下个窗口的 AI"写的冷启动 prompt。每一项具体到能直接动手，禁止泛泛总结。Resume Prompt 必须写在 HANDOFF 最后一段——不是聊天里，是文件里。**