# Linux Quest

**A retro pixel RPG that teaches the Linux command line by making you use it.**

![The Linux Quest world map, showing seven zones and their bosses](docs/world-map.jpg)

You type real commands into a terminal that behaves like bash, and each one moves the story forward. Stage 1 takes you from "what is a terminal?" to the skills that [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) expects.

**7 zones · 47 quests · 7 bosses · more than 100 simulated commands · no dependencies**

Everything runs in your browser. The shell, files, users and remote servers are all simulated, so nothing you type can touch your real computer.

## Play

You need [Node.js](https://nodejs.org) 18 or newer. There is nothing else to install.

```bash
git clone https://github.com/redwan-cpp/linux-quest.git
cd linux-quest
npm run build
```

Open `dist/linux-quest.html` in any modern browser. Your progress saves automatically in that browser.

## What you will learn

| Zone | Skills | Boss |
|---|---|---|
| **1. Terminal Town** | Moving around, reading files, hidden files, `man` | Maze Warden |
| **2. File Forest** | Creating, copying, moving and deleting, wildcards, `nano`, links | Hoarder |
| **3. Search Swamp** | `find`, `grep`, `strings`, `base64`, `xxd` | Bandit Chief |
| **4. Pipe Works** | Pipes, redirection, `sort`, `cut`, `awk`, `sed`, `xargs` | Log Golem |
| **5. Permission Peaks** | Users, groups, `chmod`, `chown`, `sudo`, setuid | Vault Keeper |
| **6. Process Caves** | Processes, signals, jobs, `PATH`, aliases | Rogue Daemon |
| **7. Remote Reaches** | Shell scripts, `ssh` and keys, archives, `cron` | Bandit King |

## How a quest works

1. **The Scroll** teaches one idea at a time, with examples you can run.
2. **The Quest** gives you a fresh world and objectives that tick off as you work.
3. **The Debrief** awards XP and sets a mission to repeat on a real Linux machine.

Live panels show what each command does to the file tree, permissions, pipes and processes. If you get stuck, each quest has three hints, and `man` works for every command.

## Under the hood

The game is plain JavaScript with no runtime or build dependencies.

| Path | What it does |
|---|---|
| `src/engine/` | A bash parser, shell, virtual filesystem, awk, cron and the commands |
| `src/ui/` | The world map, terminal, live panels, saves and sprites |
| `src/content/` | The quests and the in-game manual |
| `build.mjs` | A small bundler that turns everything into one HTML file |

```bash
npm test
```

The 173 tests cover the engine and play every quest's solution in two different random worlds, so no quest can ship unsolvable.

**Known limits:** the simulated shell has no heredocs, `case` or shell functions.

To write your own levels, see [AUTHORING.md](AUTHORING.md).
