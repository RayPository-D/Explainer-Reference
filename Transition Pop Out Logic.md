# Transition & Pop-Out Logic: movement reference

How scenes hand over to the next scene, and how elements (bubbles, windows, characters) pop
into frame in the reference explainer video. Movement mechanics only.

Sources (in this folder):
- `Transition Pop Out Logic 1.mp4`: flat-style lab explainer with human characters (from the
  Pinterest pin "Motion Graphics Character Animation for LabLogs", YouTube `ojqs4hzI6_s`),
  100 s, 30 fps, 1920×1080
- `Transition Pop Out Logic 1 - frames.png`: every frame of 10 key moves, top to bottom:
  - a) scene 1 → lab, push-past (3.86–4.63 s)
  - b) lab → quality-control, crossfade + character slide (7.86–8.63 s)
  - c) foreground bookshelf wipe (11.90–12.66 s)
  - d) book-pile wipe clearing to the next scene (13.10–14.06 s)
  - e) thought bubbles popping above a head (19.30–20.06 s)
  - f) pull back out of a screen into a monitor (30.20–30.96 s)
  - g) tablet window slide-in (32.40–33.16 s)
  - h) notification bubble pop with ripple (42.70–43.46 s)
  - i) bubbles opening into video-call cards with people (43.90–44.86 s)
  - j) search bar → circle → full-frame circle reveal (89.90–90.66 s)

  (numbers on the frames = time in hundredths of a second; 1 frame = 3.3 hundredths)

---

## 1. The core idea: nothing appears from nothing

Every new thing in frame **grows out of something that's already there**: a dot, a frame
edge, another object or the previous scene. There are no hard cuts, and nothing appears at full size
in one frame.

```
SCENE TRANSITION  = an old-scene object becomes the transition device
  ├─ push past     old scene shrinks/fades back, new foreground slides in over it      (a)
  ├─ crossfade     old scene fades while the new character slides in from an edge     (b)
  ├─ object wipe   a big foreground object sweeps across and reveals the new scene     (c, d)
  ├─ screen pull   the full frame turns out to be a screen, then the camera pulls back (f)
  └─ shape morph   a UI element collapses to a circle, then the circle grows to fill   (j)

POP-OUT           = dot → overshoot → settle (+ ripple)
  ├─ bubble        appears as a dot, grows past full size, settles back               (e, h)
  ├─ card          scales out of a bubble, and the bubble shrinks to a connector dot  (i)
  └─ window/char   slides in from the frame edge with ease-out                        (b, g)
```

---

## 2. Common ground (shared by every move in the clip)

1. **Overlap, never cut.** The old scene is still visible for ~0.2–0.4 s while the new one comes
   in (fades, wipes and slides all overlap).
2. **A bridge object.** Each transition reuses something from the scene being left (a shelf, a
   book pile, a screen, a search bar) as the moving piece that carries the eye to the next shot.
3. **Make room first, then add.** Before a new element pops in, the camera reframes: the existing
   group scales down (~100 → ~65%) and shifts sideways (h, f, g).
4. **Container first, contents after.** Windows, cards and labels land first. Their contents
   (text, dots, icons) appear ~0.1–0.2 s after the container stops (b, g, i).
5. **Stagger.** Multiple pops never start together: they're spaced ~0.3–0.5 s apart (e, h, i).
6. **Entries ease out, fills ease in.** Things entering the frame move fastest at the start and
   decelerate into place. Things that grow to fill the whole frame start slow and accelerate (c, j).
7. **Pops overshoot.** A popped element grows past its final size (~115–130%), then settles back
   over ~3–4 frames.
8. **People arrive last and from the side.** A new character slides in from the frame edge
   ~0.1–0.3 s after the set dressing is in place, or is already inside a card when the card opens.

---

## 3. Timing and easing (whole clip)

| Move | Duration | Easing |
|---|---|---|
| Bubble / notification pop (dot → full) | 0.2–0.3 s + 0.1 s settle | ease-out with overshoot |
| Ripple ring after a pop | ~0.4–0.6 s | ease-out, fading to 0 opacity |
| Character / window slide-in from edge | 0.25–0.5 s | ease-out (big steps first) |
| Crossfade between scenes | ~0.3 s | linear-ish |
| Foreground wipe / pan | 0.75–1.0 s | ease-in (speeds up) |
| Pull back out of a screen | ~0.9 s | ease-in-out |
| Shape → circle morph | ~0.25 s, hold ~0.25 s | ease-in-out |
| Circle grows to fill frame | ~0.5 s | ease-in (accelerating) |

