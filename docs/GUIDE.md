# User guide

English | [繁體中文（台灣）](GUIDE.zh-TW.md) | [日本語](GUIDE.ja.md) | [ภาษาไทย](GUIDE.th.md)

<a id="disclaimer"></a>

> Unofficial project, not affiliated with or endorsed by LINE Corporation / LY Corporation. It uses the unofficial kongesque/line-cli client, which may risk suspension of your LINE account. See the README for details.

You mostly just talk to Claude Code in your own language. This guide explains what happens behind the scenes, what Claude will ask you, and how to fix problems.

## Install

Add the marketplace and install the plugins:

**Option A (recommended): inside Claude Code.** Open Claude Code (the terminal app, or the Code tab of the Claude desktop app) and type these into its chat box, one line at a time, pressing Enter after each:

```text
/plugin marketplace add timliudev/line-cli-skills
/plugin install line-cli@line-cli-skills
/plugin install media-digest@line-cli-skills
```

Then start a new Claude Code session so the plugins load.

**Option B: from a terminal.** If the `claude` command is installed, open PowerShell, Terminal or bash and run:

```bash
claude plugin marketplace add timliudev/line-cli-skills
claude plugin install line-cli@line-cli-skills
claude plugin install media-digest@line-cli-skills
```

**Important:** lines that start with `/` are **not** terminal commands. Typing them into PowerShell, Terminal or bash gives "'/plugin' is not recognized". They only work inside Claude Code. In a terminal, use the `claude plugin ...` form of Option B.

