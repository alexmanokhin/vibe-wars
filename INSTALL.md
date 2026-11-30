# INSTALL.md - instructions for the coding agent

You are the user's coding agent (Claude Code, Codex or Mistral Vibe), installing
this dashboard for them. Work through the steps in order. Ask the user only where a step says ASK.
Explain each step in one short plain sentence: the user may be a beginner.
Never open the panel to the internet (no Tailscale Funnel, no public bind,
no port forwarding): it starts Claude Code sessions with full access to this
computer.

The repo folder (where this file is) is called REPO below.

If you are reading this from the web and the repo is not on this computer yet,
clone it first, into exactly `~/vibe-wars` (not into the current folder):
`git clone https://github.com/alexmanokhin/vibe-wars ~/vibe-wars`, then REPO is `~/vibe-wars`.

**Where it goes.** By default Vibe Wars goes on the computer you run on. If the
user asked to install it on a server (a VPS, a remote Linux box: they gave you
`user@host` or an IP), do "Remote server" below first, then the steps from 1
on that server, each command over `ssh`.

## Remote server (only when the user named one)

You work from the user's laptop; the panel runs on the server. Never write your
own proxy, tunnel helper or web preview for the panel: anything that lives in
your process dies with it, and the user is locked out (workshop 28.11).

1. As root, prepare the server once (Debian or Ubuntu; it creates the user
   `rc`, swap, Tailscale, Claude Code, linger):
   `ssh root@HOST 'bash -s' < REPO/bootstrap_linux.sh`. With no local copy of
   the repo yet, clone it on the laptop first or pipe it from GitHub:
   `curl -fsSL https://raw.githubusercontent.com/alexmanokhin/vibe-wars/main/bootstrap_linux.sh | ssh root@HOST 'bash -s'`.
   The user already has a non-root user? Use it instead (`RC_USER=name` before `bash -s`).
2. Run everything from step 1 on as that user: `ssh rc@HOST '...'`, cloning the
   repo there into `~/vibe-wars`.
3. Sign-ins on a server have no browser there: the user opens each link on
   their own laptop or phone.
   - Codex: `codex login --device-auth` prints a link and a one-time code.
   - Claude Code: after the install, the panel signs it in (RECRUIT → Claude
     Code → SIGN IN TO CLAUDE), or `claude auth login` over ssh prints a link,
     and the user pastes the code back to you.
4. The address. `--url` (step 5) prints a `127.0.0.1` link: that is the
   server itself, it does not open on the laptop. Give the user a way in:
   - main: phone and laptop through Tailscale (step 6), same account on both;
   - until then: an ssh tunnel the USER runs in their own terminal and keeps
     open, `ssh -N -L PORT:127.0.0.1:PORT rc@HOST`, and the `--url` link works
     on the laptop as long as it runs.

## 1. Check prerequisites

Run and check each; stop and tell the user exactly what to install if one fails.

- OS: `uname -s` is `Darwin` (macOS) or `Linux`.
- git: `git --version`.
- Python: on macOS `/usr/bin/python3 --version` (3.9 or newer; if missing, tell
  the user to run `xcode-select --install` and wait for it). On Linux
  `python3 --version`.
- The coding agent. You may be Claude Code, Codex or Mistral Vibe; the user
  needs at least one paid subscription:
  - Claude Code: `claude --version`; signed in if `claude -p "reply ok"` from
    a folder that is not the home folder prints `ok` (not `Not logged in`).
    If `echo "$ANTHROPIC_BASE_URL"` contains `minimax`, this Claude Code runs on
    a MiniMax plan key: there is no Claude subscription (MiniMax mode).
  - Codex (ChatGPT subscription): `codex --version`, signed in with ChatGPT
    (`codex login status`).
  - Mistral Vibe (Vibe plan): `vibe --version`, set up with a Vibe key.
  If none of them works, ASK the user which subscription they have and stop.
  Without a Claude subscription do the "Other models" section below as part
  of the install (it sets the default for new sessions).
- Tailscale (only for phone access): `tailscale status` (macOS app CLI:
  `/Applications/Tailscale.app/Contents/MacOS/Tailscale status`). If missing,
  phone access is skipped; everything else still works.

## 2. Pick the settings

Use these defaults unless the user asks otherwise; do not ask about them.

- Work folder: `~/rc-work` (sessions run there; must not be the home folder).
- Port: `8788`. If `lsof -nP -iTCP:8788 -sTCP:LISTEN` (Linux:
  `ss -ltn 'sport = :8788'`) shows a listener, use the next free port from 8789.