---

## 4. The moves, one by one

### a) Scene 1 → lab, push-past (3.86–4.63 s)
- 3.86–4.13: hold. The woman stands centered at full size.
- **4.16–4.33:** a microscope enters from the **top-right**, sliding down-left and growing.
  Big steps 4.20–4.33, small steps 4.40–4.50 → ease-out.
- **4.20–4.40:** a stack of books slides in from the **left edge**.
- **4.20–4.50:** at the same time, the woman **scales down to ~55%** and fades to ~40% opacity. She becomes
  background. The camera seems to push past her into the new set.
- **4.56–4.63+:** a new man slides in from the **right edge** ~0.1 s after the set is in place.
- New foreground pieces come from opposite edges (top-right vs left), so the frame fills from
  both sides.

### b) Lab → quality-control desk, crossfade + slide (7.86–8.63 s)
- **8.06–8.36:** the whole lab scene fades out (~9 frames). The brick-like book stack on the
  left edge stays the longest and is the last thing to dissolve.
- **8.26–8.53:** a new woman slides in from the **left edge** toward the center, covering
  most of the distance by 8.46 and settling by 8.53 → **ease-out, ~0.27 s**.
- **8.30–8.50:** a clipboard icon fades in at the top-right.
- **8.40–8.60:** the "QUALITY CONTROL TASKS" label grows and fades in, ~0.15 s **after** the
  character → container/character first, text after.

### c) Foreground bookshelf wipe (11.90–12.66 s)
- The bookshelf already sits on the right of the frame. It moves **left across the
  frame**, and the woman at the desk moves left with it: the whole old scene pans together.
- **The shelf acts as the wipe edge.** A new set (a window and books) shows on its right side.
- The pan speeds up: small shifts 11.90–12.10, much larger ones 12.30–12.66 → **ease-in**.
- About 50% of the frame width over ~0.75 s.

### d) Book-pile wipe clearing to the next scene (13.10–14.06 s)
- Leading up to this (≈12.5–13.3 s), books stack in until they cover most of the frame.
- **13.10–13.60:** the dark book mass slides **down-left** out of the frame while the stack edge
  turns into a light gradient, revealing the desk scene on the right.
- **13.86–14.06:** the next character (red-haired woman) slides in from the **right edge**.
- It's slow and even (~1 s, close to linear). The wipe object is big and moves steadily.

> Note: the book build-up before 13.10 was only seen at 2 fps in the overview, so I couldn't
> confirm the exact order the books stack in.

### e) Thought bubbles popping above a head (19.30–20.06 s)
- **Bubble 1:** a tiny dot appears top-left of the head at 19.30 and grows to full size by
  ~19.50 (~6 frames). The icon inside appears once the bubble is at size.
- **Bubble 2:** a dot appears top-right at ~19.60, **0.3 s after bubble 1**, and is full size by ~19.80.
- Each bubble is placed **diagonally above the head**, one on each side.
- The arms rise to the head over the same window (19.46–19.76), so the body move and the pops overlap.
- **19.76–20.06:** the book stack on the left rotates up at one end, pivoting at its bottom.

> Note: at this size I can't confirm whether the bubbles overshoot. Their growth looks smooth.

### f) Pull back out of a screen into a monitor (30.20–30.96 s)
- 30.20–30.56: the logo sits on a white frame that is actually the screen. It's a hold.
- **30.60–30.63:** a dark bezel line appears at the frame edges, so the frame turns out to be a monitor.
- **30.63 → ~31.5:** the monitor scales down (to ~35% of the frame width by ~31.5 s). The stand
  and base appear from the bottom edge as it shrinks.
- The shrink starts small (~2% per frame) and gets faster in the middle → ease-in-out.
- The logo stays the same size relative to the screen: it's a **child of the monitor** and scales with it.