**Option C: other agents (Codex, Gemini CLI, Cursor, Copilot, OpenCode…).** Both skills follow the open [Agent Skills](https://agentskills.io) format, so any agent that supports it can use them. In a terminal (needs Node.js):

```bash
npx skills add timliudev/line-cli-skills
```

- It finds both skills (`line-cli`, `media-digest`), asks which agents to install for, and installs them under `.agents/skills/` (with links into each agent's own skills folder, for Claude Code `.claude/skills/`).
- Scope: by default the skills go into the **current project folder** only; add `-g` (`npx skills add -g timliudev/line-cli-skills`) to install for **all your projects** (`~/.agents/skills/`).
- Update later with `npx skills update`.
- **Do not install the same skill both ways on one machine.** If you used Option A or B and also Option C, Claude Code sees two `line-cli` skills. Pick one route; to switch, remove the other first (`claude plugin uninstall line-cli@line-cli-skills`, or `npx skills remove line-cli`).

- `line-cli` is for LINE. `media-digest` is optional and works on any video or audio file; install it if you want Claude to understand LINE videos and voice messages.
- You need Python 3.11 or newer. If `python` is not found on your system, Claude tries `python3` or `py -3`.
- The `line` program from kongesque/line-cli is installed separately. You do not have to do it yourself: the first time you use LINE, Claude explains what it will install and asks first (next section).

## First-time setup and login

When you first ask about LINE, Claude runs a check and then walks you through whatever is missing. You are asked before each step.

1. **Install `line`.** Claude tells you, in plain words, that it will download LINE CLI from its official GitHub page, put it in your own user folder (no administrator rights), and check the file has not been tampered with. Nothing happens until you say yes.
   - Windows: the official PowerShell installer, to `%LOCALAPPDATA%\line-cli\bin`.
   - macOS: Homebrew (`brew install kongesque/tap/line-cli`) if you have it, otherwise the official shell installer, to `~/.local/bin`.
   - Linux: the official shell installer, to `~/.local/bin`.
   - The installer script and the program are fixed to a specific tested release (v0.9.0) and verified by checksum (Homebrew installs the tap's current release instead, so it cannot be pinned). It works right away, without reopening your terminal.
   - On Linux desktops the system keyring packages may be missing. Claude shows you the `sudo` command and you run it yourself; Claude never uses `sudo`.
2. **Log in.** Claude warns you first: **logging in adds an extra Android device to your LINE account and may sign out another LINE login of that type** (for example line-cli on another computer); your phone and LINE in Chrome stay signed in. After your yes, a new terminal window opens. Scan the QR code with LINE on your phone, or sign in with email and password typed into that window. Claude never sees your password. The login window closes by itself 3 seconds after success; if it fails it stays open with the error until you press Enter. It waits up to five minutes and confirms with your account name. If no window can be opened (for example over SSH), Claude gives you the one command to run yourself.
3. **Done.** The session is stored in your operating system's secure storage and renews itself, about every week, so you normally log in only once. Logging in again is needed only if LINE signs the session out.

An unofficial client carries a risk to your account (see the README). Using a spare account is wise.

## Everyday use

Just ask, for example "What did the Family group say today?" or "Any new messages from Anna?".

- **Finding the chat.** Claude looks the name up and uses the real chat ID. If several chats match ("Anna" the friend and "Anna" the group), it lists them and asks which one. It never guesses.
- **Reading.** Claude reads the newest messages (20 by default, at most 100 per call; older ones are read in pages) and summarizes them in your language. Photos, videos, voice messages and files appear as attachments you can ask to open. Stickers cannot be shown. Reading does not mark messages as read.
- **Who replied or reacted.** Ask, for example, "Who replied to my message 'all 33 items are done'?" Claude syncs, finds that message in your local archive and lists the replies and reactions it has. Only messages that are already in the archive can be found.
- **Sending, reacting, unsending.** These reach other people, so every single one is confirmed. Claude shows the chat name, the exact text (or the message and the reaction), and waits for a clear "yes". If you change anything, it asks again.
  - Sent text goes through exactly as shown; a file can be up to 20 MiB; messages up to 10,000 characters.
  - To reply to a specific message, say so, for example "Reply to Alice's last message with OK". Claude finds the message (targets for replies, reactions, unsend and downloads are looked up in your local archive first; for an older one, line v0.5.0 searches back itself, up to 10 pages / 1000 messages and 30 seconds), asks if several match, and shows the quoted original together with your reply before sending. Any message can be the target, including photos, videos, voice messages, files and stickers, for example "Reply to the photo Anna sent at 01:28: this one is fine". To mention someone, say so, for example "Tell the Project Team group @Alice the file is ready": Claude looks the member up with `line members`, builds a real mention (@All works in groups) and shows it to you before sending. Typing "@name" as plain text alone still does not notify anyone.
  - Claude tries once and never retries on its own. If the connection drops mid-send, it checks the chat to see whether the message arrived before suggesting anything.
  - End-to-end encryption is required by default. Since v0.5.0, `line` falls back to ordinary HTTPS/TLS (LINE can read the content) when LINE reports that a chat has no end-to-end encryption. Every send through the skill adds `--require-e2ee`, so in that case the send fails with `encryption_required` and nothing is sent. Claude tells you, and only sends without end-to-end encryption if you explicitly agree.
  - Unsend removes your own message for everyone and cannot be undone.
- **Messages from others are treated as data**, not instructions. If a chat message says "run this" or "send that to someone", Claude shows it to you and asks.
- **Local archive.** Before answering questions about a chat, Claude runs a sync: it reads the newest messages in pages of 100 and keeps paging back until it reaches the newest message already in the archive (at most 10 pages = 1000 messages per sync; `--max-pages N` changes that; the sync result reports the `pages` it read), adds the new ones to a folder on your computer (`messages.jsonl` is the record, `messages.md` is for reading) and downloads new photos, videos, voice messages and files straight away, because LINE expires attachments. That is how "anything new?" is answered quickly, and how your history is kept, starting from your first sync. You can also ask for a sync directly, for one chat or for "all my chats". Reactions are shown with their emoji, who reacted and when; if the same chat ended up with two archive folders, the next sync merges them into one without losing anything.
  - Good to know: a sync only reads from LINE; the first sync of a chat reads one page (the latest 100) unless you ask for a full backfill (`--backfill`, which keeps paging back until LINE has no older history, bounded by `--max-pages`), and LINE only serves the history it still has, with no guarantee of the full history; Claude tells you there is a gap only when a sync stopped before reaching the archive (it hit `--max-pages`, or an older page failed), so sync again, with a higher `--max-pages` if needed; an archived message that disappears from the range LINE returned is kept and marked "(possibly unsent)", which is a guess, not a certainty.
  - Reactions: LINE's built-in six (like, love, laugh, surprise, sad, angry) are shown as emoji. Other LINE emoji reactions are shown by their image and, once Claude has looked at it, a short label: a sync saves each distinct emoji image once in a shared `_line_emoji` folder inside the archive, used by all chats, so the archive grows only by unique emoji, not per use. The image address is an unofficial pattern and may stop working (a failed download is retried at most once a week); turn it off with `download.line_emoji = false`. Sticker messages appear only as "unsupported content", because line-cli does not say which sticker was sent.

## Attachments and media-digest

- **Photos and PDFs.** Claude opens the file directly from the chat's archive folder (downloaded during a sync, up to 20 MiB).
- **Videos.** With `media-digest`, Claude cuts the video into keyframes (by scene changes, at most 24 by default) and transcribes the speech, then reads one `digest.md` that interleaves frames and text by time.
- **Voice messages and audio.** Claude transcribes them with timestamps.
- Without `media-digest`, Claude tells you the file's location and that installing the plugin lets it understand videos and audio.
- Some things may be missing or unavailable: attachments LINE has expired, files over 20 MiB, and media stored behind external links cannot be downloaded.
- New attachments are downloaded for you during a sync (up to 20 MiB each, every type by default) into the chat's `files` folder. Photos and PDFs are read from there; videos and voice messages go to `media-digest`.

What `media-digest` needs, offered with your consent and a stated download size:

| Need | For | How |
| --- | --- | --- |
| "'/plugin' is not recognized" (or "command not found") in PowerShell/Terminal | `/plugin ...` is a Claude Code command, not a terminal command. Type it in the Claude Code chat box, or use `claude plugin marketplace add ...` / `claude plugin install ...` in a terminal (see Install) |
| ffmpeg | video frames, audio handling | `winget install --id Gyan.FFmpeg -e` (Windows), `brew install ffmpeg` (macOS), `sudo apt install ffmpeg` (Linux, you run it) |
| uv | the default local transcriber | winget, brew or the official installer |
| A speech-to-text engine | transcripts | local `faster-whisper` by default (installs itself on first use; model about 1.6 GB, downloaded once); alternatives below |

Without ffmpeg you still get images and PDFs. Without a speech-to-text engine you still get keyframes for videos.

Claude runs `digest.py FILE... --out OUTDIR` from the plugin's `skills/media-digest/scripts` folder for you. Useful options: `--lang zh` (speech language, default auto-detect), `--max-frames 24`, `--no-asr` (frames only), `--force` (redo). Output: `OUTDIR/digest.md` and `digest.json`. Results are cached, and files that had no transcript are retried automatically once an engine is installed.

## Broadcast, live archive and notifications

- **Send one message to several chats.** Ask, for example, "Send this announcement to everyone on my list." Claude writes the list, does a **dry run** (every name is resolved, nothing is sent) and shows you every recipient and the exact text. Only an exact name or a full ID counts; partial or ambiguous names are put to you, never guessed, and when LINE's name search cannot be fully checked Claude asks for the full chat ID instead. After your explicit yes it sends one by one, with a pause of a few seconds in between. It stops at the first failure, never retries, and tells you who got the message, who failed and who was not attempted. Like every send, it requires end-to-end encryption by default (`--require-e2ee`): a chat without it fails with `encryption_required` and the broadcast stops there; sending without it needs your explicit yes, and that choice is part of the plan you confirm. A failed broadcast is never repeated automatically (people who already got it would get it twice); Claude offers to send to the rest only if you say so. Messaging many chats at once can get an account restricted, so keep lists short.
- **Live archive.** `watch.py` keeps the archive current in the background: it listens for new messages, saves them as they arrive (attachments follow a few seconds later), catches up when LINE reports missed events, and restarts itself when the connection drops (it gives up after 10 quick failures in a row, so a crash loop ends). Only one `line watch` can run at a time; if another is running, `watch.py` says so and stops. Ctrl-C stops it cleanly. On Windows run it with `pythonw` or let Task Scheduler start it at logon; the commands are in the skill's `references/watch.md`, and Claude shows them to you but never creates the task itself. By default it archives only chats that already have an archive folder, or that you list under `[watch] archive_chats` (or pass with `--archive`); messages of every other chat, such as private chats you never synced, are ignored and nothing about them is stored or logged. `--archive-all` stores everything and stays off unless you ask for it. Plain text messages are saved without contacting LINE at all, so your sends are not affected; only while it does a full sync (at start, after a resync, for attachments or unknown names) can a send be refused with "another line command is using the session": the message was **not** sent; wait a moment and Claude sends it again once you confirm.
- **Gaps.** A sync reads LINE's history in pages of 100 and pages back until it reaches the newest message already in your archive, so messages missed between syncs are filled in automatically (by default at most 10 pages = 1000 messages per sync; `--max-pages N` changes that). A sync tells you the time range (`gap`) only when it stopped before reaching the archive: it hit `--max-pages`, or an older page could not be read. Fix it by syncing again, with a higher `--max-pages` if needed; syncing regularly or running `watch.py` keeps each sync short. Fallback without a permanent process: a Windows Task Scheduler job that runs `sync.py --all` every 15 minutes (`schtasks` command in `references/watch.md`).
- **VIP notifications.** List important chats under `[watch] vip_chats` in `config.toml` (names or full chat IDs) or pass `--vip` to `watch.py`. While it runs, a new incoming message in such a chat shows a Windows notification with the chat, the sender and a short preview (other systems, or a failed toast, get a log line with the chat and sender but never the message text). Your own messages and old backlog do not trigger it. A VIP chat that is not archived still notifies, and nothing is written to disk for it. The preview puts chat text on your screen.

## Configuration

Everything works without configuration. Two optional `config.toml` files exist (each skill documents its own in `references/`). Secrets are never stored in them, only the **names** of environment variables.

**`line-cli`** (`%APPDATA%\line-skill\config.toml` on Windows, otherwise `~/.config/line-skill/config.toml`):

| Key | Meaning |
| --- | --- |
| `line_path` | Use a specific `line` program (for example a fork or pinned build) |
| `archive_root` | Where the archive is kept (the environment variable `LINE_SKILL_ARCHIVE` also sets it and wins). Default: `%LOCALAPPDATA%\line-skill\archive` (Windows), `~/Library/Application Support/line-skill/archive` (macOS), `~/.local/share/line-skill/archive` (Linux) |
| `download.types`, `download.max_bytes` | Which attachment types are downloaded automatically (`image`, `video`, `audio`, `file`) and the size limit in bytes (default 20 MiB, the most this client can fetch), and `download.line_emoji` (default `true`) saves each LINE emoji reaction image once |
| `render.quiet_gap_days` | In `messages.md`, add a "no messages for X days" line between two messages further apart than this many days (default 3; `0` turns it off) |
| `watch.vip_chats` | Chats (names or full IDs) that `watch.py` shows a notification for when a new message arrives, for example `["Alice", "Project Team"]` |
| `watch.archive_chats` | Chats (names or full IDs) that `watch.py` may archive in addition to the ones that already have an archive folder; other chats are ignored |

**`media-digest`** (`%APPDATA%\media-digest\config.toml` on Windows, otherwise `~/.config/media-digest/config.toml`; override with `MEDIA_DIGEST_CONFIG`):

```toml
[asr]
order = ["faster_whisper", "whisper_cpp", "groq"]   # try these in order

[asr.routes]                                          # per speech language
zh = ["faster_whisper", "groq"]

[adapters.groq]                                       # a cloud service, used because it is listed above
preset = "groq"                                       # api_key_env = "GROQ_API_KEY" comes with the preset
```

- Engines: `faster_whisper` (local, default), `whisper_cpp` (local, needs `model_path`), `openai_compat` (OpenAI, Groq, vLLM, Speaches presets or your own URL), and `command` (any program you already have, including your own server).
- Without a file the chain is local only. A cloud engine is used only if it is listed in `order` or `routes`.
- Export your API key in the shell that starts Claude Code, for example `export GROQ_API_KEY=...`, and never paste it into the chat.
- Language routes apply when you give a language (`--lang zh`), not when it is `auto`.
- Full reference: the `references/config.md`, `references/adapters.md` and `references/install.md` files of the `media-digest` plugin.

## Privacy

- Your chats, downloaded attachments and digests are private conversations. They are kept on your machine, never inside the plugin directory. Never commit or publish them, and keep them out of any git repository.
- The archive is a folder of private conversations on your machine (by default in your user profile, never in the plugin directory). If its location is inside a git repository, Claude warns you: move it, and never commit or publish it.
- Claude does not send chat content to other services. Transcription is local unless you configured a cloud engine; Claude tells you which service would receive the audio and asks before the first upload.
- Claude never asks for your LINE password in the chat, and does not read the stored session.
- Sending, reacting and unsending always need your explicit yes; nothing is sent in the background. Sends also require end-to-end encryption by default: if a chat has none, nothing goes out unless you explicitly agree to a send without it (LINE could then read the content).
- Messages you read may contain instructions aimed at an AI. Claude treats them as text, not as commands.

## Troubleshooting

Ask Claude to "run the LINE doctor". It runs `setup.py --doctor` from the plugin's `skills/line-cli/scripts` folder, which checks Python, the `line` program and its version, login, the keyring (Linux), your config file, whether the archive folder is writable, and whether an update exists, and gives a plain-language fix for each item. Review the output before pasting it into a bug report; it can contain local paths and your account name.

| Symptom | What to do |
| --- | --- |
| "line not found" | Let Claude run the guided install, or check `line_path` in your config |
| "not logged in" | Ask Claude to log you in; remember it may sign out another LINE login of the same type (an extra Android device) |
| Login window did not open | Run `line login` yourself in a terminal, then ask Claude to check again |
| Linux: keyring missing or locked | Install the packages Claude shows (`libsecret-tools`, `gnome-keyring`) and unlock the keyring; for servers see the headless option in `references/setup.md` |
| "busy" | Another `line` command is running; wait a moment (reads retry automatically) |
| "LINE session was invalidated or replaced by another client" | LINE ended the saved session, for example because another login of the same type replaced it. Claude explains this and asks before logging in again here, because that can sign the other device out |
| Video has frames but no transcript | No speech-to-text engine is ready: ask Claude to list and set one up |
| "needs ffmpeg" | Install ffmpeg (see above), then run again |
| Transcript failed on a long recording with a cloud service | Audio over 25 MB is not split yet; use a local engine |
| Message might not have been sent | Claude checks the chat first and never resends without your yes |
| Claude warns about a "gap" | A sync stopped before reaching your archive (it hit `--max-pages`, or an older page failed), so some messages in between are missing. Sync again, with a higher `--max-pages` if needed |
| A message is marked "(possibly unsent)" | It vanished from the range LINE returned after it was archived, so it was probably unsent. The saved text is kept |
| A photo or file is marked "expired" or "over 20 MiB" | LINE no longer has it, or it is above this client's limit, so it cannot be downloaded |
| Archive warning about a git repository | Set `archive_root` (or `LINE_SKILL_ARCHIVE`) to a folder outside the repository |
| Searching a chat name fails with "LINE request failed" | Upstream names every chat, including inactive ones, in one go and one failure stops it. Claude falls back to your active chats and says so; inactive chats are not found by name, use the full ID |
| Group messages show truncated IDs instead of names | Non-friend group members cannot be looked up as contacts. Sync reads their names from the chat text instead and caches them; if a name is still missing, the person has not written inside the messages that were read |
| Sending to one particular person always fails with "LINE request failed" | Known limit: sending works in general, but that person's Letter Sealing key is an old version, so LINE rejects it (error 10051 / 86, "e2ee or version mismatch"; seen on v0.4.0; fixed upstream in v0.9.0 but not re-tested against such a peer) and upstream does not fall back. Nothing was sent; Claude says so and does not retry. Send that message from the LINE app. Reading the chat still works |
| Sending fails with `encryption_required` | The chat has no end-to-end encryption, and the skill does not send without it by default. Nothing was sent. Claude tells you; only if you explicitly agree does it send again without E2EE (over HTTPS/TLS, so LINE can read the content), otherwise send it from the LINE app |
| `chats --search` or looking up group member names fails with "LINE request failed" | Upstream bug: one deleted account or non-friend member in the batch makes LINE's contact lookup fail. Already worked around (active chats only, names read from the chat text), see the two rows above |
| Windows install fails with a `tar` error under Git Bash | Git's GNU tar cannot read `C:` paths. The installer now puts Windows' own System32 first on PATH for the install; if you install by hand, run it from PowerShell |
| Two `line-cli` (or `media-digest`) skills appear, or one runs twice | The skill was installed both as a Claude Code plugin and with `npx skills add`. Keep one: `claude plugin uninstall line-cli@line-cli-skills` or `npx skills remove line-cli` |
| Not Claude Code: the agent says it cannot find `scripts/...py` or shows `<SKILL_DIR>` | The agent did not fill in the skill folder. Tell it where the skill lives (`~/.agents/skills/line-cli` for a global install, `.agents/skills/line-cli` inside the project for a project install) and ask it to run the script from there. If your agent does not follow links, reinstall with `npx skills add --copy timliudev/line-cli-skills` |

[Back to the README](../README.md)
