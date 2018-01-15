# Goals
1. War and Combat
   * Get multiple civilizations going (modifiable in the editor).
   * Implement melee combat.
   * Implement ranged combat.
   * Handle unit destruction.
1. Units
   * Figure out LOS and how terrain blocks things.
   * Implement fog-of-war.
1. Cities
   * Let buildings provide percentage changes to yields.
   * Let buildings provide production modifiers to particular project types.
   * Tooltips describing what buildings do (maybe provide descriptions).
1. Technology
   * Get a reasonable and configurable UI working.
   * Add research as a resource and let civilizations research techs.
   * Use technologies to change unit permissions, improvement permissions, and yields.
1. Aesthetics
   * Render culture boundaries.
   * Better-looking cities, with buildings spread over a tile and maybe its neighbors.
1. Tile Improvements
   * Add different models for different improvement types.
   * Add lumber mills.
   * Add fortresses.
1. Resources
   * Add bonus resources and associate them with certain improvements.

#Risks and Mitigations
1. As I add more and more complexity to the game, there's a good chance that my more impacted Canon and Logic classes will begin to bloat into unmanageable dimensions, which'll hurt development.
1. Making the tech tree look good might be quite difficult, and I don't have a clear plan for performing that task.
1. While I have ideas for rendering culture boundaries, I might find my understanding of the hex map I'm using is insufficient to do what I need to do.
1. HexGridChunk is already massive to the point of being unwieldy. Adding even more code to it like I plan could exacerbate the problem and turn the class into some very unpleasant to deal with.
1. I've never done anything like fog of war, and I don't have a good plan for implementing it.
1. I might spend far too much time building unit tests and not enough time actually building the game, which could slow progress substantially.
1. I might not have budgeted enough tasks and might run into the same lack of things to do that I have in the past.
   * I went back to my task list and added a few more things to do. If I run into this problem again, hopefully I'll be 
     able to come up with more things to do, though that's not gone brilliantly in the past. One thing I could try is a 
     mid-sprint analysis. Since it's unlikely that I'll finish these tasks in the first week, I can come back next Monday 
     (or Sunday, or whenever) and see if I need to repopulate my next steps then. That might help structure task addition 
     if it becomes an issue.

# Review


# Retrospective

## What went well?
1. 

## What could be improved?
1. 

