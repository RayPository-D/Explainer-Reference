# Depth Layering Logic: objects that pass in front of and behind each other

How to layer flat objects that circle something (papers orbiting a globe, moons around a planet,
icons around a logo) so that they never jump or flicker as they move. Like
[Character Rig Logic](Character%20Rig%20Logic.md), this topic comes from **production corrections**,
not from a reference clip. Here they come from a 10 s, 1920×1080, 30 fps explainer in which a globe
rises up, two orbit rings spin around it, and eight papers ride the rings.

![Papers orbit the globe; the stacked pair keeps its order and papers slide behind the globe's edge](previews/depth-layering-orbit.gif)

A flat SVG has no real depth: each object is simply drawn above or below the others. So every change
of drawing order is a **hard cut**: it happens between two frames, with no motion in between. The
rules below are about making those cuts invisible.

---

## 1. Don't sort by live depth

**What looked wrong:** two papers drawn stacked on top of each other rode the ring together. Around
5.4 s the back paper suddenly jumped in front of the other one: the pair "switched position" in a single frame.

**Why:** every frame, the items were sorted by their live depth (`z = sin θ` on the ring). The two papers
reached the front of the ring together, where `z ≈ 1` for both. Their depths crossed, the sort flipped,
and because they overlap, the flip was visible as a pop.

**What fixed it:** each item keeps a **fixed paint order**, taken from the order in the drawing. Depth
only decides which **side** of the globe an item is on (in front of it or behind it). The full sort key is
`(side, design order)`, never the raw depth value.

---

## 2. Going behind something is a gradual move, not a cut

**What looked wrong (risk):** moving an item to the layer behind the globe at the exact frame its
depth turns negative hides any part of it that overlaps the globe in one frame. One paper crossed while
it still overlapped the globe's edge by ~35 px.

**What fixed it:** the item stays in the layer above the globe and gets its **own clip**: everything
outside a disc centered on the globe. The disc's radius grows with how far back the item is:

```
hiddenRadius = globeRadius × smoothstep(0, 0.35, -z)    // 0 while in front, full size once well behind
```

At the crossing point the disc is tiny and sits at the globe's center, far from the paper, so nothing is
hidden yet. As the paper moves back, the disc grows until it matches the globe, and the globe's edge
**sweeps across the paper**. It reads as the paper sliding behind the globe.

This is also how the source artwork did it: the papers behind the globe in `character.svg` are clipped
along the globe's outline, not hidden in one piece.

---

## 3. Thin lines go under everything that crosses them

**What looked wrong:** the front half of the orbit line was drawn over papers that were behind the
globe. When a paper crossed to the front, the 2 px line over it vanished in one frame.

**What fixed it:** draw the orbit line **below all the riders**, both in front and behind. Its front
half still passes over the globe, which is all it needs to cover. A line is too thin to need its own
depth sorting.

---

## Rules (use these when animating)

1. **Paint order is fixed per object** (the order in the drawing). Never re-sort every frame by live depth.
2. **Depth picks a side, not a rank:** the sort key is `(in front of / behind the occluder, design order)`.
3. **An object changes side only where it overlaps nothing**, for example at the ends of an orbit.
   If it can't avoid an overlap, the change must be gradual.
4. **Hide gradually:** clip an object that goes behind something with a shape that grows with depth,
   so the occluder's edge sweeps across it instead of the object vanishing in one frame.
5. **Thin connectors (orbit lines, strings, rails) sit below every object that crosses them.**
6. **Before exporting, step through every frame where the drawing order changes** (log the order per
   frame) and check that nothing visible jumps.

### Prompt snippet for Claude
> Objects orbit or pass behind other objects. Give every object a fixed paint order from the drawing,
> and use depth only to decide which side of the occluder it is on: sort by (side, design order), never by
> raw depth, so overlapping objects never swap places. When an object goes behind the occluder, keep it
> in the front layer and clip it with the occluder's shape, scaled by how far back it is
> (smoothstep over the first ~35% of the depth), so the occluder's edge sweeps across it. Draw thin orbit
> lines below every object that rides them. Before export, log every frame where the drawing order changes
> and confirm that nothing visibly jumps there.
