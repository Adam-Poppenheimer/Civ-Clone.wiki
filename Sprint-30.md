# Goals
   * Natural and curving rivers that interface with standing water properly
   * Culture boundaries that interact with water, rivers, and the terrain mesh properly
   * Exploration
   * Visibility

# Risks and Mitigation
1. A lot of my river code has strange organizational habits and lacks proper unit testing. Leaving that as it is could make the code incredibly hard to change and maintain in the future.
1. The requirements rivers impose on the program are heavy enough that performance has become a perennial problem. It's entirely possible that even a good-looking solution will have such poor performance that it's unusable, which'll make this whole problem a lot more complex.
1. It's still not clear how I'll add visibility or exploration to the terrain mesh, which remains a critical part of the final product. If I can't figure out how to push custom data into the terrain system, then a central component of my program will be unusable.
1. The relationship of cells to one-other for the purposes of rendering is now a lot more complex than the old solid-edge-corner divide. If I can't swing that in a way that's both comprehensible and efficient, it could make my heightmap and alphamap strategy unworkable.
1. I was struggling immensely to wrap my head around flowing water. It's not clear to me what I'll do if that struggle persists, given that the strategy I've found seems to be an industry standard.
1. Civ 5 handles rivers by warping the whole terrain around them. Hills are lowered and cut off around rivers so that they can lie on a flat plane. My codebase and the heightmap paradigm it's using doesn't have a way to resolve that.

# Review

# Retrospective