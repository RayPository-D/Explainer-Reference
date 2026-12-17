# Smooth Pacing Logic: movement reference

Why the reference loop feels smooth: how its timing, easing, holds and the rhythm between moves
are arranged. Movement mechanics only. All speeds and timings below were **measured per frame**
(element tracking and frame-difference energy), not judged from sampled stills.

Sources (in this folder):
- `Smooth Pacing Logic 1.mp4`: a looping flat explainer clip (from Pinterest pin
  `574771971204515760`): a portrait card of a man plus a coin, then a bar chart plus a coin. 10.87 s,
  30 fps, 1280×1280. The same **3.6 s cycle** plays 3 times.
- `Smooth Pacing Logic 1 - frames.png`: every frame of one cycle, top to bottom:
  - card exits (0.00–0.77 s)
  - bars build (0.70–1.47 s)
  - coin travels and flips (1.46–2.23 s)
  - chart exits / card enters (2.20–2.57 s)
  - card settles (2.56–3.33 s)
  - coin spins during the card's hold (3.30–4.07 s)
- `Smooth Pacing Logic 1 - motion graph.png`: how much of the picture changes on each frame,
  10 s per row. Tall = a lot of motion; the bars never touch zero.

  (numbers on the frames = time in hundredths of a second; 1 frame = 3.3 hundredths)

Positions are in a 320 px-tall copy of the frame (so 32 px = 10% of the frame height).

---

## 1. The core idea: speed peaks at the switch, and something is always moving

```
one 3.6 s cycle (card scene → chart scene → card scene)

speed
  ^        exit A                    exit B
  |          /|                        /|
  |         / |                       / |\
  |        /  |   bars               /  | \  enter A (long tail)
  |       /   |  /\_  coin travel   /   |  \___
  |  ____/    | /   \__/~~~~~~~\___/    |      \____  coin spin
  |_/         |/                        |           \/\/\___
  +---------------------------------------------------------> time
  0          0.67                      2.43              3.6
```

1. **Exits accelerate all the way out (ease-in), entrances decelerate all the way in
   (ease-out).** The switch between scenes happens at the *fastest* frame, never at a stop.
   The eye is carried across the switch by speed, so the change of scene doesn't read as a cut.
2. **Settles are long and moves are short.** Anything arriving covers most of its distance
   fast, then spends about twice as long creeping into place.
3. **Relay, not pause.** When the main element settles, a second element starts moving (bars
   → coin, card → coin spin). The motion graph never reaches zero, and there are **0 still frames**
   in the whole clip.
4. **One direction of flow.** Every scene leaves **downward** and the next one arrives
   **from the top**, so the whole loop reads as one continuous downward stream.

---

## 2. Timing and easing (measured)

| Move | Frames | Seconds | Curve | Measured speed (px/frame) |
|---|---|---|---|---|
| Card exits down | 18 | 0.60 | ease-in (accelerating) | 0.3 → 1 → 2 → 3.5 → 5 → 8 → 11 → 16 → 23 → 27 |
| Bars grow up | 16 | 0.53 | ease-out, staggered | the chart rises 3 px/f, falling to 0.6 px/f |
| Bars settle back down | 10 | 0.33 | ease-in-out | ~0.6 px/f; the bars lose ~11% of their area |
| Coin travels the arc | ~24 | ~0.8 | ease-out | (visual; not tracked) |
| Chart exits down | 12 | 0.40 | ease-in | 1.6 → 3.4 → 5.4 → 7 → 9.5 → 12 → 15 → 17 |
| Card enters from top | ~29 | ~0.95 | ease-out, long tail | 8.5 → 7 → 6 → 5 → 4 → 3 → 2 → 1 → 0.3 → 0 |
| Card true hold | 15 | 0.50 | — | < 0.1 px/f |
| Coin spin during hold | ~10 | ~0.33 per turn | fast, with speed lines | (visual) |

- **Exit acceleration:** each frame moves ~15–20% further than the frame before, so the speed
  doubles about every 4 frames (~0.13 s). There's no deceleration before leaving the frame.
- **Entrance deceleration:** over ~1 s the speed halves about every 6–7 frames. Half the
  distance is covered in roughly the first third of the time.
- **Short in, long out:** for each arrival, the settle takes about 2× as long as the travel.

> Note: the card's speed during its first 2–3 frames of entering is under-measured because it's
> partly off the top of the frame. The real entry speed is higher than 8.5 px/frame, but I can't
> confirm whether it matches the chart's exit speed (~17 px/frame).

---

## 3. The cycle, phase by phase

### a) Card scene → leaves downward (0.07–0.67 s)
- The card, the coin and the curved arrow move down **together as one group**, keeping their spacing.
- It starts imperceptibly (0.3 px in the first frame) and accelerates every frame up to ~27 px/frame
  (8% of the frame height per frame) as it leaves the bottom edge.
- The card keeps its tilt. It translates without rotating.
- **0.00–0.13:** the coin is still finishing its spin from the previous hold (speed-line
  marks beside it), so the exit starts while the previous move is ending (~2 frames of overlap).

