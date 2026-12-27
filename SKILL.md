# 3D Video Skill — Production Playbook

An original, free, production-grade workflow for planning and prompting short 3D
product videos (15–60 seconds) that look like one consistent film, not six
unrelated clips. Written for human creators and for AI assistants helping them.

Golden rule: **one product, one design, one setting, one light — in every shot.**
Consistency is what makes a 3D product video look professional and trustworthy.

Original work only: use generic, unbranded subjects. Never copy branded
products, logos, packaging, characters, music, or another creator's shots.

---

## 1. When to use this skill

- A creator wants a 15s / 30s / 45s / 60s 3D product video for YouTube Shorts,
  Reels, TikTok, or a 16:9 YouTube video.
- The product exists (or is described) but the shot list, camera moves,
  lighting, prompts, voiceover, or subtitles do not.
- The product must look **identical** in every shot — same shape, colours,
  materials, proportions, and details.
- A previous attempt came out inconsistent, morphing, cluttered, or "AI-looking"
  and needs a disciplined rebuild.

Do **not** use it to invent product facts. If a feature, size, price, rating,
or result is not given, it does not go in the video (see §11, Honest claims).

## 2. Inputs to collect first

Collect these before writing a single prompt. If one is missing, choose a
simple original default, state it, and keep moving — do not stall.

| Input | Example | Why it matters |
|---|---|---|
| Product (one line) | matte sage-green cylindrical mini projector on a U-shaped rotating stand | Becomes the locked subject line |
| Features (up to 3, real only) | rotates 180°, auto keystone, built-in speaker | Each feature gets its own close-up |
| Setting | calm modern living room, wooden side table | One setting for the whole film |
| Style | clean studio / cozy lifestyle / playful toy-like / premium dark | Fixes render keywords |
| Lighting | soft window light from the left | One light direction, never changes |
| Duration | 15 / 30 / 45 / 60 seconds | Decides shot count and pacing |
| Aspect ratio | 9:16 (Shorts) / 16:9 (YouTube) / 1:1 | Decides framing and export size |
| Audience | viewers in the USA, UK & Canada | Calm documentary tone, clear English |
| Call to action | "Subscribe for more useful finds" | Fixed ending, every video |

## 3. The subject sheet (write once, lock it, reuse verbatim)

The subject sheet is the single most important page in the project. Every
prompt in the film is built from it, word for word.

### 3.1 Template

```text
SUBJECT SHEET
Name (generic, unbranded):        mini projector
One-line locked description:      matte sage-green cylindrical mini projector
                                  on a U-shaped rotating stand, perforated
                                  round base, small orange strap tab
Shape & proportions:              short cylinder, wider than tall, rounded edges
Main colours (exact):             sage green body, warm grey stand, orange tab
Materials & finish:               matte soft-touch plastic, brushed metal ring,
                                  clear glass lens
Signature details (never change): perforated round base, orange strap tab,
                                  single round lens, one small power button
Logo / text rules:                NO logo, NO brand name, NO text on product
Scale reference:                  fits in one hand; beside a coffee mug
Consistency lock:                 the one-line description above is pasted,
                                  unchanged, into every shot prompt
```

### 3.2 Rules that keep the product identical

1. **Copy-paste, never retype.** Retyping "sage-green" as "green" in shot 4 is
   how products change colour mid-video.
2. **Fix the palette with exact colour words** (sage green, warm grey, orange) —
   and use the same words everywhere. Add hex codes in your notes if your tool
   accepts them, but keep the words too.
3. **Fix materials and finish** — matte vs glossy, metal vs plastic, fabric vs
   leather. Materials are identity; a glossy version of a matte product is a
   different product.
4. **Name 2–4 signature details** and repeat them. Details anchor the model:
   a perforated base, a strap tab, a single button.
5. **Logo/text rule:** no logos, no brand names, no readable text on the
   product unless the creator owns the brand. AI text on products garbles and
   looks fake; clean surfaces look premium.
6. **Proportions in words:** "short cylinder, wider than tall" beats hoping the
   model guesses. Add a scale reference (in a hand, beside a mug, on a desk).
7. **One setting, one surface, one background colour** for the whole film
   unless the story deliberately moves (then change once, cleanly, on a cut).
8. **Hands:** if hands appear, it is the same person every time — same skin
   tone, same sleeves, same nails, no jewellery appearing and disappearing.
9. **Render-style words are part of the lock.** "Clean 3D render, photorealistic
   materials, soft shadows" goes in every prompt, unchanged.

## 4. Shot system by duration

