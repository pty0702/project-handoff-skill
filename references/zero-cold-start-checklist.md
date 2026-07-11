# 零背景问题接手验证清单

本清单来自用户原话：「内容必须具体到新窗口的 Claude 不需要再问我任何背景问题就能直接动手，禁止使用"已完成主要功能""部分调试中"这类泛泛总结，每一项都要写出具体的文件名、路径、函数名、行号、命令、报错原文。」

HANDOFF 写完后，**自检必过本清单**——任何一项不达标都视为交接失败，回去补。

---

## A · 必备信息项（缺一项就过不了）

- [ ] 项目目标 1-2 句话说清：做什么 + 给谁用 + 解决什么问题（不是只描述"项目很伟大"）
- [ ] 验收标准（AC）明确：怎样算做完？什么数字 / 什么状态 / 什么命令能验？
- [ ] 已完成内容按模块分，每条带模块名 + 具体功能 + 测试结果
- [ ] 文件改动清单：路径 + 操作（新增/修改/删除）+ 改了什么函数/字段
- [ ] 关键代码位置：文件:行号 + 这段代码干什么 + 入口在哪
- [ ] 当前报错：原文（直接复制）+ 触发条件 + 复现步骤 + 怀疑原因
- [ ] 已尝试但失败的方案：至少 1 条（技术/调试/决策三类各举例）
- [ ] 配置信息：端口 / endpoint / 模型 / 环境变量 / .env 路径
- [ ] 下一步计划：按优先级 + 具体任务（不是"继续优化"）
- [ ] （如有服务器）SSH/账号/部署路径/当前服务清单
- [ ] Resume Prompt：独立成段，能直接粘贴
- [ ] 变更日志：本次条目（日期 + 模式 + 改了啥）

---

## B · 禁止词清单（出现任何一条就重写）

HANDOFF 全文 grep 下面这些词，**全部为 0 才合格**：

```
grep -niE "(已完成主要功能|部分调试中|基本可用|差不多了|继续优化|后续完善|初步实现)" HANDOFF.md
```

- ❌ "已完成主要功能"
- ❌ "部分调试中"
- ❌ "基本可用"
- ❌ "差不多了"
- ❌ "继续优化"
- ❌ "后续完善"
- ❌ "初步实现"
- ❌ "基本完成"
- ❌ "大致搞定"
- ❌ "应该没问题"

---

## C · 具体性自检（每条对应 HANDOFF 一项）

### C1 · 第 3 项「已完成」具体性

- [ ] 每条带 `文件:行号` 或具体路径
- [ ] 每条带测试命令（`pytest tests/test_x.py::test_foo`）
- [ ] 每条带测试结果（"3 passed" / "AssertionError: ..."）
- [ ] 未完成项写清"卡在哪"，不是"待完成"

**反例**：
```
❌ - ✅ 实现了用户登录功能
✅ - ✅ 在 `src/auth/login.py:42` 实现 `login(user, pwd)`，测试 `pytest tests/test_auth.py::test_login -v`，3 passed
```

### C2 · 第 4 项「文件清单」具体性

- [ ] 每行格式：`路径` + `操作`（新增/修改/删除）+ `改动说明`
- [ ] 改动说明带函数名或字段名，不是"加了功能"

**反例**：
```
❌ | `src/auth.py` | 新增 | 登录功能 |
✅ | `src/auth/login.py:42-78` | 新增 | `def login(user: User, password: str) -> Token`，调 `User.verify_password()` 验证后签 JWT |
```

### C3 · 第 6 项「报错」具体性

- [ ] 报错原文完整（含 traceback / 堆栈）
- [ ] 触发条件明确（"在 XX 条件下报"）
- [ ] 复现步骤可执行（步骤 1、2、3...）
- [ ] 怀疑原因带具体怀疑点（"可能是 X 在 Y 时为 None"）

**反例**：
```
❌ ### 报错
TypeError，不能解析 options
✅ ### 报错 6.1：parse() 缺少 options 参数
**原文**：[完整 traceback]
**触发条件**：CLI 调用时不传 --options 时
**复现步骤**：
  1. `python -m myproject --input foo`
  2. 见上面 traceback
**怀疑原因**：`src/parser.py:23` 的 `parse()` 签名是 `(input, options=None)`，
  默认值应该 OK，但 `src/main.py:88` 调用前没判 None；待确认调用链
```

### C4 · 第 7 项「失败方法」具体性

参考 `references/failure-log-examples.md`。