### b) Bars build (0.70–1.57 s)
- **0.67–0.70:** the switch happens on the frame where the card is fastest. The next frame shows only
  a thin baseline and the first bar.
- The bars grow **upward from the baseline** (scaling from the bottom), **left to right**, each
  starting **~2 frames (0.07 s)** after the previous one: ~0.70, 0.76, 0.83, 0.90, 0.96, 1.03 s.
- **0.70–1.23:** growth is ease-out. The chart's vertical center rises 3 px/frame at first,
  then 1 px/frame, then 0.6.
- **1.23–1.57: overshoot settle.** The bars reach their peak at 1.23, then sink back (~11% of their
  area) over 10 frames and hold. The heights also reshuffle slightly while settling (the last bar
  becomes the tallest).

### c) Coin enters and flips (1.00–2.23 s)
- **~1.00:** a tiny dot appears above the first bars. A thin curved arrow draws itself left → right
  over the chart (1.06–1.30).
- **1.00–1.80:** the coin travels up and right along that arc while **growing** from the dot to full
  size.
- **1.50–2.23:** the coin turns slowly on its vertical axis. It's edge-on at ~1.63, face-on
  1.76–1.90, then edge-on again ~2.13. Small sparkles appear beside it from ~1.80.
- The coin starts moving **while the bars are still settling**, so the motion is handed over
  without a gap.

### d) Chart leaves, card arrives (2.03–2.43 s, overlapping)
- **2.03–2.43:** the chart and coin move **down** together, accelerating (ease-in, 12 frames).
- **2.17–2.20:** the card appears at the top edge while the chart is still on screen. For ~0.25 s both
  scenes are visible, moving the same direction.
- **2.40–2.43:** the chart leaves at its fastest frame (~17 px/frame).

### e) Card settles (2.23–3.17 s)
- The card, coin and arrow come down from the top as one group and **decelerate for ~0.95 s**:
  quick at first, then a long, gradually slowing tail (5–8 px/frame → 1 → 0.3 → 0).
- The card ends **0.5–1 px from where the cycle started**, so the loop joins seamlessly.

### f) Hold: card still, coin spins (3.17–3.70 s)
- The card is fully still for **~0.5 s** (< 0.1 px/frame).
- **3.33–3.70:** the coin does **one fast full turn** (edge-on 3.43, face 3.53, edge 3.57–3.60),
  with speed-line marks, then eases into a slight wobble.
- **0.07 (next cycle):** the card starts its next exit as the spin ends.

> Note: the coin's turns weren't tracked numerically. Their timings come from the every-frame
> sheets and are accurate to about ±1 frame.

---

## Rules (use these when animating)

1. **Switch scenes at peak speed.** Have the outgoing group accelerate with ease-in
   (`cubic-bezier(0.55, 0, 1, 0.45)`) for 0.4–0.6 s until it's off-frame. Show the new scene on the
   very next frame.
2. **Arrive fast and settle long.** Use ease-out (`cubic-bezier(0.16, 1, 0.3, 1)`, expo-out) for
   ~0.9–1.0 s. About ⅓ of the time covers half the distance; the remaining ⅔ is the slow settle.
3. **Never let the screen stop.** When the main element settles, start a secondary move (a coin
   spin, an icon, a line drawing) within 0–5 frames. Overlap consecutive moves by 2–8 frames.
4. **Keep holds short and active:** ~0.5 s of the main element fully still, with exactly one
   small secondary move playing inside the hold.
5. **Stagger builds by ~2 frames (0.07 s)** per item (bars, list items), growing from their anchor
   edge with ease-out, about 0.5 s total.
6. **Overshoot only on build-ups:** grow ~10% past the final size, then settle back over ~10 frames
   (0.33 s).
7. **One direction for the whole loop.** Everything exits the same way (down) and enters from the
   opposite side (top). Overlap the outgoing and incoming scenes for ~0.25 s while both move in
   that direction.
8. **Move groups as one.** The card, the coin and the arrow translate together and keep their
   spacing. Secondary motion happens *inside* the group (the coin spins).
9. **Rhythm:** with a ~3.6 s cycle, about 0.6 s is exit, ~1.5 s is build and secondary moves, ~1 s
   is entrance settle and ~0.5 s is hold.
10. **End where you started** (within ~1 px) so the loop has no visible seam.

### Prompt snippet for Claude
> Pace the animation as a continuous downward stream with no dead frames. Each scene leaves by
> accelerating downward as one group (ease-in, 0.4–0.6 s, speed roughly doubling every 4 frames)
> and the next scene appears on the very next frame, at that peak speed. Incoming groups drop in
> from the top with an expo ease-out over ~1 s, covering half the distance in the first third
> and creeping into place for the rest. Outgoing and incoming scenes overlap for ~0.25 s while
> both move down. Builds (like chart bars) grow from their baseline left to right, 2 frames apart,
> ease-out over ~0.5 s, overshoot ~10% and settle back over 0.33 s. Whenever the main element
> settles, start a small secondary move (a coin flip or spin, a line drawing on) within 0–5 frames,
> so something is always moving. Holds last ~0.5 s, with one fast secondary spin inside them. The
> cycle is ~3.6 s and ends exactly where it began, so it loops seamlessly.