Every film follows the same spine: **Hook → Reveal → Orbit → Feature close-ups
→ Scale/Hand → Lifestyle → Hero end → CTA.** Longer durations add features and
breathing room; they do not add new locations or new products.

Pacing rules: hook inside the first 2 seconds; one idea per shot; one camera
move per shot; a brief pause (under 1 second) in the voice at each shot change;
fast 2–3 second shots feel eye-catching, but never so fast the product blurs.

### 4.1 15 seconds — 5 shots (pure Shorts hook film)

| # | Time | Shot | Purpose |
|---|---|---|---|
| 1 | 0–3s | Hook | Product doing its most impressive thing, close, already moving |
| 2 | 3–6s | Reveal + orbit | Full product, slow 90° orbit, clean background |
| 3 | 6–9s | Feature close-up | Hero feature working, macro detail |
| 4 | 9–12s | Scale / in hand | Hand picks it up or uses it; true size reads instantly |
| 5 | 12–15s | Hero end + CTA | Centred hero shot, gentle rotation, end-card text space |

### 4.2 30 seconds — 7 shots (the standard product film)

| # | Time | Shot | Purpose |
|---|---|---|---|
| 1 | 0–3s | Hook | Most impressive action first, no logo intro, no slow fade |
| 2 | 3–7s | Reveal | Slow push-in, full product in its setting |
| 3 | 7–11s | Orbit | 90–180° orbit showing design from every side |
| 4 | 11–15s | Feature close-up 1 | Hero feature, macro, working |
| 5 | 15–19s | Feature close-up 2 | Second feature or material/detail pass |
| 6 | 19–24s | Lifestyle / in use | Real room, real use, calm documentary feel |
| 7 | 24–30s | Hero end + CTA | Hero rotation, subscribe line, end card |

### 4.3 45 seconds — 9 shots (feature-rich film)

| # | Time | Shot | Purpose |
|---|---|---|---|
| 1 | 0–3s | Hook | Impressive action, close and moving |
| 2 | 3–7s | Reveal | Push-in reveal in setting |
| 3 | 7–12s | Orbit | Full design orbit |
| 4 | 12–17s | Feature 1 | Hero feature close-up |
| 5 | 17–22s | Feature 2 | Second feature close-up |
| 6 | 22–27s | Feature 3 / detail | Third feature or materials macro pass |
| 7 | 27–32s | Scale / hand | In-hand scale and controls |
| 8 | 32–38s | Lifestyle | In use in the real setting |
| 9 | 38–45s | Hero end + CTA | Hero shot, summary line, subscribe |

### 4.4 60 seconds — 11 shots (mini documentary)

| # | Time | Shot | Purpose |
|---|---|---|---|
| 1 | 0–4s | Hook | Problem or impressive action, immediately |
| 2 | 4–9s | Reveal | Slow reveal in setting |
| 3 | 9–15s | Orbit | Design orbit, both sides |
| 4 | 15–20s | Feature 1 | Hero feature |
| 5 | 20–25s | Feature 2 | Second feature |
| 6 | 25–30s | Feature 3 | Third feature |
| 7 | 30–35s | Detail pass | Materials, texture, build quality macro |
| 8 | 35–41s | Scale / hand | Hands, controls, true size |
| 9 | 41–47s | Lifestyle 1 | Morning/day use in setting |
| 10 | 47–53s | Lifestyle 2 | Evening/second use moment, same room |
| 11 | 53–60s | Hero end + CTA | Hero rotation, recap line, subscribe |

If only one or two real features are given, fill feature slots with a detail
pass and a second lifestyle moment — never invent a feature to fill time.

## 5. Camera moves

One move per shot. Two moves in one shot looks amateur and breaks AI video
tools. State the move, its speed, and the lens feel in every prompt.

| Move | How to prompt it | Best for | Avoid |
|---|---|---|---|
| Orbit | "slow 120-degree orbit around the product, camera at product height" | Reveal, design, hero end | Full 360° in under 4s (nauseating) |
| Push-in / dolly-in | "slow push-in from medium shot to close-up" | Reveal, feature build-up | Fast zooms (reads as cheap) |
| Pull-back | "slow pull-back revealing the full scene" | Lifestyle, ending | Revealing clutter |
| Macro slide | "extreme close-up, slow sideways slide across the surface" | Materials, texture, buttons | Showing the whole product |
| Top-down | "top-down overhead shot, product centred" | Layout, controls, flat-lay, unboxing | Tall products (they flatten) |
| Tracking | "camera tracks alongside the product in use" | In-use, movement | Shaky handheld unless intended |
| Whip pan | "fast whip pan transition to the next angle" | Energetic cuts between features | Calm premium films (use sparingly) |
| Static + subject motion | "locked-off camera, product rotates on its stand" | Hero end, turntable | Long static shots with no motion |
| Crane / rise | "camera slowly rises from table level to slightly above" | Reveal, lifestyle | Fast rises |

