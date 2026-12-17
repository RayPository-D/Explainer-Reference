# Character Rig Logic: building a flat character so it moves cleanly

How to cut up and rig a flat vector character so that joints, hands and head turns still look
drawn when they move. Unlike the other topics, this one doesn't come from a reference clip. It
comes from **production corrections** made while animating a flat vector character. Each section
says what goes wrong, why, and what fixes it.

The numbers are for a character whose face is about **140 px wide** and whose sleeve (upper arm) is
about **67 px wide**. Scale them to your own character.

---

## 1. Joints must stay one continuous limb

**What looked wrong:** when the arm bent, the elbow broke. Sometimes the round end of the upper
sleeve poked out past the cuff. At other times a notch opened up, or the forearm came out of one
corner of the sleeve instead of its middle. At the wrist, the hand looked stuck on.

**Why:** the pivots were placed by eye and were **15–25 px away** from where the drawn pieces
actually meet. The original cuff shape was also wider than the forearm (78 px against 55 px) and
angled about 5° differently. Both are invisible in the rest pose and obvious as soon as a joint bends.

**What fixed it:**

- **Take each pivot from the geometry, not by eye.** A limb drawn as a capsule (two parallel sides
  with round ends) bends at the **center of its round end cap**. That center is the midpoint between
  the two points where the side lines end. Use it for the shoulder, elbow and wrist on both arms.
- **Center the piece that covers the joint on that pivot.** The cuff (the sleeve piece that rides
  on the forearm) is rebuilt as a snug tube:
  - its back end is a **semicircle centered on the elbow pivot**, with a radius equal to the upper
    sleeve's half-width (33.6 px here), so the outside of the bend stays one smooth curve at any angle;
  - its opening is **centered on the forearm's own axis** and is only **~5 px wider than the forearm**
    on each side (66 px opening for a 55 px forearm), so the forearm always comes straight out of the
    middle.
- **The inside of the bend can crease.** A sharp V on the inner side of the elbow is fine and looks
  right. Only the outer side has to stay round.
- **Wrists taper.** A hand drawn for a new pose starts with a **rounded wrist end whose radius about
  equals the forearm's end cap** (~21–22 px here) and only then widens into the palm. Its origin sits
  exactly on the wrist pivot, and its long axis follows the forearm.

---

## 2. Hand pose swaps

**What looked wrong:** the hanging, relaxed hand from the drawing was simply rotated up into a wave
or a presenting gesture. It "doesn't make any sense": a relaxed hand pointing at the sky.

**What fixed it:** the hand **changes shape to fit the gesture**, and the swap is hidden in the motion.

| Moment | Hand shape |
|---|---|
| Arms at rest, walking in | the hand as drawn (relaxed, hanging) |
| Wave | open palm, fingers up, thumb toward the head |
| Presenting something | open palm, fingers pointing toward the thing |
| Putting or dropping something | open hand reaching toward it |
| Ta-da | open palms on both sides |

- **Swap during the fastest part of the move**, never during a hold. For example, the wave hand
  swaps in at 0.97 s, in the middle of a 0.85 → 1.10 s raise.
- **Ease the new hand in:** it grows from **82% to 100% over ~0.1 s** (3 frames, ease-out), so the
  swap reads as part of the motion instead of a cut.
- **Match the size of the drawn hand.** Measure wrist-to-fingertip on the original (107 px and
  120 px here, because the two hands were drawn differently) and scale the new hand **about the wrist
  pivot** to match. An open hand drawn "by feel" came out ~20% too small.
- **Same style as the drawing:** solid skin color, no outline, at most one coral crease line on the
  palm. Extra small lines near the finger bases read as a little face, so leave them out.
- **Mirror the hand for the other arm** (`scale(-1, 1)`), so the thumb is always on the correct side.

---

## 3. 3/4 head turn: morph, don't slide

**What looked wrong:** sliding the eyes, glasses and mouth to one side while the hair stayed still
(the front-view trick in [Face Angle Logic](face%20angle%20logic.md)) left an empty patch of cheek and
read as a mask sliding over the head. That's fine for a tiny glance, but not for a real look to the side.

**What fixed it:** move the points of the face, features and fringe by different amounts, so the
head looks turned while its outline stays the same. For a look to the right:

| Part | What it does | Amount (face ≈ 140 px wide) |
|---|---|---|
| Eyes, brows, glasses, mouth | shift toward the look, **foreshortened**: full shift on the near side, **0 at the far face edge** | up to 19 px (~14%) |
| Far eye and far lens | get narrower as a result | lens 47 → ~35 px |
| Nose | shifts with the features, plus a few px more at the tip (it sticks out) | +4 px at the tip |
| Jaw and chin | swing toward the look; the top of the face doesn't move | **~7 px (~5%) only** |
| Hair parting | moves toward the look | ~16 px (~11%) |
| Near-side fringe | falls further over the cheek to cover the gap | ~14 px (~10%) |
| Outer hair outline | **does not move at all** | 0 |
| Near glasses arm | fades out (it goes behind the cheek) | opacity 1 → 0 |

