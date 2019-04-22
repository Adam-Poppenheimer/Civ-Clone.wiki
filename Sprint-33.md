# Goals
   * A startup time for a Tiny map at max player count of no more than 45 seconds.
   * A startup time for a Small map at max player count of no more than 45 seconds.
   * A startup time for a Standard map at max player count of no more than 45 seconds.
   * Mountains with ridges and rough surfaces that back away from rivers in a natural-looking manner.
   * A better distribution of trees in forests and jungles.
   * Features for farms.
   * Features for oases.
   * Better riverbank textures that have smooth contours but don't require an excessive alphamap resolution.
   * A visual indication of how big a city is, with higher-population cities having more buildings spread across a larger 
     area.

# Risks and Mitigation
1. The graphics system has a long startup time and a heavy memory overhead even on my small test space, which is insignificant compared to the smallest map size. The current implementation at its current level of efficiency won't be able to support large map sizes without absurd and unjustified resource requirements.
   * I think the majority of this sprint will be devoted to performance and bugfixing. To be honest, I don't really know 
     what the performance and memory requirements of the game will be in a real environment because I haven't been 
     generating maps for the past several months. Since that will be the basis of the final product, I should root all 
     future performance improvements in certain conditions for each size of map. I should use generated maps to determine 
     what needs to be optimized and when I'm done optimizing. Given that the current build cannot generate maps, I'll also 
     need to integrate the graphics overhaul more thoroughly with the rest of the game.
1. Rendering the map is a fairly complex task with lots of moving parts. Trying to make things more efficient will likely involve changing lots of classes, especially in sections of the codebase that need to be redesigned to be more efficient. And since it's hard to regression test visual elements, that could cause lots of hidden problems.
   * There's not a straightforward solution to the regression testing issue. I do have some code coverage over the 
     MapRendering namespace, but it's probably not enough to guarantee early detection of visual bugs. it might be useful 
     to build a sample map that contains all sorts of different visual cases and then refer back to that after making 
     significant changes to the codebase. That can at least help the process of manually discovering bugs, since I'll have 
     a configuration designed specifically to spot them. Doing that will require map serialization, which I suspect isn't 
     currently working. Beyond that, I can try extending test coverage by refactoring my code into chunks that are easier 
     to test. It might be that I can disentangle the gnarliest bits of code (i.e. the ones with the most severe 
     optimization strategies) from the other pieces to make regression testing a bit easier. And of course being careful 
     here will help, as will architectural decisions I made earlier in development. Modifying heightmap calculations 
     shouldn't affect the alphamap, for instance.
1. Blending the various contributions to the Terrain bake texture has proven a constrained and difficult problem. It's not clear that the problem can be solved in its current presentation, which could put a very important subsystem in jeopardy.
   * The problem I'm currently facing is blending between multiple transparent textures. This is almost certainly a 
     problem that's been encountered many times before and has been discussed in detail. There must be types of blending 
     that work better for stacks of transparent objects. And I've got a major advantage here in that I don't need to 
     render every frame. I can afford a few extra passes or a bunch of expensive shader code that wouldn't otherwise be 
     feasible. If that doesn't work I can always change my Marsh implementation to not make use of transparency, or else 
     have it use transparency in a very different way. If I could figure out how to get the color value already in the 
     frame into my fragment shader I might be able to do something fancier. I suppose I could accomplish that with an 
     additional render pass just for marshes. Or maybe one just for culture. Either way, research and expanding the 
     possibility space seems smart here.
1. Adding a large number of extra features to the map could cause significant performance problems, especially if they're not instanced properly. Given the heavy performance requirements of the project, that could become a severe issue.
   * I know Civ 5 uses billboards for its trees, which is probably something I can get away with if I get rid of map 
     rotation (which I probably should). That should vastly decrease the performance overhead of forests and jungles. I'm 
     curious to know if I could add buildings as trees to my Terrain, or whether trees are more specialized objects than 
     that. I could probably afford to have 3D features for everything but trees, since they're unlikely to achieve a very 
     high saturation. And I can always disable/despawn features that are too far away to be visible or are beyond the 
     bounds of the camera. That way I only need memory and processing time for what's on the screen. I can probably do 
     that with my render textures, as well.
1. Mountain heightmapping has proven difficult to resolve. I don't have a presentation-quality solution at the moment, so not finding a better one will leave my mountains in a very poor state.
   * I've been away from mountains long enough that I should be able to look at it with fresh eyes. I've some vague ideas 
     about using the incircle and circumcircle of a particular cell to determine its mountainous nature. So I might be 
     able to build a better solution now that I've had time to stew. Even if I can't easily think of something, the issue 
     is relatively low priority. Having bad mountains isn't the end of the world.
1. My texture baking currently has very large memory requirements that'll expand enormously with the size of the map. It's entirely possible that my computer won't have enough RAM to run the game on its largest map setting, which cannot stand in a final product.

# Review

# Retrospective

## What went well?

## What could be improved?