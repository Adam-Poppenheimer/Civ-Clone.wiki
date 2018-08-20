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
   * I'll need to keep changing the way things are organized. Right now there's several things I ought to do, things I 
     started to do during the last sprint but was too scatterbrained to implement properly. MapGenerator probably needs to 
     be separated into multiple pieces, for instance. Things like creating the Voronoi Partition should really belong in 
     their own class. I'll also need to decide what precisely a MapRegion is, since that's currently in flux. Ideally 
     RegionGenerator should handle all terrain, shape, vegetation, feature, river, and resource placement and everything 
     else should simply call into RegionGenerator with a particular set of cells/MapSections and a template. Having 
     RegionGenerator be agnostic to where the region is located and how the region is configured seems important from an 
     organizational standpoint.
1. The current implementation of region balancing is a finicky and often unreliable process. It's entirely possible that there are fundamental problems with its design that'll make any success costly and unreliable.
   * The biggest problem right now is the oversaturation of bonus resources, particularly on land cells in regions without 
     many rivers. This happens because there aren't a lot of other reliable means of adding score to a region besides 
     adding new bonus resources. Ostensibly I can correct this in a number of ways. If I add more balance strategies, 
     balancing will choose to place resources less often. If I enforce soft limits on resource saturation (either by 
     changing placement weight or changing the rate at which bonus resource addition is selected as a strategy) I can also 
     get better control over that. I might also consider changing the way in which things are scored. Perhaps it makes 
     sense to add a bit of "artificial" score to sea cells, since they allow civilizations to create naval units and 
     conduct trade more easily. Or perhaps I change the value of forests to account for the flexibility they provide. It's 
     also possible I need to add more selection weight to fish so that bonus resources are more often placed in the sea. 
     That'll reduce clutter by spreading resources across a larger area and increase the strategy's efficacy, since fish 
     are some of the most valuable resources in the game.
1. It's not clear to me how a civilization's homeland should be separated, nor is it clear that my current region generation system will work well if I start subdividing a civ's homeland into lots of small chunks.
   * I can spend some time studying Civ 5's map generation algorithms again to see how it works. It's entirely possible 
     that there's not much differentiation to speak of. The only thing I'm really concerned about is luxury resource 
     placement and the starting city. So I can start out with two regions: Starting City and Everywhere Else. Starting 
     City can simply be a radius-3 block of cells somewhere in the civ's homeland that I carefully seed with at least two 
     luxuries and some generous sum of resources. Everywhere else I can handle more randomly. I might need to rework how 
     resource selection occurs to distribute copies of a homeland's 3-4 luxuries between Starting City and Everywhere 
     Else. If that doesn't produce good results I can try more sophisticated things, like adding hinterlands. I suspect 
     that won't be necessary, though.
1. It's not entirely clear how I'll implement biome selection. I have an acceptable way of figuring out temperature, though it's often produces sub-optimal results for the game's needs. And I have no clear way of selecting for precipitation intelligently without running the same sort of water cycle simulation I already ruled out as being too unreliable.
   * 
1. While my current continent generation system produces natural-looking results, it doesn't always produce a handful of separated continents. It will occasionally produce pangaea-like maps. As it stands, I don't have a way of reliably enforcing continental separation, which could make it impossible to keep the promises certain map types require.
1. Region generation currently assumes a contiguous blotch of land surrounded by that land's coastal region. It's not clear how well it'll work for more water-heavy models, like archipelagoes. And if it doesn't work, I'll need to spend a bunch of time coming up with a similar but distinct system.
1. The large number of configuration variables map generation has makes it very difficult to pursue specific results. This might make the generation of specific map templates, like pangaeas and archipelagoes, impractically difficult.

# Review

# Retrospective 

## What went well?
1. 

## What could be improved?
1. 