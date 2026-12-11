# hvoyai/skills

来自 [hvoyai.com](https://www.hvoyai.com) 的助手技能。

## 中文

### hvoy-api-verify

对助手说「测一下当前会话是不是opus 5.5」。助手用这次会话自己的地址和 Key，通过 hvoyai.com 检测这个型号是不是真的，并给出分数和未通过的检查项。通过或不通过时给出报告链接。只有另外给出 API 地址和 Key，才会改测那个接口。

- 每个 IP 每天有免费次数，不用注册。北京时间 0 点恢复。还剩几次以 `verify.py quota` 的结果为准。
- 只需要 Python 3，不用安装其它包。
- 被检测的 Key 只发给 hvoyai.com 做这一次检测，不保存 Key 原文。
- Key 无效、余额不足或中转站出错时说明原因，没有报告链接。

#### 安装

**Claude Code**（插件）：

```
/plugin marketplace add hvoyai/skills
/plugin install hvoy-api-verify@hvoy
```

**Claude Code**（复制到技能目录）：

```bash
d=$(mktemp -d) && git clone --depth 1 https://github.com/hvoyai/skills "$d" && mkdir -p ~/.claude/skills && rm -rf ~/.claude/skills/hvoy-api-verify && cp -R "$d/skills/hvoy-api-verify" ~/.claude/skills/ && rm -rf "$d"
```

**Codex CLI**：

```bash
d=$(mktemp -d) && git clone --depth 1 https://github.com/hvoyai/skills "$d" && mkdir -p ~/.codex/skills && rm -rf ~/.codex/skills/hvoy-api-verify && cp -R "$d/skills/hvoy-api-verify" ~/.codex/skills/ && rm -rf "$d"
```

更新时再运行同一条命令。

**其它能读取 `SKILL.md` 的助手**：把 `skills/hvoy-api-verify` 复制到助手的 skills 目录。

**claude.ai**：把 `skills/hvoy-api-verify` 文件夹打成 zip，在「设置 → 功能」里上传，并允许访问 `www.hvoyai.com`。

#### 不通过助手，直接运行

```bash
python3 skills/hvoy-api-verify/scripts/verify.py models
HVOY_TARGET_API_KEY='sk-...' python3 skills/hvoy-api-verify/scripts/verify.py run \
  --base-url https://relay.example.com/v1 --model claude-opus-5-5 --lang zh
```

`run` 输出一个 JSON，里面有 `verdict`、`score`、`checks` 和 `report_url`。检测超过 110 秒时会输出 `resume_command`，再运行那条命令继续等。

#### 付费检测

有 hvoyai.com 的检测 API Key 时，设置 `HVOY_API_KEY`。这次检测走你的点数，不占这个 IP 的免费次数。

## English

Agent skills from [hvoyai.com](https://www.hvoyai.com).

### hvoy-api-verify

Ask your AI assistant *"Check whether this session is opus 5.5."* It checks the endpoint this session is already using, with hvoyai.com: whether the answers really come from that model, a score, the notable findings and a report link when the check passes or fails. Send another API address and key only when you want a different API checked.

- Free daily checks per IP, no sign-up. They reset at 00:00 Beijing time (UTC+8); `verify.py quota` shows how many are left.
- Needs only Python 3, no packages.
- The key you check is sent only to hvoyai.com for that one check and is not stored.

### Install

**Claude Code** (plugin):

```
/plugin marketplace add hvoyai/skills
/plugin install hvoy-api-verify@hvoy
```

**Claude Code** (plain skill folder):

```bash
d=$(mktemp -d) && git clone --depth 1 https://github.com/hvoyai/skills "$d" && mkdir -p ~/.claude/skills && rm -rf ~/.claude/skills/hvoy-api-verify && cp -R "$d/skills/hvoy-api-verify" ~/.claude/skills/ && rm -rf "$d"
```

**Codex CLI**:

```bash
d=$(mktemp -d) && git clone --depth 1 https://github.com/hvoyai/skills "$d" && mkdir -p ~/.codex/skills && rm -rf ~/.codex/skills/hvoy-api-verify && cp -R "$d/skills/hvoy-api-verify" ~/.codex/skills/ && rm -rf "$d"
```

Run the same command again to update.

**Other assistants that read `SKILL.md`**: copy `skills/hvoy-api-verify` into the assistant's skills folder.

**claude.ai**: upload the `skills/hvoy-api-verify` folder as a zip under Settings → Capabilities → Skills, and allow network access to `www.hvoyai.com`.

### Use it without an assistant

```bash
python3 skills/hvoy-api-verify/scripts/verify.py models
HVOY_TARGET_API_KEY='sk-...' python3 skills/hvoy-api-verify/scripts/verify.py run \
  --base-url https://relay.example.com/v1 --model claude-opus-5-5 --lang en
```

`run` prints one JSON object with `verdict`, `score`, `checks` and `report_url`. If the check takes longer than 110 seconds it prints a `resume_command` to keep waiting.

### Paid checks

If you have an hvoyai.com detection API key, set `HVOY_API_KEY` and the script uses your credits instead of the free daily checks.

## 许可证 / License

MIT
