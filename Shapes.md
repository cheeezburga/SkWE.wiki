## Creating shapes

**skript-worldedit** can create spheres (and ellipsoids), cylinders, and pyramids, just like WorldEdit's `//sphere`, `//cyl`, and `//pyramid` commands. There's an effect for each shape, as well as a section that can create any of them, so let's go through how each of them work.

### Using the effects

Each effect needs a pattern to make the shape out of, and the locations to create it at. Any of them can be made hollow, and their sizes are all optional:
- **Spheres** can take up to three radii. One radius is used for every axis, two are used as (x and z, y), and three are used as (x, y, z). The default radius is 5.
- **Cylinders** can take up to two radii (x, z), and a height. The default radius is 5, and the default height is 1.
- **Pyramids** can take a size, which defaults to 5.

Here's a few examples of the effects:
```applescript
create a hollow sphere made out of glass with radii (10, 5, 10) at location of player
create a cylinder made out of "50%%stone,50%%cobblestone" with radius 5 and height 10 at {location}
create a pyramid made out of sandstone with size 10 at {location}
```

### Using the section

The section can create any of the shapes, using entries for all of its options. The shapes it can create are `sphere`, `ellipsoid`, `ellipse`, `cylinder`, and `pyramid`, and which entries can be used depends on the shape:
- **pattern** (any shape): the pattern to make the shape out of. This has to be a pattern from the pattern expression, e.g. `pattern of stone`
- **hollow** (any shape): whether or not the shape should be hollow (unlike the effects, this defaults to true)
- **radius**, and optionally **radiusY** and **radiusZ** (spheres): the radii of the sphere, where the optional ones default to the radius
- **radius**, optionally **radiusZ**, and **height** (cylinders): the radii and height of the cylinder
- **size** (pyramids): the size of the pyramid

With all this in mind, let's have a look at an example of the section:
```applescript
create a sphere at {location}:
    pattern: pattern of stone
    hollow: false
    radius: 5
    radiusY: 4
    radiusZ: 3
```

## Lines and curves

You can also draw a line or curve through a list of locations, using a pattern. A curve (or spline) goes smoothly through all of the locations, while a `rigid` (or `straight`) line goes straight from each location to the next, so the order of the locations matters. They can also be given a thickness (which defaults to 0, i.e. one block wide), and can be made hollow.

```applescript
create a curve using {locations::*} with "stone"
create a straight line from {pos1} and {pos2} using "glass" with thickness 2
```

> [!NOTE]
> Using `line` on its own still draws a curve, so make sure to include `rigid` or `straight` if you want straight lines.

## Other info

Just like the region operations, all of these can have `lazily` added to the end, so that Skript doesn't wait for them to finish. For more information on generating shapes in general, the [WorldEdit generation docs](https://worldedit.enginehub.org/en/latest/usage/generation/) would be the best resource.
