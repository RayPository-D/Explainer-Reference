# Face Angle Logic: movement reference

How the face moves in both reference videos. Movement mechanics only.

Sources (in this folder):
- `face angle logic 1.mp4`: guy with glasses, front view, 25 fps
- `face angle logic 2.mp4`: girl with coffee mug, 3/4 view, ~33 fps
- `face angle logic 1 - frames.png`: every frame of one head turn (1.40–2.16 s)
- `face angle logic 2 - frames.png`: every frame of two head turns (0.90–1.47 s and 2.52–3.09 s)
  (numbers on the frames = time in hundredths of a second)

---

## 1. Smooth and slow, never snappy

- One head turn takes about **0.3–0.4 s** (≈8–10 frames at 25 fps, ≈12 frames at 33 fps).
- Every turn is **eased in and eased out**: it starts slowly, moves fastest in the middle, then
  slows down and settles into the new position. There is no hard stop.
  - Guy (1.48 → 1.84 s): the first frames barely move, the big shift happens around
    1.60–1.72, then the last frames make tiny adjustments into place.
  - Girl (1.00 → 1.35 s and 2.55 → 2.95 s): the same curve, spread over slightly more frames.
- Between turns the face **holds** a pose for a while before the next turn. The motion is calm:
  turn, settle, hold, turn.
- Ease: use ease-in-out (e.g. `cubic-bezier(0.45, 0, 0.55, 1)` or a sine in-out). Avoid linear
  and avoid snapping.

---

## 2. Guy: the head shape stays, the inside of the face moves

The outline of the head (skull, jaw, neck) stays the same shape and almost the same position.
Only the **features inside the face** move to show the angle.

**Looking slightly left:**
- Both eyes (and the glasses) slide left together.
- The nose and mouth slide left too.
- The pupils sit toward the left side of the eyes.
- The face features end up closer to the left edge of the head, with more empty cheek space
  on the right.

**Looking slightly right:** the exact mirror. Eyes, glasses, nose and mouth all slide right,
and the empty cheek space is on the left.

**Details that sell it:**
- All the features move **as one group**, at the same time and with the same ease. Nothing
  slides on its own.
- The pupils travel a little further than the eyes (they lead toward the edge of the eye).
- The ears stay attached to the head outline. As the features slide away from an ear, that ear
  shows a bit more. On the side they slide toward, the glasses' arm pokes out past the head edge.
- The hair mass shifts only slightly, much less than the features. The head shape doesn't
  rotate. The face rides on top of it.
- During the turn the whole head rises a few pixels and settles back down when the turn ends,
  so it moves on a gentle arc instead of a flat line.

---

## 3. Girl: the profile changes with the angle

Same principle (the head silhouette stays, the features slide), plus the side-view details change.

**Nose:**
- Facing front: the nose is **just a straight vertical line**.
- Turning to a side: the nose line **bends into a hook and sticks out** toward the direction she's
  facing. The more she turns, the further it sticks out.
- Going back to front, the hook flattens back into a straight line.

**Ears:**
- When she turns toward a side, **the ear on that side disappears**, because from that angle it
  would be behind the head.
- The ear on the opposite side stays visible (with the earring) at the edge of the head.

**Eyes and mouth:**
- Both eyes slide toward the side she's facing. The eye on the far side gets closer to the
  edge of the face.
- The mouth slides the same direction, staying under the nose.

**Hair:**
- The hair silhouette stays mostly fixed. The front strand and side hair shift slightly with the
  turn and settle a frame or two after the face does (a little follow-through).

---

## Rules (use these when animating)

1. **Keep the head silhouette fixed.** Don't rotate or redraw the skull shape for small turns.
2. **Slide the features as one group** (eyes, brows, glasses, nose, mouth) toward the look
   direction: about 10–20% of the head width for a slight turn, more for a 3/4 view.
3. **Pupils lead slightly** toward the look direction, inside the eyes.
4. **The nose shows the angle:** a straight line at front, a hook pointing toward the
   direction faced when turned, with a bigger hook for a bigger turn.
5. **Ears react to the angle:** the ear on the turning side hides (or shrinks). The other ear
   stays visible or shows more.
6. **Accessories follow the face:** glasses move with the eyes, and the arm of the glasses
   pokes past the head edge on the turning side.
7. **Timing:** 0.3–0.4 s per turn, ease-in-out, then hold the pose before the next turn.
8. **Small arc:** lift the head a few px during the turn and settle it at the end.
9. **Hair follows late:** loose hair settles 1–2 frames after the face stops.

### Prompt snippet for Claude
> Animate head turns using 2D feature-sliding: the head silhouette stays fixed, and the eyes,
> brows, glasses, nose and mouth slide together as one group toward the look direction
> (~10–20% of head width; pupils lead slightly). At front view the nose is a straight line;
> when turned it bends into a hook pointing the way the face is facing. The ear on the turning
> side hides, and the opposite ear stays visible. Each turn takes 0.3–0.4 s with smooth
> ease-in-out, rises a few px on a small arc, then holds. Loose hair settles 1–2 frames after
> the face.
