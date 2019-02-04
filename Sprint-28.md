# Goals
1. Explore alternate methods for rendering the map.

# Risks and Mitigation
1. While I have some vague idea for how to combine different heightmaps for different shape and terrain types, it's not clear how that'll work with rivers or the sea.
   * I know Unity has built-in solutions for water. I can probably handle the coast by creating a flat plain of water and 
     ducking the terrain mesh underneath it for underwater cells. I think the key here will be a ElevationBuilder class 
     that can select between a number of heightmap policies. The center of the cells will take from one of the pre-defined 
     heightmaps (for flatland, hills, mountains, and the ocean). Cell edges will need to mix the height results for their 
     adjacent cells, and corners will need to mix results from all three cells. That mixing will need to be overridden for 
     rivers, which are a special case. Those can seek out a particular configured elevation, perhaps, but otherwise remain 
     flat. Or maybe I don't represent rivers as a deformation of the terrain mesh at all and opt for drawing them as a 
     mesh onto the surface of the world. That would simplify mesh triangulation a fair bit.
1. The whole reason why I want to do this is to make my map rendering code organized and possibly unit-tested. If I can't come up with a sensible architecture, though, then the whole point is moot.
   * I'll need to very carefully plan out my architecture ahead of time, well before I start rendering triangles to the 
     screen. I can probably organize it in a similar way as the old triangulation code was developed: consider inner 
     cells, two-cell boundaries, and three-cell corners. Probably I'll need a class to figure out heights, another one to 
     figure out texture splatting. I'll probably need, maybe, an ISecondaryMeshBuilder interface to wrap additional meshes 
     around the terrain mesh once I have it. This might have a set of standardized methods (TriangulateCenter, 
     TriangulateEdges, TriangulateCorners). I'll probably want some notion of cell edges, and possibly methods for 
     perturbing them, so that I can draw things like rivers along cell edges and have them follow irregular paths. It 
     might also be prudent to create interfaces around the terrain mesh object so I can mock the terrain out during unit 
     testing. Oh, and I should make a clearer distinction between the simulation side and rendering side of HexMap, 
     perhaps by separating them into distinct namespaces.
1. Exploration is implemented in an unusual way that might not be compatible with a future solution, which could be very difficult given my lack of experience with that matter.
   * It's possible that the existing solution I've got'll work, though it's not the most organized plan. I could probably 
     deal with features and units by disabling objects on unexplored cells, so that they don't render at all. And if I can 
     get the cell data system working properly, I can use that to obscure terrain. There's probably a way to push that 
     into the non-terrain secondary meshes, as well. Either way, exploration is likely a late-stage task, to be 
     implemented only once I'm sure I want to use this new rendering method over the old one.
1. While I'm sure there are some things from my rendering system I can repurpose, it might be difficult to disentangle them from the current mess of architecture I've got.
   * Some of the things have already been separated out. Feature placement, for instance, is fairly well encapsulated, so 
     repurposing it won't be that difficult. HexCellShaderData can probably be carried over, as well, since it's agnostic 
     to the triangulation strategies I'm trying to remove. The shaders are likely to be troublesome, if for no other 
     reason than I'm not that experienced building shaders. And the triangulation code is being intentionally tossed aside 
     because it's impossible to think about. It might be that very little should be reused at all.
1. Even if I start down a much better rendering strategy, that strategy could take so long to work through that it's ultimately not worth the time to build it.
   * The key here is time-boxing. I'll devote a single sprint to this endeavor to see how it goes, mostly because I'm 
     curious about a better way of doing things. Afterwards I can decide whether I should keep what I've done and convert 
     everything else over or throw it away and go back to what I had before. This is an exploratory period, and its 
     results will be the resolution of this conundrum.
1. I'm not entirely sure how I'm going to handle cell data in my new solution. Given how important pushing cell data into the shaders is to the current implementation, that could be a huge problem.
   * I'll have to make sure that my new architecture operates with cells in mind. I'll probably build out from cell 
     centers, edges, and corners as I have, passing in appropriate index data. That task should probably be handled by 
     whatever the highest-level deformation class is, since it's a service required by a lot of different subtasks. How 
     exactly I manage that isn't clear to me yet.
1. My current implementation makes heavy and fairly intelligent use of multiple meshes to render various components of the map. It's not clear to me how I'll build out those alternate meshes without my triangulation code.
   * The terrain mesh should let me pull the height of the mesh at arbitrary locations. As long as I'm always pulling from 
     the same set of points (so I set and read the heightmap from the same collection of points) I should be able to 
     conform meshes to the terrain without hovering over or clipping through it by copying its height. It's also possible 
     that some meshes (like roads) can be implemented as terrain and can just be painted onto the Terrain object directly.
1. This task is so large that doing it all at once will just overwhelm me. But it's also not entirely clear what its component subproblems look like.
   * There's a few basic things I'll need to address as a high priority. I'll definitely need to figure out chunking. I'll 
     need to resize the terrain I've got. I'll need to paint basic textures on it and figure out how to blend them. I'll 
     need to figure out how to read from and mix various heightmaps and apply their height to the terrain mesh. There's a 
     whole bunch of other, more sophisticated tasks, but that should be enough for now. Once I've got a better idea of my 
     architecture, I'll have a much better idea of what my subtasks are.

# Review

# Retrospective

## What went well?

## What could be improved?