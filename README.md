# Afentiko21 — install in one line

**Mac (any Mac, M1 to M4 or Intel) and Linux.** Open the **Terminal** app, paste this line, press Enter:

```
curl -fsSL https://github.com/ahmedhafdi-maker/afentiko2_1/releases/latest/download/install.sh | sh
```

When it finishes, paste the two lines it shows you. That is all: no security pop-up, nothing to unlock.

**Windows:** download `afentiko-windows-x64.exe` from the Releases page and follow the Windows steps below.

---

# Smart Vibe Coding — build Hanout Shop with an AI agent

ALX hub · Saturday 5 December 2026 · 13:00–15:00

You will build a small online shop: a page customers can browse, and a real database
behind it. You will not type the code. You will *direct* an agent that types it, and you
will check its work. That skill is the point of the session.

---

## 1. Install Afentiko21

Download the one file for your computer, then run the lines for your system.

**macOS** — Apple Silicon (M1/M2/M3/M4) uses `afentiko-darwin-arm64`; an Intel Mac uses
`afentiko-darwin-x64`. Check under  → About This Mac.

```
cd ~/Downloads
mkdir -p ~/bin && mv afentiko-darwin-* ~/bin/afentiko && chmod +x ~/bin/afentiko
xattr -d com.apple.quarantine ~/bin/afentiko
export PATH="$HOME/bin:$PATH"
afentiko --version
```

The `xattr` line matters: without it macOS silently kills the app.

**Windows (PowerShell)**

```
cd $HOME\Downloads
mkdir $HOME\bin -Force
Move-Item .\afentiko-windows-x64.exe $HOME\bin\afentiko.exe
Unblock-File $HOME\bin\afentiko.exe
$env:Path += ";$HOME\bin"
afentiko --version
```

If a blue "Windows protected your PC" box appears: **More info** → **Run anyway**.

**Linux**

```
cd ~/Downloads
mkdir -p ~/bin && mv afentiko-linux-x64 ~/bin/afentiko && chmod +x ~/bin/afentiko
export PATH="$HOME/bin:$PATH"
afentiko --version
```

You should see a version number. If you see "command not found", run the `export` line again
in that same window.

## 2. Connect the model

Nothing to do. This workshop build already knows where the model is.

## 3. Start

```
mkdir hanout-shop && cd hanout-shop
afentiko
```

## 4. Your first message

Say hello first: does it answer? Then follow the slides. Once your `AGENTS.md` is in the
`hanout-shop` folder, start a new session (type `/new`) and ask:

```
What are my rules?
```

It must repeat your rules back to you.

Read what it proposes. Change what you disagree with. Only then let it build, one step at
a time.

**Three habits that separate a good result from a mess:**
- **Plan before building.** Press `Tab` to reach Plan mode, where it cannot touch files.
- **One change at a time.** Finish it, look at it, then ask for the next.
- **Be exact.** "Add a cart" gives you something vague. "Add a cart that keeps items in
  memory and shows the total in MAD" gives you what you wanted.

It will ask permission before writing a file or running a command. Read what it is about to
do before you accept. That prompt is your safety net, not a formality.

## 5. If something does not work

| What you see | What to do |
|---|---|
| macOS: "bad CPU type" | Wrong file — download the other Mac version |
| macOS: "cannot be opened" or it dies instantly | Run the `xattr` line again |
| `afentiko: command not found` | Run the `export PATH` line again in this window |
| It answers nothing, or an error about the model | Tell the trainer: the model connection is the problem, not your laptop |
| Stuck for more than 5 minutes | Raise your hand, then use the fallback below |

**Fallback — keep working whatever happens.** Open **claude.ai**, paste the contents of
`AGENTS.md` as your first message, and carry on with the same prompts. You lose the automatic
file writing, so you copy the code into your own files by hand. Everything else about the
session still applies.

---

Quit the agent with `Ctrl+C`. Your files stay in the `hanout-shop` folder.
