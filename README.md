# M.O.N.D.A.Y.

A voice assistant for your laptop, with a holographic interface. Say
**"Hey Monday"** (or clap, or type) and it answers, searches the web, plays
music, finds your files, opens apps, drives your browser, writes plans you
approve, remembers what matters about you, and messages you on Telegram.

Monday does not run everything on one paid model. Every request goes to the
cheapest **lane** that can do it well: a model running on this laptop, free
APIs, **Hermes Agent** as the everyday brain, and the frontier tools (Claude
Code, Codex, Gemini through Antigravity) only for work that needs them.

The face is a web page (React, Vite, Three.js, custom GLSL). The brain is a
Node process, the **bridge**, that runs those lanes, the tools and the memory.

---

## Contents

- [What it can do](#what-it-can-do)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [How a request is handled](#how-a-request-is-handled)
- [The lanes: every model it uses](#the-lanes-every-model-it-uses)
- [Hermes Agent, the everyday brain](#hermes-agent-the-everyday-brain)
- [The local model](#the-local-model)
- [Free APIs](#free-apis)
- [The action agent](#the-action-agent)
- [Claude's tools](#claudes-tools)
- [Memory](#memory)
- [Plans](#plans)
- [Handoffs and image jobs](#handoffs-and-image-jobs)
- [Outputs, Activity and the terminal log](#outputs-activity-and-the-terminal-log)
- [Telegram](#telegram)
- [Monday as an MCP server](#monday-as-an-mcp-server)
- [Voice, hands and camera](#voice-hands-and-camera)
- [The interface](#the-interface)
- [Controls](#controls)
- [Configuration](#configuration)
- [Scripts](#scripts)
- [Bridge HTTP endpoints](#bridge-http-endpoints)
- [Security](#security)
- [Tests](#tests)
- [Project layout](#project-layout)
- [Troubleshooting](#troubleshooting)
- [Credits & licence](#credits--licence)

---

## What it can do

| You say | What happens |
|---|---|
| *"Play lofi hip hop on YouTube"* | Opens the first matching video at once, with no model call |
| *"Where is my resume?"*, *"Find the AHAAR report"* | Searches Desktop, Documents, Downloads, AI and OneDrive; names the newest match |
| *"What's my battery?"*, *"Close Notepad"*, *"Open Spotify"* | Reads the laptop's status, open windows and installed apps, and acts on them |
| *"Search the web for the latest Node.js LTS"* | Web search, then reads the best page, and answers |
| *"Hi Monday, how was your day?"* | Small talk on Hermes, which runs on a free model |
| *"Ask Codex to write a PowerShell one-liner that…"* | Sends the work to the lane you named |
| *"Make a plan to compare three laptops and save a summary"* | Drafts numbered steps for you to approve, then runs them |
| *"Make an image of a reactor at night in ChatGPT and Gemini"* | Writes the prompt and opens both apps with it copied, then collects the images |
| *"Remember that Meera is my manager"*, *"Forget that"* | Stores or deletes a memory at once |
| *"Look at what I'm holding"* | Takes one camera frame and describes it (only when asked) |
| *"Show me that article"* | Puts the page on screen in reader or live mode |
| *"Make the interface red"* | Changes the HUD's colours, reactor, effects |

It also speaks first when you switch it on, if something from your last
conversation is open or something is due within a week, and messages you on
Telegram when it needs a decision from you.

---

## Requirements

**Needed**

- **Windows 10 or 11.** The laptop tools (apps, windows, status, file search)
  use PowerShell. The rest also runs on macOS and Linux.
- **Node.js 22.5 or newer**, from <https://nodejs.org>. The bridge keeps its
  log, memory, plans and outputs in Node's built-in SQLite, which arrived in
  22.5.
- **Chrome or Edge, in a real window.** Embedded preview panes block the
  microphone, so the page looks alive and never hears you.
- **Claude Code, installed and logged in** (`npm install -g
  @anthropic-ai/claude-code`, then run `claude` once). The Claude lane uses
  that login through the Claude Agent SDK. No Anthropic API key is needed.

**Optional, each adds a lane or a feature**

| What | Gives you | Cost |
|---|---|---|
| Groq API key(s) | The action agent, Hermes's model, the free lane | Free plan (8,000 tokens a minute per key) |
| OpenRouter key | A last free fallback for Hermes (`:free` models only) | Free |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | The everyday brain, phone access over Telegram | Free, runs locally |
| llama.cpp + a `.gguf` model | A local lane that works offline | Free, about 2.4 GB of RAM while loaded |
| Codex CLI (ChatGPT login) | The `codex-cli` lane for code | Uses your ChatGPT plan |
| Antigravity CLI `agy` (Google login) | Gemini for very long inputs | Uses your Google plan |
| Claude for Chrome extension | Monday drives your real, signed-in Chrome | Comes with Claude |
| Telegram bot token | Monday messages you | Free |
| ElevenLabs key | A better voice and cloud transcription | Paid after the free tier |
| Any of 11 other free-tier APIs | More models for the free lane and `ask_model` | See [Free APIs](#free-apis) |

`npm run setup` checks your machine and says, in plain language, what is
ready and what is missing.

---

## Quick start

```bash
npm install
npm start
```

Open the address it prints (default <http://localhost:5173>) in Chrome, click
**INITIALISE** (or clap), allow the microphone, and say **"Hey Monday"**.

Add keys and settings before the first start:

```powershell
copy .env.example .env.local
copy monday.config.example.yaml monday.config.yaml
```

Keys go only in `.env.local`, which git ignores. `scripts\set-groq-key.ps1`
and `scripts\set-telegram.ps1` add the Groq key and the Telegram bot for you.

**As a Windows app.** One command adds a **Monday** icon to the Desktop and
Start menu and starts Monday at login:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\install-app.ps1
```

The icon starts the bridge and the face hidden (log in
`data\logs\monday.log`) and opens Monday in its own Chrome window. Stop it
with `scripts\stop-monday.ps1`. Add `-NoStartup` to skip starting at login.

**Two terminals instead**: `npm run bridge` in one, `npm run dev` in the other.

**Letting it act.** Out of the box the Claude session is read-only. Start
with `npm start -- --writes` to give it a shell and file editing (see
[Security](#security)). The action agent and the play shortcut work without
it, and ask you before anything that changes something.

---

## How a request is handled

Every spoken or typed request goes through the same steps in
`bridge/server.mjs`:

1. **Memory commands act first.** "Remember that …" and "forget …" are
   carried out before any lane answers, and the lane is told what was done.
2. **Your choice wins.** If you picked a lane in the composer, or named one
   ("ask Codex", "use Gemini", "with the local model"), that lane answers.
3. **Play shortcut.** "Play X", "put on X", "open YouTube and play X" or
   "search YouTube for X" opens the first video (or the results page, or
   Spotify's search) straight away, with no model call. Vague requests ("play
   it", "play chess", "play the role of …") go on to step 5.
4. **Action agent.** Anything to *do* online or on the laptop (open, search,
   find, download, close, check, "where is my …") goes to the
   [action agent](#the-action-agent) on Groq. If it cannot finish, the
   request carries on to step 5.
5. **The router** (`bridge/router.mjs`), in this order:
   - your own rules from `monday.config.yaml` (`routes.rules`);
   - with `MONDAY_DESKTOP_ACTIONS=1`: code and terminal work goes to Codex,
     browser and desktop work to Gemini, each with approval before it acts;
   - with Hermes as the brain: the camera, the screen, your Chrome and the
     laptop go to Claude; code goes to Codex; anything current goes to
     Claude; very long inputs go to Gemini; everything else goes to Hermes;
   - without Hermes: very long inputs go to Gemini; tools, the web, files and
     code go to Claude; rewriting, summarising, translating and small talk go
     to the local or free lane; anything else goes to Claude.

The lane chosen, the reason, each tool call and its time appear live in the
**Activity** drawer. If a cheap lane fails, Claude takes over (with desktop
actions on, the error is shown instead). A lane that answers 401, 402, 403 or
429 is paused for an hour (ten minutes for 429) so routing stops sending it
work.

---

## The lanes: every model it uses

| Lane | What runs | Used for | Set up with |
|---|---|---|---|
| `claude-cli` | Claude Code through the Claude Agent SDK, default model `claude-opus-5`, effort `high` | Tools, the web, files, your browser, the camera, the laptop, hard reasoning | Your Claude Code login |
| `hermes` | Hermes Agent's API server on `127.0.0.1:8642` | Everyday conversation; it calls other lanes itself | `HERMES_API_KEY` ([docs/hermes.md](docs/hermes.md)) |
| `agent` | The action agent: `openai/gpt-oss-120b` on Groq with tool calling | Doing things online and on the laptop | `GROQ_API_KEY` |
| `quick` | No model | Play requests | Nothing |
| `local` | llama.cpp's `llama-server` with a `.gguf` model, or Ollama | Free, offline language work | `data/llama/` and `data/models/` |
| `free` | A free-tier API (Groq by default) | Summarise, rewrite, translate, small talk | A provider key and model |
| `codex-cli` | Codex CLI, `codex exec --json --sandbox read-only` | Code, scripts, a second opinion | `codex` installed and logged in |
| `antigravity` | Antigravity CLI, `agy -p … --mode plan` (carries Gemini) | Very long inputs, a second opinion, memory filing | `agy` installed and logged in |

The CLI lanes run read-only, each in its own folder under `data/lanes/`, with
a timeout (`MONDAY_CLI_TIMEOUT_MS`, default 180 s). Gemini CLI itself refuses
personal Google logins, which is why Antigravity carries Gemini.

Pick a lane for the next request in the composer's lane picker, or leave it
on **Auto**. The picker shows each lane's model, whether it can run now and,
if not, why.

---

## Hermes Agent, the everyday brain

[Hermes Agent](https://github.com/NousResearch/hermes-agent) (Nous Research)
runs its own gateway, the same one that serves Telegram, with an
OpenAI-compatible API on `127.0.0.1:8642`. With `HERMES_API_KEY` set, ordinary
conversation goes to Hermes (`MONDAY_BRAIN=claude` turns that off).

- **Its model.** Hermes thinks on Groq's `openai/gpt-oss-120b`, through
  Monday's relay at `/groq/v1`. The relay uses `GROQ_API_KEY`, switches to
  `GROQ_API_KEY_2` when the first is rate-limited, then steps down to
  `openai/gpt-oss-20b`, then to a free OpenRouter model
  (`MONDAY_OPENROUTER_FREE_MODEL`, `:free` ids only, so it never spends
  money). When all of those are limited, Hermes falls back to the local model
  through the bridge at `/v1`.
- **Its tools.** Hermes reaches Monday through the
  [MCP server](#monday-as-an-mcp-server): it can run work on any lane, save
  outputs, propose plans, recall and add memories, open handoffs and message
  you on Telegram.
- **One session per conversation**, so Hermes keeps the thread; turns other
  lanes answered are passed to it as context.
- **From your phone.** Hermes answers you on Telegram, and work it sends to
  Monday shows up in the HUD's Activity drawer and on the Outputs page.

Setup, the relay and the Telegram link are in [docs/hermes.md](docs/hermes.md).

---

## The local model

`bridge/llama.mjs` runs llama.cpp's own server, with no Ollama service and no
tray app:

- **Files** (under `data/`, which git ignores): `data/llama/<build>/llama-server.exe`
  from the llama.cpp releases (CPU build) and a model under `data/models/`,
  for example `LFM3-1.7B-Q4_K_M.gguf`.
- **Started on first use, stopped after 10 minutes idle**, so it holds RAM
  (about 2.4 GB for that model) only while needed. Listens on `127.0.0.1:8790`.
- **One copy serves everything**: the local lane, memory filing, and Hermes,
  which reaches it at `http://127.0.0.1:8787/v1`.
- **Settings**: `lanes.local` in `monday.config.yaml`, or `MONDAY_LLAMA_SERVER`,
  `MONDAY_LLAMA_MODEL`, `MONDAY_LLAMA_PORT`, `MONDAY_LLAMA_CTX` (default
  65536, which Hermes needs), `MONDAY_LLAMA_THREADS`, `MONDAY_LLAMA_IDLE_MS`.
- **Ollama instead**: set `MONDAY_LOCAL_BACKEND=ollama` and
  `MONDAY_LOCAL_MODEL`. With Ollama, a small model can also make routing
  decisions (`MONDAY_ROUTER_MODEL`).

---

## Free APIs

`bridge/models.mjs` speaks the OpenAI chat-completions format, so one client
covers every provider. A provider is live when its key is in `.env.local`:

| Provider | Key |
|---|---|
| Groq | `GROQ_API_KEY` (and `GROQ_API_KEY_2` for the relay) |
| Cerebras | `CEREBRAS_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Together | `TOGETHER_API_KEY` |
| NVIDIA NIM | `NVIDIA_API_KEY` |
| Fireworks | `FIREWORKS_API_KEY` |
| DeepInfra | `DEEPINFRA_API_KEY` |
| SambaNova | `SAMBANOVA_API_KEY` |
| Hyperbolic | `HYPERBOLIC_API_KEY` |
| Mistral | `MISTRAL_API_KEY` |
| Hugging Face | `HF_TOKEN` |
| Gemini API | `GEMINI_API_KEY` |
| Ollama | none (local) |

Add your own OpenAI-compatible provider with `MONDAY_EXTRA_PROVIDERS`. The
`free` lane uses `lanes.free` in `monday.config.yaml` (or
`MONDAY_FREE_PROVIDER` and `<PROVIDER>_MODEL`). On OpenRouter only `:free`
models are used. The model lists come from each provider, so they are always
what your key can call.

---

## The action agent

`bridge/action-agent.mjs` is one model that does things. It runs
`openai/gpt-oss-120b` on Groq (`MONDAY_ACTION_MODEL` to change) and calls
tools in a single loop inside the bridge, up to 10 steps, each step one HTTP
call. Typical requests take 2 to 6 seconds.

| Tool | Does | Asks first? |
|---|---|---|
| `play_media` | Plays a song, video or trailer: the first YouTube video, or Spotify's search | No |
| `open_url` | Opens an https address in your default browser | No |
| `web_search` | Searches the web (DuckDuckGo, no key) and returns titles, links and snippets | No |
| `read_url` | Reads a page as text | No |
| `find_file` | Finds files and folders by the words in their name, newest first | No |
| `open_app` | Opens an installed app by name | No |
| `list_windows`, `get_status`, `list_apps` | Open windows; CPU, memory, disk, battery, uptime; installed apps | No |
| `run_shell` | Runs a PowerShell command | Only read-only commands run without asking |
| `explore_folder`, `inspect_window`, `get_active_window` | Lists a folder, the controls in a window, the focused window | No |
| `open_target` | Opens a file, folder or link | https links no; files and folders yes |
| `window_action`, `switch_tab`, `close_app` | Clicks, types, selects tabs, closes apps | Yes |
| `chrome_*` | Your Chrome tabs and pages, when the extension is connected | Reading and navigating no; clicking and typing yes |

Rules it keeps:

- **Asked to find, it does not open.** A request that asks for nothing to be
  opened, played or changed does not get the tools that do that.
- **A "no" stands.** Decline one step and it answers with what it has,
  without trying another way.
- **It hands over when stuck.** No key, both keys rate-limited, Groq silent
  for 30 seconds or 10 steps without an answer, and the request goes to the
  router as before.

`MONDAY_ACTION_AGENT=0` switches it off. Each model call's time and token
count is written to the bridge log.

---

## Claude's tools

The Claude lane is Claude Code running headless. Besides the tools you give
it in `~/.claude.json` (narrow them with `MONDAY_MCP_SERVERS`), the bridge
gives it these, in-process:

| Server | Tools | What they do |
|---|---|---|
| `monday_hud` | `display`, `blade`, `probe_url` | Panels it designs itself; blades for articles, video and pages in reader or live mode |
| `monday_ui` | `ui_theme`, `ui_reactor`, `ui_orbit`, `ui_chrome`, `ui_effect`, `ui_screen`, `ui_reset` | Colours, the reactor, images in orbit, which rails show, glitch/pulse/scan/shake/flash |
| `monday_eyes` | `look`, `watch` | One camera frame, or a few seconds, only when you ask it to look |
| `monday_chrome` | `chrome_status`, `chrome_tabs`, `chrome_navigate`, `chrome_read_page`, `chrome_page_text`, `chrome_find`, `chrome_screenshot`, `chrome_scroll`, `chrome_console`, `chrome_network`, `chrome_click`, `chrome_type`, `chrome_key`, `chrome_form_input`, `chrome_new_tab`, `chrome_close_tab` | Your real, signed-in Chrome, through the Claude for Chrome extension's local pipe |
| `monday_laptop` | `list_apps`, `list_windows`, `get_status`, `get_active_window`, `inspect_window`, `explore_folder`, `switch_tab`, `window_action`, `open_app`, `open_target`, `close_app` | The laptop through PowerShell and Windows UI Automation |
| `monday_models` | `list_models`, `ask_model`, `ask_council` | Hands work to a free model, or asks several and compares |

Clicking, typing and opening need writes on (`--writes`). Your claude.ai
account connectors stay out unless `MONDAY_ACCOUNT_CONNECTORS=1`.

---

## Memory

`bridge/brain.mjs` keeps what Monday knows about you in `data/monday.db`.

- **Recall.** Before a lane answers, the memories related to what you said
  go into its context, with every rule you set and the few things that matter
  most. Claude's session hears each memory once per conversation (again if
  you edit it); other lanes hear them every turn.
- **Digest.** After 3 minutes of quiet, every 10 exchanges, and when you close
  the HUD, a lane reads the conversation and files people, projects,
  preferences, decisions, and every correction as a **rule**, plus a short
  summary of the conversation. The lane is set by `brain.lane`: `auto` (local,
  then free, then Claude), or a fixed lane such as Gemini, with Claude taking
  over if it fails. A memory must share a word with what you actually said.
- **Reflection.** About once a day, while you are away, it merges duplicates,
  drops what is stale, re-weighs importance and notes patterns across
  conversations. Unused minor memories fade after 60 days.
- **Protected.** Rules and anything you set are never deleted by a digest or
  reflection, and your own words are never rewritten: an update is filed
  beside them. Anything that looks like a password, key or card number is
  never kept, in memories or summaries.
- **Commands.** "Remember that …" and "forget …" act at once. "Forget
  everything" is done on the Memory page, which also cancels anything still
  waiting to be filed.
- **The Memory page** shows everything, grouped, with every conversation
  summary. Edit, re-weigh, delete or add a memory yourself.
- **Speaking first.** When you switch Monday on, it greets you if something
  from your last conversation is open or a dated memory is due within a week,
  at most once every 4 hours (`brain.opener: false` to turn off). The greeting
  goes to the lane you picked, or Hermes.

---

## Plans

`bridge/plans.mjs` and `bridge/planrun.mjs` turn a task into numbered, typed
steps, checked before anything runs and approved by you on screen.

- **Step tools**: `run_claude`, `run_codex`, `run_antigravity`, `run_free`,
  `run_local` (model lanes), and `save_output`, `list_dir`, `read_file`,
  `write_file` (into `data/outputs/` only), `run_shell`, `read_url`,
  `browse_url` (a real headless Chrome or Edge with an empty profile, for
  pages built by JavaScript, with an optional screenshot) and `handoff`.
- **A later step can use an earlier one's output** with `<stepN.output>`.
- **Every step is checked**: `non_empty`, `contains`, `min_length` or `json`.
  On failure it stops, retries once, or asks you to retry, skip or stop.
- **Unknown facts** are written as `TODO: <question>` and answered on the
  approval screen, not guessed.
- **Cheap lanes first**: the planner sends plain language work to the free or
  local lane, code to Codex, and has a different model family review the
  final write-up.
- **Run all at once, or one step at a time.** Editing a paused plan reruns the
  edited step and every step that uses its output.
- **Plan memory**: a plan that worked is kept. A new task that is at least 80%
  alike reuses it without calling the planner; less alike ones are shown to
  the planner as examples.
- Shell commands outside the read-only allowlist need you to tick **Allow**.
  Files a plan may read are limited to `MONDAY_FILE_ROOTS` (default: this
  project, Downloads, Documents, Desktop, outputs), never `.env` or key files.

Start one with the plan button next to the composer, by asking for a plan,
or from Hermes (`propose_plan`). Only you can run it.

---

## Handoffs and image jobs

Some work is finished in another app, by you. `bridge/handoffs.mjs` copies the
prompt to the clipboard and opens **ChatGPT**, the **ChatGPT desktop app**
(pasted in, never sent), **Claude**, **Gemini** or **Canva**. You check it and
press Enter yourself; nothing is sent for you and nothing is read back from
those pages.

While a handoff waits:

- a new file in **Downloads** is copied to `data/outputs/<date>/` and attached
  to it;
- a **ChatGPT, Gemini, Claude or Canva link** you copy is attached to it. The
  filter runs inside the watcher, so anything else you copy never leaves it.

**Image jobs**: describe an image, Monday writes the prompt on the cheapest
lane, then opens ChatGPT, Gemini or both. Every version (downloaded, pasted,
finished in Canva) lands on the same job card, with buttons to download, run
the prompt again or finish in Canva.

---

## Outputs, Activity and the terminal log

- **Outputs page**: every answer, file, image and handoff, as a searchable
  grid, stored in SQLite with a real file under `data/outputs/<date>/`. Drop
  or paste files into it. Anything saved only in the browser while the bridge
  was down is moved to the bridge on the next load.
- **Activity drawer**: each turn step by step: the lane and why, each tool
  call with its input, result and time, memory filed, plans, handoffs.
- **Terminal log**: the commands each agent (Claude, Codex, Gemini, the action
  agent) is running right now.
- **Log**: every session, turn and event in `data/monday.db`, plus each lane's
  raw output in `logs/<session>/<lane>.jsonl`.

---

## Telegram

`bridge/telegram.mjs` messages **you only** (`TELEGRAM_CHAT_ID`, or the first
id in `TELEGRAM_ALLOWED_USERS`): decisions it needs, plans or actions waiting
for your approval, outcomes of work you approved, and points worth
discussing. At most 40 a day (`MONDAY_TELEGRAM_MAX_PER_DAY`). Replies go to
Hermes, which can read these notices. Approving still happens on Monday's
screen; a Telegram message never runs anything. Set it up with
`scripts\set-telegram.ps1`.

---

## Monday as an MCP server

`bridge/mcp.mjs` lets Hermes (or any MCP client) use Monday over stdio. Every
call goes to the running bridge, so the work is logged, shows in Activity and
lands on Outputs. Access needs the token in `data/bridge-token`, created on
first start.

| Tool | Does |
|---|---|
| `list_lanes` | Which lanes can run now, and why the others cannot |
| `ask_lane` | Runs one prompt on one lane, read-only |
| `save_output` | Puts something on the Outputs page |
| `search_outputs` | Searches the Outputs page |
| `propose_plan`, `plan_status`, `recall_plans` | Proposes a plan for you to approve, follows it, finds plans that worked |
| `recall_memory`, `remember` | Reads and adds memories |
| `tell_me`, `recent_notices` | Messages you on Telegram; reads what was sent |
| `handoff` | Opens ChatGPT, Gemini, Claude or Canva with a prompt copied |

Hermes config (`config.yaml`, under `mcp_servers`):

```yaml
monday:
  command: "node"
  args: ["C:/path/to/Monday/bridge/mcp.mjs"]
  timeout: 600
```

---

## Voice, hands and camera

- **Wake word** "Hey Monday", or **Space**, or **clap** (a sharp clap is told
  apart from a door or a cough by its shape). One recogniser stays open the
  whole time, so you can **interrupt** Monday mid-sentence.
- **Listening**, chosen at boot (`VITE_STT_ENGINE`, default `auto`):
  ElevenLabs Scribe when a key is set; **Whisper in the browser**
  (`whisper`, about 80 MB once, on WebGPU or the CPU, nothing leaves the
  laptop); or the browser's own speech recognition.
- **Speaking** (`VITE_TTS_ENGINE`): ElevenLabs when a key is set; **Kokoro**
  (`kokoro`, an 82M neural voice in the browser, about 86 MB once); or the
  system voice. A failed cloud voice falls back to the local one.
- **Fillers**: one short line ("Cross-referencing.") the moment a slow tool
  starts, then quiet until the answer.
- **Hands** (**G**): the camera tracks your hand as a skeleton; your index
  fingertip is the cursor and a pinch presses. Off by default.
- **Camera for the model** (`look`, `watch`): only when you ask it to look,
  with an on-screen indicator; no frame is stored.

---

## The interface

- **Boot sequence**: a four-beat start-up with a boot log, reticle rings, a
  suit schematic and the reactor lighting up, with the start-up sound.
- **Reactor** in Three.js and GLSL, with particles and orbits, reacting to
  your voice and Monday's.
- **Panels and blades** that the model designs; articles and pages shown in
  reader mode (restyled, everything fetched through the bridge) or live mode
  (the real page, scripts removed). YouTube and Vimeo play inline.
- **Telemetry**: CPU, memory, temperature, battery, network, mic level and
  uptime, read from Windows.
- **Composer**: type instead of speaking (Enter sends, Shift+Enter is a new
  line), with the lane picker and the plan button.
- **Suggestions** rotate while idle; a waveform tracks the mic.

---

## Controls

| Key / phrase | Does |
|---|---|
| **"Hey Monday"** | Wake it |
| **Clap** | Power up from the dark screen |
| **Space** | Talk without the wake word |
| Just speak | Interrupt it mid-sentence |
| **Enter** in the composer | Send typed text |
| **V** | Try the next system voice |
| **G** | Camera and hand tracking on or off |
| **T** | One-line audio self-test |
| **D** | Diagnostics panel |
| **Escape** | Stand down (closes the Outputs page first) |

---

## Configuration

Two files, both git-ignored:

- **`monday.config.yaml`** (copy `monday.config.example.yaml`): lanes and
  models, your routing rules, the long-input threshold, handoff watchers,
  shell and folder allowlists, and the memory lane, timing and greeting.
  Never put keys here; anything that looks like a key is refused.
- **`.env.local`** (copy `.env.example`): keys and every other setting. A
  value in the shell or `.env.local` beats the same setting in the YAML.

The settings you are most likely to change:

| Setting | Default | Effect |
|---|---|---|
| `MONDAY_MODEL`, `MONDAY_EFFORT` | `claude-opus-5`, `high` | Claude lane model and effort |
| `MONDAY_ALLOW_WRITES` | off | `1` (or `--writes`) gives Claude a shell and file editing |
| `MONDAY_BRAIN` | `hermes` when its key is set | `claude` keeps Claude as the default brain |
| `HERMES_API_KEY`, `HERMES_API_URL` | none, `http://127.0.0.1:8642` | Hermes's API server |
| `GROQ_API_KEY`, `GROQ_API_KEY_2` | none | Groq keys for the agent, Hermes and the free lane |
| `MONDAY_ACTION_AGENT`, `MONDAY_ACTION_MODEL` | on, `openai/gpt-oss-120b` | The action agent |
| `MONDAY_DESKTOP_ACTIONS` | off | `1` lets Codex and Gemini act on the laptop and in Chrome, with approval |
| `MONDAY_BRAIN_LANE` | `auto` | Which lane files memories |
| `MONDAY_OPENER` | on | `0` stops Monday speaking first |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | none | Telegram messages |
| `MONDAY_FILE_ROOTS` | project, Downloads, Documents, Desktop, outputs | Folders plans and tools may read |
| `MONDAY_SHELL_ALLOW` | none | Extra commands that run without the Allow tick |
| `MONDAY_MCP_SERVERS` | all in `~/.claude.json` | Which of your MCP servers Claude gets |
| `MONDAY_DISABLE` | none | Leave out `browser`, `camera`, `interface`, `models` or `laptop` |
| `MONDAY_BRIDGE_PORT`, `MONDAY_BRIDGE_HOST` | `8787`, `127.0.0.1` | Where the bridge listens |
| `MONDAY_DATA_DIR`, `MONDAY_LOG_DIR` | `data/`, `logs/` | Where the database, outputs and logs go |
| `ELEVENLABS_API_KEY`, `MONDAY_VOICE_ID` | none | ElevenLabs voice and transcription |
| `VITE_STT_ENGINE`, `VITE_TTS_ENGINE` | `auto`, `system` | Listening and speaking engines |

`.env.example` lists every setting with a note on each.

---

## Scripts

| Command | Does |
|---|---|
| `npm start` | Runs the bridge and the face together (`-- --writes` to allow actions) |
| `npm run bridge` / `npm run dev` | Runs either half alone |
| `npm run setup` | Checks your machine and says what is missing; changes nothing |
| `npm test` | Runs the tests |
| `npm run build` | Type-checks and builds the face |
| `npm run lint` | Lints with oxlint |
| `scripts\install-app.ps1` | Desktop and Start menu icon, start at login |
| `scripts\stop-monday.ps1` | Stops Monday |
| `scripts\set-groq-key.ps1` | Checks and saves a Groq key for Hermes and the free lane, without showing it |
| `scripts\set-telegram.ps1` | Connects the Telegram bot, for you only |

---

## Bridge HTTP endpoints

All on `http://127.0.0.1:8787`, local only. The WebSocket on the same port
carries turns, events and tool output to the HUD.

| Endpoint | Does |
|---|---|
| `/health` | Which voice and listening engines are available |
| `/tts`, `/stt` | ElevenLabs speech and transcription |
| `/page`, `/img`, `/media`, `/file` | Pages, images, video and files fetched for the HUD (SSRF-guarded) |
| `/history`, `/telemetry` | Past turns; laptop telemetry |
| `/outputs`, `/outputs/import` | The Outputs store |
| `/brain`, `/brain/reflect` | The Memory page |
| `/handoff-file` | An image job's file, for its card (only files inside `data/outputs`) |
| `/v1` | The local model, OpenAI-compatible (for Hermes) |
| `/groq/v1` | The Groq relay with two keys (for Hermes, needs the bridge token) |
| `/jobs/*` | What `bridge/mcp.mjs` calls: lanes, run, plans, memory, outputs, Telegram, handoffs (needs the bridge token) |

---

## Security

- The bridge listens on `127.0.0.1` and answers only requests addressed to
  `localhost`, `127.0.0.1` or `[::1]`, which blocks DNS rebinding. The
  WebSocket accepts only local dev origins.
- `/jobs/*` and `/groq/v1` also need the token in `data/bridge-token`, so no
  other local program can spend your plans.
- **Claude's tool gate** (`decideTool` in `bridge/policy.mjs`, enforced by a
  `PreToolUse` hook on every call) starts read-only: no shell, and file tools
  reach only `~/.monday/workspace`, the temp folder and
  `MONDAY_BRIDGE_FILE_ROOTS`. `~/.ssh`, `~/.claude` and `.env` files stay
  refused. `--writes` adds `Bash`, `Write`, `Edit` and `NotebookEdit`; the
  shell can then reach anything your account can, so read `decideTool()`
  first.
- **The action agent and the desktop lanes** run looking and opening at once
  and ask on screen before anything else; no answer within 90 seconds is a no.
- **Plans** run only after you approve them, and shell commands outside the
  read-only allowlist need your tick.
- `/file`, `/img`, `/media`, `read_url` and `browse_url` refuse private and
  loopback addresses. `browse_url` uses an empty browser profile.
- Laptop commands never splice model text into a script; arguments travel in
  an environment variable.
- Keys live only in `.env.local`; memories and summaries never keep anything
  that looks like a secret; the clipboard watcher only ever passes on chat
  links.
- Telegram writes only to your own chat and never runs anything.
- Model-written panel HTML is sanitised (DOMPurify, a class allowlist and a
  strict CSP in `index.html`).

---

## Tests

`npm test` runs about 180 tests with Node's built-in runner, without opening a
model session: routing and lanes, the action agent and play shortcut, memory
(digest, reflection, recall, protection, forgetting), plans and their
validation, handoffs, outputs, the Groq relay, the local model, Hermes, the
CLI lanes, config, the tool policy, the MCP allowlist, network binding and
the WSL browser relay (WSL only).

---

## Project layout

```
bridge/              the brain (Node)
  server.mjs         WebSocket + HTTP, turns, routing glue, Claude session
  router.mjs         which lane answers
  action-agent.mjs   the Groq tool-calling agent
  quick-play.mjs     "play X" without a model
  hermes.mjs  groq.mjs  llama.mjs  models.mjs  clis.mjs   the lanes
  frontier-desktop.mjs   Codex and Gemini acting, with approval
  brain.mjs          memory
  plans.mjs  planrun.mjs  tools.mjs  browser.mjs   plans and their tools
  handoffs.mjs  outputs.mjs  jobs.mjs  mcp.mjs  telegram.mjs
  panels.mjs  ui.mjs  vision.mjs  chrome.mjs  laptop.mjs  page.mjs   Claude's tools
  policy.mjs  net.mjs  config.mjs  env.mjs  state.mjs  agent-terminal.mjs
src/                 the face (React, Vite, Three.js)
  lib/               voice, VAD, Whisper, Kokoro, hands, clap, camera, bridge client, stores
  ui/                HUD, composer, Activity, Outputs, Memory, plans, handoffs, blades, panels
  scene/             the reactor, particles and orbits
scripts/             start, setup, Windows app, Groq and Telegram setup
docs/hermes.md       Hermes setup
test/                the tests
```

---

## Troubleshooting

- **Monday cannot hear, or cannot be heard.** Press **D** for diagnostics and
  **T** for an audio self-test. Use Chrome or Edge in a real window and allow
  the microphone.
- **The bridge is not reachable.** Check that `npm start` is still running and
  nothing else holds port 8787; the bridge says so in one line if it is taken.
- **The face loads but nothing answers.** If you changed the face's port, start
  it with `npm start` (it tells the bridge) or add the origin to
  `MONDAY_ALLOWED_ORIGINS`.
- **A lane shows as unavailable.** The lane picker says why: a missing key, a
  CLI not installed, or a provider refusal that paused it.
- **Hermes is slow or refuses.** Both Groq keys are probably rate-limited; it
  falls back to the local model. See [docs/hermes.md](docs/hermes.md).
- **Browser control.** Open Chrome with the Claude extension signed in; the
  bridge finds its pipe by itself on each request. Under WSL with Chrome on
  Windows it connects through a short PowerShell relay.

---

## Credits & licence

MIT. Monday started from JARVIS by Aditya Dewaskar (MIT licence, see
[LICENSE](LICENSE)).

Music under `public/audio/` is credited in
[public/audio/CREDITS.md](public/audio/CREDITS.md). If you build something
commercial on this, clearing the rights to that audio is your responsibility.
