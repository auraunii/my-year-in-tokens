# My Year in Tokens

![The first 11 seconds of the example film: every model joins the party, then the busiest day shoots up as a tower](examples/preview.gif)

**One prompt that turns your AI usage logs into a 30-second pixel-art year-end recap.**

Every model you used this year joins your party on the day you first used it, and you all walk through the year together: Claude, GPT, Gemini, Kimi, Qwen, DeepSeek, GLM or anything else that keeps local history. No ranking, no race. Your wildest numbers become the jokes: your busiest day as a skyscraper, your latest prompt after midnight, every time you hit Esc, what it all would have cost at API prices, and how often you said thank you.

Above: the first 11 seconds of the example film. [Download the whole film (30 s, 1080p60 MP4)](examples/my-2026-in-tokens.mp4); GitHub can't play it on the page. It is the film this prompt was distilled from.

[中文说明](#中文说明)

## How to use it

1. Make an empty folder and open a coding agent in it: Claude Code, Codex CLI, Gemini CLI, Cursor or any other agent that can read files and run code on your computer.
2. Open [PROMPT.md](PROMPT.md), copy the prompt and send it as your first message. If it's no longer 2026, change the year.
3. The agent looks for your local logs and shows you a table of sources, models, date ranges and token totals before it builds anything. Check that the numbers look right.
4. It draws the film in code (the prompt asks for Remotion), synthesises its own chiptune, checks every frame and hands you an MP4.

Expect a long session with a few drafts. Watch each one and tell the agent what to fix.

## Privacy

- The prompt tells the agent to read local files only, keep only counts, dates and model names, and never open credential files.
- Your agent's model still sees what the agent reads, as in any agent session.
- The finished video shows your real numbers. Watch it before you post it.

## What's in the film

| Level | The number |
|---|---|
| Speedrun | every model joins on its first day; days with AI and your longest streak |
| Tower | your busiest day drawn to scale against a typical day; most agents at once |
| Night | your latest prompt after midnight |
| ESC | how often you interrupted, then how often you typed "continue" |
| HQ | subagents hired and the messages between them |
| Think | the longest single thought |
| Vault | your usage at API list prices (just for fun) |
| Home | commands run for you, and your thank-yous |

If your logs can't support a level, the prompt has the agent swap in another true number.

## Files

- `PROMPT.md`: the prompt
- `examples/my-2026-in-tokens.mp4`: the example film
- `examples/preview.gif`: its first 11 seconds, for this page
- `examples/cover.png`: its last frame

## License

MIT. Use it, change it, share what you make.

---

## 中文说明

一段提示词，把你电脑里的 AI 使用记录做成 30 秒的像素风年度回顾。

今年用过的每个模型，都会在你第一次用它的那天加入队伍，陪你走完这一年。Claude、GPT、Gemini、Kimi、通义、DeepSeek、GLM，只要本机有记录都算。不排名，也不比赛。你最夸张的数字会变成笑点：最忙的一天画成摩天楼，半夜最晚的一次提问，按了多少次 Esc，按 API 价格算要花多少钱，还有你说了多少次谢谢。

最上面的动图是示例成片的前 11 秒。完整成片在 [examples/my-2026-in-tokens.mp4](examples/my-2026-in-tokens.mp4)（30 秒，1080p60），GitHub 网页上放不了，要下载来看。这段提示词就是从它总结出来的。

### 用法

1. 新建一个空文件夹，在里面打开一个能读文件、能在本机跑代码的 Agent，比如 Claude Code、Codex CLI、Gemini CLI、Cursor。
2. 打开 [PROMPT.md](PROMPT.md)，把提示词整段复制下来，作为第一条消息发给它。不是 2026 年的话，把年份改掉。
3. Agent 会先找本机的使用记录，列一张表：数据来源、模型、日期范围、token 总数。确认数字没问题再让它往下做。
4. 它会用代码画出整段视频（提示词要求用 Remotion），自己合成 chiptune 配乐，逐帧检查，最后交给你一个 MP4。

会花不少时间，中间会出几版。每版看一遍，哪里不对就告诉它。

### 隐私

- 提示词要求 Agent 只读本机文件，只保留计数、日期和模型名，不打开任何凭据文件。
- Agent 读到的内容会发给它背后的模型，这和平时用 Agent 一样。
- 成片里是你的真实数字，发出去之前自己看一遍。

视频里的文字都是英文，方便发到 X 上。

### 许可

MIT，随便用，随便改。
