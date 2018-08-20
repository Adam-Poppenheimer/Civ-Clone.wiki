# Goals
   * Carefully divided civ home regions with clear starting city locations, core territory, and hinterlands.
   * Resource distribution that balances different civ home regions without oversaturating regions with bonus resources, 
     lakes, or rivers.
   * Different biomes that provide considerable mechanical and visual variety for different places on the map.
   * A Pangaea map generator, where all players are on a single large continent.
   * An archipelago map generator, where players are scattered in a tangled mass of small and large islands.
   * The notion of ocean regions, which include things like small and large islands and small archipelagos.
   * Cultural borders that run along the edges of rivers when present, rather than meeting in the middle of the river.

# Risks and Mitigation
1. The way in which information is passed between classes in the MapGeneration namespace, as well as the distinction between class responsibilities, remains messy and unclear. This could make it difficult to make substantial modifications to the system, or could make maintaining it costly.
1. The current implementation of region balancing is a finicky and often unreliable process. It's entirely possible that there are fundamental problems with its design that'll make any success costly and unreliable.
1. It's not clear to me how a civilization's homeland should be separated, nor is it clear that my current region generation system will work well if I start subdividing a civ's homeland into lots of small chunks.
1. It's not entirely clear how I'll implement biome selection. I have an acceptable way of figuring out temperature, though it's often produces sub-optimal results for the game's needs. And I have no clear way of selecting for precipitation intelligently without running the same sort of water cycle simulation I already ruled out as being too unreliable.
1. While my current continent generation system produces natural-looking results, it doesn't always produce a handful of separated continents. It will occasionally produce pangaea-like maps. As it stands, I don't have a way of reliably enforcing continental separation, which could make it impossible to keep the promises certain map types require.
1. Region generation currently assumes a contiguous blotch of land surrounded by that land's coastal region. It's not clear how well it'll work for more water-heavy models, like archipelagoes. And if it doesn't work, I'll need to spend a bunch of time coming up with a similar but distinct system.
1. The large number of configuration variables map generation has makes it very difficult to pursue specific results. This might make the generation of specific map templates, like pangaeas and archipelagoes, impractically difficult.

# Review

# Retrospective 

## What went well?
1. 

## What could be improved?
1. 