# Goals
   * Natural and curving rivers that interface with standing water properly
   * Exploration
   * Visibility
   * Culture boundaries that interact with water, rivers, and the terrain mesh properly
   * A better way of displaying farmland

# Risks and Mitigation
1. I was already having a hell of a time figuring out rivers and culture when their locations were standardized and emerged directly from the triangulation. Making the rivers natural and curving (and by extension the cultural boundaries, the heightmaps, the alphamaps, etc) could make this task so much more difficult that I can't even begin to address it.
   * One possible solution to the river conundrum is to change the way in which edges are calculated. Instead of 
     defaulting to straight lines, I can do a pass of my cell graph and generate a small set of Bezier curves (maybe 1 to 
     3, randomly chosen) for each edge. Then I can define a single inner path that runs along those curves and a pair of 
     outer paths that follow either side. I can run rivers along the inner path and run culture along either the outer or 
     the inner paths based on the presence of a river. Culture might also go to the midline when there's no river. Corners 
     seem like a complicated case here (as they always are) but I'm sure I can math them given enough time. I can perhaps 
     add a new PointOrientation to help duck the heightmap down as it approaches rivers (differentiating between OuterEdge 
     and InnerEdge, for instance). And I've got some ideas for how to get this to play nice with the terrain mesh itself. 
     I think if I sample my Bezier curves.
1. I've struggled a lot with farmland. It's a perennial issue for this project. Improving it is now a critical task, since it looks particularly poor against the new, more natural map. But I still don't have a clear strategy for adding natural-looking farms to the game.
   * I remember I came up with a solution that worked OK for flatlands but failed on hills because of perturbation and the 
     nature of the triangulation. One of the motivations of using Unity's Terrain was so that I could meaningfully sample 
     the terrain and therefore wrap a rectangular mesh around it. I've got some ideas for how I can apply a rectangle to 
     the terrain now, which should make that old solution more viable. At the very least it's an idea I can try.
1. Exploration and visibility are both fairly involved tasks that require custom shaders and a lot of attention in the codebase. Since I'm not doing triangulation of the mesh anymore, I can't assign cell weights on a per-vertex basis anymore, so it's not clear how I'll resolve this very important problem.
   * I can apply a custom material to my terrain. I'm sure that'll be sufficient to pop in an appropriate shader. The 
     question, then, is how I get the correct information painted onto the terrain mesh. Right now I'm using a Vector3 to 
     store index triplets and a Color to store weights. The Vector3 is used to key into a texture (basically just an array 
     of visibility and exploration data) and the Color to mix those data. It's possible that I could instead reserve a 
     pair of alphamaps for exploration and visibility and record them on a point-by-point basis, then use those alphamap 
     values directly for visibility and exploration. That'll require performing visibility and exploration mixing in the 
     CPU, but I'm already doing things very similar to that (getting barycentric coordinates and getting relative weights 
     of edge zones). I feel like that's going to cause performance issues, since I'll have to redraw the alphamap every 
     time visibility changes. But I think I can swing that. It's at least worth trying. If that doesn't work, I might have 
     to do something really drastic like modify the Terrain system itself.
1. I've been struggling to create depressions in the terrain mesh for rivers to flow through. But it's not clear that I have any other alternatives. There's not a clear way of applying rivers to the terrain without creating either a trough or a flat surface to accept a river mesh.
   * It might help to standardize edge elevations a bit, or else to use somewhat different heightmaps or height strategies 
     when there are rivers present. I've been thinking about burning a hexagonal grid into the Hills heightmap so that it 
     goes towards zero as it gets to the cell edges. I might also apply something similar independently of the heightmap 
     texture, perhaps using the distance from the point to the inner edge to weight the heightmap results. That might make 
     this whole process a lot easier. Though adding curving cell boundaries like I want to do for rivers could make this a 
     lot harder, as well. It's also possible that I could do clever things with Z offsets in my river shader to make 
     rivers appear above the terrain mesh even when they're positionally below them. that seems like a poor solution to 
     the problem, but it's probably worth looking into. Then I don't have to care about river troughs; I can just let the 
     river render over the terrain.

# Review


# Retrospective

## What went well?

## What could be improved?