# Goals
   * Procedural generation of maps.
   * A data-driven way of defining map templates, in the same way continent and region templates exist now.
   * A small continents map generator, where players are scattered in pairs across some number of small continents.
   * Procedural distribution of rivers and fresh water.
   * Procedural distribution of strategic, luxury, and bonus resources.
   * Statistical balancing of starting locations, so that every starting location has approximately equal amounts of 
     resources and yields available to them.
   * Procedural placement of the starting units of civilizations in ideal first-city locations.

# Risks and Mitigation
1. Ensuring that starting regions have similar yields could end up taking a tremendous amount of time, which could make map generation impractically slow.
   * Ostensibly I can keep a running tally of gold, production, and food yields. I can then build some strategies for 
     increasing any of these yields and then call into these strategies for the yield with the largest disparity. I'll 
     need to come up with a strategy for estimating the yield of resources, hills, and terrain types. That might require 
     knowledge of cell yield, improvements, and technologies, which could confuse things a bit. At the very least I can 
     separate that logic into separate classes and keep it away from region generation and resource balancing. That should 
     make things easier to work through.
1. Ensuring that starting locations have similar yields could make all starting locations feel samey, which would defeat the whole point of generating maps procedurally.
   * I'm not sure how big of a problem this'll be. Chances are good that it won't be, especially since there'll be many 
     ways of addressing a particular resource abundance or shortage. If it turns out to be a problem, I can add a number 
     of yield templates that a starting region can go for. For instance, there might be some starting locations with less 
     food and gold but more production. Or there might be some starting regions with more yield but fewer specialty 
     resources to trade. But I should defer that until starting location sameness becomes a problem, which it might never.
1. Map generation is currently in a somewhat messy and half-formed state. If I'm not careful, I could end up creating a rat's nest of code that's hard to extend or maintain.
   * I already have a pattern for region and continent generation that I can apply to map generation as a whole. I know I've had problems figuring out what my weight and filter functions should consider. I'll need to spend some time standardizing those. The most important thing will be spending some time early on cleaning things up. I'll need to attend to that continuously every time I add something new
1. I ran into many problems with river generation during my first attempt, many of which made it difficult to ensure the existence of sane rivers. I don't have a clear plan for resolving the problems I encountered.
1. While I can imagine how to create a map template for small and large continents, it's not clear how I'll make a template that can handle things like archipelagos.
1. It's not clear to me how I'll detect good starting locations once I have a map region, which could make it difficult to ensure balanced starts.


# Review


# Retrospective

## What went well?
1. 

## What could be improved?
1. 