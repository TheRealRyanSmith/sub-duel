# Sub duel game – Claude Code build spec

Dec 15, 2026 · @Ryan

## How to use this with Claude Code

Export this doc as Markdown, save it as `SPEC.md` in an empty project folder, and build one phase per session.

1. Create `CLAUDE.md` in the same folder with the text below. It stays short and points to the spec instead of copying it.
2. Start Claude Code in plan mode (Shift+Tab until it shows plan mode on, or `claude --permission-mode plan`) and paste the kickoff prompt.
3. Approve the plan and let it build Phase 0. Review the result, then run `/clear` and paste the phase prompt for the next phase.

`CLAUDE.md`:

```markdown
# Sub Duel
- The full spec is SPEC.md. Read the relevant phase before changing code.
- Deliverable: one self-contained index.html (vanilla JS + canvas). No dependencies, CDNs, web fonts or network requests.
- Every tunable number lives in the CONFIG object at the top of the script.
- Sim logic never touches the DOM. The AI never reads true positions.
- After any change from Phase 1 on, open index.html?test=1 and fix failures and console errors.
- Build only the phase you were asked for, then stop and summarize.
```

Kickoff prompt (plan mode):

```text
Read SPEC.md and CLAUDE.md. Don't write code yet.
1. List anything in the spec that is contradictory, underspecified or risky, with your recommended fix.
2. Propose a plan for Phase 0 only.
Then wait for my go-ahead.
```

Phase prompt (replace N):

```text
Implement Phase N of SPEC.md. Stay inside that phase's scope.
When done: run the phase's acceptance checks and ?test=1 and fix what fails. Then give me a 5-line summary, a list of what to playtest, and any spec changes you'd suggest. Stop there.
```

## Overview and constraints

Sub Duel is a single-player, real-time submarine duel in the browser with a retro green-on-black terminal look. The player commands a fictional submarine with typed commands and listens with passive sonar. The goal is to build a firing solution and torpedo one AI submarine before it does the same. Everything is fictional and simplified: the mechanics should feel authentic but don't need to be realistic.

Hard constraints:

- One self-contained `index.html` with vanilla JS, a canvas for the map and inline CSS. No frameworks, build step, CDN, web fonts or network requests.
- Runs from `file://` and from a subpath such as `smithx.net/labs/sub-duel/` (relative paths only, no service worker).
- Desktop with a keyboard comes first. Secondary target: iPad in landscape at 1024×768 or larger (see Panels, layout, look and sound).
- Every tunable number lives in one `CONFIG` object at the top of the script.
- The RNG is seeded, so `?seed=123` reproduces a round. `?debug=1` shows true positions and tracker internals.
- Fairness rule: the AI receives only its own sonar events and its own tracker output. It never reads the player's true state.

## Units, world and simulation loop

- Units: range in yards (yd), speed in knots (kt), depth in feet (ft). Bearings and courses are in degrees true and shown as 3 digits (`047`). 1 kt = 0.5626 yd/s.
- Open ocean: no land, no sea floor, no currents. Movement and torpedoes are 2D. Depth is a separate number that only affects sonar, through the thermal layer.
- Each round has one thermal layer at a random depth of 300–500 ft. The ownship panel shows ABOVE LAYER or BELOW LAYER, with the depth rounded to 50 ft ("Layer \~400 ft").
- The simulation runs at a fixed 0.1 s step of game time, separate from rendering (`requestAnimationFrame`). Time compression of 1×, 2×, 4× or 8× runs more steps per frame. Pause stops the simulation but keeps the UI and command input live.
- The game clock shows as `T+00:12:34`.
- There are two vessels: the player's submarine (fictional name, e.g. Barracuda) and the opponent, which the player only ever sees as a contact.

## Ownship movement and commands

Both submarines share these stats. All changes are gradual, and the panel shows ordered and actual values (`HDG 322 → 287`).

