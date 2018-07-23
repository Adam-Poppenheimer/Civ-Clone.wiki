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
1. Ensuring that starting locations have similar yields could make all starting locations feel samey, which would defeat the whole point of generating maps procedurally.
1. Map generation is currently in a somewhat messy and half-formed state. If I'm not careful, I could end up creating a rat's nest of code that's hard to extend or maintain.
1. I ran into many problems with river generation during my first attempt, many of which made it difficult to ensure the existence of sane rivers. I don't have a clear plan for resolving the problems I encountered.
1. While I can imagine how to create a map template for small and large continents, it's not clear how I'll make a template that can handle things like archipelagos.
1. It's not clear to me how I'll detect good starting locations once I have a map region, which could make it difficult to ensure balanced starts.


# Review


# Retrospective

## What went well?
1. 

## What could be improved?
1. 