<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="DEPARTURES, a split-flap project board" width="440">
  </picture>
</p>

# Your projects, on a train station board.

Glance up and see where everything stands, and which project to work on next.

<br>

<a href="https://github.com/JosephOIbrahim/Slit-Flap/releases/download/v0.5.12/departures-0.5.12-py3-none-any.whl"><img src="assets/readme/download-departures.svg" alt="Download DEPARTURES" height="64"></a>

<sub>v0.5.12 · Needs Python 3.11 or newer. No account and no cloud.</sub>

<br>

<p>
  <img src="docs/screenshot.png" alt="The DEPARTURES board with three sample projects in split-flap letters and one card open for editing" width="720">
</p>

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Install it and open the board |
| **[02 The board](#02-the-board)** | Learn the board in two minutes |
| **[03 Your data](#03-your-data)** | Find, back up or restore your data |
| **[04 Share it](#04-share-it)** | Let someone else look |
| **[05 Reference](#05-reference)** | Look up commands, the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1.** Download the file with the orange button.

**2.** Open a terminal in your downloads folder and run:

```bash
pip install departures-0.5.12-py3-none-any.whl
departures
```

The board opens in your browser, with 16 sample projects.

<br>

Rather build it yourself? **[Build from a clone](docs/USING.md#build-from-a-clone)**

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 The board

| Part | What it does |
|:---|:---|
| **Card** | Shows a project's status, next step and progress. Click it to edit |
| **↻** | Flips the card over to its notes. They save as you type |
| **NEXT UP** | An amber edge marks the project to do next |
| **TODAY** | Puts today's timed work and events in order, with a line for now |
| **REC** | Shows what you touched today and for how long |

<br>

**The dot in the header times your session.** Green is under 2 hours. Amber means think about a break. Red is 4 hours or more, so walk away.

<br>

<details>
<summary><strong>How it picks what's next</strong></summary>

<br>

| Signal | Points |
|:---|:---|
| Time set for today | +100 |
| Active | +50 |
| In review | +45 |
| Rolling | +40 |
| Blocked | +5 |
| Track 01, 02 or 03 | +30, +20 or +10 |
| Each day untouched | +3, up to +40 |
| Deadline close or passed | up to +35 |

Queued and shipped projects never score.

</details>

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Your data

Everything is in one folder on your computer: `~/.departures/`, or the folder you set in `DEPARTURES_HOME`.

**It backs itself up.** The first time you use it each day, it saves a checked copy if anything changed. Later edits wait for the next day. It keeps the newest 14.

**Nothing is deleted.** Archive hides a card. You can bring it back from the ARCHIVED filter.

<br>

**To restore a backup,** stop the board first, then:

```bash
departures restore
departures restore departures-2026-11-10.db
```

The first line lists your backups. The second puts one back, after asking. Your current board is kept too.

<br>

Command won't run? **[Restore by hand](docs/USING.md#restore-by-hand)**

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Share it

Sharing is off until you turn it on. Guests can look but not change anything.

```bash
departures --host 0.0.0.0
```

<br>

**1.** Click **SHR** and enter their email.

**2.** Click **INVITE**, then **COPY LINK**, and send them the link.

They need to be on the same network as you. You can remove a link at any time.

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Command | What it does |
|:---|:---|
| **`departures --port 9000`** | Uses another port |
| **`departures --no-browser`** | Starts without opening a browser |
| **`departures recap`** | Prints today's recap |
| **`departures seed`** | Replaces your board with the samples. It asks first and backs up first |

<br>

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every feature, filter and command |
| **[Using it](docs/USING.md)** | Building, firewall and restoring by hand |
| **[Architecture](docs/ARCHITECTURE.md)** | Data, backups and design rules |

<br>

### License

**MIT.** There is no license file in the repo yet.