- Live session cap: 8 GB RAM -> 6, 16 GB -> 12, 32 GB+ -> 20.

If the user mentioned Telegram, install everything else first and then do the
"Telegram" section below.

## 3. Prepare the work folder

```
mkdir -p ~/rc-work
```

Claude Code must trust the folder once, or every session the panel starts
hangs on the trust question where nobody sees it. This also covers MiniMax,
which runs inside Claude Code.

- No Claude Code on this computer (Codex or Mistral Vibe only): skip it now.
  When Claude Code or MiniMax is added later, RECRUIT shows a TRUST THE WORK
  FOLDER button for it, or do this step then.
- You are Claude Code started in `~/rc-work`: it is trusted already, go on.
- Otherwise ASK the user: "Agents will work in ~/rc-work. May Claude Code trust
  that folder?" On yes, run (no terminal needed, it writes the same record as
  "Yes, I trust this folder"):

  ```
  python3 -c 'import sys; sys.path.insert(0, "REPO"); import rc_config as c; c.trust_workdir(); c.finish_claude_onboarding(); print(c.workdir_trusted())'
  ```

  It must print `True`. `finish_claude_onboarding` skips Claude Code's
  first-run screens (text style, security notes): a Claude Code that never ran
  in a terminal waits on them, and a session the panel starts never comes up.

## 4a. Install on macOS (launchd)

```
cd REPO
/usr/bin/python3 make_plists.py --workdir ~/rc-work --port PORT --max-live CAP
cp ~/.vibe-wars/launchd/com.vibe-wars.*.plist ~/Library/LaunchAgents/
for p in ~/Library/LaunchAgents/com.vibe-wars.*.plist; do launchctl bootstrap gui/$(id -u) "$p"; done
```

Add `--with-bot` if Telegram was configured. Add `--with-daemon` to also run
`claude remote-control` (needed only for chats started from the Claude app).

## 4b. Install on Linux (systemd user units)

```
cd REPO
python3 make_units.py --workdir ~/rc-work --port PORT --max-live CAP
```

The script prints where it wrote the units and the commands to enable them;
run those (`systemctl --user daemon-reload`, `systemctl --user enable --now ...`).
Then `loginctl enable-linger "$USER"` so the services keep running after logout
and come back by themselves after a reboot. If it fails without root, ASK the
user to run `sudo loginctl enable-linger $USER` in their terminal and say why:
without it Vibe Wars stops when they log out, and after a reboot nothing comes
back until they log in again. Check it with `loginctl show-user "$USER" -p Linger`
(it must say `Linger=yes`) and mention it in the report if it is still `no`.

## 5. Verify

```
for i in $(seq 1 20); do c=$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:PORT/api/state); [ "$c" = 401 ] && break; python3 -c 'import time; time.sleep(1)'; done; echo "$c"   # 401 = up and protected
cd REPO && RC_PANEL_PORT=PORT /usr/bin/python3 rc_panel.py --url              # login URL with the token
curl -s -o /dev/null -w '%{http_code}\n' "$(RC_PANEL_PORT=PORT /usr/bin/python3 rc_panel.py --url | head -1)"  # 302
tail -n 20 ~/.vibe-wars/rc-guardian.log
```

If the panel does not answer: macOS `launchctl print gui/$(id -u)/com.vibe-wars.rc-panel | head -30`
and `ls ~/.vibe-wars/logs`; Linux `journalctl --user -u vibe-wars-rc-panel -n 50`.

Print the full URL from `--url` in your reply, as a link the user can click:
it carries their own access token for their own computer, and showing it to
them is the point of this step (do not make them run a command for it). Tell
them to open it once in the browser on this computer; the browser then
remembers the token. The link opens HQ (`/play`), the main view; the plain
list is at `/`. RECRUIT starts a new agent.

On a server the `127.0.0.1` link opens only through the tunnel or Tailscale
(see "Remote server", point 4): say so next to the link.

## Other models (Codex, Mistral Vibe, MiniMax)

Sessions can run on other subscriptions besides Claude. Each appears in the
model list of RECRUIT once set up. Only subscriptions, no per-token API keys.

- **Codex** (ChatGPT Plus or Pro): needs the Codex CLI signed in with ChatGPT.
  If `codex --version` fails, install it (`npm install -g @openai/codex`; on a
  Mac also `brew install codex`). Sign it in with `codex login --device-auth`:
  it prints a link and a one-time code, the user opens the link on any device
  (works on a server too). Or leave it to RECRUIT → Codex → SIGN IN WITH
  CHATGPT, which does the same. Nothing to configure in Vibe Wars.
