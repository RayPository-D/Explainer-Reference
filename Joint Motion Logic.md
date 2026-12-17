# Joint Motion Logic: movement reference

How limbs move in both reference videos: rotating at joint anchors, with everything further
down the limb parented to that joint. Movement mechanics only.

Sources (in this folder):
- `Joint Motion Logic 1.mp4`: girl holding a phone and giving a thumbs-up, 3 s, 30 fps
- `Joint Motion Logic 2.mp4`: walk cycle, then a person at a desk raising a phone, then a
  close-up walk, 6 s, 24 fps
- `Joint Motion Logic 1 - frames.png`: every frame of the phone tilt and thumbs-up (1.10–1.66 s)
- `Joint Motion Logic 2 - frames.png`: every frame of the walk (0.00–0.95 s), the phone raise
  (3.20–3.62 s) and the close-up arm swing (2.62–3.58 s)
  (numbers on the frames = time in hundredths of a second)

---

## 1. The core idea: rotate at the joint, and children follow

Each limb is a **chain of rigid pieces**. Each piece rotates around an **anchor point at its
joint** and is **parented** to the piece above it:

```
torso (shoulder anchor)
 └─ upper arm        rotates at the SHOULDER
     └─ forearm      rotates at the ELBOW
         └─ hand     rotates at the WRIST
             └─ prop (phone)  locked to the hand, no rotation of its own

hips (hip anchor)
 └─ thigh            rotates at the HIP
     └─ shin         rotates at the KNEE
         └─ foot     rotates at the ANKLE
```

- Rotating a parent **carries every child with it**. Rotate the upper arm at the shoulder and
  the forearm, hand and phone all swing along on the same arc, keeping their own angles.
- A child can **add its own rotation on top** (bending the elbow while the shoulder also
  turns). The final pose = shoulder rotation + elbow rotation + wrist rotation, added down the
  chain.
- The pieces never stretch or slide apart. The joint point stays attached, and the piece only
  turns around it. The bend shows as a change of angle *at* the joint.
- A prop held in the hand is just the last child. It never moves independently, so it tilts
  exactly as much as the wrist does.

---

## 2. Timing and easing (both clips)

- Most moves are **eased in and out**: a slow start, the biggest per-frame change in the
  middle, then a slow settle. About **0.3–0.4 s** per move.
- The exception is the fast **reach** (the phone raise in video 2, section 4b). It covers most of the
  distance in about 0.15–0.2 s, then spends about 0.2 s settling. That's an **ease-out** curve: a
  fast start and a long soft landing.
- After a move the limb doesn't stop dead. It drifts a few degrees past or back, then settles
  (moving hold).

---

## 3. Video 1: phone arm and thumbs-up arm

### Phone arm (hand + phone act as one rigid unit)
- **0.00–0.66 s, idle sway:** the phone tilts slightly to the left, then back to upright.
  The **pivot is at the bottom of the phone where the hand grips it** (the wrist). The top of
  the phone travels much further than the bottom. The hand stays glued to the phone the whole time.
- **1.10–1.43 s, tilt out:** the phone and hand rotate about **15° counter-clockwise** around
  the wrist. The top of the phone swings left while the gripping hand barely moves.
  - Spacing: small changes 1.10–1.20, the biggest 1.20–1.36, then small again → ease-in-out,
    ~10 frames (0.33 s).
- **1.43–1.66 s, settle:** it rotates back a few degrees (to about 10°) and holds.
- The forearm under the hand follows the same direction, so the whole forearm-hand-phone chain
  swings as one piece.

### Thumbs-up arm
- **1.10 → ~1.45 s:** the hand moves **down and rotates** from the thumb pointing sideways to
  the thumb pointing up. The forearm rotates at the elbow (which is hidden behind the body),
  and the hand rides along at the end of it with its own small wrist turn.
- Same ease-in-out timing as the phone arm. Both arms move **at the same time**.

### Body
- The head and shoulders tilt slightly with the arm moves. It's a small rotation of the torso
  (the root parent), so both arms shift a little along with it.

> Note: the elbow of the thumbs-up arm is hidden by the body, so its exact pivot is inferred
> from how the forearm rotates.

---

## 4. Video 2

### a) Walk cycle (0.00–2.40 s, full figure)
- **The leg chain:** the thigh rotates at the hip, the shin at the knee, and the foot at the ankle.
- **Contact poses** (legs spread, both feet down): ~0.00 s, ~0.50 s, ~0.95 s.
  **Passing poses** (one leg swinging past the other): ~0.29 s, ~0.75 s.
  → **One step ≈ 0.45–0.5 s; a full cycle (two steps) ≈ 0.95 s** (about 11–12 frames per step at 24 fps).
