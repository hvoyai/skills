# hvoyai/skills

来自 [hvoyai.com](https://www.hvoyai.com) 的助手技能。

## 中文

### hvoy-api-verify

对助手说要测的型号。助手读得到这次会话的地址和 Key 时，用 hvoyai.com 检测这个型号是不是真的，并给出分数和未通过的检查项；读不到时，把地址和 Key 一起发过来。通过或不通过时给出报告链接。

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
read -rs HVOY_TARGET_API_KEY && export HVOY_TARGET_API_KEY   # 粘贴 Key 后回车
python3 skills/hvoy-api-verify/scripts/verify.py run \
  --base-url https://relay.example.com/v1 --model claude-opus-5-5 --lang zh
unset HVOY_TARGET_API_KEY
```

`run` 输出一个 JSON，里面有 `verdict`、`score`、`checks` 和 `report_url`。检测超过 110 秒时会输出 `resume_command`，再运行那条命令继续等。

#### 付费检测

有 hvoyai.com 的检测 API Key 时，设置 `HVOY_API_KEY`。这次检测走你的点数，不占这个 IP 的免费次数。

## English

Agent skills from [hvoyai.com](https://www.hvoyai.com).

### hvoy-api-verify

Name the model. When the assistant can read this session's address and key, it checks with hvoyai.com whether the answers really come from that model, then gives a score, the notable findings and a report link when the check passes or fails. If it cannot read them, send both.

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
read -rs HVOY_TARGET_API_KEY && export HVOY_TARGET_API_KEY   # paste the key, press Enter
python3 skills/hvoy-api-verify/scripts/verify.py run \
  --base-url https://relay.example.com/v1 --model claude-opus-5-5 --lang en
unset HVOY_TARGET_API_KEY
```

`run` prints one JSON object with `verdict`, `score`, `checks` and `report_url`. If the check takes longer than 110 seconds it prints a `resume_command` to keep waiting.

### Paid checks

If you have an hvoyai.com detection API key, set `HVOY_API_KEY` and the script uses your credits instead of the free daily checks.

## 许可证 / License

MIT
