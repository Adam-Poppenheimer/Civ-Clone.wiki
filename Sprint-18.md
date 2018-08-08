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
1. I have no clear way of guaranteeing sensible starting locations for the initial city, either creating or finding them. This could make starting city locations very imbalanced despite the overall balancing of regions.
1. While I know how to create some visual representation of an oasis, it's not at all clear how I'll make something that looks natural. There's a good chance that polygonal oases will look very poor, which'll leave me without a clear solution.
1. Adding islands and archipelagos to oceans could result in map clutter and could also make it difficult to ensure consistent separation between continents.
1. Several of the configuration values I've defined are very sensitive to changes. It's possible their sensitivity makes the whole map generation system brittle, meaning that it'll break every time I make any substantial changes to it.
1. 

# Review

# Retrospective

## What went well?
1. 

## What could be improved?
1. 