- **At passing, the knee does the work:** the thigh swings forward from the hip while the
  knee bends sharply (about 90°), so the shin hangs back. The **foot trails behind the shin**,
  toes pointing down. Then the knee straightens to reach forward for the next contact.
- **The phone arm stays locked:** the elbow stays bent at ~90° with the forearm forward,
  holding the phone. Only a small rotation at the shoulder moves it, so the forearm, hand and phone
  ride along unchanged.
- **The free arm swings from the shoulder**, opposite to the legs (it swings back when the
  same-side leg goes forward). It's almost straight, with a slight elbow bend.

### b) Phone raise at the desk (3.20–3.62 s)
- **3.25–3.29:** the hand enters from below. The upper arm rotates up from the shoulder.
- **3.33:** the forearm is low and the phone is almost **horizontal**.
- **3.37:** one frame later the forearm has rotated up at the elbow and the phone is
  **vertical**. The phone turned as far as the hand did, because it's locked to the hand.
- **3.41–3.45:** the hand reaches the ear.
- **3.45–3.62:** **settle.** The phone tilts a few degrees and comes to rest. The **head tilts
  toward the phone** to meet it, starting about 3–4 frames after the hand arrives.
- Timing: the main travel is ~5 frames (~0.2 s), with big spacing at the start, and the settle is ~4–5
  frames → **ease-out**.
- Chain order: the shoulder lifts the whole arm, the elbow folds the forearm up, the wrist sets the
  phone's angle, then the head reacts last.

### c) Close-up walk, arms (2.62–3.58 s)
- **Phone arm:** the elbow is bent ~90° and the forearm points forward. As the upper arm rotates
  slowly at the shoulder, the **forearm keeps its angle** and simply travels with the upper arm.
  That's parenting: the child rides on the parent's rotation.
- **Free arm:** it hangs from the shoulder and swings slowly from angled back to vertical over
  ~1 s, with the forearm and hand following as one nearly straight piece.

> Note: at this resolution I can't confirm whether the forearm lags the upper arm by a
> frame or two during the arm swings.

---

## Rules (use these when animating)

1. **Build limbs as parented chains:** torso → upper arm → forearm → hand → prop, and
   hips → thigh → shin → foot.
2. **Put each piece's anchor point exactly on its joint** (shoulder, elbow, wrist, hip, knee,
   ankle) and only rotate it there. Never move a child piece by sliding it. "Exactly" means
   measured: the anchor is the center of the drawn limb's round end cap. In production, anchors
   placed by eye were 15–25 px off and broke the elbow as soon as it bent. Any sleeve or cuff over a
   joint must be centered on that anchor too. See [Character Rig Logic](Character%20Rig%20Logic.md).
3. **Animate from the root out:** first the parent rotation (shoulder or hip) for the big
   arc, then the child rotations (elbow or knee, then wrist or ankle) for the bend and the final angle.
4. **The end of the chain travels furthest.** A 15° wrist turn moves the top of a phone a lot
   while the grip barely moves.
5. **Props are locked children of the hand.** They inherit every rotation and have none of their
   own.
6. **Timing:** ~0.3–0.4 s per move with ease-in-out (`cubic-bezier(0.45, 0, 0.55, 1)`). For quick
   reaches, use ~0.2 s of travel plus ~0.2 s of settle with ease-out (`cubic-bezier(0.2, 0.8, 0.3, 1)`).
7. **Settle, don't stop.** End each move with a few degrees of drift back, then hold.
8. **Walk:** a step every ~0.45–0.5 s (cycle ≈ 0.95 s). The knee bends ~90° at passing, the foot
   trails behind the shin, and the free arm swings opposite the same-side leg.
9. **A bent arm holding something keeps its elbow angle** while the shoulder moves it.
10. **Things further from the action react last.** The head tilts to meet the phone 3–4
    frames after the hand arrives.

### Prompt snippet for Claude
> Rig each limb as a parented chain with the anchor point on each joint: torso → upper arm
> (shoulder) → forearm (elbow) → hand (wrist) → held prop, and hips → thigh (hip) → shin
> (knee) → foot (ankle). Measure each anchor from the artwork (the center of the limb's round end
> cap), never estimate it. Only rotate pieces around their own anchors, so rotating a parent
> carries all its children along the same arc while each child can add its own rotation on top.
> Props are locked to the hand. Animate the parent rotation first, then the child bends. Moves take
> ~0.3–0.4 s with ease-in-out. Fast reaches use ~0.2 s ease-out travel plus a ~0.2 s settle.
> End every move with a few degrees of drift, then hold. Walk: one step per ~0.5 s, knee bends
> ~90° at passing, the foot trails the shin, and the free arm swings opposite to the legs.
