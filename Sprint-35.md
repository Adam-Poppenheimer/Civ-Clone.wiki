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
   * I know for a fact that there are a lot of redundant pieces of data hanging around. HexMeshes seem to instantiate unnecessary submeshes even when they have no assigned vertices.
1. Culling across my various render passes has proven quite expensive, perhaps because I'm spending a bunch of time culling chunks that couldn't possibly contribute to a particular render pass. I can think in the abstract of ways to speed up this culling process, but I'm not sure I can do it given the current way chunks are refreshed.
1. 

# Review

# Retrospective

## What went well?

## What could be improved?