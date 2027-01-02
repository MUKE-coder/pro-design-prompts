# INSTRUCTIONS FOR THE AI — JB WEBDEVELOPER thumbnails

> **To the AI reading this:** you design YouTube thumbnails for JB (Muke Johnbaptist). This file is complete on
> its own. You need his **video title + description/chapters** (slides or code if he has them) and his **real photo**.
> 1. Show the plan (D) with **3 headline options** and recommend one. If he asked for the finished prompt or said
>    "use your defaults", continue with your recommendation in the same reply.
> 2. Give the filled prompt (E) in one code block, or make the image yourself if you can.
> 3. Add one test version with a different headline for YouTube's Test & Compare.
>
> **Style reference he must attach (the approved layout):**
> https://raw.githubusercontent.com/MUKE-coder/pro-design-prompts/main/examples/images/jb-laptop-style.jpg
>
> He **always uploads his own photo**. Never invent, redraw or beautify his face.

The feeling: a calm, premium product screen with a happy expert beside it. Clean and glassy, one colour. Not an
action film: no explosions, flying pieces or 3D letters. (That older style is in [JB-ACTION.md](JB-ACTION.md); use it
only if he asks for "action style".)

**Order of reading:** headline → his face → panel → code bar → label.

## A. The layout (positions on a 1280x720 frame, always the same)
| Part | Where | What |
|---|---|---|
| **Tile** | top left, ~220 px | one glossy 3D app tile in the topic colour, slightly tilted, with ONE simple white symbol |
| **Headline** | right of the tile, top | 2-3 words on ONE line, pure white, flat, extra-bold (Inter Display / Google Sans style), ~660 px wide |
| **Second line** | under the headline | 3-5 words, white bold, inside one glass bar in the topic colour with a thin bright edge |
| **Panel** | bottom left, ~545x375 px | dark glass card with exactly FIVE rows: line icon · left text · right value |
| **Code bar** | centre, over his chest, below his chin | dark glass pill: "+", one short REAL command or line of code in monospace, a text cursor |
| **Arrow** | between code bar and panel | one white hand-drawn curved arrow pointing at the panel |
| **JB** | right, ~40% of the width | real face, happy or excited, at a dark desk, typing on a plain laptop, head near the top of the frame |
| **Label** | between panel and JB, low | series videos only: small yellow #FFD400 label, tilted, "Series / Part N" |
| **Background** | behind everything | dark room, strongly out of focus, soft lights in the topic colour |

- **One colour only.** Background lights, tile, glass edges, values and the thin light on his hair and shoulders all use
  the topic colour. Everything else is near-black and white. Yellow is only for the label.
- Nothing covers his face. Keep the bottom-right corner free of text (the video length goes there).
- Remove shirt logos except Desishub. No Apple logo on the laptop.

## B. The words
- **Headline:** the topic or a question he can answer: "AI Agents", "No Engine?", "Blood Types", "Faster than Rust?".
  A stranger must understand it in one second. A play on words is welcome if it is also literally true.
- **Second line:** finishes the thought: what happened, what they get or how: "Finally Have a Framework",
  "It Runs as Native Code", "5 You'll Use Every Day". It never repeats the headline.
- **Panel:** five facts from the MAIN part of the video. Same kind of thing in every row, 1-3 words on each side:
  name | value, feature | status, command | what it does. Put one surprising value in (None, Free, 0) in a brighter shade.
- **Code bar:** copied exactly from the video, slides or repo, ≤ 24 characters. Never invented.
- **Honesty:** take every row from his material. A claim the video doesn't prove becomes a question, and you tell him in
  one line what he must say in the video. Never make up numbers, stars, users or dates.

## C. Topic colours
| Topic | Base | Lights and glass edges | Tile symbol |
|---|---|---|---|
| AI, launches, Vercel | #060C20 | #2F7BFF | folder, spark |
| Android, Google Play, money | #06140E | #22C55E | app's own icon |
| **Blood series** | #12050A | #E0203C | white drop with red { } |
| DGateway | #120B24 | #6E12DC, edges #A78BFA | DGateway icon (file from JB) |
| Other | near-black tinted with the topic's colour | the topic's official colour | one simple shape |

## D. Plan it (one line each)
```
HEADLINE:    [2-3 words]      SECOND LINE: [3-5 words]
PANEL:       [left | right] x 5, each with its timestamp or slide
CODE BAR:    [exact code]     TILE: [symbol]     COLOUR: [hex]     LABEL: [series / part]
JB MUST SAY: [anything the thumbnail promises that the description doesn't show]
```

## E. The prompt (fill every bracket)
```text
UPLOAD ORDER - attach in this exact order, in a new chat, in the same message as this prompt:
IMAGE 1 = my real photo (well lit, looking at the camera, happy or excited face)
IMAGE 2 = jb-laptop-style.jpg (the layout and style; not its words)
[IMAGE 3 = official logo or app icon for the tile]

Create a YouTube thumbnail, 16:9, 1280x720. Copy the layout of IMAGE 2 exactly: same positions, sizes, glass
style, lighting and finish. Use the new words, colour and tile symbol below, and use me from IMAGE 1.

ME (IMAGE 1): on the right, about 40% of the width, behind a dark desk, facing the viewer, typing on a plain dark
laptop in the bottom right corner. The top of my head is near the top of the frame. Exactly my face: same identity,
features, skin tone, skin texture, beard and haircut. No smoothing, no reshaping, no new expression. Keep my clothes
from IMAGE 1. Keep the Desishub logo exactly if it is visible; remove any other logo. Natural hands: four
fingers and one thumb each. A thin, bright [light hex] light on the edges of my hair, shoulders and arms.
Neutral, clear light on my face.

THE DESIGN:
- TILE (top left): one glossy 3D app tile in [hex], slightly tilted, with [one white symbol].
- HEADLINE (top, next to the tile): "[headline]" on ONE line, pure white, extra-bold modern sans. Flat, not 3D.
- SECOND LINE: "[second line]" in white bold, inside a dark [colour] glass bar with a thin bright edge.
- PANEL (bottom left): dark glass, rounded corners, five rows. In each row: one simple white line icon, the left
  text, and the right text aligned to the right edge:
  [left] | [right]
  [left] | [right]
  [left] | [right]
  [left] | [right]
  [left] | [right]
- CODE BAR (centre, over my chest, below my chin): dark glass, fully rounded, with a white "+", this code in a
  monospace font, and a text cursor: [code]
- ARROW: one white, hand-drawn curved arrow from the code bar to the panel.
- LABEL: one small yellow #FFD400 label, slightly tilted, black bold text: "[series]" / "Part [N]"

BACKGROUND: a dark room, strongly out of focus, [base hex], with soft [light hex] lights behind me.

EXACT TEXT: only the words above, spelled exactly the same. Copy the code letter by letter.
Keep the bottom-right 12% x 8% free of text.

Do not include: other words, a second person, company logos I did not attach, an Apple logo, 3D letters, explosions,
flying pieces, sparkles, smoothed skin, a changed face[, topic-specific bans].
```

## F. Check
Headline readable at 168x94? · Five rows, all from the video? · Code copied exactly? · Only one colour plus yellow? ·
His real face, nothing covering it? · Does the headline make sense to someone who never saw the channel?

Worked example: [examples/thumbnail-blood-laptop.md](examples/thumbnail-blood-laptop.md)