| Property | Value |
| --- | --- |
| Speed | 0–28 kt, changing 0.4 kt/s |
| Turn rate | 3°/s at 8 kt or more, scaling down linearly to 1°/s at 2 kt or less |
| Depth | 100–1,200 ft, changing 4 ft/s |
| Start state | 5 kt, depth 200–600 ft, random heading |

Commands are case-insensitive and allow spaces (`h 322` works the same as `H322`), except that the `T` command needs spaces between its arguments. Each accepted command echoes to the log with a crew acknowledgment. Each rejected command gets a reason in plain words (`Helm: heading must be 000–359.`). Up and down arrows recall command history. The command line keeps focus at all times.

| Command | Example | Effect | Crew reply |
| --- | --- | --- | --- |
| `H###` | `H322` | Set heading (exactly 3 digits), turning the shorter way | Helm, aye. Coming left to 322. |
| `P##` | `P30` | Turn to port by 1–180° from the ordered course, always turning left, even mid-turn | Helm, aye. Left 30, new course 292. |
| `S##` | `S45` | Turn to starboard by 1–180° from the ordered course, always turning right, even mid-turn | Helm, aye. Right 45, new course 007. |
| `K##` | `K12` | Set speed, 0–28 kt | Helm, aye. Making turns for 12 knots. |
| `D###` | `D600` | Set depth, 100–1,200 ft (3 or 4 digits) | Dive, aye. Making my depth 600 feet. |
| `CR` | `CR` | Center rudder: stop turning and hold the present heading (also `CENTER RUDDER`) | Helm, aye. Rudder amidships, steady on 305. |
| `AS` | `AS` | All stop: order 0 kt (also `ALL STOP`) | Helm, aye. All stop. |
| `T# ### ###` | `T1 045 30` | Preset tube 1: torpedo heading 045, seeker on after 30 s (10–420 s) | Weapons, aye. Tube 1 set, 045, enable 30 seconds. |
| `F#` | `F1` | Fire that tube (it needs a preset and must be loaded) | Fire 1! … Weapons: unit 1 running normally. |
| `C#` | `C1` | Select a contact for the details panel (clicking it also works) | — |
| `X#` | `X4` | Time compression: 1, 2, 4 or 8 | — |
| `Z##` | `Z10` | Map scale (radius of the outer ring): 2, 5, 10 or 20 thousand yd (the mouse wheel on the map also works) | — |
| `PAUSE` | `PAUSE` | Toggle pause (Esc also works) | — |
| `MUTE` | `MUTE` | Toggle sound | — |
| `CMD` | `CMD` | Open the command window (also `CMDS`, `COMMANDS` or `HELP`) | — |
| `RESIGN` | `RESIGN` | End the round after confirming with `Y` | — |
| `NEW` | `NEW` | Start a new round from the end screen | — |

## Sonar detection

The game uses passive sonar only. Every 5 s of game time, each vessel checks whether it can hear each noise source, using a simple decibel budget:

`signal excess = source level(target speed) − 20·log10(range in yd) − self noise(own speed) − layer penalty − hearing penalty + random fluctuation`

A source is detected when signal excess is 0 or more. The fluctuation is Gaussian with σ = 2 dB per check, so contacts fade in and out near maximum range. The layer penalty applies only when the two vessels are on opposite sides of the layer. The hearing penalty is 0 dB for the player and 3 dB for the AI.

Choose the constants so detection ranges land within ±20% of the targets below. They're starting points for playtesting and all live in CONFIG. A detection range is the range with a 50% chance of detection on a single check (mean signal excess 0).

Source level rises 0.5 dB per knot. Self noise is 0 dB at 5 kt or less, 1.5 dB at 12 kt, 7 dB at 15 kt and 15.5 dB at 25 kt, linear between those points and on the same slope above 25 kt.

| Own speed | Target speed | Layer | Detection range |
| --- | --- | --- | --- |
| 5 kt | 5 kt | Same side | about 9,000 yd |
| 5 kt | 15 kt | Same side | about 16,000 yd |
| 15 kt | 5 kt | Same side | about 4,000 yd |
| 25 kt | 5 kt | Same side | about 1,500 yd |
| 5 kt | 5 kt | Opposite sides | about 4,500 yd |

