# Goals
1. Some passable form of map generation

# Risks and Mitigation
1. Procedurally generating maps is something I've never done. That lack of experience could hurt me substantially.
   * Luckily the hex map guide I've been using has sections on procedural generation of maps. I can start there to get a 
     basic sense of how such things are supposed to work. If that's not sufficient, I can spend some time looking for 
     other techniques that people have used. I suspect this sprint will primarily be a learning experience and I should 
     treat it as such.
1. While the hex map guide I've been using up to this point has several sections on map generation, it's not clear how well they'll apply to my current implementation. I have changed a lot of what I've taken from that guide, which means its solutions might not produce good results.
   * There are some fundamental things from the guide I'll definitely need; building continents, simulating a water cycle, 
     and determining biomes will all be important. The basic logic for rivers and vegetation I can almost certainly make 
     use of. Elevation will be less useful. If it turns out that the guide's implementation doesn't work as a good base, I 
     can always look for another solution. I'm sure there's more information on procedural generation of maps. Maybe I can 
     find out how Civ 5 does it.
1. Generating maps will require more than distributing continents. I'll also have to figure out how to distribute terrain shapes, vegetation, specialty resources, and player starting locations. That'll require policies for distribution and figuring out how to implement those policies, both things that I do not have at the moment.
   * There are a couple of things I can do here. For starters, I can study Civ 5's map generation for ideas about how it 
     does what it does, what its priorities are, and whatnot. I can look for more specific information online. At the end 
     of the day, I don't need my map generation to be perfect, and I can build it in steps. I can start with a fairly 
     rigid template for nearby hills, forests, luxury resources, and strategic resources and make it more sophisticated 
     from there.
1. Generating a large map is going to emphasize the severity of my performance problems. It's entirely possible that even simple maps have such poor performance that I can't work with them efficiently.
   * The performance problems will have to be addressed one way or another. If anything, random map generation will give 
     me a much better sense of where those problems arise and how I might solve them, since it'll produce more typical 
     results I can use as a benchmark. Probably I'll defer such performance considerations until next sprint, but if they 
     start getting too severe I can set aside map generation and work on improving performance. The important thing is to 
     prioritize work. If performance becomes a higher-priority issue that more sophisticated map generation, then that's 
     what I should be working on anyways.
1. Generating a good map will require understanding how to set up good starting locations, hinterlands, regions of conflict, and whatnot. It'll be intrinsically tied to the design of the game. I do not have a very thorough understanding of Civ 5's design, which might make it very difficult to come up with reasonable solutions.
   * While I don't know how Civ 5 was designed, I have played it for hundreds of hours. My familiarity with it is one of 
     the reasons I chose to clone it. I can spend some time studying Civ 5's randomly-generated maps, trying to figure out 
     how they function. I can also spend some time looking for talks or lectures on 4X map generation more generally to 
     give me a sense of what I need to worry about. And of course I can build it in stages. More important than building a 
     balanced map is building any map at all. I can slowly add more complexity as time goes on.

# Review

# Retrospective

## What went well?

## What could be improved?