### g) Tablet window slide-in (32.40–33.16 s)
- **32.56:** a thin vertical line appears at the right edge (the tablet's left border).
- **32.56–33.03:** the tablet outline slides in from the **right**. Most of the travel
  happens by 32.70 and it creeps the rest of the way → **ease-out, ~14 frames (0.47 s)**.
- It stops **overlapping the monitor's lower-right corner**: the new item partly covers the
  old one, so the two read as a pair.
- **33.06–33.16:** the content dots inside the tablet appear only after it has stopped.
- The monitor and tablet shift slightly left together at the end to re-center the pair.

### h) Notification bubble pop with ripple (42.70–43.46 s)
- **42.70–43.10, make room:** the monitor scales from ~100% to ~65% and drifts right/down.
- **43.06:** a tiny dot appears top-left.
- **43.10–43.23:** it grows slowly to ~40% of its final size (a small "wind-up").
- **43.26:** it jumps to **~130%** in one frame (the pop).
- **43.26–43.36:** it settles back to 100% (~3 frames).
- **43.26–43.46+:** a thin **ripple ring** expands outward from the bubble and fades out.
- Full pattern: **dot → slow grow → snap past full size → settle → ripple**.

### i) Bubbles opening into video-call cards with people (43.90–44.86 s)
- **43.90–43.96:** a second bubble (top-right) pops with an overshoot ring, then settles by ~44.10.
- **44.13–44.30:** a **card grows out of the top-left bubble**. The card scales open from
  the bubble's position, with a woman on a laptop already inside it (the card masks her; she doesn't
  move in on her own).
- **44.26–44.50:** the bubble **shrinks into a small connector dot** on the card's edge and stays attached to it.
- **44.40:** a third bubble starts as a dot at the bottom. It's full size with an overshoot ring by 44.60
  and settled by ~44.70.
- **44.80–44.86:** the next card (a man) begins opening out of the right-hand bubble.
- Stagger between items: **~0.3–0.5 s**. Each bubble is first a notification, then the seed
  of a card, then a connector.

### j) Search bar → circle → full-frame reveal (89.90–90.66 s)
- **90.00–90.23:** the search bar's text deletes letter by letter while the bar **shrinks in
  width** to a small circle (~7 frames). Both happen at the same pace.
- **90.23–90.46:** the circle holds (~7 frames).
- **90.50:** a dark dot appears in the circle's center.
- **90.53 → ~91.0:** the white ring and the dark inner disc both **scale up**, with each frame's
  step bigger than the last → **ease-in**. The dark disc grows faster than the ring and fills the
  frame, becoming the next scene's background.

---

## Rules (use these when animating)

1. **No hard cuts.** Overlap the old and new scenes by 0.2–0.4 s using a crossfade, a wipe or a push.
2. **Pick a bridge object** from the outgoing scene (a shelf, a screen, a UI element) and let
   it carry the transition: wipe with it, pull back out of it, or morph it into a circle.
3. **Pop = dot → 115–130% → 100%.** Grow over 0.2–0.3 s with ease-out, overshoot, then settle in
   3–4 frames (~0.1 s). Add a ripple ring that expands and fades over ~0.5 s for emphasis.
4. **Stagger pops 0.3–0.5 s apart.** Never pop two things on the same frame.
5. **Reframe before adding.** Scale the existing group to ~65% and shift it over ~0.4 s
   before a new item appears.
6. **Slide-ins from the edge:** 0.25–0.5 s with ease-out (`cubic-bezier(0.2, 0.8, 0.3, 1)`).
   Let the new item overlap the existing one slightly.
7. **Container, then contents.** Start labels, text and icons inside a card 0.1–0.2 s after the card lands.
8. **Characters enter last,** sliding in from the edge 0.1–0.3 s after the set dressing, or
   revealed inside a card that scales open from a bubble.
9. **Full-frame wipes and fills accelerate** (ease-in, `cubic-bezier(0.5, 0, 0.9, 0.4)`) over
   0.5–1.0 s. Entries decelerate.
10. **Children scale with parents.** Content on a screen or card is parented to it, so it scales
    and moves with its container.
11. **Elements change role instead of disappearing.** A notification bubble becomes a card's
    origin, then shrinks to a connector dot.

### Prompt snippet for Claude
> Animate flat explainer scenes with no hard cuts. Every transition overlaps the outgoing scene
> by 0.2–0.4 s and uses an object from that scene as the bridge: a foreground object sweeping
> across as a wipe (ease-in, ~0.8 s), a pull back out of a full-frame screen into a monitor
> (ease-in-out, ~0.9 s), or a UI element collapsing to a circle that holds 0.25 s and then grows
> with ease-in to fill the frame as the next background. New elements never appear at full size:
> bubbles and icons start as a dot, grow over 0.2–0.3 s to ~120–130%, settle to 100% in ~0.1 s,
> and emit a ripple ring that expands and fades over ~0.5 s. Stagger pops 0.3–0.5 s apart. Before
> adding an item, scale the existing group to ~65% to make room. Windows and characters slide in
> from the frame edge over 0.25–0.5 s with ease-out, overlapping existing items slightly. Contents
> (text, icons) start 0.1–0.2 s after their container lands. Cards can scale open out of a bubble,
> which then shrinks into a connector dot on the card's edge.