Each successful check produces one bearing reading. Its Gaussian error σ runs from 0.5° when signal excess is 10 dB or more up to 2° at 0 dB, interpolated linearly.

Contacts:

- On first detection, the operator assigns the next number: "Conn, sonar. New contact bearing 047, designate C1."
- After 60 s with no detection: "Conn, sonar. Lost contact C1." The track stays on screen, dimmed, and its estimate keeps moving forward with growing uncertainty.
- A new detection within 20° of a lost track's predicted bearing and within 5 min keeps the old number ("Regained C1"). Otherwise it gets a new number.
- The MVP has one opponent, but the code should handle several contacts.
- Sensors tag each reading with an anonymous source ID that carries no position. A lost track is deleted after 5 min.

Weapon sounds are heard by both sides. They use fixed ranges instead of the table and ignore the layer, self noise and the hearing penalty. Neither side gets a threat alert for its own weapons. A torpedo is logged when first heard and when its sound changes, not on every check.

| Sound | Heard up to | Bearing error | Log line |
| --- | --- | --- | --- |
| Torpedo launch | 12,000 yd | σ 3° | Conn, sonar. Launch transient bearing 210! |
| Torpedo running quietly (seeker off) | 1,000 yd | σ 5° | Conn, sonar. Torpedo noise close aboard, bearing 205! |
| Torpedo seeker pinging | 8,000 yd | σ 10° (rough direction only) | Conn, sonar. Torpedo seeker active, bearing 200! |

Torpedo alerts show in amber with an alert tone. Torpedoes are tracked as W1, W2 and so on, separate from the C contacts.

## Sonar operator estimate

The operator turns bearing readings into an estimate of each contact's range, course and speed. The key rule: bearings alone can't pin down range while ownship holds a steady course. The estimate only sharpens after the player changes course and starts a new leg, which is what rewards patience and smart maneuvering. This should come out of the math, not be coded as a special case.

Recommended method: one particle filter per contact.

- 1,500 particles, each a guess at {x, y, course, speed}.
- Start them along the first bearing (±σ), with range log-uniform from 500 to 20,000 yd, course uniform 0–359° and speed uniform 2–25 kt.
- Each step, move every particle by its own course and speed, with small process noise (course ±1°/min, speed ±0.2 kt/min) so the estimate can follow a target that maneuvers.
- On each reading, weight particles by the Gaussian likelihood of the measured bearing, using 2 × the reading's σ so a single noisy bearing can't collapse the estimate. Resample (systematic) when the effective sample size drops below 50%. Replace 3% of particles with fresh ones along the current bearing so the filter recovers when the target turns.
- With no readings, keep moving the particles, so uncertainty grows on its own.

Outputs per contact: latest bearing, range as a median with a 10th–90th percentile band, course and speed as median ± spread, and a confidence from 0 to 100%.

Confidence = 100 × (0.5·R + 0.3·Cs + 0.2·Sp), with each term clamped to 0–1:

- R = 1 − (90th − 10th percentile range) ÷ (2 × median range)
- Cs = 1 − circular course spread (10th–90th) ÷ 180°
- Sp = 1 − speed spread (10th–90th) ÷ 20 kt

Operator lines:

- The first time confidence crosses 25, 50, 75 or 90% (once per level for each contact): "Conn, sonar. C1 solution improving: range 7,000 to 11,000, course 120, 8 knots, confidence 52%."
- If confidence hasn't risen 5 points in 3 min and ownship hasn't turned 30° or more in that time: "Conn, sonar. Recommend new leg to refine C1 range." At most once every 3 min, and never above 75% confidence.
- Spoken numbers are rounded: range to 500 yd, course to 5°, speed to 1 kt.

The Contact Details panel shows the selected contact (the newest by default): bearing, bearing drift (°/min, left or right), range band, course ± spread, speed ± spread, confidence, time since the last reading, and status (TRACKING or LOST).

