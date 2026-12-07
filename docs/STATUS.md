# where sumud is at

last proper update: 1 october 2026. the repo is the source of truth, nothing needed to carry on lives anywhere else.

## right now

**paused, with day 1 and day 3 playable in a first pass.** the lock is signed (`docs/production/lock.md`), production has started, and the plan is full game by december 2026 (`pipeline.md` has the dates and where they clash with the quality bar).

what got locked on 1 october: the quality bar, the references, the order (day 1, then day 3, then everything else), the family tree, the day 1 script, generated silhouette frames for characters, the AI limits (F-09), and every P1/P2 row. what changed that day:

- **no artist.** art is generated or built in code, and i judge everything in-engine.
- **layla's scarf is dusty blue.** her frames have been regenerated with it.
- **eyes stay open**, "take inspiration from limbo". both options go on the next style frame.
- **sound is elevenlabs** for world sound only. the quran is never generated; every scripture moment has an audio slot that gets a real recording.
- a friend sings only the songs (named later), a young girl sings layla's lines with consent, i do the scholar review for now. readers are deferred but required before any public build.

### day 1

all eight beats exist and play end to end: `d1_home_fajr`, `d1_street_morning`, `d1_beach`, `d1_kite_run`, `d1_home_asr`, `d1_roof_maghrib`, `d1_roof_isha`, then the notebook page. every beat has a bot, and the flow test plays the whole day (223 checks). shared pieces: `Say.choose`, `Beat.hold_action`, `Beat.adhan`, all 131 day 1 lines in `lines.csv` (english only, arabic goes in the `ar` column).

known stuff to fix in the polish pass:

- hajja amina's hail fires first in the morning street (her house sits by the home door so her roof can end the kite run)
- the sheet draws as the generic box
- you never see the scarf being put on
- sami's maghrib kite is launched by code
- the chapter card opens the day instead of stitching in after scene 0
- no whistle, crowd or adhan recordings yet (placeholders stand in)
- layla's run frames have a string stub above the head in places, and one jump frame is off

### day 3

