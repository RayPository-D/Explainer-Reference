# Human Motion Logic

A reference library of **movement logic** for 2D / flat-style character and motion-graphics
animation. Each topic is a `.md` file that breaks reference clips down frame by frame into
mechanics only: what moves, where, how far, how fast and in what order. Each one ends with
**Rules** to act on and a **Prompt snippet** you can paste to Claude to reproduce the motion.

## Topics

| Logic | What it covers | Clips |
|---|---|---|
| [Face Angle Logic](face%20angle%20logic.md) | Head turns: the head shape stays, features slide as a group, the nose hooks, the ear hides, hair settles late | 2 |
| [Joint Motion Logic](Joint%20Motion%20Logic.md) | Limbs as parented chains rotating at joints, props locked to hands, walk cycle, reaches | 2 |
| [Body Weight Logic](Body%20Weight%20Logic.md) | Heavy torso vs light limbs, sink before effort, counterbalance, loaded walk with a box | 2 |
| [Transition & Pop-Out Logic](Transition%20Pop%20Out%20Logic.md) | Scene transitions with bridge objects, dot → overshoot → settle pops, staggering, slide-ins | 1 |
| [Smooth Pacing Logic](Smooth%20Pacing%20Logic.md) | Switching scenes at peak speed, fast arrival + long settle, no dead frames, seamless loops | 1 |

## File layout

For every topic `<Name>`:

- `<Name>.md`: the written logic (core idea, timing table, per-clip breakdown, rules, prompt snippet)
- `<Name> N.mp4`: the reference clip(s)
- `<Name> N - frames.png`: every-frame sheets of the key moves (numbers on frames = time in
  hundredths of a second)

## How to use

- **Animating by hand:** read the **Rules** section of the topic you need.
- **Animating with Claude:** paste the **Prompt snippet** at the bottom of the file, or point
  Claude at this repo and name the topic.
- **Adding a topic:** use the `learn-animation-logic` skill with reference links. It downloads
  the clips, makes frame sheets and writes a new `.md` in the same format. Then add a row to the
  table above.

## Possible next topics

- Facial acting: blinks, expression changes, lip sync
- Idle / breathing loops
- Anticipation and follow-through
- Hand pose swaps
- Full-body turnarounds
- Run, jump and stop
- Text and UI motion
- Camera moves (push-in, parallax, shake)

> The reference clips come from Pinterest and belong to their original creators. They are kept here
> only as study references.