## Map view

- Canvas with ownship always in the center and north always up, a north mark, and bearing ticks every 30° on the outer ring.
- The scale is the radius of the outer ring. Range rings at quarters of the selected scale (2k, 5k, 10k or 20k yd), labeled in thousands. The default scale is 10k.
- Ownship is a small sub symbol pointing along its actual heading, plus a short line showing the ordered course while it turns. Track dots every 30 s cover the last 10 min.
- How a contact is drawn depends on its estimate:
  - Line: from ownship along the latest bearing to the map edge, while the range band is wider than 75% of the median range or there are fewer than 3 readings.
  - Segment: from the 10th to the 90th percentile range along the bearing, once the band is narrower than that.
  - Marker: a contact symbol at the median position with a course leader showing 3 min of travel, once the band is under 10% of the median or confidence is 85% or more.
  - The C1 label sits beside it. Lost contacts are dimmed, and the selected contact is brighter.
- Own torpedoes are drawn in green at their estimated position (the player knows their heading and speed), with a dashed path. When a seeker is on, its search cone shows as a wedge.
- Enemy torpedoes that have been heard show as an amber bearing line, which flashes when their seeker pings.
- `?debug=1` adds the true positions of both subs and all torpedoes in a different color, plus each tracker's particles as faint dots.

## Panels, layout, look and sound

At 1440×900 (scale proportionally), the map takes the left side at about 60% of the width. A column of panels sits on the right, and the message log and command line run across the bottom.

Panels:

- OWNSHIP: heading (ordered → actual), speed, depth, layer status, time compression and game clock.
- CONTACTS: one row per contact with its number, bearing, confidence and status.
- CONTACT DETAILS: as described in Sonar operator estimate.
- WEAPONS: the status of tubes 1 and 2 (LOADED, RELOADING 0:42 or EMPTY), each tube's preset heading and enable delay, and for the selected contact a SUGGESTED intercept heading and enable delay (Phase 3). Below that, torpedoes in the water, each with its W number, time until the seeker turns on, run remaining, and ACQUIRED once it locks on.
- COMMAND WINDOW: an overlay listing every available command with a short description. Opening it pauses the simulation. Enter or Esc (or a click) closes it and restores the earlier pause state. Nothing else is accepted while it is open.
- LOG: timestamped crew lines with the newest at the bottom, about 8 lines visible and scrollable.
- Command line: a ` >  ` prompt with a blinking block cursor.

On an iPad in landscape (1024×768 or larger), use the same layout with tighter type. Use `visualViewport` so the on-screen keyboard never covers the command line or the log. While it is open, shrink the map and keep at least 3 log lines. Below 1024 px wide, show "Best on a larger screen" with a Continue anyway button.

Look:

- Background #000, primary text #33FF66 and dim or secondary text #1A8033. Amber #FFB000 is only for warnings: torpedoes, danger to ownship and errors.
- Font stack: `ui-monospace, "SF Mono", Menlo, Consolas, monospace`. No web fonts.
- A subtle CRT feel with a slight text glow. Faint scanlines can be turned off in CONFIG and are off when `prefers-reduced-motion` is set.
- Crew lines use short naval phrasing ("Conn, sonar…", "Helm, aye…"), with no jokes and no real-world navies, ships or places.

Sound is synthesized with Web Audio (no audio files) and muted by default. The lower left of the map shows `SOUND: OFF` or `SOUND: ON`, and the title screen says that `MUTE` toggles it. `MUTE` toggles it, plays a short blip when turning sound on (so the player can confirm it works), and the choice is saved in localStorage (wrapped in try/catch).

- A soft blip for a new contact.
- A repeating ping while any torpedo seeker the player can hear is active.
- A two-tone alert for launch transients and torpedo warnings.
- A click when a tube finishes reloading.

## Torpedoes

