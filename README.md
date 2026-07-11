# project-handoff skill

把"项目上下文跨 session 延续"标准化为一条流水线。无论你这次用的是 Claude Code、opencode、mimo-code、Codex 还是普通 Hermes，按本 skill 执行后产出的 HANDOFF.md 都必须让下一个 session 的 AI **零背景问题直接动手**。

完整文档见 [`SKILL.md`](./SKILL.md)。

## 一行命令安装（任意 CLI）

**Windows (git-bash) / WSL / macOS / Linux：**
```bash
git clone https://github.com/pty0702/-project-handoff-skill.git \
  "$HOME/.codex/skills/project-handoff"
```

**Hermes：**
```powershell
git clone https://github.com/pty0702/-project-handoff-skill.git `
  "$env:LOCALAPPDATA\hermes\skills\software-development\project-handoff"
```

## 一行命令使用

进入任意项目目录后，对 AI 说：

```
handoff
```

或更稳：

```
按 project-handoff skill 执行 handoff
```

## 内容

- `SKILL.md` — 完整 skill 规范（12 项 HANDOFF 模板、触发场景、CLI 无关性保证、验证清单）
- `references/` — 失败方法留痕范本、零背景问题接手清单
- `templates/` — `HANDOFF.md` 骨架、中文 `README.md` 骨架

## License

MIT
