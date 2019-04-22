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
   * 
1. Rendering the map is a fairly complex task with lots of moving parts. Trying to make things more efficient will likely involve changing lots of classes, especially in sections of the codebase that need to be redesigned to be more efficient. And since it's hard to regression test visual elements, that could cause lots of hidden problems.
1. Blending the various contributions to the Terrain bake texture has proven a constrained and difficult problem. It's not clear that the problem can be solved in its current presentation, which could put a very important subsystem in jeopardy.
1. Adding a large number of extra features to the map could cause significant performance problems, especially if they're not instanced properly. Given the heavy performance requirements of the project, that could become a severe issue.
1. Mountain heightmapping has proven difficult to resolve. I don't have a presentation-quality solution at the moment, so not finding a better one will leave my mountains in a very poor state.
1. My texture baking currently has very large memory requirements that'll expand enormously with the size of the map. It's entirely possible that my computer won't have enough RAM to run the game on its largest map setting, which cannot stand in a final product.

# Review

# Retrospective

## What went well?

## What could be improved?