- [ ] 至少 1 条
- [ ] 每条三要素：做了什么 → 结果如何 → 是否回滚
- [ ] 技术类带 commit hash 反查
- [ ] 调试类带"主线接下来查什么"

### C5 · 第 11 项「Resume Prompt」可粘贴性

- [ ] 独立成 markdown code block
- [ ] 第一句明确说"读 HANDOFF.md"
- [ ] 含具体任务（不是"请继续"）
- [ ] 含反重复提示（"不要重蹈第 7 项的方案"）
- [ ] 含自我闭环指令（"完成后请更新 HANDOFF 并贴新 Resume Prompt"）

**反例**：
```
❌ 请阅读 handoff 继续干
✅ 请先阅读 ./HANDOFF.md 和项目代码，继续上次任务。
  特别注意：
  - 第 6 项的报错（已记录原文和复现步骤），不要从零复现
  - 第 7 项是已失败的方案，**不要重蹈覆辙**
  - 第 9 项是下一步计划，按优先级执行
  具体任务：修 6.1 的 TypeError（在 src/parser.py:23 给 options 加默认值 None）。
  完成本轮后请按 project-handoff skill 更新 HANDOFF 的「已完成」「下一步」「变更日志」三项，并在最后一段贴出新的 Resume Prompt。
```

---

## D · 流程性自检

- [ ] HANDOFF.md 在仓库根目录，不在子目录
- [ ] 如果有 .gitignore，.env / 凭据不在待 commit 列表
- [ ] 文档顶部有「最后更新时间戳」和「模式」标记
- [ ] 变更日志时间戳与顶部时间戳一致
- [ ] （如有服务器）密码/密钥没出现在 HANDOFF.md 或已明确"不要 commit"
- [ ] 整篇文档能在一个屏幕（80x24）内快速扫到 12 个二级标题

---

## E · 「开新 session 验证」法（强烈推荐）

如果有时间，开个新 Claude/opencode/mimo 窗口，把 HANDOFF.md 贴进去，然后问一句：

```
基于 HANDOFF.md，当前这一轮你打算做什么？请复述你的理解和你的下一步计划。
```

**判断标准**：
- 如果新窗口能复述 12 项 + 提出具体下一步任务 = 合格
- 如果新窗口反问「这个项目是什么」「X 是干嘛的」「报错是什么」= 不合格，回 HANDOFF 补具体细节

---

## F · 验证脚本（可复制到 CI 或本地跑）

```bash
#!/usr/bin/env bash
# verify-handoff.sh —— HANDOFF.md 自检脚本
# 用法：./verify-handoff.sh HANDOFF.md
set -e

H="${1:-HANDOFF.md}"
[ -f "$H" ] || { echo "❌ $H 不存在"; exit 1; }

echo "▶ 必备信息项检查"
for sec in "1. 项目目标" "2. 当前功能/修改需求" "3. 已完成内容" "4. 已修改/新增文件清单" "5. 关键代码位置" "6. 当前报错或未解决问题" "7. 已尝试但失败的方法" "8. 当前配置" "9. 下一步执行计划" "10. 服务器信息" "11. Resume Prompt" "12. 变更日志"; do
  if grep -qF "$sec" "$H"; then
    echo "  ✅ $sec"
  else
    echo "  ❌ 缺少：$sec"
    exit 1
  fi
done

echo "▶ 禁止词检查"
if grep -niE "(已完成主要功能|部分调试中|基本可用|差不多了|继续优化|后续完善|初步实现|基本完成|大致搞定|应该没问题)" "$H"; then
  echo "  ❌ 发现禁止词，HANDOFF 需要重写"
  exit 1
fi
echo "  ✅ 无禁止词"

echo "▶ Resume Prompt 可粘贴性"
if awk '/## 11\. Resume Prompt/,/^```$/' "$H" | grep -q "完成本轮后请按 project-handoff skill 更新"; then
  echo "  ✅ 含自我闭环指令"
else
  echo "  ⚠️  Resume Prompt 缺自我闭环指令（不致命，但下一个 session 不知道要更新 HANDOFF）"
fi

echo "▶ 变更日志最新条目"
LAST_LOG=$(awk '/## 12\. 变更日志/,/^$/' "$H" | tail -3)
echo "  最近变更：$LAST_LOG"

echo
echo "✅ HANDOFF.md 自检通过"
```

把这段保存到项目根目录的 `scripts/verify-handoff.sh`（或 `verify-handoff.ps1` Windows 版），每次 wrap 前跑一次。