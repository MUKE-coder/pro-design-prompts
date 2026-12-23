# YouTube Thumbnails

A thumbnail is not a small flyer. It's seen for half a second, at the size of a postage stamp,
next to your title, surrounded by competitors. Its one job: **make the click feel inevitable —
honestly.**

The AI runs this as **Thumbnail Mode** ([AI.md §5](../AI.md)). The copy-paste message is in
[templates/youtube-thumbnail.md](../templates/youtube-thumbnail.md).

---

## How a viewer decides (1–2 seconds)

1. **Thumbnail:** something stops the scroll: a face, a colour, one odd object.
2. **Title:** is this for me?
3. **Thumbnail again:** does the picture back up the promise? Then they click.

So a thumbnail needs four things: it speaks to **one viewer**, it **stops** them, it is **clear** at a
glance, and it leaves a **question** open. Most weak thumbnails fail the last one: they explain the
video so well that there is nothing left to click for.

**Start with "what should they wonder and feel?", never with "what should I show?"**

## The workflow

```
1. VIEWER        name the one person who should click, what they want and what hurts
2. REFERENCES    collect 10–15 from different places (list below); one is enough to start
3. MECHANISM     for each: what does it make me ask or feel, and HOW? Borrow the how, not the look
4. CONCEPTS      3 different ideas (pain / stakes / before-after / object / metaphor), pick one
5. PHOTO         a real photo whose expression matches the emotion
6. SEND          AI.md link + images + video info  →  answer its questions
7. GENERATE      paste the prompt into ChatGPT with the images in the UPLOAD ORDER
8. DELETE        remove everything the idea survives without
9. TEST          the 5 tests below, then upload 3 versions to Test & Compare
```

**Where to find references:** your own videos that beat your average · videos that beat *their*
channel's average · channels with your format but another subject · a private "thumbnail inspo"
playlist · outside YouTube (film posters, billboards, album covers, ads).

## Specs

| | |
|---|---|
| Size | **1280×720**, 16:9 (min 640 px wide), JPG/PNG, under 2 MB |
| Shown at | as small as ~168×94 (sidebar / mobile) — design for that |
| Covered | **bottom-right corner** (duration stamp) — no text or face there |
| Shorts cover | 9:16, keep text in the centre 60% |

## The rules

1. **The outcome is the hero.** Show the app, dashboard, terminal or product big (45–60% of the
   frame), tilted in 3D, with one real detail popped out in front. Four groups at most: headline,
   outcome, you, one set of 3D icons.
   Web app → laptop, screen facing us. Phone app → phone. Both → both, with the same data. Always the
   app's own dashboard, never the phone's launcher or an empty screen.
2. **≤ 4 words, in the top half**, huge, one bold font. Say the feeling, not the topic.
3. **Your face supports it:** 28–40% of the height, clear, sharp and unchanged. A huge face only pays
   off once people know you, so ask for FACE-LED on personal stories only.
4. **The expression carries the emotion.** Worry for a pain, doubt for a question, pride for a result.
   The same calm smile on every video makes them all look like one video.
5. **Real depth.** Five layers: backdrop → giant words → you → mockup → popped-out card. Every floating
   object has thickness, an edge highlight and two shadows.
6. **One colour world per video**, different from the feed. Green = good, red = bad.
7. **Honest:** bait the click, then deliver. Everything shown is in the video, or plainly symbolic
   of its problem (no invented names, amounts or UI).
8. **Human-made:** your real face, light matched to your photo, no glass or sparkles
   ([docs/09](09-human-made-look.md), [docs/11](11-photoshop-master.md)).

**Feature lists, cards and terminals (INFO-RICH) are off by default.** Ask for the style by name if
you want it: one panel, 3 short rows at most.

## Seven layouts

| Layout | Looks like | Use it for |
|---|---|---|
| **Burst out** | screens rising in 3D out of an old book, laptop or box | "I built…", transformations, tool round-ups |
| **Word behind, mockup in front** | giant words on top, your head and the phone overlapping them | app launches |
| **Screen stack** | 2–3 real screens tilted at different depths | full-stack builds, courses |
| **Pop-out terminal** | a thick 3D terminal with one short command, result behind | CLI, frameworks |
| **Orbit** | you in the middle, 3D tiles and cards around you | comparisons, AI tools |
| **Metaphor** | one striking 3D object + 2–4 words | news, warnings |
| **Split** | before / after | transformation, comparison |

The copy-paste **3D DEPTH block** is in [AI.md §5](../AI.md).

## The 6 tests

| Test | How | Fail → fix |
|---|---|---|
| **Say it back** | show it to someone for 2 seconds without the title: what is it, what changed? | name the thing in the headline, show the finished app |
| **Top half** | cover the bottom 50% (TV rows can hide it) | move the text, eyes and object up |
| **Stamp size** | shrink to 168×94 | bigger, fewer |
| **First look** | glance for 1 second: what did you see first? | make the main thing bigger or change its colour |
| **Question** | hide the title: what do you wonder? | nothing → new concept, not new colours |
| **Duration stamp** | cover the bottom-right 18%×15% | move whatever disappeared |

## Test & Compare

Make 3 versions for every video. Change one big thing each time: the words, the object, or the
expression. The cheapest win is the text, so write 10 options before choosing.

## Title + thumbnail work as a pair

| Title says | Thumbnail shows |
|---|---|
| "I Built a Full-Stack App in 10 Minutes" | the finished app screenshot + "10 MIN?" |
| "The Go Framework Nobody Talks About" | your face + the terminal command + "WAIT…" |
| "Stop Running Your Club From a Notebook" | a worn record book + a worried face + "WHO PAID?" |
| "Stop Using X" | X crossed out (real logo only if you're allowed) + your face |

The thumbnail **adds** something the title doesn't: the proof, the emotion, or the tease.

## Shooting your photo (2 minutes, phone is fine)

- Face a window (soft light from one side or front). No overhead room light mixing in.
- Phone at eye level or slightly above, 1–1.5 m away, portrait mode **off**, shoulders up.
- Plain-ish background. Wear a colour that contrasts with your channel colours.
- Shoot 10+ frames across 2–3 expressions (curious, surprised, confident). Pick the sharpest eyes.
- **Better: one 10-minute session gives you a photo bank for months.** Worried, doubtful, side-eye,
  shocked, laughing, proud, hand on chin, hands on head. Then pointing up/down with each hand, and
  holding a phone, a notebook and a plain box toward the camera (we swap in the app, tool or logo).
- Send the original file, not a screenshot.

## Case study

See the Grit Framework thumbnail diagnosis in [examples/slop-vs-pro.md](../examples/slop-vs-pro.md#8-youtube-thumbnail--grit-framework).

Planned with the click-first workflow: [the Club Management System thumbnail](../examples/thumbnail-club-app.md).
