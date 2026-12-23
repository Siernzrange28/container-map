# Container Map

[![Flying from the map to a folder drawn as a planet](docs/fly.webp)](#run-it)

A map of the folders on your computer. When an AI agent finishes a job in one, that folder lights up so you can go check it.

## Run it

You need Python 3.10 or newer and git, on Linux or a Mac.

```
git clone https://github.com/Siernzrange28/container-map
cd container-map
python3 cli.py demo
```

Wait a few seconds and it prints an address. Open it in your browser. You get seven practice folders, not yours.
Press **I** to fly. Press **Ctrl-C** in the terminal to stop.

In the demo a script plays the agent, so you don't need an AI account. Everything it makes stays in `~/.cache/container-map`.

## Use it on your own work

```
python3 cli.py doctor ~/work      # checks this computer: Python, git, which agents you have
python3 cli.py serve ~/work       # then open http://127.0.0.1:7428/ in your browser
```

Point it at the folder that holds your projects. To give tasks to a real agent you need one of
these on your PATH: Claude Code (`claude`), Codex (`codex`), Gemini CLI (`gemini`) or aider
(`aider`). The map finds them on its own.

![the map in 2D](docs/demo.png)

## What you are looking at

| On the map | What it is |
|---|---|
| A planet | One of your folders. Its look tells you what kind (code, notes, data, an archive). |
| The sun | This computer. |
| A ship | An agent working on a task. Its engines burn while it works. |
| A red or yellow mark | Something needs you: a task to review, a check that failed. |
| **For you** (right side) | Everything waiting on you, newest first. |

## Give an agent a task

Press **N** (or **+ Task**), say what you want in plain words, pick the folder and the agent, and
start. For example: *"Add a dark mode toggle to the settings page"*.

- In a git project the agent works on its own copy, so your files are never touched while it works.
- Give the task a **check** if you can: one command that must pass, like `npm test`. If it fails,
  the agent gets the error back and tries again (up to 3 times).
- When it finishes, the task shows up under **For you → Review**. Read what changed, then **Merge**
  to keep it, **Follow up** to ask for more, or **Set aside** to drop it. Nothing is merged without
  you.

## Fly it

Press **I** (or **Fly in 3D**). The ship always flies forward.

| Key | Does |
|---|---|
| **A / D** | Turn (the wings bank into the turn) |
| **W / S** | Nose down / up (it levels itself when you let go; Settings can swap them) |
| **Q / E** | Tilt hard for a tight turn; double-tap for a roll |
| **Shift** | Boost |
| **C** | Brake |
| **V** | Cockpit or behind-the-ship view |
| **L** | Select the planet ahead (**Tab** the next one, **Enter** opens it) |
| **Esc** | Pause; **I** goes back to the map |

The map's view selector also switches between **2D map**, **Cockpit** and **Behind ship**. The in-flight
**Controls** menu lists every key. Near the edge of the map the ship turns back in. On a phone, drag the **Steer** circle
to turn; **Select planet**, **Boost** and **Brake** do the rest.

## Requirements

Linux or macOS with Python 3.10 or newer, git and bash. On Windows, use WSL2 (`wsl --install`) and run it
inside. No packages to install, no account, no network. Optional: tmux (the map shows each tmux window an agent
runs in) and a crontab (the map shows your scheduled jobs).

The page is built from your own computer: your folders, your scheduled jobs and the programs running in your
folders. A command line shows only its plain words, paths and links; anything that could be a password, a
token or a key shows as `[hidden]`. The page file (`game.html`) still names your folders and jobs, so look it
over before you send it to anyone.

## Everything else

Installing it for good, using it from your phone, themes and every setting: [docs/REFERENCE.md](docs/REFERENCE.md). What changed: [CHANGELOG.md](CHANGELOG.md). MIT, see [LICENSE](LICENSE).
