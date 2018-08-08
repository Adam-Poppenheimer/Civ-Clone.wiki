# Goals
* A continents map generator, where players are scattered across 2 or 3 continents.
* The notion of oases, which are essentially small lake cells that only appear on deserts.
* The notion of flood plains, which appear along rivers that run through deserts.
* Procedural distribution of strategic resources.
* Procedural placement of the starting units of civilizations in ideal first-city locations.
* The notion of ocean regions, which include things like small and large islands and small archipelagos.

# Risk and Mitigation
1. Flood plains in Civ 5 usually have lush green borders along the rivers, but not throughout the entire cell they occupy. As it stands, I don't have a clear way of mixing a flood plains terrain in the middle of a cell without causing it to bleed over into the boundary regions of various neighbors.
   * I might consider adding another HexMesh and simply render my flood plain texture on top of the desert, extending it 
     right up to the water perhaps. That way I wouldn't have to change the way I render cell terrain types to the screen.
1. My current model for splitting the map into continents seems likely to create very samey maps, all with the same basic structure. That could end up compromising the whole point of procedural generation, which is to create new and interesting maps with unpredictable and unexpected features.
   * I can take a look at how Civ 5 does their normal continents generation and go from there. There are some world 
     generation techniques I might be able to make use of. I might be able to get decent results from a Voronoi diagram, 
     whose sections I can aggregate into continents and oceans. How exactly I'll do that remains to be seen, but it's at 
     least a start.
1. I have no clear way of guaranteeing sensible starting locations for the initial city, either creating or finding them. This could make starting city locations very imbalanced despite the overall balancing of regions.
   * I've been thinking about changing how I reason about regions. Right now I'm representing a civ's starting location as 
     one large region. It might make more sense to subdivide that into additional regions. So I could define a small 
     "first city" region, then a larger "secondary core" region next to that, and maybe a "hinterlands" region opposite. 
     If I do that, I can make my starting location much smaller, which should make it more reliably produce good starting 
     locations. I can then drop the settler right in the middle of this region and have a reasonable guarantee that it'll 
     be in a good place.
1. While I know how to create some visual representation of an oasis, it's not at all clear how I'll make something that looks natural. There's a good chance that polygonal oases will look very poor, which'll leave me without a clear solution.
   * If hollowing out the center of my cells doesn't work, I can try creating an additional HexMesh and layering the oasis 
     water on top of it. If I'm to do that I'll need some way of creating smooth-edged blotches of water. Most likely I'll 
     accomplish that through a texture I read for transparency data, much like what I did with marshes. To add variety 
     I'll need many patterns of splotches, which I might accomplish by aggregating a bunch of samples into a grid, 
     rendering that grid to a texture, and then picking a random cell within that grid using UV coordinates.
1. Adding islands and archipelagos to oceans could result in map clutter and could also make it difficult to ensure consistent separation between continents.
   * Islands and archipelagos are a pretty low-priority task right now. And they certainly don't need to be that 
     complicated. I can search for cells sufficiently far from land that changing their terrain won't compromise my ocean 
     boundaries. I'm sure I can use my region-generating system to come up with something reasonable for archipelagos or 
     large islands once I've removed inappropriate cells. If it proves too complex I can always defer it to another time.
1. Several of the configuration values I've defined are very sensitive to changes. It's possible their sensitivity makes the whole map generation system brittle, meaning that it'll break every time I make any substantial changes to it.
   * I might be able to mitigate this issue by setting better ranges on some of my values. At the very least that'll 
     emphasize the significance to changes of those values. In theory those configurations will only become invalid if I 
     change my region generation code, especially since it's tied to cell count. So if I avoid changing my region 
     generation code I can probably avoid this issue. Though it remains to be seen if this'll even be a problem.

# Review

# Retrospective

## What went well?
1. 

## What could be improved?
1. 