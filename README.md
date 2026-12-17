# Human Motion Logic

A reference library of **movement logic** for 2D / flat-style character and motion-graphics
animation. Each topic is a `.md` file that breaks reference clips down frame by frame into
mechanics only: what moves, where, how far, how fast and in what order. Each one ends with
**Rules** to act on and a **Prompt snippet** you can paste to Claude to reproduce the motion.

## The references

All the clips are flat, vector-style explainer and character animations (from Pinterest). They
share one look: simple shapes, solid colours, no shading, and characters built from a few rigid
pieces. That style hides nothing, so every bit of "life" has to come from **how things move**:
timing, easing, joints and weight. That's exactly what this repo studies.

| Reference | What's in it |
|---|---|
| `Smooth Pacing Logic 1.mp4` | A looping explainer: a portrait card + coin, then a bar chart + coin, in a 3.6 s cycle |
| `Joint Motion Logic 1.mp4` | A girl tilting a phone and giving a thumbs-up |
| `Joint Motion Logic 2.mp4` | A walk cycle, a person raising a phone to their ear, a close-up walk |
| `Body Weight Logic 1.mp4` | A man at a desk leaning over to flip a laptop open, then sitting up to type |
| `Body Weight Logic 2.mp4` | A woman walking while hugging a heavy box |
| `face angle logic 1.mp4` / `2.mp4` | Head turns, front view (guy with glasses) and 3/4 view (girl with a mug) |
| `Transition Pop Out Logic 1.mp4` | A 100 s lab explainer full of scene transitions and pop-out bubbles |

## What I like about them

The GIFs below are cut straight from the reference clips (in [`previews/`](previews)). Each section
says what to look for, then links to the full breakdown.

### Smooth pacing

![Smooth pacing: one full cycle](previews/smooth-pacing-cycle.gif)

- **The screen never stops.** There are 0 still frames in the whole loop. When the main thing
  settles, something small (the coin spin, the arrow drawing on) is already moving.
- **Scenes switch at full speed.** The card accelerates down and out, and the chart appears on the
  very next frame. Speed carries your eye across the change, so it never feels like a cut.
- **Fast in, long settle.** Things arrive quickly, then spend about twice as long easing into place.
  It feels calm without feeling slow.
- **One direction of flow.** Everything leaves downward and enters from the top, so the loop reads
  as one continuous stream and joins up seamlessly.

Full breakdown: [Smooth Pacing Logic](Smooth%20Pacing%20Logic.md)

### Joints

![Joint motion: phone tilt and thumbs-up](previews/joint-phone-thumbs-up.gif)
![Joint motion: walk cycle and phone raise](previews/joint-walk-and-reach.gif)

- **Limbs rotate, they never slide.** Every piece turns around its joint (shoulder, elbow, wrist,
  hip, knee, ankle), so the arm stays connected and reads as a real arm.
- **Children ride on parents.** Turn the shoulder and the forearm, hand and phone all swing along.
  The phone is locked to the hand, so it tilts exactly as much as the wrist.
- **The tip travels furthest.** A small wrist turn swings the top of the phone a lot while the grip
  barely moves. That little lever makes it feel physical.
- **The reach has an order.** Shoulder lifts, elbow folds, wrist sets the phone, then the head tilts
  to meet it a few frames later.
- **The walk is clean and readable:** a step every ~0.5 s, the knee bends ~90° as the leg passes,
  and the free arm swings against the legs.

Full breakdown: [Joint Motion Logic](Joint%20Motion%20Logic.md)

### Body weight

![Body weight: lean, lift the lid, release](previews/body-weight-lean-lift.gif)
![Body weight: walking with a heavy box](previews/body-weight-loaded-walk.gif)

- **Heavy body, light limbs.** The torso moves slowly and late; the arm snaps in a few frames.
  That contrast alone tells you how heavy each part is.
- **Sink before the effort.** He curls down over the desk first, and the fast lift comes out of that
  low pose.
- **Counterbalance.** As the arm swings out left, the torso leans back right instead of following.
- **The torso lands last.** After the arm drops, the body pops up and then takes ~3× longer to settle.
- **The box changes the whole walk.** Arms locked around it, short low steps, a small bob and a
  slight lean back. You can feel the weight without any squash and stretch.

Full breakdown: [Body Weight Logic](Body%20Weight%20Logic.md)

### Face angle

![Face angle: front view turns](previews/face-angle-front.gif)
![Face angle: 3/4 view turns](previews/face-angle-three-quarter.gif)

- **The head shape stays, the face slides.** The skull outline barely changes; the eyes, glasses,
  nose and mouth slide together as one group. Cheap to animate, and it still reads as a turn.
- **The nose tells the angle.** A straight line from the front, bending into a hook that points the
  way she's facing.
- **Ears hide on the turning side,** and hair settles a frame or two after the face.
- **Calm timing:** ~0.3–0.4 s per turn, eased in and out, with a tiny lift of the head on the way.

Full breakdown: [Face Angle Logic](face%20angle%20logic.md)

### Transitions & pop-outs

