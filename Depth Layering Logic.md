# Depth Layering Logic: objects that pass in front of and behind each other

How to layer flat objects that move in depth: things that circle a central object, pass behind a
character, or cross each other. The goal is that they never jump or flicker as they move. Like
[Character Rig Logic](Character%20Rig%20Logic.md), this topic comes from **production corrections**,
not from a reference clip.

![Objects orbit a central shape: overlapping objects keep their order and slide behind its edge](previews/depth-layering-orbit.gif)

Words used below:
- **occluder:** the object that others pass behind (a planet, a product, a character's body);
- **riders:** the objects that move around or past it (cards, icons, moons, particles);
- **depth:** how far toward or away from the viewer a rider is. On a circular path seen at an angle,
  a simple measure is `z = sin θ`: +1 at the front, −1 at the back, 0 at the two side ends.

In flat 2D animation (SVG, vector layers) there is no real depth: each object is simply drawn above or
below the others. So every change of drawing order is a **hard cut**: it happens between two frames,
with no motion in between. These rules are about making those cuts invisible.

---

## 1. Don't sort by live depth

**What goes wrong:** two riders drawn overlapping (a stacked pair) move together. At some frame the
back one suddenly jumps in front of the other, and the pair swaps places in one frame.

**Why:** the riders are re-sorted every frame by their live depth. When two riders reach nearly the
same depth (both at the front of the path, for example), their values cross, the sort flips, and because
they overlap, the flip shows as a pop.

**What fixes it:** every rider keeps a **fixed paint order**, taken from the order in the artwork.
Depth only decides which **side** of the occluder a rider is on (in front of it or behind it). The full
sort key is `(side, artwork order)`, never the raw depth value.

---

## 2. Going behind something is a gradual move, not a cut

**What goes wrong:** a rider is moved to the layer behind the occluder at the exact frame its depth
turns negative. If it still overlaps the occluder's edge at that moment (even by a third of its own
size), that part of it vanishes in one frame.

**What fixes it:** the rider stays in the layer above the occluder and gets its **own clip**:
everything outside a copy of the occluder's shape. That copy grows with how far back the rider is:

```
hiddenSize = occluderSize × smoothstep(0, 0.35, -z)    // 0 while in front, full size once well behind
```

At the crossing point the hidden shape is tiny and sits at the occluder's centre, far from the rider,
so nothing is hidden yet. As the rider moves back, the shape grows to the occluder's full outline, and
the occluder's edge **sweeps across the rider**. It reads as the rider sliding behind.

Flat illustrations usually draw it the same way: a rider half-hidden behind an object is clipped along
that object's outline, not hidden in one piece.

---

## 3. Thin lines go under everything that crosses them

**What goes wrong:** the front half of a path line (an orbit ring, a string, a rail) is drawn over
riders that are behind the occluder. When a rider crosses to the front, the line over it vanishes in
one frame.

**What fixes it:** draw thin connector lines **below all the riders**, in front and behind. The line's
front half still passes over the occluder, which is all it needs to cover. A line is too thin to need
its own depth sorting.

---

## Rules (use these when animating)

1. **Paint order is fixed per object** (the order in the artwork). Never re-sort every frame by live depth.
2. **Depth picks a side, not a rank:** the sort key is `(in front of / behind the occluder, artwork order)`.
3. **An object changes side only where it overlaps nothing**, for example at the side ends of a path.
   If it can't avoid an overlap, the change must be gradual.
4. **Hide gradually:** clip an object that goes behind something with a shape that grows with depth,
   so the occluder's edge sweeps across it instead of the object vanishing in one frame.
5. **Thin connectors (path lines, strings, rails) sit below every object that crosses them.**
6. **Before exporting, step through every frame where the drawing order changes** (log the order per
   frame) and check that nothing visible jumps.

### Prompt snippet for Claude
> Objects move in depth around or past other objects. Give every object a fixed paint order from the
> artwork, and use depth only to decide which side of the occluder it is on: sort by (side, artwork
> order), never by raw depth, so overlapping objects never swap places. When an object goes behind the
> occluder, keep it in the front layer and clip it with the occluder's shape, scaled by how far back it is
> (smoothstep over the first ~35% of the depth), so the occluder's edge sweeps across it. Draw thin path
> lines below every object that rides them. Before export, log every frame where the drawing order changes
> and confirm that nothing visibly jumps there.