| Property | Value |
| --- | --- |
| Tubes | 2, both loaded at start |
| Reload | Automatic, 60 s of game time, one tube at a time |
| Stock | Unlimited for the MVP (`CONFIG.torpedoStock = Infinity`, later 6) |
| Speed | 50 kt |
| Maximum run | 12,000 yd (about 7 min), then it shuts down: "Weapons: unit 1 end of run." |
| Enable delay | 10–420 s, set per tube in the preset |
| Seeker cone | ±25° ahead of the torpedo (50° total), out to 2,000 yd |
| Once locked on | Steers toward the target at up to 15°/s and holds lock while the target stays within ±45° and 2,500 yd |
| Hit | Within 30 yd of a sub, once the torpedo has run 200 yd |
| Depth | Ignored (2D) for the MVP |

Rules:

- Firing takes two steps: a preset (`T1 045 30`), then a fire command (`F1`). Presets stay until changed, so they can be set in advance. Firing an empty, reloading or unset tube gives a clear error.
- The torpedo leaves along ownship's current heading, turns to its preset heading at 15°/s and then runs straight.
- Before its seeker turns on, the torpedo runs quietly (see Sonar detection for what can hear it).
- When the seeker turns on, the torpedo starts pinging, and the opponent may hear it and get a rough bearing.
- If it loses lock, it carries straight on and can lock on again.
- There's no safety against circling back: a seeker can lock onto any sub, including the one that fired it.
- The first hit ends the round.

Intercept helper: once the selected contact's confidence reaches 55%, the Weapons panel shows a SUGGESTED torpedo heading to meet the median estimate at 50 kt. It also suggests an enable delay that turns the seeker on about 1,500 yd before the meeting point predicted for the near end (10th percentile) of the range band. `T1` or `T2` with no numbers loads the suggestion into that tube; firing still takes `F1` or `F2`. The suggested delay is clamped to 10–420 s. The suggestion is only as good as the estimate.

Balance check: the torpedo makes 50 kt and a sub 28 kt. A target that hears the seeker early and runs straight away can make the torpedo run out of fuel, which is the intended counterplay.

## Opponent AI

The AI uses the same submarine stats, sonar model (with the 3 dB hearing penalty), tracker and torpedo rules as the player. Its only inputs come through a sensor interface: sonar readings, weapon sounds, its own ownship state and its own tubes. It decides every 2 s of game time, and waits a random 5–15 s before reacting to new sounds.

States, in priority order (higher overrides lower):

1. EVADE, when it hears a launch transient or seeker pings: turn to put the threat bearing astern, speed up to 25 kt and cross the layer. Hold this for 3 min, or until no pings have been heard for 60 s. Then go back to TRACK if it still holds a contact, otherwise PATROL.
2. ATTACK, when confidence is 38% or more and estimated range is 9,000 yd or less (tuned for the win rate below): preset and fire one torpedo using the same intercept helper, then turn 90° away and slow to 8 kt. It doesn't fire again for 90 s or until the first torpedo ends its run.
3. TRACK, while it holds a contact (including one lost for up to 4 min): slow to 5–8 kt and run 2–4 min legs about 45° either side of the contact bearing to build its estimate. Close to about 4,000 yd once range is known.
4. PATROL: 6–10 kt with a new random leg every 3–6 min, biased back toward the AI's start position, sometimes changing depth across the layer.

The AI should feel fair, not perfect: it never fires on its first reading. For now it is deliberately a little underpowered: against a competent player it wins about 40% of decided rounds.

`?target=scripted` replaces the AI with a harmless scripted target for practice.

When the player hears a launch transient or a hostile torpedo, time compression drops to 1× and the log says so. In debug mode, log each state change ("AI: TRACK → ATTACK, conf 52%").

## Round flow

