# Goals
   * A startup time for a Tiny map at max player count of no more than 45 seconds.
   * A startup time for a Small map at max player count of no more than 45 seconds.
   * A startup time for a Standard map at max player count of no more than 45 seconds.
   * A startup time for a Large map at max player count of no more than 45 seconds.
   * A startup time for a Huge map at max player count of no more than 45 seconds.

# Risks and Mitigation
1. Map generation is a major and CPU-intensive expense in the current implementation. Ostensibly multi-threading would help, but map generation wasn't built to handle multi-threading at all. Trying to parallelize that process could create huge problems, or simply eat up hours and hours of time.
   * I don't know if there's a clear way to resolve this problem, if it even is a problem. I do know that map generation 
     isn't in a brilliant place right now. It overproduces mountains, underproduces hills, and doesn't seem to handle 
     arctic regions very well. It might be sensible to take another pass at the whole architecture of map generation, 
     improving it not just for multithreading, but for other qualities, as well. Regardless, I'll need to take a careful 
     look at it before I come to any conclusions. And I should avoid the instinct to immediately re-architect, since 
     that's been a major problem in the past.
1. It's been so long since I attended to map generation that I can't really remember how it works. That makes it much more likely that optimization attempts will break the system severely.
   * Again, I'll need to take a close look at map generation and remind myself of how it functions. If it proves too 
     obtuse, it might be a candidate for redesign.
1. I've already done a lot to reduce memory requirements for my maps, and I suspect there's not a lot more that I can remove. If larger map sizes are too memory-hungry, it's not clear what else I can do to optimize.
   * I know for a fact that there are a lot of redundant pieces of data hanging around. HexMeshes seem to instantiate 
     unnecessary submeshes even when they have no assigned vertices. That might carry some expense with it. I do a lot of 
     material instantiation, which might be memory-intensive. It probably makes the graphics card run slower, at least. 
     I've no doubt that memory leak is also an issue, so perhaps I could save some disk space by fixing that. There might 
     also be redundant components on terrains, chunks, and HexMeshes I can throw away. And there's always the possibility 
     of tweaking the bake texture's resolution to save some space. I don't think I can do without the pair of bake 
     textures, but if I can get away with just one that'll substantially decrease memory usage. Profiling the program will 
     be useful here, I'm sure.
1. Culling across my various render passes has proven quite expensive, perhaps because I'm spending a bunch of time culling chunks that couldn't possibly contribute to a particular render pass. I can think in the abstract of ways to speed up this culling process, but I'm not sure I can do it given the current way chunks are refreshed.
   * Whether and how I can save time on culling depends on what, exactly, Unity is doing when it culls geometry. For 
     instance, is it intelligent enough to toss aside entire objects whose AABB is outside of the camera's frustrum? If 
     it's not, I could gain some speed by manually enabling the terrains I require, disabling them after I'm done. Then 
     once the map's finished loading I can turn all my chunks back on (or the ones that are visible, at least). Another 
     problem might be the technique I'm using to occlude water when doing terrain baking. Baking without rendering the 
     terrain's geometry could save some time. I might be able to streamline the baking process further by being more 
     careful about land and water.

# Review
Unfortunately I waited a week between the end of this sprint and the beginning of its review process, that its events are not fresh in my mind.

This sprint ended up being somewhat unfocused, though I did make some meaningful progress. Partway through the sprint it occurred to me that framerate is probably a bigger issue than map loading time, especially given how poor the framerate is currently. And so I started drifting into performance more generally.

Before I did this, however, I continued to attend to setup times. I noticed that HexGrid.AttachChunksToCells was running incredibly slowly, taking 9-10 seconds on a small map and causing a huge amount of heap allocations. This turned out to be a dominant factor in the cost of map generation. This arose from a the naive method by which I checked for chunk/cell overlap. In an hour or two I managed to come up with a solution that much more carefully and intelligently paired chunks with cells. This ended up completely removing AttachChunksToCells as a performance bottleneck and substantially reduced the burden of map generation in general.

After that, I spent 2 1/2 days working on better chunk refreshing. I noticed that my program was spending a tremendous amount of time waiting. Semaphore.WaitForSignal and other locking methods were a consistently large contribution to the cost of loading chunks. I figured this was caused by CPU/GPU locking and looked for ways to prevent it.

This turned out to be quite a task. I started out by modifying OrientationBaker so that multiple chunks could be refreshed at the same time. This required creating OrientationSubBakers that served the needs of individual chunks, and also required chunks to wait for their assigned SubBaker to finish before attempting to create their heightmap tasks. I also made use of AsyncGPUReadback to avoid hangs from things like ReadPixels().

# Retrospective

## What went well?

## What could be improved?