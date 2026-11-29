<h1 align="center">
  <img src="icon.png" alt="ExCombo icon" width="128"><br>
  ExCombo
</h1>

<p align="center">
  <b>Build your FFXIV job rotation as a node graph. Your hotbar follows it live.</b><br>
  A Dalamud plugin. Open it in-game with <code>/excombo</code>.
</p>

<p align="center">
  <a href="#install"><b>Install</b></a> &nbsp;·&nbsp;
  <a href="#features"><b>Features</b></a> &nbsp;·&nbsp;
  <a href="#chat-commands"><b>Commands</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/nixglacie/ExCombo-dist/releases/latest"><b>Latest release</b></a>
</p>

---

## How it works

1. **Pick a hotbar action** to take over, for example your basic combo button.
2. **Wire up a flow**: triggers, priorities, combo groups and condition gates decide what fires.
3. **Play.** The slot's icon and the cast switch live to whatever the flow picks right now.

<p align="center">
  <img src="images/branching-flow.png" alt="Monk flow branching on melee range, fury gauges and positionals" width="85%">
  <br><sub>A Monk flow: range check, fury gauges, flank/rear positionals with True North fallback.</sub>
</p>

<p align="center">
  <img src="images/hero-editor.png" alt="Gunbreaker single-target flow: opener, ammo gate and combo" width="85%">
  <br><sub>A Gunbreaker flow on Keen Edge: run the opener first, spend cartridges on Burst Strike at 3 ammo, otherwise continue the 1-2-3 combo. Lightning badges mark oGCDs woven between GCDs.</sub>
</p>

## Features

<table>
<tr>
<td width="50%" valign="top">
<img src="images/flow-list.png" alt="Flow list with flows grouped by job">
<h3>Flows for every job</h3>
Starter templates for all 21 combat jobs. Enable, disable and organize flows per job and per duty. Warning and conflict badges flag problems before you pull.
</td>
<td width="50%" valign="top">
<img src="images/conditions.png" alt="Condition editor on a gate node">
<h3>Real conditions</h3>
Job gauge, statuses (every tier of evolving buffs), cooldowns and charges, action history,
resource cost, target, party, incoming damage and burst windows.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="images/combat-report.png" alt="Combat report after a fight">
<h3>Combat report</h3>
After each pull: GCD uptime, clipping, the busiest routes and actions that never fired. Plus a rotation recorder and flow diff.
</td>
<td width="50%" valign="top">
<img src="images/workshop.png" alt="Workshop browser with shared flows">
<h3>Workshop</h3>
Share your flows and download other players' flows without leaving the game.
</td>
</tr>
</table>

### And also

- **Weaving and openers**: oGCD weave slots (any / early / late), opener sequencing with tolerance.
- **Retargeting**: 26 target modes per action (lowest-HP ally, role, party slot, mouse-over, focus, ground cursor, named enemies...).
- **Level sync**: actions above your synced level are skipped automatically.
- **Simulator**: see which path fires right now, with mocked cooldowns, gauge and statuses.
- **Overlays and toggles**: on-screen toggles for burst, AoE or anything you name, plus a status overlay.
- **Lint**: warns about shadowed priority ports, level-capped actions and weave overflow.
- **Editor comforts**: undo/redo, copy/paste, minimap, frames, auto-layout, built-in node wiki and guided tour.
- **Themes**, including a colorblind-safe preset.

## Install

Requires XIVLauncher with Dalamud.

1. In-game, run `/xlsettings` → **Experimental** → **Custom Plugin Repositories**.
2. Paste this URL, click **+**, then **Save**:
   ```
   https://raw.githubusercontent.com/nixglacie/ExCombo-dist/main/pluginmaster.json
   ```
3. Run `/xlplugins`, search **ExCombo**, click **Install**.
4. Run `/excombo`.

New versions arrive as an **Update** button in the Plugin Installer.

## Chat commands

`/excombo help` lists them all. `/exc` is an alias.

| Command | What it does |
| --- | --- |
| `/excombo` | Open the flow list |
| `/excombo flow <name> [on\|off]` | Enable, disable or flip a flow |
| `/excombo toggle <name>` | Flip a Toggle node |
| `/excombo sim` | Simulator on/off for the flow in the editor |
| `/excombo report` | Last combat report |
| `/excombo wiki` | Node reference |
| `/excombo tour` | Replay the editor tour |

---

<sub>This repository distributes the compiled plugin only.</sub>