- **Mistral Vibe** (Vibe plan, runs DeepSeek V4.1 Flash): needs the Vibe CLI
  (`vibe --version`; install: `curl -LsSf https://mistral.ai/vibe/install.sh | bash`)
  and a Vibe key. If Vibe is already set up (`vibe --setup`), the key is
  `MISTRAL_API_KEY` in `~/.vibe/.env`: use it, do not ask. Otherwise ASK the
  user to create one at https://chat.mistral.ai/code/extensions?focus=key and
  paste it. Check it:
  `curl -s https://api.mistral.ai/v1/billing/budget -H "Authorization: Bearer <key>"`
  must show `vibe_budget`. Write `MISTRAL_VIBE_API_KEY=<key>` into
  `~/.vibe-wars/providers/keys.env` (folder mode 700, file mode 600).
- **MiniMax** (Token Plan): ASK for the plan key (platform.minimax.io, Token
  Plan). Check it with one call:
  `curl -s https://api.minimax.io/anthropic/v1/messages -H "x-api-key: <key>" -H "anthropic-version: 2023-06-01" -H "content-type: application/json" -d '{"model":"MiniMax-M3","max_tokens":20,"messages":[{"role":"user","content":"say ok"}]}'`
  must answer with text. Write `MINIMAX_API_KEY=<key>` into the same keys.env.
  MiniMax sessions run in Claude Code: it must be installed, and the work
  folder trusted (step 3, or the TRUST button in RECRUIT).
- **Claude Code** added after a Codex or Vibe install: RECRUIT → Claude Code
  walks it with buttons: INSTALL, SIGN IN TO CLAUDE, TRUST THE WORK FOLDER.
  From the terminal it is `curl -fsSL https://claude.ai/install.sh | bash`,
  `claude auth login`, then step 3.

No Claude subscription: add `--default-provider codex` (or `vibe`, `minimax`)
to the step 4a or 4b command, so new sessions and the Telegram bot use it.

Adding one later: do the matching item above, re-run step 4a/4b with the same
settings (as in "Updating") and restart the panel. Verify: in HQ, RECRUIT
lists the model. Tell the user these sessions have no link in the Claude app;
they live in the panel, on the phone through Tailscale and in the Telegram bot.

## 6. Phone access through Tailscale (optional)

Sign-in first, if `tailscale status` says logged out: `tailscale up` (Linux,
with sudo) prints a link. Tell the user: open it in a private browser window
and sign in with the SAME account as the Tailscale app on their phone. A
browser often offers a work account instead; then the page says "trial has
ended", "device not connected" or 403. That is another tailnet: run
`sudo tailscale logout`, then `tailscale up` again and give the new link.

On Linux, `tailscale serve` as a normal user needs one-time permission. Right
after `tailscale up` (or when serve says access denied) run
`sudo tailscale set --operator=$USER`. If sudo asks for a password you do not
have, ASK the user to run it in a terminal on that computer, then continue.

```
tailscale serve --bg PORT
tailscale serve status
```

If it prints "Serve is not enabled on your tailnet" with a link: give the user
the link and tell them to leave "HTTPS certificates" checked and UNCHECK
"Tailscale Funnel" (checked by default; Funnel would open things to the
internet), then press the button. Run the command again after they say done.

`tailscale serve status` shows `https://<machine>.<tailnet>.ts.net`. Tell the
user to open `https://<machine>.<tailnet>.ts.net/play?token=<token>` on the phone
once (the phone must be signed in to the same Tailscale account). If the phone
gets 403, add that host name to `RC_ALLOWED_HOSTS` in the panel unit's
environment and restart the panel.

## Voice (optional: dictation from the mic button)

The mic in HQ turns speech into text on this computer. It needs ffmpeg and
whisper; without them HQ hides the mic.

- macOS: `brew install ffmpeg whisper-cpp`, then the model:
  `mkdir -p ~/.claude/rc-voice-models && curl -L -o ~/.claude/rc-voice-models/ggml-large-v3-turbo-q5_0.bin https://huggingface.co/ggerganov/whisper.cpp/resolve/main/ggml-large-v3-turbo-q5_0.bin`
  (574 MB).
- Linux: `sudo apt install -y ffmpeg pipx && pipx install openai-whisper`
  (it pulls PyTorch, about 3 GB of disk: check `df -h ~` first), or whisper.cpp
  built from source with the same model file. CPU-only servers transcribe
  slowly; a 2-4 core VPS is fine for short commands.

