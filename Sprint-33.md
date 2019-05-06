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
I began the sprint by getting map generation up and running again. There were several crashing bugs I encountered, but I managed to resolve them within a few hours and get to performance profiling. As soon as I started generating maps, I immediately became aware of the enormity of my performance issues. At first I could not generate Tiny maps with my profiler attached. The memory requirements were so huge that my computer ran out of RAM and crashed. I had to create another, smaller size just to profile map generation at all.

Once I did that I learned some important things. As expected, alphamap and heightmap calculations represented the overwhelming majority of the processing burden for map rendering. The vast majority of that came from point orientation calculations, which were incredibly inefficient. Memory use was largely being dominated by bake textures. But I was also experiencing huge heap allocations on the order of several gigabytes for my scripts, an unusual discovery indeed.

After profiling, I started trying to improve PointOrientationLogic's performance, as well as the performance of its helper classes. I spent a few hours trying to improve the design I currently had before realizing I needed to throw it away and come up with something completely new. This led me to a very curious idea. Instead of generating PointOrientationData through geometry in the CPU, I decided instead to represent cell indices, sextants, and weights visually through colored meshes, render those meshes to textures, and then sample those textures to produce orientation data. That way I can use the graphics card to perform my triangle-heavy orientation calculations and reserve the CPU for other things.

This turned into a multi-day ordeal that caused extensive changes to my map rendering system. It turns out trying to solve geometry problems with rendering is quite difficult. But I very slowly started building point orientation up again from scratch, first handling non-river cases, then trying to incorporate rivers, then handling weights properly.

As I was dealing with the new render-based orientation subsystem, I was also searching for more mundane ways of reducing CPU costs and memory allocations. This led me to a couple of places. I saved a lot of memory by avoiding additional instantiations of PointOrientationData. Instead of creating a new object for every sample of the heightmap, I opted to reuse the same object over and over again. That saved a lot of memory. I did a similar thing for alphamaps, reusing the same small set of float[] arrays instead of instantiating new ones, and that dropped allocation significantly.

I also learned a lot about major sources of heap allocation. Boxing and unboxing is apparently a real source of problems, as are Linq queries. Most unusual however was a relatively innocuous error that ended up costing me over two gigs of allocations. It turns out the way in which I was accessing certain collections (particularly ReadOnlyCollections) was creating millions of unnecessary ReadOnlyCollection objects.

As the new point orientation subsystem was coming online, I also did what I could do address the texture memory issue. This mostly involved fiddling with configuration variables to change the resolution of my textures and my alphamaps so that I wasn't using excessively large textures. This, too, helped a lot, though I could only push that so far before it started to degrade visual quality. I did manage to halve the resolution of my alphamap, however, particularly once I started using my bake texture to render riverbeds.

The end result of this was a vast increase in performance and reduction in memory allocations. I managed to get Tiny maps generated and rendered in a much more reasonable amount of time and cut huge amounts of unnecessary memory allocations out of the codebase. But it wasn't nearly enough. There was still much to be done.

From there, I started working on smaller, more specific performance improvements.

I spent a bit of time improving the terrain baking process by using a single TerrainBaker object for all of my MapChunks rather than a baker per chunk. This ended up saving me the cost of a bunch of cameras and RenderTextures and generally made the codebase a bit cleaner.

After that, I spent some more time profiling to get a better idea of where my expenses came from. I made a few small improvements before trying to make map generation (rather than map rendering) run faster. Particularly I was looking to reduce heap allocations, since those are quite expensive. I made some progress by reducing the incidence of Linq queries and making relatively small changes to things like HexGrid.GetNeighbor().

At some point I realized that there was no reason for me to store orientation and weight textures for each MapChunk. I saved a fair amount of memory by changing orientation and weight refreshing to make use of two textures for the entire map. I did the same for the meshes, which are now cleared and rebuilt repeatedly so that only two meshes are ever in use.

The final issue I addressed was a combination between performance and appearance. Mountains haven't looked good for quite a while now, and at some point I realized that mountain heightmap generation was a slow and allocation-heavy section of the codebase. I decided to improve the efficiency and appearance of mountains at the same time. This required me to redo how I was triangulating my orientation and weight meshes so that I was properly taking rivers into account.

At some point I completely rebuilt the refresh system of MapChunk, creating a much cleaner architecture that prevents redundant terrain bakes and doesn't resort to WaitForEndOfFrame yields to sequence various refresh types. It also hides implementation details from the rest of the codebase, which has helped with the architecture of map rendering.

I also added something I've been somewhat humorously calling a Duck Texture, which is a relatively simple gradient I've created around rivers. The intent is to interpolate between hill or mountain textures and flatland textures, going from full mountains to full flatland as the heightmap samples get closer to rivers. While the construction of the Duck Texture was fairly involved, it ended up producing very good results. Hills and mountains are now much simpler and transition into rivers in a fairly smooth and natural-looking way. I'm also thinking I can use the Duck Texture to smooth the transition between hills/mountains and water, though that's a task for another day.

The end result of this sprint was some major performance improvements and a lot of learning. All forms of painting are much more responsive. Things like roads can be added with almost no delay, and even large heightmap changes happen much faster. However, there's still much to do and much to improve. I'm a long ways away from building a Huge map in under a minute. I still have severe memory requirements, expensive calculations, lots of memory allocations, and all sorts of things that need to be made better.

# Retrospective

## What went well?
1. I have vastly increased the efficiency of my codebase, cutting out tons of unnecessary slack and inefficient calculations.
1. I managed to fix the weird refresh paradigm I was using, replacing it with something much cleaner, much more correct, and much easier to understand.
1. I've learned a ton about heap allocation in C#, particularly about common pitfalls and how to avoid them. Those lessons will be of great importance in the future.
1. I think I've finally got a reasonable, low-case solution for mountains, hills, and rivers. In fact, the whole process of performing calculations through rendering seems to be helping if-then-else overuse more generally.
1. The Duck texture ended up being a really smart solution to the hill/mountain-to-river transition problem and will probably be useful for solving the hill/mountain-to-ocean problem, as well.
1. I've improved the implementation and use of alphamaps so much that they're now no longer a performance bottleneck of any kind. I brought it from a huge expense to a performance footnote over about two weeks.

## What could be improved?
1. My terrain bake textures are currently taking up a huge amount of memory. If I'm ever to get this solution working for large map sizes, I need to reduce the memory footprint of these textures enormously. Probably some combination of compression and the freeing-up of textures when their chunks aren't visible will be paramount.
1. The way in which I'm blending my bake textures is in need of improvements. I need to find better ways of dealing with multiple transparent meshes and of blending together their contributions.
1. My codebase is now spending a lot of effort performing culling on meshes that are outside of the bounds of various cameras. Culling is now a significant chunk of the performance costs of map rendering, particularly for texture baking. I need to figure out how to enable and disable my chunks so I don't waste resources on chunks that could not possibly contribute to a render or to the final scene itself.
1. HexGrid is still too entangled with the MapRendering namespace. I need to separate out some of its components into a GameMap class or something of that nature to maintain separation of concerns.
1. The diminishing returns on performance improvements could make it very difficult to get all the way to huge maps with my current implementation. I should be on the lookout for more drastic re-implementations that might improve performance.
1. The nature of my heightmap and alphamap calculations might make limited multithreading possible, since heightmap samples can be calculated independently of each-other and of the game object hierarchy. I should look into multithreading to make more efficient use CPU resources.