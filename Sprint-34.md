# Goals
   * A startup time for a Tiny map at max player count of no more than 45 seconds.
   * A startup time for a Small map at max player count of no more than 45 seconds.
   * A startup time for a Standard map at max player count of no more than 45 seconds.

# Risks and Mitigation
1. My terrain bake textures in their current state require an enormous amount of memory. There's no way I'll be able to generate a large or even a standard map with them like this. If I can't figure out how to make terrain baking less expensive, I'll be left with small maps that consume an enormous amount of memory and take a long time to load.
   * I might gain a lot from texture compression. If DTX5 can cut my memory requirements by enough, I might not need to do 
     anything else. It's also possible I could use a narrower color format, maybe something like 4 or 6 bits per channel 
     rather than 8. That would reduce memory. I don't know if I can reduce the resolution of the texture when culture is 
     present, since culture requires fairly high resolution. But maybe I could adapt the resolution of the texture to the 
     needs of the MapChunk holding it. A MapChunk with no features, for instance, could have a tiny texture (like 1x1) or 
     a null texture whose sampling is trivial. A MapChunk with a few lower-demand textures like Marshes or riverbanks 
     might get an intermediate-resolution texture. Something with roads and culture might get the highest resolution. Even 
     just implementing the null texture idea would save a lot of memory in ocean chunks, which should be fairly common. If 
     that's not sufficient I can always try deallocating (and not immediately loading) bake textures on chunks that aren't 
     visible. That might cause major performance issues when moving the camera, though, so I'm hesitant to do that.
1. Blending the contributions to my bake texture has proven a difficult task. And I know that blending multiple transparent objects is nontrivial. If I can't figure out how to make culture play nice with everything else, I might need to add an entirely new texture for baking, further exacerbating my memory problems.
   * Adding another texture is unacceptable. Performing another render pass, however, is much more reasonable. Since the 
     standard Blend directives haven't produced the results I need, I might be able to do something fancy with a "post- 
     process" pass that adds culture by sampling what's already been rendered and doing some more complex math on it. That 
     might be an operation similar to UI overlays. Maybe there's something I can learn there? At the very least I should 
     do some more research on semitransparent blending. The fact that I'm blending over a clear background might 
     complicate things, but surely that's been done before.
1. Multi-threading seems like a very good way of using CPU resources more efficiently and decreasing load times. But I've only engaged in the most trivial multi-threading tasks before. Given Unity's lack of support for the operation, adding parallelism to the codebase could open up a whole can of worms that I'm not equipped to deal with.
   * Apparently, Unity does have a job system for doing somewhat safe multithreading tasks. That was introduced in the 
     2018 version, so I don't think I have it in my current version, but I could always try updating. I can also make use 
     of standard .Net threads, though that incurs some extra difficulties. Regardless of the difficulty, multithreading is 
     a very important aspect of programming and I really ought to know how to do it. I can use this performance bottleneck 
     as a learning experience, perhaps.
1. Optimization is a game of diminishing returns, especially if I'm hacking away at the same basic plans the entire time. It's entirely possible that my current implementation cannot be optimized to get it where I want to go. And if that happens, I'm not sure what I'll do.
   * Even at this stage, with my current architecture, I have a bunch of ideas for reducing memory usage and processing 
     time. Compression, null bake textures, and multithreading alone are major potential sources of improved performance. 
     I highly doubt I'm about to run out of things to improve. If I do start running out of avenues of improvement, I can 
     always try reducing visual quality or trying completely new approaches. I'm sure there are others who've put lots of 
     thought into large, procedurally-generated terrains at runtime. Most of those focus on generating natural-looking 
     maps, but maybe I can take some lessons from their approaches.
1. Processing bake textures takes a lot of time, since I have to use ReadPixels() to pull data into the CPU. While switching to a compressed format might save memory, it'll probably also increase the burden on the CPU, which will increase the time it takes to load the game. That'll increase the need for multi-threading, which'll increase the complexity of the codebase. Compression could end up being so expensive as to not be worth the memory savings, especially if the level of compression is fairly modest.
   * Right now memory is the big bottleneck. Slow load times are not as big of a problem as the game crashing the whole 
     system. I feel like I have more room at the moment to change CPU performance than I do with memory performance. I can 
     imagine multithreading making the game run faster, but I cannot imagine how I'd make terrain baking work without lots 
     of textures. Taking burdens from main memory and placing them on the CPU is probably an acceptable tradeoff.

# Review

# Retrospective

## What went well?

## What could be improved?