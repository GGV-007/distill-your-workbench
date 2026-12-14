# 定时蒸馏智能体 · Distill Your Workbench

> Switching AI agents is like moving house: things in the corners always get left behind.
> Distill yourself on a schedule, and any agent can rebuild your workbench from one file.
>
> 换 Agent 就像搬家，角角落落的东西总会遗留。定时蒸馏自己，任何 Agent 拿到一份文件就能重建你的工作台，接着干活。

## What this is / 这是什么

A lightweight, agent-agnostic method for periodically "distilling" your working state into a single portable Markdown file: who you are, how you work, what your projects are, what you have decided, and what is still open.

When you switch agents — a quota runs out, a new model appears, an old tool goes away — you hand the latest distillation file to the new agent and say "this is me, keep going." No re-explaining yourself for three days.

这是一套与具体 Agent 无关的轻量方法：定期把你的工作状态蒸馏成一份可移植的 Markdown 文件——你是谁、你怎么工作、你在做什么项目、你做过哪些决定、还有什么没解决。

换 Agent 时，把最新一份蒸馏文件交给新 Agent，说一句"这是我，接着干"，不用从头再讲三天。

## The four layers / 四层结构

Every distillation file has four layers:

1. **Persona** — how you talk: tone, phrasing, communication and decision style.（人设层：我怎么说话）
2. **Methodology** — how you work: where your material comes from, your habits, your main workflows, how deeply you and the AI should communicate, and classic problems you have already solved. This is the core layer.（方法论层：我怎么做事，最核心的一层）
3. **Workbench** — what you are doing: active projects (each with background, intent, process and results — not just status), key decisions, important relationships, long-term rules, open todos, key file locations.（工作台层：我在干什么）
4. **Context** — what just happened: recent progress, unresolved questions, corrections and lessons.（上下文层：最近发生了什么）

## Quick start / 快速开始

1. Copy `templates/distillation-template.md` and name it with a timestamp, e.g. `distillation-20260101-090000.md`.
2. Fill it in. First time takes a while; focus on the methodology section and on background / intent / process / results for each project. Not sure how it should read? See `examples/example.md` (fully fictional).
3. Update on a schedule (see below). Each run only updates what changed.
4. Every 20 distillations, run a batch review with `templates/review-template.md`: is the frequency right, is the content accurate, should old versions be deleted? Deleting is always your call.
5. When switching agents, paste the latest file to the new agent together with your current task.

1. 复制 `templates/distillation-template.md`，按时间戳命名，例如 `distillation-20260101-090000.md`。
2. 按模板填写。第一次会花点时间，重点是方法论一节，以及每个项目的背景 / 意图 / 过程 / 成果。不知道怎么写就看 `examples/example.md`（内容完全虚构）。
3. 定时更新（见下）。每次只更新变化的部分，不用重写。
4. 每 20 次用 `templates/review-template.md` 做一次批量审查：频次对不对、内容准不准、旧版本删不删。删不删永远你自己定。
5. 换 Agent 时，把最新一份文件连同当前任务一起交给新 Agent。

## Scheduling / 定时蒸馏

Frequency follows usage, not the calendar:

| Usage | Frequency |
|---|---|
| Heavy day, lots of state change | Twice a day |
| Normal working day | Once a day |
| Light use, little change | Every 2–3 days |
| Away for over a week | Once a week |

If your agent supports scheduled tasks, give it the ready-to-use prompt in `prompts/scheduled-distillation-prompt.md` and a daily time (for example late evening). The prompt makes the agent decide from that day's usage whether a distillation is needed at all, so quiet days cost nothing.

频次按用量定，不按日历写死：忙日一天两次，正常一天一次，轻用 2–3 天一次，离开超过一周则一周一次。

如果你的 Agent 支持定时任务，把 `prompts/scheduled-distillation-prompt.md` 里的现成提示词给它，再定一个每天的时间（比如深夜）。提示词会让 Agent 先按当天用量判断要不要蒸，闲置的日子不白消耗。

## Safety rule / 安全铁律

**Never put secrets in a distillation file that leaves your machine.** No accounts, passwords, API keys, tokens, or private project details in anything you publish or share. The templates in this repository are empty on purpose; your filled-in distillations are yours alone. Before sharing any file publicly, read it through once, file by file.

**离开你电脑的蒸馏文件里，绝不放秘密。** 账户、密码、API key、token、私人项目细节，一律不进任何要发布或分享的文件。本仓库的模板是特意做空的；你填好的蒸馏文件只属于你自己。任何文件公开发布前，逐文件通读检查一遍。

## Files / 文件清单

| File | What it is |
|---|---|
| `templates/distillation-template.md` | The blank distillation template / 空白蒸馏模板 |
| `templates/review-template.md` | Batch review every 20 distillations / 每 20 次的批量审查模板 |
| `examples/example.md` | A fully fictional filled-in example / 完全虚构的填好示例 |
| `prompts/scheduled-distillation-prompt.md` | Ready-to-use scheduling prompt / 定时蒸馏现成提示词 |
| `CHANGELOG.md` | Version history / 版本记录 |

## Make it yours / 可以改

This method is a starting point. Add a section, drop one, change the frequency — whatever fits how you work. The habit matters more than the format.

这套方法是抛砖引玉。加一节、减一节、换频次，都可以。适合你的，才是最好的；养成这个动作，比格式本身重要。

## License

MIT. See `LICENSE`.
