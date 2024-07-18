Regions are _very_ useful. They're essentially 3D shapes that most operations use to define where they work. They allow for much more flexibility than Skript's simple `blocks` expression, with complex shapes for maximum customization.

They can be created by using their respective expression. So far, the implemented regions are `cuboid`, `cylinder`, `ellipsoid`, and `convex polyhedral`. These seem to be the most useful ones, and both WorldEdit and FAWE support them.

### Cuboid
Cuboid regions are pretty self-explanatory, and just takes two locations to create. You can think of this one as a rectangular prism in the world. Here's a few examples of how to get one:
```applescript
set {cuboid} to a new cuboid region from {location1} to {location2}
set {cuboid} to region from {location1} to {location2}
```
These regions also have a couple of additional syntax that the other region types don't; there are expressions to get the walls and faces of a cuboid region, which actually return another region.

#### Walls
The walls of a cuboid region are exactly what you would assume they are. You can get them (as another region) using the expression `[region] walls of %worldeditregion%`, where the region is any cuboid region. Here's an example of how to get them:
```applescript
set {walls} to the region walls of {cuboid}
```

#### Faces
The faces of a cuboid region are just the walls, but including the ceiling and floor. Similar to the walls, you can get them (as another region) using the expression `[region] faces of %worldeditregion%`, where the region is, you guessed it, any cuboid region. Here's an example of how to get them:
```applescript
set {faces} to the region faces of {cuboid}
```

### Cylinder
Cylindrical regions are also pretty easy to understand, but they require a little bit more information. With these, you need to provide a location (where the centre of the region should be), a radius (or radii [x,y]), and a height. Here's another few examples of how to get these:
```applescript
set {cyl} to a new cylindrical region at {centre} with radius 5 and with height 10
set {cyl} to cyl region at {centre} with radii (10,9) with height 30
```

### Ellipsoid
Ellipsoid regions are simple as well, and are fairly similar to their cylindrical counterparts. They take another radius in place of the height though, so that all three axes (x,y,z) can have their radius modified. Once again, here's a few examples of how to get these:
```applescript
set {ellipsoid} to a new spherical region at {centre} with radius 5    # x=5 y=x z=x
set {ellipsoid} to ellipsoid region at {centre} with radii (10,9,8)    # x=10 y=9 z=8
set {ellipsoid} to ellipse region at {center} with radii (7,12)        # x=7 y=12 z=x
```

### Convex polyhedral
Convex polyhedral regions are when regions are at their trickiest, though they're still fairly simple to understand. This type of region uses a list of locations to be constructed, where each location represents a vertex. The resulting convex polyhedral region will be an area which contains all of the locations provided. If you're still a bit confused on how these works, I recommend playing around with them in-game. As you might have guessed by now, here's a few examples of how to get these:
```applescript
set {convex} to a new convex polyhedral region using {locations::*}
set {convex} to convex region at {locations::*}
```
> [!WARNING]
> There seems to be a bug somewhere with serializing a convex polyhedral region (i.e. storing it in a global variable). While they do sometimes work, I wouldn't rely on SkWE being able to do this reliably.

## Properties



## Operations

Now, as stated before, regions by themselves don't do anything, but they _do_ provide the area in which operations can happen.

### 



For more information on regions in general, the [WorldEdit region docs](https://worldedit.enginehub.org/en/latest/usage/regions/) would be the best resource. Just note that there is some stuff which skript-worldedit doesn't support yet (e.g. WorldEdit CUI stuff, some of the operations, etc.).