![Transition: push past into the lab](previews/transition-push-past.gif)
![Pop-out: notification bubbles opening into video-call cards](previews/pop-out-bubbles-to-cards.gif)
![Transition: search bar shrinks to a circle that fills the frame](previews/transition-circle-reveal.gif)

- **Nothing appears from nothing.** Every new element grows out of something already there: a dot,
  the frame edge, another object or the previous scene. No hard cuts.
- **A bridge object carries each transition.** A shelf becomes a wipe, a screen pulls back into a
  monitor, a search bar shrinks to a circle that grows to become the next background.
- **Pops are dot → overshoot → settle.** Bubbles grow past full size (~120–130%), snap back, and
  send out a ripple ring.
- **Elements change role instead of vanishing.** A notification bubble opens into a card, then
  shrinks into a small connector dot on its edge.
- **Room first, then content.** The scene scales down before something new pops in, and the text
  inside a card arrives just after the card lands. Pops are staggered ~0.3–0.5 s apart.

Full breakdown: [Transition & Pop-Out Logic](Transition%20Pop%20Out%20Logic.md)

### Character rig (learned in production)

This topic has no reference clip. It collects corrections made while animating a flat vector
character, i.e. the things that only show up once your own drawing starts moving.

- **Joints are measured, not guessed.** Each pivot is the center of the drawn limb's round end cap.
  Pivots placed by eye were 15–25 px off and broke the elbow on the first bend.
- **Sleeves are built around the joint.** The cuff's back is a semicircle on the elbow pivot, and
  its opening is centered on the forearm, only ~5 px wider. The outside of the bend stays round,
  with no notches, gaps or poking ends.
- **Hands change shape with the gesture.** A relaxed hanging hand rotated into a wave makes no
  sense. Swap to an open palm during the fast part of the move, at the drawn hand's size.
- **A side look is a 3/4 morph, not a slide.** The features foreshorten, the chin swings a little
  (~5% of the face width), and the near fringe covers the cheek while the outer hair outline stays fixed.
- **One gesture per pose.** A ta-da uses both arms symmetrically, not one arm up and one arm out.

![Character rig: talking mouth as one connected smile](previews/character-rig-talking-mouth.gif)

- **A talking mouth is one connected smile.** The lower lip bends down with its corners pinned to
  the upper lip, and white teeth fill the opening. Stretching the closed lips, or dropping the lower
  lip as a separate piece, doesn't read as a real mouth.

![Character rig: a stiff arm swing vs. a raise with drag and a soft settle](previews/character-rig-fluid-raise.gif)

- **A big arm raise flows instead of snapping.** A small dip first, a slower slow-in sweep, the elbow
  and then the wrist landing later than the shoulder so the hand drags up, an overshoot that grows
  toward the fingertips, two shrinking settle swings, and a gentle sway after, so the arm never freezes.

Full breakdown: [Character Rig Logic](Character%20Rig%20Logic.md)

### Depth layering (learned in production)

Also from production, not a clip: objects that orbit or pass behind other objects.

![Depth layering: objects orbit and slide behind a central shape without popping](previews/depth-layering-orbit.gif)

- **Never sort by live depth.** Two overlapping objects swap places in one frame when their depths
  cross. Each object keeps its paint order from the artwork; depth only decides which side of the
  occluder it is on.
- **Going behind is a gradual move, not a cut.** The occluder's edge sweeps across the object (a clip
  that grows with depth) instead of the object vanishing in one frame.
- **Thin path lines go under everything that rides them,** so they never pop over a passing object.

Full breakdown: [Depth Layering Logic](Depth%20Layering%20Logic.md)

## File layout

For every topic `<Name>`:

- `<Name>.md`: the written logic (core idea, timing table, per-clip breakdown, rules, prompt snippet)
- `<Name> N.mp4`: the reference clip(s)
- `<Name> N - frames.png`: every-frame sheets of the key moves (numbers on frames = time in
  hundredths of a second)
- `previews/*.gif`: short looping cuts of the moments described above

`Character Rig Logic.md` and `Depth Layering Logic.md` are the exceptions: they come from production
corrections, not clips, so they have no `.mp4` or frame sheets. Their preview GIFs are cut from the
corrected animation instead, and every new production rule gets one.

## How to use

- **Animating by hand:** read the **Rules** section of the topic you need.
- **Animating with Claude:** paste the **Prompt snippet** at the bottom of the file, or point
  Claude at this repo and name the topic.
- **Adding a topic:** use the `learn-animation-logic` skill with reference links. It downloads
  the clips, makes frame sheets and writes a new `.md` in the same format. Then add a section
  (and a preview GIF) to **What I like** above.

## Possible next topics

- Facial acting: blinks, expression changes, lip sync
- Idle / breathing loops
- Anticipation and follow-through
- Hand pose library (more shapes beyond the open palm in Character Rig Logic: pointing, thumbs-up, holding)
- Full-body turnarounds
- Run, jump and stop
- Text and UI motion
- Camera moves (push-in, parallax, shake)

> The reference clips and the preview GIFs cut from them come from Pinterest and belong to their
> original creators. They are kept here only as study references.
