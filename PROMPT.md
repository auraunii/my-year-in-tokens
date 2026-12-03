# The prompt

Copy everything in the box below and send it to your agent as the first message.
If it's no longer 2026, change the year.

复制下面框里的全部内容，作为第一条消息发给你的 Agent。不是 2026 年的话，把年份改掉。

```text
Make me a 30-second pixel-art video called "MY 2026 IN TOKENS": a year-end recap of every AI model I used this year, from any company or country, built only from usage logs already on this computer.

PRIVACY FIRST
- Read local files only. Never upload my logs or send them anywhere.
- Keep aggregates only: counts, dates, clock times, model names. No project names, file paths, branch names, session titles or message text in the video or in any file you write.
- When you scan my messages, match them against fixed word lists and keep only the counts.
- Never open credential or auth files.

1. FIND THE DATA
Look for every AI tool on this machine that keeps local history. For example:
- Claude Code: ~/.claude/projects/**/*.jsonl. Assistant records carry usage and model. A user record starting "[Request interrupted by user" is an Esc. Agent/Task tool calls are subagents, SendMessage calls are agent-to-agent messages, Bash/PowerShell calls are commands, and thinkingDurationMs is how long one thought took.
- Codex CLI: ~/.codex/sessions and archived_sessions (.jsonl.zst; Node 22+ can read them with zlib.zstdDecompressSync). Use token_count events, with the model from turn_context. turn_aborted with reason "interrupted" is an interrupt. Count spawn_agent, send_message and shell exec calls.
- Gemini CLI, Antigravity, Cursor, Windsurf, Cline, Kimi, Qwen Code, DeepSeek or GLM tools, usage trackers: whatever exists.
Merge rule: for each day and model, if two sources record the same usage, take the larger number, never the sum. Treat suffix variants (-high, -low, -thinking) as one model.
Before you build anything, show me a table of sources, models, date ranges and token totals.

2. THE NUMBERS (skip any line the data can't support)
- Total tokens, number of models, active days, longest daily streak.
- Reading time: tokens × 0.75 words ÷ 238 words per minute, nonstop. "A HUMAN WOULD NEED [N] YEARS TO READ THAT."
- Busiest day: weekday, date, tokens, and how many times taller it is than a typical active day.
- Most agents working at once: treat each session and each subagent as busy while its records are at most 5 minutes apart, then take the peak overlap.
- Busiest weekday by tokens.
- Latest prompt between midnight and 5 AM, and how many prompts I sent in those hours.
- Interrupts (Esc presses and aborted turns).
- Prompts containing "continue", "go on" or "keep going" (plus the same words in my language).
- Subagents spawned, and messages agents sent each other.
- The longest single thought, in minutes.
- Shell commands run for me.
- Cost at public API list prices, always labelled "(JUST FOR FUN)".
- Thank-yous (thanks, thank you, ty, plus my language).
If a level below has no data, swap in another true number: lines of code written, screenshots I sent, the longest task, questions the AI asked me.

3. THE STORY: TRAVELLING TOGETHER, NOT A RACE
I'm a small white pixel character. Each model is a companion that joins my party on the day I first used it: an original pixel mascot in its maker's colour, no logos. No ranking. The UI accent is gold, which belongs to no maker. The ground is neutral grey. Brand colours appear only on the companions and their names.

4. THE NUMBERS ARE THE HEROES
Every stat is the centre of gravity of its level: a big gold number near the middle of the frame, at least 6× the pixel size. Never park numbers in a corner, a HUD or a terminal log.
- It counts up and lands on a beat: a 3-frame white flash, a small lift, and sparks spraying off its top edge (never blinking in the gaps between digits). Anything that repeats faster than 3 times a second (a counter ticking up on every join) gets a small bump, not a white flash.
- Right-align it to its final width, so the digits never shuffle sideways while it counts.
- Its label types in under it as soon as it starts counting, so viewers know what is counting. A dimmer second line can follow.
- Numbers are screen-fixed. When the level ends they slide up out of the frame, or ride off with the world when the camera moves. Anything held on screen while the camera moves is drawn on the screen layer (world pixels snapped against a scrolling camera wobble).
- Build each level around its number: move the camera or the props, never the number into a corner.
- A number that is alone on screen stands in the middle. When a second number comes, the first slides aside just before it arrives. Give the two outer edges the same margin to the frame.
- Each payoff holds about a second after it lands before it leaves. It can stay on screen while the camera travels on, and zips away just before the next level's number starts. Nothing from the next level may pass behind it.

5. BEAT SHEET: 144 bpm, 18 bars of 4 beats = 30.0 s, every action on a beat
- 0–2 s, hook. Frame 0 is already moving: "> HOW WAS MY 2026?" over the token counter, its last digits still rolling. It locks on beat 1 with a camera bump and a "!" over me. The reading-time line types in. I bounce on the beat.
- 2–7 s, speedrun. I jump down onto a road of daily columns (height = square root of tokens) and hop every half beat to the next day a new model appeared. It pops out of the ground and joins the line. A big party count "n/N" sits at the top centre, with the newest companion's name under it in its maker's colour. As I land on day one, a dim "DAY ONE: [DATE]" types in under the name and stays about a second and a half (a flag in the world leaves the frame too soon to read). Month labels run under the road. I land on today and the count rolls on into "[N] DAYS WITH AI", with "[M] IN A ROW" under it. The month labels fade, and a bracket under the streak's days takes their row.
- 7–30 s, the party keeps running right through levels. Each level is one joke plus one or two big numbers:
  - Tower: the busiest day's column shoots up as a skyscraper drawn to scale and knocks the days card off the screen. Beside it a big "[N]×" counts up as it grows, over "A NORMAL DAY" and the date. Windows light up one per 16th note, a companion typing in each, while a second big number counts them to the agents-at-once peak. A Monday-to-Sunday calendar marks the busiest weekday in gold ("WEEKENDS? NEVER HEARD OF THEM." if it's Saturday or Sunday), then a rimshot.
  - Night: the sky darkens, stars and a moon come out. A big clock time rolls up to the latest prompt ("STILL PROMPTING", then "[N] PROMPTS AFTER MIDNIGHT") while a street clock rings. Companions fall asleep one by one. I hold a coffee mug, eyelids twitching. A shooting star, then dawn.
  - ESC: a giant red ESC key. I slam it on three beats while a big red counter over it climbs to the interrupt total. Every slam stops the music dead and freezes everyone mid-sentence. A green CONTINUE key pops up with its own green count; I hop on it and the music and the party restart.
  - HQ: companions split like cells into mini helpers at desks, and envelopes fly between them. Two big numbers over the roof. "SUBAGENTS HIRED" counts in the middle, then slides left as "MESSAGES BETWEEN THEM" comes in on the right.
  - Think: a companion with a spinner and a thought bubble. The progress bar sticks at 99% while a clock races, and a big "[N] MIN FOR ONE THOUGHT" in the middle above the bubble races with it. I grow cobwebs and a spider drops down. Ding at 100%: the minutes land and hold through the walk to the vault.
  - Vault: "IF YOU'D PAID API PRICES:", then the dollar amount slams down big in the middle, coins pour from under it and bury everyone. "(JUST FOR FUN)" types in under it as the last coins land, and I pop out on top. All three lines stay on the screen together while the camera heads home, then zip away together before the next number starts; never leave the aside behind on its own.
  - Home: "[N] COMMANDS RUN FOR YOU" counts in the middle, then slides left as "[N] THANK-YOUS" comes in on the right. The second number lands just as the music cuts. Everyone turns and stares: a few "…" bubbles, well apart, none over my head. One cricket chirps for two beats. I shout "THANK YOU!" in a bubble well below the numbers, so it never reads as one line with them, and hearts burst from every companion. The shout stays up for at least a second. Everyone lines up for a group photo, then the flash: two solid white frames and a fast fade. A dialog box types "THANK YOU TOO." The title "MY 2026 IN TOKENS" lands on the last chord with a short tail.

6. CRAFT
- 1920×1080, 60 fps, every frame drawn in code (Remotion or canvas). Draw the pixel art at 480×270 and upscale ×4 nearest-neighbour. Make your own 5×7 pixel font with a dotted zero. Text at least 2× so it reads on a phone. All text in English.
- The camera follows the party smoothly, at most 60 px per frame, with no hard cuts. It settles in each level and travels between levels; small shakes only on impacts.
- Something always moves: twinkling stars, typing, dust, coins, bobbing companions.
- Keep the bottom-left corner clear (X puts its badge there).
- Music: an original chiptune synthesised in code (pulse waves, triangle bass, noise drums) at 144 bpm. Each newcomer plays the next note of a rising scale in its maker's timbre. Put the sound effects on the same beats: digit ticks while numbers count, window pings, rimshot, alarm, snores, ESC slams with a tape-stop, power-up, bloops, swooshes, clock ticks that turn into a stuck loop, a coin cascade, crickets, hearts, shutter. Master with a 25 Hz high-pass (pulse waves carry DC), a 5 ms fade-in and an oversampled true-peak limiter, at −16 LUFS.

7. CHECK BEFORE YOU HAND IT OVER
- Write a script that checks every frame:
  - no number or label over a character;
  - no two pieces of text overlapping or closer than 4 px, counting speech bubbles and signs;
  - nothing sitting in the bottom-left corner, props included (labels under the road, brackets); things sliding through on a camera move are fine;
  - every label and second line, once fully typed, holding still for at least 1 second (time spent sliding, flying off or moving with the camera doesn't count).
- Make contact sheets every 0.5 s at phone width and read every line.
- Never more than 3 flashes a second, and log the camera speed.
- Nothing appears or vanishes in a single frame: bubbles fold up, props come and go with a puff big enough to see on a phone, or fly out of the picture.
- Search every output file for private strings.
Deliver the MP4 and a short table of every number with its source.
```