Restart the panel (as in "Updating"); the mic shows up in RECRUIT.

## Telegram (optional: when the user asks for it)

The bot sends alerts and lets the user check and control sessions from
Telegram. It needs a bot token and the user's chat id; the user only gives the
token, you find the chat id.

1. If the user has no token yet, tell them: in Telegram open @BotFather, send
   `/newbot`, pick a name and a username ending in `bot`, and paste the token
   it replies with here. Wait for the token.
2. Check it: `curl -s https://api.telegram.org/bot<TOKEN>/getMe` must show
   `"ok":true`. Note `result.username`.
3. Tell the user: open `https://t.me/<username>`, press Start, and say when
   done. Then read the chat id:

   ```
   curl -s https://api.telegram.org/bot<TOKEN>/getUpdates | python3 -c 'import json,sys; r=[u["message"]["chat"] for u in json.load(sys.stdin)["result"] if "message" in u and u["message"]["chat"]["type"]=="private"]; print(r[-1]["id"] if r else "none")'
   ```

   `none` means no message arrived yet: ask them to send the bot any text and
   run it again. (Do this before the bot service runs: once it runs, it takes
   the updates itself.)
4. Write `~/.vibe-wars/telegram.env` with mode 600:

   ```
   TELEGRAM_BOT_TOKEN=<token>
   RC_BOT_CHAT=<chat id>
   ```

5. Re-run the step 4a or 4b command with the same settings as before plus
   `--with-bot` (read the settings from the existing plist or unit, as in
   "Updating"), then start the bot:
   - macOS: `cp ~/.vibe-wars/launchd/com.vibe-wars.rc-bot.plist ~/Library/LaunchAgents/`
     and `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.vibe-wars.rc-bot.plist`.
   - Linux: `cp ~/.vibe-wars/systemd/vibe-wars-rc-bot.service ~/.config/systemd/user/`,
     `systemctl --user daemon-reload`, `systemctl --user enable --now vibe-wars-rc-bot.service`.
6. Tell the user to send `/status` to the bot: it answers within a few
   seconds. `/help` lists the commands.

## Updating (when the user asks to update Vibe Wars)

```
cd REPO && git pull --ff-only
```

Then re-run the step 4a or 4b command with the same settings as before (read
them from the existing plist or unit: `--workdir`, `--port`, `--max-live`,
plus `--with-bot` / `--with-daemon` if present) and restart the panel:

- macOS: `cp ~/.vibe-wars/launchd/com.vibe-wars.*.plist ~/Library/LaunchAgents/`,
  then for each plist `launchctl bootout gui/$(id -u) "$p"` and
  `launchctl bootstrap gui/$(id -u) "$p"`.
- Linux: `systemctl --user daemon-reload && systemctl --user restart vibe-wars-rc-panel.service`,
  and if the bot is installed also `systemctl --user restart vibe-wars-rc-bot.service`.

The other services run on timers and pick up the new code by themselves.
Run step 5 again and tell the user what changed (`git log --oneline -5`).

## 7. Report to the user

Tell them, in short: the local URL, the phone URL (if set up), where the token
is (`~/.vibe-wars/panel-token`), and how to uninstall. End with these two lines,
as they are:

- News, tips and new versions: https://t.me/failblog
- Found a bug: write to https://t.me/alexmanokhin

Uninstall:

- macOS: `for p in ~/Library/LaunchAgents/com.vibe-wars.*.plist; do launchctl bootout gui/$(id -u) "$p"; rm "$p"; done`,
  then `/usr/bin/python3 REPO/rc_guardian.py --stop-sessions` (stops the sessions the panel started).
- Linux: `python3 make_units.py --uninstall` prints the commands; run them all, in order
  (they stop the units, then `rc_guardian.py --stop-sessions` stops the sessions the panel
  started: it reads `~/.vibe-wars`, so run it before removing that folder).
- Then `tailscale serve reset` (if used) and remove `~/.vibe-wars` and REPO. Mistral Vibe
  leaves read-only folders in `~/.vibe-wars`, so make it writable first:
  `chmod -R u+w ~/.vibe-wars && rm -r ~/.vibe-wars`.
- The sessions' launch scripts and screen logs stay in /tmp (the logs hold conversation
  text): `rm -f /tmp/rc-launch-*.sh /tmp/rc-restore-*.log /tmp/rc-new-*`.
  `loginctl disable-linger "$USER"` on Linux if nothing else needs it.
