# 聊天遥控 Claude · Chat Remote for Claude Code
**在手机上传一则 Lark 私讯，家里那台一直开着的 Mac 就跑 Claude Code 帮你做，做完回复在聊天里。**
**Send a Lark DM from your phone, and Claude Code runs it on your always-on Mac at home, replying right in the chat.**

> Saysheji OS · saysheji-os-chat-bridge

## 中文

### 它帮你做什么
- 人在外面，也能用聊天叫电脑上的 Claude Code 做事：「帮我总结最新那份笔记」「这个文件夹里有什么」「写一份关于 X 的草稿」。
- 聊天里有一张进度卡，会一直更新它在做什么，还有一个停止按钮。
- 用你现有的 Claude Code 登入，不需要另外的 API key 或另一份账单。
- 需要碰到工作文件夹以外的东西时，先在聊天里给你一张审批卡，写清楚要做什么，你按了才执行。
- 电脑重开后会自己启动，你也有一行指令可以把它彻底停掉。

### 适合谁 / 不适合谁
适合：已经有一台一直开着的 Mac、用 Lark、愿意花一个下午照着文件一步步设置和测试的老板或技术负责人。**这是进阶项目。**
不适合：想要装好就能用的人；没有一直开着的电脑的人；想让很多同事都能指挥它的团队（它只听你自己一个人的 ID）。

### 装之前要有
- 一台一直开着的 Mac（文件以 macOS 为准，Linux 有另外的说明）。
- Node.js 20.6 或更新版本，加上 `git`。
- Claude Code 已安装并登入。
- 一个 Lark（或飞书）账号，可以建自己的机器人 app；还要装 `lark-cli`（npm 套件 `@larksuite/cli`）。
- 一个你允许它工作的文件夹，例如一个笔记文件夹。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

这不是一个 skill，也没有一行指令就装好的办法。它是一个程序，要照着引导一步步设置，每一步都要看到对的结果才往下走。大概的路线：

1. 下载到 `~/Scripts/chat-bridge`（不要放在 Documents、Desktop 或 Downloads，否则电脑冷开机后启动不了）：
   ```bash
   git clone https://github.com/Say-Sheji-Group-Sdn-Bhd/saysheji-os-chat-bridge.git ~/Scripts/chat-bridge
   ```
2. 跑离线测试 `npm test`，再用 `scripts/probe-claude.sh` 确认 Claude Code 被锁在安全范围里。
3. 先填好 `EIGHT-CELLS.md` 这张工作表。
4. 照 `docs/lark-setup.md` 建 Lark 机器人，用 `scripts/whoami.sh` 找到你自己的 ID。
5. 把 `bridge/example.env` 复制成 `bridge/.env` 填好，先在前台跑起来，从日志证明它安全。
6. 装成 LaunchAgent 开机自动启动，再测试一次「彻底停掉」。

每一步的细节和该看到的结果：`docs/lark-setup.md`、`docs/launchd.md`、`docs/proof.md` 和 `CHECKLIST.md`。

### 装好之后怎么开始
没有固定的一句话。设置完成后，在 Lark 私讯你的机器人，直接写你要它做的事，例如「这个文件夹里有什么?」。传 `/new` 可以开一段新对话。

### 它不会做的事
- 只听你自己的 ID；群组里只有被 @ 才回应。允许名单空着时，它根本不启动。
- Claude Code 没有 shell，只在一个指定文件夹里读写，工具清单是锁死的，永远不用 bypass permissions。每次运行都检查这个锁，不对就立刻停。
- 工作文件夹以外的写入，必须你在审批卡上按了才执行，而且只执行卡上写的内容。
- 不会把同一则讯息做两次；重开机后，跑到一半的工作不会被重跑。
- 安静太久或超过时限会自己停，并在聊天里告诉你。

完整技术说明（含逐步 Quick start）看 `docs/guide.md`，另有 `docs/gotchas.md` 和 `CHECKLIST.md` · Full technical guide with the step by step quick start: `docs/guide.md`; also `docs/gotchas.md` and `CHECKLIST.md`

### 更新
这个程序不在 boss-pa-update 的范围里。要更新，在 `~/Scripts/chat-bridge` 里跑 `git pull`，先看 `CHANGELOG.md` 写的「要重做什么」，再重跑 `npm test` 和 `scripts/probe-claude.sh`。每次 Claude Code 升级后也要重跑这个检查。

## English

### What it does for you
- Away from your desk, you can still have Claude Code on your computer do things by chat: "summarize my latest note", "what's in this folder?", "draft a file about X".
- A progress card in the chat updates as it works, with a Stop button.
- It uses your existing Claude Code login, so no separate API key or second bill.
- When something reaches outside its working folder, it first shows you an approval card with exactly what will happen, and runs only after you tap.
- It starts on its own after a reboot, and one command stops it for good.

### Who it is for
For: owners or tech leads who already have an always-on Mac, use Lark, and will spend an afternoon setting it up and testing it step by step. **This is an advanced project.**
Not for: anyone wanting something that works straight after install; anyone without an always-on computer; teams that want many people to drive it (it answers only your own id).

### Before you install
- An always-on Mac (the guide is written for macOS; Linux notes exist separately).
- Node.js 20.6 or newer, and `git`.
- Claude Code installed and logged in.
- A Lark (or Feishu) account that can create its own bot app, plus `lark-cli` (npm package `@larksuite/cli`).
- One folder you allow it to work in, such as a notes folder.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt and paste it into Claude Code.

This is not a skill, and there is no single install command. It is a program set up through a guided path, where each step must show the right result before you move on. The route in short:

1. Clone it into `~/Scripts/chat-bridge` (not Documents, Desktop or Downloads, or it will fail to start after a cold boot):
   ```bash
   git clone https://github.com/Say-Sheji-Group-Sdn-Bhd/saysheji-os-chat-bridge.git ~/Scripts/chat-bridge
   ```
2. Run the offline tests with `npm test`, then `scripts/probe-claude.sh` to prove Claude Code is locked down.
3. Fill in the `EIGHT-CELLS.md` worksheet first.
4. Create the Lark bot with `docs/lark-setup.md` and find your own id with `scripts/whoami.sh`.
5. Copy `bridge/example.env` to `bridge/.env`, fill it in, run it in the foreground and prove it safe from the log.
6. Install it as a LaunchAgent so it starts at boot, then test that it stops for good.

Detail and the expected result for each step: `docs/lark-setup.md`, `docs/launchd.md`, `docs/proof.md` and `CHECKLIST.md`.

### Start using it
There is no fixed phrase. Once set up, DM your bot in Lark with what you want done, for example "what's in this folder?". Send `/new` to start a fresh conversation.

### What it never does
- It answers only your own id, and in groups only when @-mentioned. With an empty allowlist it refuses to start.
- Claude Code gets no shell, one pinned folder and a fixed tool list, never bypass permissions. Every run checks that lock and stops at once on a mismatch.
- A write outside the working folder runs only after you tap the approval card, and runs exactly what the card showed.
- It never handles the same message twice, and never reruns a half-finished job after a restart.
- A run that goes silent too long, or passes its time limit, is stopped and you are told in the chat.

### Updates
This program is outside boss-pa-update. To update, run `git pull` in `~/Scripts/chat-bridge`, read what `CHANGELOG.md` says to redo, then rerun `npm test` and `scripts/probe-claude.sh`. Rerun that probe after every Claude Code upgrade too.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
