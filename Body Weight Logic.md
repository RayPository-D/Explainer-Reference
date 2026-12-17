# Body Weight Logic: movement reference

How weight shows in the body in both reference videos: where the mass sits, how the torso
bends and counterbalances, how fast the heavy parts move compared with the light parts, and how
a carried load changes a walk. Movement mechanics only.

Sources (in this folder):
- `Body Weight Logic 1.mp4`: flat yellow/black illustration of a man at a desk who leans over,
  reaches out and lifts a laptop lid open, then sits up to type. 17.6 s, 30 fps, 720×900
  (Pinterest pin `569353577914102223`)
- `Body Weight Logic 2.mp4`: flat pink illustration of a woman walking in place, side view,
  hugging a heavy box. 8.06 s, 30 fps, 640×640, one walk cycle looped
  (Pinterest pin `53972895522938620`)
- `Body Weight Logic 1 - frames.png`: every frame of the lean-and-reach (0.20–1.00 s, top
  block) and the lid lift, hold, drop and settle (1.00–1.90 s, bottom block)
- `Body Weight Logic 2 - frames.png`: every frame of one full walk cycle (0.00–1.05 s)
  (numbers on the frames = time in hundredths of a second; 1 frame = 3.3 hundredths)

---

## 1. The core idea: the heavy mass moves late and slow, and the light parts move fast

Both clips treat the body as **one heavy mass (torso + hips) with light parts hanging off it**
(arms, hands, head, held objects). Weight reads from three things:

```
HEAVY MASS (torso/hips)  moves slowly, travels a short distance, sinks down before any effort
   ├─ counterbalance     when a light part reaches out one way, the mass leans the other way
   ├─ squash before work the torso bends and lowers BEFORE the arm makes its fast move
   └─ bob in a walk      lowest when both feet are down, highest when one leg passes

LIGHT PARTS (arm, hand, lid, box, head)
   ├─ fast travel        short, quick moves (3–5 frames) once the mass has set up
   └─ hold / stop        they pause in their extreme pose while the mass catches up
```

- **Slow mass, fast limb.** In clip 1 the torso takes ~11 frames to lean down. The arm then
  flips the lid open in ~5 frames, and later drops back down in ~3 frames.
- **Sink before effort.** Before the fast move the torso lowers and curls forward over the
  desk. The fast move starts from that lowest, most compressed pose.
- **Counterweight.** When the arm stretches far to the left, the torso leans back to the
  right instead of following the arm.
- **A load locks the arms.** In clip 2 the arms never swing. They are wrapped around the box,
  and the box rides on the torso. The whole torso + arms + box block becomes the heavy mass.

---

## 2. Timing and easing (both clips)

| Move | Frames | Seconds | Easing |
|---|---|---|---|
| Clip 1: torso curls down over the desk (sink) | ~11 | 0.40–0.76 | slow, ease-in-out |
| Clip 1: arm lifts the lid open | ~5 | 0.80–0.96 | fast, ease-out |
| Clip 1: hold with arm extended (small drift) | ~14 | 1.00–1.46 | moving hold |
| Clip 1: arm drops, torso pops upright | ~3 | 1.46–1.56 | snap, near-instant |
| Clip 1: torso settles into typing pose | ~9 | 1.56–1.86 | ease-out |
| Clip 2: one step | ~15 | ~0.50 | even, cycled |
| Clip 2: full walk cycle (two steps) | 30 | 1.00 | loop |

- **Moves come in "slow setup → fast action → hold → fast release → slow settle".** Only the
  light parts are fast. The heavy torso is never fast, except at the moment it is released and
  pops upright, and even then it settles slowly afterwards.
- Settles take roughly **3× longer** than the snap before them (3-frame drop → 9-frame settle).

---

## 3. Clip 1: man at the desk (lean, reach, lift, release)

### a) Rest and sink (0.20–0.76 s)
- **0.20–0.36:** rest pose. The man is slumped. His head is down near the desk, and one arm
  lies flat on the desk toward the closed laptop on the left.
- **0.40–0.76:** the **torso curls forward and down over the desk**. The rounded back grows
  into a big curve that covers more of the desk, the head lowers further and the shoulder pushes
  toward the laptop. The arm slides further left along the desk until the hand reaches the edge
  of the laptop lid.
- The spacing is even and small: it's the slowest part of the move. This is the **sink / setup**:
  the mass gets low and close before the effort.

### b) Lift the lid (0.80–0.96 s)
- **0.80–0.83:** the hand catches the lid edge. The lid tilts up a little.
- **0.86–0.96:** the **arm swings up and out to the left** in ~4–5 frames, pulling the lid open
  to almost vertical. The hand (fingers spread) leads at the top of the lid.
- **At the same time the torso leans back to the right**: the rounded back straightens and the
  shoulder rises. The arm goes left/up while the mass goes right/back → **counterbalance**.
- Big spacing at the start of the lift and small spacing at the end → **ease-out**.

### c) Moving hold (1.00–1.46 s)
- The arm stays stretched up-left, holding the top of the lid. The torso stays leaning back.
- It's not frozen: the hand and lid creep a few pixels and the torso keeps a slight drift
  (a moving hold), so the pose keeps "carrying" weight.

### d) Release and settle (1.46–1.86 s)
- **1.46–1.56 (~3 frames):** the arm **drops** almost at once from the lid down to the desk. The lid
  stays open on its own. The torso **pops upright** into a seated pose in the same frames.