- **Subtle wins.** A first version swung the chin 18 px (~13%), and that was "a bit much". About 5%
  of the face width was right.
- **Keep the outline pinned.** Draw a static copy of the near fringe underneath the moving one, so the
  silhouette can never shrink, and give outer edge points zero movement.
- **Timing still follows Face Angle Logic:** 0.3–0.4 s ease-in-out, pupils lead by ~2 frames, and
  the fringe and parting follow 1–2 frames after the face.
- **Implementation:** parse each path into absolute points and move every point with a smooth
  weight (by distance from the far edge, by height for the jaw), then blend from the front pose
  (0) to the turned pose (1). The front view must be the original drawing, untouched.

---

## 4. One gesture per pose

**What looked wrong:** the ending had one arm thrust straight up and the other stuck out sideways.
Each arm made sense on its own, but together they read as "raising a hand in class" rather than "ta-da".

**What fixed it:**

- **Both arms make the same gesture.** For a ta-da, open them **symmetrically**: upper arms ~35°
  below horizontal, elbows softly bent, forearms ~30° above horizontal, open palms to the viewer.
- **Both arms move together:** the same quick reach (~0.25 s ease-out) and settle (~0.25 s).
- **Keep hands clear of on-screen UI.** If a hand lands on a card, angle the forearms up instead of
  moving the card.
- **Check the pose as a silhouette.** If you can't tell what the gesture is from the outline, change it.

---

## 5. Talking mouth: one connected smile

![Talking mouth: lower lip bends, teeth fill the opening](previews/character-rig-talking-mouth.gif)

This applies to any flat character whose artwork has only a closed mouth (an upper lip shape and a
lower lip shape).

**Two common mistakes:**

1. **Stretching the closed lips** taller and narrower in time with the syllables. That reads as
   wobbling lips, not as talking.
2. **Moving the lower lip down as a separate piece**, with a dark mouth and a band of teeth in the
   gap. Skin shows at the corners and the lips come apart, which doesn't look like a real mouth.

**What works:** the mouth stays **one lip-coloured shape** and opens like a smile.

| Part | What it does |
|---|---|
| Upper lip | stays exactly as drawn |
| Lower lip | **bends** down in the middle; its corners stay **pinned** to the upper lip's corners (weight 1 at the centre, 0 at the corners) |
| Opening | filled entirely with **white teeth**, from the upper lip's bottom edge to the lower lip's top edge. No dark mouth and no skin gap |
| Closed-mouth line | fades out over the first ~1/3 of the full opening, and back in as the mouth closes |
| Chin crease (if drawn) | moves down with the jaw (~85% of the lip drop), so the lip never covers it |

- **Subtle:** the drop peaks at **~17% of the mouth width** (for example 7 px on a 42 px-wide mouth).
- **Syllables:** open and close at ~4–5 per second, with some full closes, and vary the size slowly
  for louder and softer phrases. Use **√(syllable)** for the opening so mid syllables still read as
  open while the peak stays small.
- **Tuck the teeth under the lips:** extend the teeth slightly (~2–3% of the mouth width) under each
  lip edge, so no skin line can show where they meet.
- **Follow the head turn:** the bent lip and the teeth go through the same 3/4 warp as the other features.

---

## 6. A big arm raise flows: drag, follow-through, soft settle

![Arm raise: one stiff swing vs. drag and soft settle](previews/character-rig-fluid-raise.gif)

This applies to any large limb move where the forearm swings through a big angle (~90° or more), for
example lifting a hanging arm into a presenting pose.

**What looked wrong:** the arm came up "snappy and stiff". It swung up in ~0.4 s with an ease that
starts at full speed, the elbow and wrist were only 1–3 frames behind the shoulder, so the whole arm
moved like one rigid stick, and it stopped dead on the pose and then froze.

**What fixed it:** the same pose, the same end point, but each joint moves on its own beat.

| Phase | What happens | Example values (30 fps) |
|---|---|---|
| Anticipation | the shoulder dips the *opposite* way before the lift | ~2–3° over ~0.2 s |
| Sweep | a slow start, then a smooth ease out; about **twice** as long as the snappy version | ~0.7–0.8 s for a ~110° forearm swing, `cubic-bezier(0.45, 0, 0.25, 1)` |
| Overlap | each joint starts and lands later than its parent | elbow ~2–3 frames (0.08 s), wrist ~5 frames (0.16 s) behind the shoulder |
| Drag | while the forearm swings up, the hand trails and bends back the other way | it falls out of the lag above; add a few degrees of extra bend if needed |
| Follow-through | the joints pass the pose, the hand furthest | overshoot ~4° shoulder, ~7° elbow, ~9° wrist |
| Settle | 2 smaller swings back, each ~⅓ of the last, ~0.3 s apart | at rest ~0.8 s after arriving |
| Alive hold | it never locks; a slow sway runs down the chain, each joint a little later | 1–2° per joint, phase offset ~0.25 s per joint |