1. Title screen: game name, a one-paragraph briefing, the seed, and "Type START or press Enter." HELP works here too.
2. Setup: the subs start 6,000–12,000 yd apart at random positions and headings, at 5 kt and random depths of 200–600 ft. Neither side starts with a contact, but they may hear each other right away depending on range.
3. Play continues until a hit, or until the player types `RESIGN` and confirms with `Y`.
4. End screen: WIN ("C1 destroyed"), LOSS ("Ownship hit") or RESIGNED, with game time and torpedoes fired by each side. It also shows a truth map with both real tracks and every torpedo path, so the player can see what really happened. `NEW` starts a round with a fresh seed.

## Code organization and testing

Inside the single file, keep labeled sections in this order: CONFIG · RNG · math and units · sim core (fixed step) · vessel · sonar · tracker · torpedo · AI · command parser · UI rendering · audio · tests · boot.

- Sim modules are pure logic with no DOM access, so they can run headless.
- `?test=1` runs built-in checks and prints PASS or FAIL to the console and the screen:
  - Movement: `H322` from 000 turns left and reaches 322 in the expected time at 10 kt.
  - Detection ranges land within ±20% of the tuning table.
  - Tracker (bypasses detection and feeds a bearing every 5 s with σ 1°; target starts bearing 000 at 8,000 yd, course 090, 8 kt; ownship steers 090 at 10 kt, then turns to 000 after 5 min): taking the median of 9 fixed seeds, after 5 min on one steady leg the range band is still wider than 50% of the median, and within 4 min of the turn it narrows below 50%.
  - Torpedoes: a reload takes 60 s and only one tube reloads at a time. A torpedo fired with a short delay across ownship's own path can lock onto ownship.
  - AI: AI modules receive only a sensor object, and a source scan checks that they never read the true-state objects.
- Prefer clear code over clever code, and briefly comment the sonar and tracker math.
- If Playwright or headless Chrome is available, use it after each phase to screenshot the page at 1440×900 and 1024×768 and check for console errors.

## Build phases

Each phase ends with something playable (or viewable), then stops for review.

**Phase 0: UI mockup**

- Build `mockup.html`: static, with fake data and no game logic. Show a mid-game moment: C1 as a range segment at 62% confidence, one own torpedo running with its seeker cone, an amber enemy-torpedo bearing line, tube 2 reloading, and a log of 8 realistic crew lines.
- Screenshot it to `mockup-1440.png` and `mockup-1024.png`.
- Done when: both screenshots exist and every panel in this spec appears with plausible content.

**Phase 1: Movement and map**

- Sim loop, time compression, pause, ownship physics, and the commands H, P, S, K, D, CR, AS, X, Z, PAUSE, MUTE (no sound yet) and HELP. Ownship panel, map with rings and track dots, log with acknowledgments, and command history.
- Done when: course changes take the shorter way at the set rate, speed and depth change gradually, 8× visibly runs faster, and bad commands get clear errors.

**Phase 2: Sonar and estimates**

- Add a scripted target in place of the AI so this phase is playable: it moves in a straight line at a random course and 4–12 kt, and turns now and then (every 5–10 min).
- Sonar model, contacts, tracker, Contact Details, the map's line → segment → marker drawing, operator lines and `?debug=1`.
- Done when: detection matches the tuning table, holding course keeps the range band wide, a new leg narrows it, and the map drawing matches the confidence shown.

**Phase 3: Torpedoes**

- Title screen, tubes, presets, firing, reloads, seeker, lock-on, hits, self-acquisition, weapon sounds, the intercept helper, the end screen with the truth map, RESIGN and NEW. Still against the scripted target, which doesn't shoot or evade.
- Done when: a player can find and sink the scripted target, and the `?test=1` torpedo checks pass.

**Phase 4: AI opponent and sound**

- Replace the scripted target with the AI. Both sides hear each other's weapons. Add Web Audio.
- Done when: across 5 rounds in debug mode, the AI detects the player, builds an estimate, fires in most rounds and evades torpedoes it hears, and the fairness check passes.

## Out of scope for the MVP

Active sonar for the player, decoys and countermeasures, damage states, more than one opponent, difficulty levels, terrain or a sea floor, wire-guided torpedoes, torpedo depth, a blind zone astern (baffles), save and load, and phones.