Lens feel: wide (24mm feel) for environment, 50mm feel for the product hero,
macro for detail. Shallow depth of field for lifestyle; deeper focus for
studio product shots so every detail stays readable.

Framing: product centred or on a third; headroom at top for the hook text;
keep the lower-middle clear for subtitles; in 9:16 keep the product in the
middle band, clear of platform buttons on the right and caption area below.

## 6. Lighting setups

Pick **one** setup for the whole film. Changing light direction between shots
is the fastest way to make a product look like three different products.

| Setup | Prompt words | Mood | Best for |
|---|---|---|---|
| Soft window light | "soft natural window light from the left, gentle shadows" | Calm, real, documentary | Lifestyle, home products |
| Studio softbox | "large softbox studio lighting, soft reflections, clean gradient background" | Clean, commercial | Hero shots, reveal, orbit |
| Premium dark | "dark navy background, single warm rim light, soft gold accent glow" | Premium, dramatic | Tech, evening products |
| Bright daylight | "bright even daylight, white and light-wood setting, airy" | Fresh, honest | Kitchen, cleaning, morning use |
| Warm evening | "warm lamp light, cozy evening room, soft bokeh background" | Cozy, emotional | Lighting, comfort, bedroom |
| Golden hour | "golden-hour sunlight through a window, long soft shadows" | Cinematic | Lifestyle hero moments |

Rules: shadows soft and falling the same way in every shot; reflections
controlled (a glossy product should show a soft window shape, not a warped
room); no flicker; no floating objects; contact shadow under the product
always — a product without a contact shadow floats and looks fake.

## 7. Backgrounds and settings

- **One setting per film.** Same room, same table, same wall colour. If the
  story moves, move once, on a clear cut, and stay there.
- Backgrounds stay simple: a clean wall, a wooden table, a soft gradient.
  Every prop must earn its place; clutter steals attention and breaks
  consistency (props morph more than products do).
- Colour discipline: background colours support the product palette — navy,
  white, warm wood, and gold accents read premium and keep a sage/orange (or
  any) product readable. Avoid backgrounds the same colour as the product.
- Depth: a slightly blurred background (shallow depth of field) makes the
  product pop and hides AI background artifacts.

## 8. Materials and render-style keywords

Materials must read at a glance. Use precise finish words:

- Plastics: matte soft-touch, satin, glossy, textured grip, translucent
- Metals: brushed aluminium, polished chrome, matte black metal, gold accent
- Glass: clear glass lens, frosted glass, tinted glass
- Fabric/soft: woven fabric, knitted texture, smooth silicone, leather grain
- Wood/stone: light oak, walnut, matte ceramic, brushed stone

Render-style keyword sets (pick one set, lock it, reuse verbatim):

- Clean studio: "clean 3D product render, photorealistic materials, soft
  studio shadows, ultra-detailed, commercial product film"
- Cozy lifestyle: "photorealistic 3D render, natural light, shallow depth of
  field, calm documentary feel, ultra-detailed"
- Premium dark: "premium 3D render, dark background, warm rim light,
  photorealistic reflections, cinematic, ultra-detailed"
- Playful: "stylised 3D render, soft rounded shapes, bright colours, soft
  shadows, friendly toy-like finish"

Never mix keyword sets inside one film ("photorealistic" in shot 1 and
"toy-like" in shot 5 produces two different products).

## 9. Per-shot prompt formula

Build every shot prompt from the same six blocks, in this order:

```text
[Locked subject line] + [action in this shot] + [setting/background] +
[camera move + lens feel] + [lighting setup] + [locked render-style words]
```

Example:

```text
matte sage-green cylindrical mini projector on a U-shaped rotating stand,
perforated round base, small orange strap tab, slowly rotating to face the
wall, calm modern living room with wooden side table, slow 120-degree orbit
at product height, 50mm lens feel, soft natural window light from the left,
gentle shadows, clean 3D product render, photorealistic materials,
soft studio shadows, ultra-detailed, commercial product film
```

### Negative prompt (reuse for every shot)