- **The ease is what makes it snappy.** An ease that leaves at full speed (`cubic-bezier(0.2, 0.8, …)`)
  on a big rotation reads as a jerk. Use it for small, quick moves, not for a whole-arm raise.
- **Lag is what makes it fluid.** With 1–3 frames between joints the arm moves as one block; with
  ~2–3 frames per joint *down the chain* (elbow, then wrist ~twice as late) it bends like an arm.
- **The tip overshoots most and settles last,** because it rides on every rotation above it
  (see [Joint Motion Logic](Joint%20Motion%20Logic.md), "the end of the chain travels furthest").
- **React to what the hand presents.** When something appears at the hand (a bubble, a prop), lift
  the palm 2–3° to "receive" it, spread over the same joints with the same lag.
- **Check it with the tip's speed.** Plot how far the fingertip moves each frame. A fluid raise gives
  one smooth hump (a dip just before it for the anticipation) and small wiggles in the settle. A snap
  shows a jump to top speed in 1–2 frames and then a flat zero.

---

## Rules (use these when animating)

1. **Pivot = the center of the drawn joint's end cap**, measured from the path, never placed by eye.
2. **Any piece covering a joint is centered on that pivot:** a round back with the limb's half-width
   radius, and an opening centered on the next limb's axis that is only ~5 px wider than that limb.
3. **Outer side of a bend is round, inner side may crease.** No poking ends, notches or gaps.
4. **Hands taper in from the wrist** (a round wrist end ≈ the forearm's end radius), with their
   origin on the wrist pivot.
5. **Hands change shape with the gesture.** Swap during the fast part of the move and pop the new
   hand in over ~3 frames (82% → 100%).
6. **Swapped hands match the drawn hand's size,** scaled about the wrist and mirrored for the other arm.
7. **A side look is a 3/4 morph:** foreshorten the features toward the far edge, swing the chin
   ~5% of the face width, move the parting and let the near fringe cover the cheek, keep the outer
   hair outline fixed, and hide the near glasses arm.
8. **Keep distortion subtle.** The front pose is the untouched drawing; the turned pose changes the
   face outline only a little.
9. **One clear gesture per pose.** Celebrations and presentations are symmetric and both arms move
   together; hands stay clear of UI.
10. **Before exporting, check every joint at its tightest bend** and every pose as a silhouette.
11. **A talking mouth is one connected smile:** the upper lip stays, the lower lip bends down with its
    corners pinned, white teeth fill the opening (no dark gap, no separated lips), the seam line fades
    out, and the chin crease moves with the jaw. Never just stretch the closed lips.
12. **A big arm raise flows, it doesn't snap:** a small opposite dip first, a slow-in sweep about twice
    as long as a quick snap (~0.7–0.8 s for ~110°), elbow ~0.08 s and wrist ~0.16 s behind the
    shoulder so the hand drags, an overshoot that grows toward the tip, two shrinking settle swings,
    then a slow sway down the chain so the arm never locks.

### Prompt snippet for Claude
> Rig the flat character with pivots measured from the artwork: each pivot is the center of the
> limb's round end cap, never estimated. Rebuild any cuff or overlapping piece so its back is a
> semicircle centered on the elbow pivot (radius = the upper limb's half-width) and its opening is
> centered on the forearm's axis, ~5 px wider than the forearm. The outer side of every bend stays
> round, and there are no gaps or poking ends. Hands taper in from a rounded wrist end on the wrist
> pivot. Swap hand shapes to fit each gesture (open palm for a wave, present or ta-da) during the
> fastest part of the move, popping in from 82% to 100% over ~3 frames, scaled to match the drawn
> hand. For side looks, morph instead of sliding: features shift up to ~14% of the face width and
> foreshorten to 0 at the far edge, the chin swings ~5%, the parting moves ~11%, the near fringe
> covers the cheek, the outer hair outline stays fixed, and the near glasses arm hides. Make every
> pose one readable, symmetric gesture, and check all joints at their tightest bend before export.
> When the character talks, keep the mouth one connected smile: the upper lip stays as drawn, the
> lower lip bends down in the middle (up to ~17% of the mouth width) with its corners pinned to the
> upper lip, white teeth fill the whole opening with no dark gap, the closed-mouth line fades out, and
> any chin crease moves down with the jaw. Drive it with √(syllable) at ~4–5 syllables per second.
> For a big arm raise, never use one stiff swing: dip the shoulder 2–3° the opposite way first, then
> sweep over ~0.7–0.8 s with `cubic-bezier(0.45, 0, 0.25, 1)`, with the elbow ~0.08 s and the wrist
> ~0.16 s behind the shoulder so the hand drags on the way up. Overshoot ~4° / 7° / 9° (shoulder /
> elbow / wrist), settle with two smaller swings ~0.3 s apart, then keep a 1–2° sway running down the
> chain so the arm never freezes. Lift the palm 2–3° when something appears at the hand.
