# Goals
1. Experience and promotion trees.
1. The ability to fortify.
1. The ability to pillage.
1. Unit maintenance.
1. The notion of fresh water.
1. The notion of shallow and deep water.
1. Rivers that run along the edges of cells.
1. Elevation and water that more closely resembles the base game.
1. Bugfixing of existing components.
1. The ability to spend culture on social policies.

# Risks and Mitigations
1. Changing where rivers appear is going to require major changes to the way the terrain mesh is generated. Since that section of the codebase is both fairly complex and very, very messy, that could end up opening an enormous can of worms that'll take me weeks to figure out.
   * The state of the HexMap namespace would be a problem even if I never touched it again. It needs to be extensively 
     refactored and regression-tested anyways. This simply gives me a clear reason to spend time modifying it, which'll 
     make things better in the long run. And the appearance of the map is important enough to justify weeks of work. The 
     simplification I'm planning for the map's representation should help make things easier, as well. If it starts 
     becoming a big problem, I can always take stop-gap measures (like representing rivers as something other than 
     deformations in the terrain mesh) as partial solutions.
1. Because of what it modifies and how I acquired it, my HexMap namespace has no test coverage. This means that tinkering around in it could create a ton of bugs that I wouldn't immediately become aware of.
   * Since all of the pieces of HexMap I'm going to modify are decoupled from the rest of the codebase, the bugs I'm 
     likely to get will be visual rather than problems with the simulation. That should at least contain the problems, 
     making them easier to find and resolve. As long as I build things out in stages and carefully consider all the edge 
     cases (using the original guide as a starting point) I should be able to avoid most latent visual glitches.
1. Making rivers run along the edges of cells might make it difficult to define where rivers appear, since they cannot be as trivially associated with a particular cell as before.
   * 
1. Many of the social policies up to the medieval era require pieces of the game I've not and might never implement, which decrease the value of their implementation.
   * 
1. While I've become more aware of the places in my codebase likely to cause problems, going into the innumerable classes with incomplete test coverage and adding automated tests would take an enormous amount of time. But the ad-hoc testing I've been using to find bugs thus far will become less and less effective at finding problems as the obvious and close-to-startup problems disappear. Thus I don't have a good way of ensuring code quality for classes not already under tests.
   * 
1. 

# Review

# Retrospective

## What went well?
1. 

## What could be improved?
1. 