- **1.56–1.86 (~9 frames):** the body settles. The torso sinks back a few pixels, the back curve
  softens and both hands come to rest on the keyboard area. The head tilts slightly forward to
  look at the screen.
- The heavy torso arrives last and takes the longest to come to rest.

> Note: the man's legs are hidden behind the desk, so how the weight shifts in the seat or hips
> can't be seen. Everything here is read from the torso, shoulder, head and arm.

> Note: the hand-off between the hand gripping the lid and the lid staying open is only ~1 frame,
> so I couldn't confirm whether there's a small bounce on the lid as it's let go.

---

## 4. Clip 2: woman carrying a heavy box (loaded walk)

### a) Cycle structure (0.00–1.00 s, then it loops)
- **Contact poses** (legs spread, both feet on the floor): ~0.00 s and ~0.50 s.
- **Passing poses** (one leg swinging past the standing leg): ~0.23–0.30 s and ~0.70–0.76 s.
- **One step ≈ 0.5 s (15 frames). A full cycle = 1.0 s (30 frames).** That's a little slower than
  a normal unloaded walk cycle (~0.95 s in `Joint Motion Logic.md`) and much shorter in stride.

### b) The body bobs: low at contact, high at passing
- The head is at its **lowest at contact** (0.00 and 0.50) and at its **highest at passing**
  (~0.23–0.33 and ~0.73), when the standing leg is straight under the body.
- The bob is about **3% of the figure's height**. It's small and steady, with no bounce.
- The box, arms and head all rise and fall together with the torso. They're one block.

### c) Short, low steps (the legs carry the load)
- The stride is short: at contact the feet are only about **one torso-width apart**.
- The swinging foot stays **low**. It peels off heel-first (toes point down at 0.06–0.13 and
  0.56–0.63) and barely clears the floor as it passes.
- The knee bends only a little during the swing. The wide trousers show the bend as a soft fold,
  not a sharp angle.
- The standing leg is nearly straight and vertical at passing: it's holding all the weight.

### d) The upper body leans back against the box
- The box is held high against the chest, in front of the body.
- To balance it, **the upper body leans slightly back** (shoulders behind the hips) and the
  back curves outward at the shoulder blades. The weight line runs from the box, through the
  hips, down to the standing foot.
- **The arms don't swing at all.** They stay wrapped around the box for the whole cycle, so the
  only "arm" movement is the bob of the whole block.
- The box tilts a few degrees as she walks: the front edge tips up a little around passing
  (~0.16–0.26) and levels out at contact.

> Note: at this resolution I can't confirm whether the box lags the torso by a frame when it
> moves up or down. It looks locked to the torso.

---

## Rules (use these when animating)

1. **Split the body into one heavy mass and light parts.** The torso + hips (plus anything
   hugged to them) is heavy; arms, hands, head and held objects are light.
2. **The heavy mass moves slowly:** ~0.3–0.4 s (10–12 frames) for any lean or shift, ease-in-out.
   Light parts can move in 3–5 frames.
3. **Sink before effort.** Before a fast reach or lift, lower and curl the torso toward the
   target over ~0.3 s. Start the fast move from that lowest pose.
4. **Counterbalance every reach.** When an arm reaches far in one direction, lean the torso the
   opposite way (a few degrees back and away) at the same time.
5. **Pattern for one effort:** slow setup (~11 frames) → fast action (~5 frames, ease-out) →
   moving hold (~0.4–0.5 s with a few px of drift) → fast release (~3 frames) → slow settle
   (~9 frames, ease-out). The settle is ~3× longer than the release.
6. **The heavy torso arrives last.** After a release, let the torso pop and then sink back a few
   pixels while everything else is already still.
7. **Loaded walk:** 1.0 s per cycle (0.5 s per step), short stride (feet about one torso-width
   apart at contact), low foot clearance, small knee bend, heel peels off first.
8. **Bob the body ~3% of its height:** lowest at contact, highest at passing. Move the head,
   arms and load with it as one block.
9. **A held load stops the arm swing.** Arms wrapped around a heavy object stay locked to it.
   The object rides on the torso and tilts only a few degrees.
10. **Lean back against a load in front of you.** Shoulders sit behind the hips. The weight line
    goes from the load, through the hips, to the standing foot.

### Prompt snippet for Claude
> Animate weight by treating the torso and hips as one heavy mass and the arms, hands, head and
> props as light parts. The heavy mass moves slowly (10–12 frames, ease-in-out) and light parts
> move fast (3–5 frames). Before any effort the torso sinks and curls toward the target over ~0.3 s,
> then the arm makes a fast ease-out move from that low pose while the torso leans back the
> opposite way to counterbalance. Hold the extended pose for ~0.4–0.5 s with a few pixels of drift,
> release the arm in ~3 frames, and let the torso pop upright and then settle over ~9 frames,
> arriving last. For a loaded walk carrying a heavy box against the chest: 1.0 s per cycle,
> 0.5 s per step, short stride, low heel-first foot lift and a small knee bend. The body bobs ~3%
> of its height (lowest at contact, highest at passing) with the head, arms and box moving as one
> locked block. The arms don't swing, the upper body leans slightly back behind the hips, and
> the box tilts only a few degrees.