script is in `docs/story/day3-script.md` (first draft, nine scenes, 89 `d3.*` lines, english only; teta's proverbs are `[proverb]` placeholders for the readers). eight beats: `d3_roofs_fajr`, `d3_dress`, `d3_strike`, `d3_minaret`, `d3_bakery`, `d3_dark_street`, `d3_roof_night`, then the notebook. new shared scenes: `neighbour_roof.tscn`, `abu_khalil_roof.tscn`. `tests/bot_flow.gd --day=3` plays the day (275 checks). the two day 3 scripture rows came straight from the verified table in `docs/gdd.md`.

to carry into the polish pass:

- the strike's cover area is just the stairwell column (x 1080-1380, y 560-910), so the retry clock is beatable on foot
- layla's input is off from cover until baba's beam line
- the bakery beam has collision off so tasks can be done in any order; baba can't crawl there because of a collision layer, not `player.gd`
- layla hands the candle back to herself at the end of the bakery (one hand slot), sami might want a line there
- the notebook's door list shows ids until `d3.s7.door.<id>` names exist
- mama sits on the bone rig in the dress scene (her frames have no sit)
- abu khalil is basically invisible at night, maybe a faint light on his roof
- `night_street_beat.gd`'s `_radial`, `_apply_window`, `_interact_windows`, `_try_deliver` should be public helpers now that two beats extend it
- no recordings yet for the adhan, whistle, crowd or the count

### sound

`tools/eleven.py` generated 22 world sounds (strike, birds, sea and wind loops, candle, footsteps, cloth, paper, stitches, door, grab, drop, kite) from the prompts in `game/assets/audio/generated.json`. takes are cached in `.cache/eleven` (git-ignored). the API key is read from `ELEVENLABS_API_KEY` in the environment, never from a file. **free-tier output is non-commercial**, so these are drafts: before any sale the account goes paid and the files get regenerated. still synthesised by `tools/audio.py`: drone, rumble, ringing, and the placeholder for the friend's part.

### art

the whole day 1 cast and the beach hero props are generated images. route: generate in canva, pull the page previews (600px on the long side), key them with `tools/roto.py key` (or `key --key d9d9d9` for coloured props), `strip`, then `game/tools/build_frames.gd` makes the `SpriteFrames`. every prompt is in `docs/art/prompts.md`. full-size exports (1776px) need a proper download route, and everything is swappable by path once that exists.

still built in code: the world (skies, sea, skyline, facades, home interior, ground), the kite string and tail, the tatreez. still on the bone rig: any NPC without a frames folder (the twins, hajja amina and the rest of day 1's extras).

## next, in order

1. polish day 1 and day 3 toward the bar in `pipeline.md`, stranger test first.
2. days 7, 10, 8, 5, 2, 4, 6, 9, each from a script written like day 1's and day 3's.
3. open questions: F-05 (eyes), the friend's name, a full-size canva export route, a paid elevenlabs plan then rerun `tools/eleven.py`.
4. the palestinian writer's arabic into the `ar` column, and the readers' proverbs.
5. steam fee and store page by mid november (K-04).

before any scripture card ships: sahih al-bukhari 1284 and sunan ibn majah 1896 only have their first verification. check https://sunnah.com/bukhari:1284 and https://sunnah.com/ibnmajah:1896 in a browser and match the text, numbers and grade.

## reading order

1. `docs/production/lock.md`: every decision, its status and owner.
2. `docs/production/pipeline.md`: stages, the quality tests, roles, backlog, risks.
3. `docs/playtests/2026-09-29-founder.md`: the first playtest, and the lessons from it.
4. `docs/story/beat-sheet.md`, `characters.md`, `world.md`, `day1-script.md`: the story as it gets built.
5. `docs/art/direction.md`, `docs/art/artist-brief.md`, `docs/audio/direction.md`, `docs/design/feel-and-readability.md`: how it looks, sounds and plays.
6. `docs/tech/codebase.md`: running, testing, rendering, changing the code.
7. `docs/gdd.md` (the design doc), `docs/decisions.md` (every decision by date), `docs/research/` (13 to 18 are the fact check, nothing may contradict them), `docs/rights.md` (every asset's source and licence), `docs/outreach.md`.

## rules that don't bend

- **halal.** no instruments ever, nothing imitating one. the duff only at the wedding, on the women's side. the quran only as a full stop: play paused, every bus silent, skip at ayah boundaries, audio only from a licensed human reciter or else text. women's dancing never shown, no romance on screen.
- **AI generation** is allowed for art, textures, props, animation frames, sound effects and ambience, within lock F-09: never quran, never music or anything that sounds like an instrument, never prompted on or traced from footage or likenesses of real gazans. every asset gets reviewed, gets a row in `docs/rights.md` naming the model, and goes in the steam AI disclosure. character voices wait for the scholar.
- **no combat.** the perpetrator is "they": present, faceless, never a character or a target. never write the colloquial arabic word for "the jews".
- **sami's death** (day 7) is aftermath only. never preventable, never a fail state, never caused by a player choice. children's deaths may be shown as aftermath.
- **facts** get checked against `docs/research/13` to `18` before they go in. no invented real people on signs or in lines.
- **made with, not for.** the palestinian readers' notes are binding. no public build before they've read it.
- every session ends with `bash tools/check.sh` green and a commit on `main`.
- before handing a build to anyone: render through `main.tscn` at 1920x1010 and look at it, make sure the bots walk every route, and test a fresh clone with `tools/play.bat`.

## first playable (29 september), for reference

the day 1 sampler: beach, street, home, night street, notebook page, all through `main.tscn`. the world was already at the bar (`docs/research/23-art-critique-1.md`); the people, the synthesised sound and the scene structure were what the lock replaced. my verdict after playing it on windows: "if my dream is v2.0, this is v0.2". characters wooden, walk and jump weird, story dead, gameplay dry, cuts sudden, sounds weird. that's why everything got locked before real production started.

small things still open from then (all in `lock.md`): sami as cousin (C-05), teta's biography (C-06), the arabic fonts (amiri and noto naskh arabic, OFL, in `game/assets/fonts/`), decisions 5, 13 and 14, the signs "مخبز أبو أحمد" and "كشك الشاطئ" (D-04).
