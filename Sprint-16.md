# Goals
1. Some passable form of map generation

# Risks and Mitigation
1. Procedurally generating maps is something I've never done. That lack of experience could hurt me substantially.
1. While the hex map guide I've been using up to this point has several sections on map generation, it's not clear how well they'll apply to my current implementation. I have changed a lot of what I've taken from that guide, which means its solutions might not produce good results.
1. Generating maps will require more than distributing continents. I'll also have to figure out how to distribute terrain shapes, vegetation, specialty resources, and player starting locations. That'll require policies for distribution and figuring out how to implement those policies, both things that I do not have at the moment.
1. Generating a large map is going to emphasize the severity of my performance problems. It's entirely possible that even simple maps have such poor performance that I can't work with them efficiently.
1. Generating a good map will require understanding how to set up good starting locations, hinterlands, regions of conflict, and whatnot. It'll be intrinsically tied to the design of the game. I do not have a very thorough understanding of Civ 5's design, which might make it very difficult to come up with reasonable solutions.

# Review

# Retrospective

## What went well?

## What could be improved?