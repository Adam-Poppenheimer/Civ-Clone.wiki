# Goals
   * Natural and curving rivers that interface with standing water properly
   * Exploration
   * Visibility
   * Culture boundaries that interact with water, rivers, and the terrain mesh properly
   * A better way of displaying farmland

# Risks and Mitigation
1. I was already having a hell of a time figuring out rivers and culture when their locations were standardized and emerged directly from the triangulation. Making the rivers natural and curving (and by extension the cultural boundaries, the heightmaps, the alphamaps, etc) could make this task so much more difficult that I can't even begin to address it.
   * One possible solution to the river conundrum is to change the way in which edges are calculated. Instead of defaulting to straight lines, I can do a pass of my cell graph and generate a small set of Bezier curves (maybe 1 to 3, randomly chosen) for each edge. Then I can define a single inner path that runs along those curves and a pair of outer paths that follow either side. I can run rivers along the inner path and run culture along either the outer or the inner paths based on the presence of a river. Culture might also go to the midline when there's no river. Corners seem like a complicated case here (as they always are) but I'm sure I can math them given enough time. I can perhaps add a new PointOrientation to help duck the heightmap down as it approaches rivers.
1. I've struggled a lot with farmland. It's a perennial issue for this project. Improving it is now a critical task, since it looks particularly poor against the new, more natural map. But I still don't have a clear strategy for adding natural-looking farms to the game.
1. Exploration and visibility are both fairly involved tasks that require custom shaders and a lot of attention in the codebase. Since I'm not doing triangulation of the mesh anymore, I can't assign cell weights on a per-vertex basis anymore, so it's not clear how I'll resolve this very important problem.
1. I've been struggling to create depressions in the terrain mesh for rivers to flow through. But it's not clear that I have any other alternatives. There's not a clear way of applying rivers to the terrain without creating either a trough or a flat surface to accept a river mesh.

# Review


# Retrospective

## What went well?

## What could be improved?