```text
no logo, no brand name, no text, no watermark, no extra products, no
duplicate product, no morphing, no warped shape, no changing colours, no
extra fingers, no deformed hands, no clutter, no flicker, no floating
objects, no harsh shadows, no blurry product, no cartoon style
```

Adjust only the tail (e.g. remove "no cartoon style" for a playful film).
Keep the head of the negative prompt identical across shots.

### Prompt discipline

- Subject line first, always. Models weight early words most.
- One action verb per shot: rotating, opening, pouring, glowing, folding.
- Say what the camera does, not just where it is.
- Duration words help: "slow", "gentle", "smooth" — AI video defaults to fast.
- If a shot fails twice, simplify: fewer props, slower move, closer framing.

## 10. Motion, sound, voiceover, subtitles

### Motion
Real moving motion in every shot — product movement, camera movement, or
both. No stills, no slideshow, no zoom-on-photo passed off as video. Movement
is smooth and calm for documentary feel; whip pans and pops only for energy.

### Sound
- Voiceover: warm, calm, natural American English; one fixed voice for the
  whole series. Female voice for Global Pick Hub narration.
- Music: soft, modern, upbeat-but-calm, always **under** the voice.
- Natural product sounds where they help — click, hum, pour, soft whoosh on
  transitions, gentle pop on subtitle keywords — never louder than the voice.
- Brief pause (under 1 second) in the voice at each shot change.

### Voiceover script rules
- One short line per shot, written to the shot's duration (roughly 2–2.5
  words per second; a 4-second shot carries about 8–10 words).
- Hook line states the benefit or the problem in the first 2 seconds.
- Feature lines name the feature and what it does for the viewer.
- No claim that anyone tested the product. No invented numbers.
- Final line is the fixed CTA: "Subscribe to Global Pick Hub for more useful
  finds." (or "Subscribe for more" on very short cuts.)

