# Goals
   * Roads
   * A better way of displaying farmland
   * Marshes
   * Flood plains
   * Mountains with ridges and rough surfaces that back away from rivers in a natural-looking manner.

# Risks and Mitigation
1. The current method I use to wrap meshes around the terrain requires a ton of triangles that aren't reduced by LOD changes because they're not part of the mesh. If I keep on using meshes to add features to the map (farmland, marshes, flood plains, roads, etc) then I'm going to end up with a huge and unwieldy number of triangles that'll tank performance.
   * I feel like I could resolve this problem by baking things like culture, roads, flood plain accents, and whatnot into 
     a texture and then sampling that texture in the fragment program of my terrain shader. I'm imagining the following 
     process. Place a camera over a chunk and align it so that its frustrum hugs the boundaries of the chunk tightly. Then 
     render the basic triangulation for that culture (the one that only conforms to contours) and just the culture, 
     ignoring everything else, and place that render into a fairly high-resolution texture. That effectively bakes the 
     Then figure out how to hand a particular MapChunk its corresponding culture texture so that its fragment program can 
     override the terrain if there's something rendered to the culture texture.
1. Coming up with a reasonable triangulation for farmland is a perennially difficult task and can't be deferred any longer. Past attempts have been difficult and unproductive. If I can't come up with something new and useful, farms will continue to look very poor, which will be a huge problem for the game's visual aesthetics.
1. My original marsh solution made use of my old water solution. This was fine when my water calculations were straightforward, but might not well with the more complex water I'm now using.
1. If I build roads in a naive, case-based fashion, I'll end up having a completely unwieldy number of cases, given the sheer number of possibilities a roaded cell might exhibit. That'll make things hard to unit test and unpleasant to maintain.
1. While it would be reasonable to represent roads as splines, if I use the same pattern as rivers I'll end up with a large mesh that crosses chunk boundaries, which could be a problem for refreshing and chunk disabling. Given the likelihood of high triangle count (especially if I use conforming meshes for roads) that could lead to performance issues.

# Review

# Retrospective

## What went well?

## What could be improved?