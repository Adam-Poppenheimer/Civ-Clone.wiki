# Goals
1. Sensible estuaries for rivers when they make contact with standing water.
1. A reasonable visual profile for marshes.
1. Better terrain textures.
1. A smooth terrain with natural-looking hills and mountains.
1. Cultural borders that run along the edges of rivers when present, rather than meeting in the middle of the river.
1. Version tolerance for saved games and maps, so that old versions of saved games don't throw exceptions and are not
   immediately invalidated when small changes are made.
1. Some sensible way of displaying farms.

# Risks and Mitigation
1. The shaders for estuaries in the guide's original implementation were quite complex, and I found myself struggling with estuaries towards the end of last sprint. It's possible that I'll continue to struggle on estuaries and waste a lot of time.
1. While I suspect welding my mesh will smooth out my terrain mesh, I won't know for sure until I've done if. And if welding doesn't work, I'll more or less be at a loss as to what I should do.
1. My current implementation of culture is messy and inefficient. That could make modifying culture to adhere to rivers a lot more difficult.
1. It's not entirely clear how I might adhere farms to the terrain mesh, especially since farms in Civ 5 often have somewhat complex visual behavior. Figuring out and implementing a policy could take an inordinate amount of time.
1. I'm not sure how I'm going to make marshes work. It's not clear if I should use a marsh texture, if I should have marsh-like features, if I should perturb the terrain mesh, or what.
1. Making hills and mountains look more rugged and natural might require either normal maps or a much more complicated triangulation. Given that I tried and failed to add such things before, it's not clear that I'll be able to apply such solutions now.

# Review

# Retrospective

## What went well?

## What could be improved?