### Subtitles (always, every spoken line)
- Large bold rounded sans-serif, **2–4 words at a time**, synced to narration.
- White text, thick black outline, **key word highlighted gold (#D4AF37)**.
- Lower-middle of frame, clear of bottom caption area and right-side buttons.
- Gentle pop-in per chunk; exact narration spelling; never cover the product's
  hero feature.

## 11. Honest claims rule (non-negotiable)

- Use **only facts given in the brief/prompt**: features, colours, materials,
  included items. Nothing else.
- Never invent prices, discounts, ratings, review counts, sales numbers,
  battery hours, sizes, savings, or "best-selling" claims.
- Never claim the product was tested, reviewed, or personally used.
- If a fact is unknown, show the feature visually and describe it plainly
  ("rotates to face the wall") instead of quantifying it ("rotates 270° in
  2 seconds") unless that number was given.
- Comparisons only against generic alternatives ("instead of a bulky TV"),
  never against named brands.

## 12. Export settings

| Format | Resolution | Frame rate | Notes |
|---|---|---|---|
| 9:16 Shorts/Reels | 1080×1920 | 24–30 fps | Product in middle band; subtitles lower-middle |
| 16:9 YouTube | 1920×1080 | 24–30 fps | Product on a third; room for title-safe text |
| 1:1 Square | 1080×1080 | 24–30 fps | Centre product; keep edges clean |

- High bitrate export (YouTube will re-compress; give it a clean master).
- Audio: voice clearly above music; no clipping; loudness consistent.
- Thumbnail/end card: hero frame, 2–4 big words maximum, gold keyword.
- Small channel watermark top-right on product videos if the creator uses one.
- File name pattern: `product-name-30s-9x16.mp4`.

## 13. Quality checklist (run before export)

Subject & consistency
- [ ] Locked subject line pasted verbatim into every prompt
- [ ] Same shape, colours, materials, signature details in every shot
- [ ] No logo, brand name, or garbled text on the product
- [ ] Same setting, surface, background, and light direction throughout
- [ ] Same hands/sleeves if hands appear; hands look natural

Shots & camera
- [ ] Hook lands in the first 2–3 seconds, product already moving
- [ ] One camera move and one action per shot; moves are slow and smooth
- [ ] Every given feature gets a clear close-up; no invented features
- [ ] Scale reads correctly (hand/mug/desk reference)
- [ ] Hero end shot centred with space for end-card text

Sound & subtitles
- [ ] One warm voice, calm pace, pauses under 1s at shot changes
- [ ] Music and natural sounds under the voice
- [ ] Subtitles on every line: 2–4 words, white/black outline, gold keyword
- [ ] Subtitles clear of product hero detail and platform buttons

Honesty & export
- [ ] Only brief facts used; no price/rating/tested claims invented
- [ ] Correct resolution/aspect/fps; high bitrate; clean audio levels
- [ ] CTA spoken and shown; thumbnail words ≤ 4

## 14. Common mistakes and fixes

| Mistake | Why it happens | Fix |
|---|---|---|
| Product changes colour/shape | Subject line retyped or shortened | Paste the locked line verbatim; add signature details |
| Morphing during orbit | Orbit too fast or too wide | Slow down; 90–120° per shot; closer framing |
| Floating product | No contact shadow | Add "soft contact shadow under the product" |
| Garbled text/logo appears | Model invents branding | Negative prompt: no logo/text; clean surfaces in subject line |
| Hands look wrong | Hands asked to do complex actions | Simple grip/hold actions; macro on product, hands at edge |
| Cluttered background morphs | Too many props | One surface, one wall, max 1–2 props, shallow depth of field |
| Lighting jumps between shots | Lighting words changed | Lock one lighting setup phrase for the whole film |
| Video feels like an ad | Fast cuts, hype words, claims | Calm documentary pace, plain benefit lines, honest claims |
| Subtitles cover the product | Subtitles too low/big | Lower-middle placement; 2–4 words; check safe areas |
| Hook too slow | Logo intro or fade-in first | Start on the most impressive action, already moving |
| Two camera moves in one shot | Prompt asks orbit + push-in | Split into two shots or keep one move |
| Feature never actually shown | Voice mentions it, visual doesn't | Every spoken feature gets its own close-up shot |

## 15. Example — filled 30-second shot list

Product: matte sage-green cylindrical mini projector on a U-shaped rotating
stand, perforated round base, small orange strap tab. Features given: rotates
to face the wall, built-in speaker, fits in one hand. Setting: calm modern
living room, wooden side table. Lighting: soft window light from the left.
Style: clean 3D product render, photorealistic materials, soft shadows.
Format: 30s, 9:16.

| # | Time | Shot (camera) | Visual | Voiceover | Subtitle |
|---|---|---|---|---|---|
| 1 | 0–3s | Hook (push-in) | Projector rotates, beam lights the wall | "A whole cinema, from this tiny projector." | A whole **cinema** |
| 2 | 3–7s | Reveal (slow push-in) | Full product on side table, room calm | "Meet the mini projector that fits anywhere." | Fits **anywhere** |
| 3 | 7–11s | Orbit (120°) | Design from every side, strap tab visible | "Clean design, soft matte finish." | Soft **matte** finish |
| 4 | 11–15s | Feature 1 (macro slide) | Stand rotates, lens tilts to ceiling | "It rotates to face the wall or ceiling." | Rotates to the **ceiling** |
| 5 | 15–19s | Feature 2 (close-up) | Perforated base, speaker detail | "And the speaker is built right in." | Speaker **built in** |
| 6 | 19–24s | Lifestyle (tracking) | Evening film glow, same room, hand adjusts angle | "Movie night, without the bulky TV." | No bulky **TV** |
| 7 | 24–30s | Hero end (static + rotation) | Centred hero shot, gentle rotation | "Subscribe to Global Pick Hub for more useful finds." | **Subscribe** for more |

Per-shot prompt example (shot 4):

```text
matte sage-green cylindrical mini projector on a U-shaped rotating stand,
perforated round base, small orange strap tab, stand slowly rotating so the
lens tilts up toward the ceiling, calm modern living room, wooden side
table, macro close-up with slow sideways slide, soft natural window light
from the left, gentle shadows, clean 3D product render, photorealistic
materials, soft studio shadows, ultra-detailed, commercial product film
```

Negative prompt: the standard block from §9, unchanged.

## 16. Output format for assistants using this skill

Deliver in this order, every time:

1. **Subject sheet** (locked line, colours, materials, signature details,
   logo/text rule, scale reference).
2. **Timed shot list** — per shot: time, shot name, visual action, camera
   move, lighting, full prompt, negative prompt, sound cue.
3. **Voiceover script** — one line per shot, matched to timings, fixed CTA last.
4. **Subtitle notes** — 2–4 word chunks with the gold keyword marked.
5. **Title ideas** (3–5) and thumbnail text (≤4 words).
6. **Export settings** for the chosen aspect ratio.
7. **Checklist result** — confirm the §13 checks, flag any missing input or
   unverified fact instead of inventing it.

---

Built by Global Pick Hub. Free tool: https://globalpickhub.github.io/3d-video-skill/
Template packs: https://globalpickhub.github.io/template-store/
MIT licensed — use it, adapt it, ship better videos.
