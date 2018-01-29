# Goals
1. War and Combat
   * Get multiple civilizations going (modifiable in the editor).
   * Implement melee combat.
   * Implement ranged combat.
   * Implement city combat and capturing cities.
   * Handle unit destruction.
1. Units
   * Figure out LOS and how terrain blocks things.
   * Implement fog-of-war.
1. Cities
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

# Risks and Mitigations
1. As I add more and more complexity to the game, there's a good chance that my more impacted Canon and Logic classes will begin to bloat into unmanageable dimensions, which'll hurt development.
   * For some of the more complex classes, it might be time to switch to the Chain of Responsibility pattern, or something 
     similar to it. There's something to be said about passing queries (like CanPlaceUnitAtLocation) to a series of 
     smaller classes that check for specific things (terrain restrictions, units that are already there, foreign cities). 
     I might even be able to reuse some of those smaller classes in multiple contexts. I should look for an opportunity to 
     do that, but it's paramount that I don't start refactoring my classes until it's necessary. I've been down that road 
     before.
1. Making the tech tree look good might be quite difficult, and I don't have a clear plan for performing that task.
   * I can use a ScrollRect to get a large, scrollable space, which should resolve the issue of navigating the tech tree. 
     I think Civilization defines the location that technologies appear in the tech tree on the technology itself, so I 
     can add that to my Technology data structure to orient techs in space. I don't need to worry about icons for now (nor 
     will they be difficult to implement) so that just leaves drawing lines between techs to represent prerequisite 
     relationships. I just did a bit of research, and apparently Unity doesn't support 2D line-drawing out of the box. 
     However, there's a project called Unity UI Extensions that might have the line-drawing I'm looking for. I can check 
     it out, and if that doesn't work I can look for another solution. Worst case, I can use GL.Lines as a rough first 
     draft.
1. While I have ideas for rendering culture boundaries, I might find my understanding of the hex map I'm using is insufficient to do what I need to do.
   * I still have bookmarks to the tutorial, so I can always go back and read it. All I need to do is build a shader that 
     renders a single color and whose alpha transitions from zero (at the inside of the inner hex, maybe?) to one (at the 
     outer edge of the hex). I know this sort of outward-facing UV gradient was used for the water texture. I'll need to 
     add a new mesh for culture and modify the way those UVs are calculated (use ownership rather than elevation). I'm 
     pretty sure I know how to do that, and if I get stuck I know where the relevant information is. It shouldn't be too 
     arduous.
1. HexGridChunk is already massive to the point of being unwieldy. Adding even more code to it like I plan could exacerbate the problem and turn the class into something very unpleasant to deal with.
   * I don't have a clear way of separating HexGridChunk into pieces, since so much of it seems interrelated. I can try to 
     break it up into a handful of classes (maybe elevation, water, and roads?) to reduce the size of the code, though 
     it's not clear that this will help anything. I could resolve the issue by adding a lot of comments to the code to 
     make it easier to understand. Or I could simply leave it as it is and address the problem only if it becomes an 
     issue. It's not clear that separation is going to help me much here, since everything'll be tightly coupled anyways 
     and almost none of it is public.
1. I've never done anything like fog of war, and I don't have a good plan for implementing it.
   * Luckily for me, there's a fog of war section on the Hex Map Guide that I can work through which should help me deal 
     with the basics. If that doesn't work, I can search for other solutions. Fog of war is such a common gameplay element 
     that there must be tons of information on how to implement it. I would be shocked if I couldn't find another helpful 
     guide.
1. I might spend far too much time building unit tests and not enough time actually building the game, which could slow progress substantially.
   * I'll avoid tests for any UI elements and anything related to the geometry of the map. I don't think those are useful 
     anyhow. It still seems prudent to have tests for gameplay logic, though I can structure my classes to make them 
     easier to test. Side effects, for instance, seem like they add a lot of complexity and messiness. I can try to keep 
     my classes stateless whenever possible.
1. I might not have budgeted enough tasks and might run into the same lack of things to do that I have in the past.
   * I went back to my task list and added a few more things to do. If I run into this problem again, hopefully I'll be 
     able to come up with more things to do, though that's not gone brilliantly in the past. One thing I could try is a 
     mid-sprint analysis. Since it's unlikely that I'll finish these tasks in the first week, I can come back next Monday 
     (or Sunday, or whenever) and see if I need to repopulate my next steps then. That might help structure task addition 
     if it becomes an issue.

# Review
I managed to add combat, technology, and visible cultural boundaries to the game. I've substantially improved the UI and have made it a lot easier to figure out what's going on. There's now city capturing, more diverse improvements, and more opportunity to change the appearance of various important elements. However, my changes seem to have introduced several exception-throwing bugs that are getting in the way of things. I still haven't created a strong separation between the civilization the player controls and other, foreign civilizations. And though I've got a class for handling line-of-sight, it's not been tested in integration yet. I've also intentionally started to reduce the amount of the codebase that's under unit tests, as it's not clear if they're worth the effort of building them in many cases.

# Retrospective

## What went well?
1. I accomplished the majority of the goals for this sprint.
1. I've made a fairly stable and user-friendly combat system that should serve me for quite some time.
1. I successfully worked through the geometry and shader code necessary to make cultural boundaries work.
1. I had pretty good task prioritization. All of the critical issues were resolved before all of the important ones, which were resolved before anything desirable came into play.
1. My signal architecture is proving quite useful. I was able to, without much difficulty, completely change the way City pointer events fired and it didn't affect hardly any of my codebase.

## What could be improved?
1. I've introduced a bunch of bugs into the codebase that I'll need to spend some time stomping out, which'll waste time in Sprint 6. I should consider blocking off time at the end of the sprint to search for and resolve bugs (maybe Friday on the second week?) so that I force myself to search for and address problems with my implementation before moving on.
1. I intentionally stepped away from Test-Driven Development during this sprint and I have no idea if it was a smart choice. On the one hand, not having to build tests for all of my UI sped development up considerably, as did ignoring the trivial methods of simulation classes. On the other, maybe the large number of bugs in the codebase are a direct result of less unit testing. I need some objective way of analyzing the value of unit tests so that I can wrap my head around their place in software development. But for the life of me I can't think of a better way than going without for a while.
1. HexGridChunk has ballooned to unmanageable proportions. It's over 1200 lines of code, which is far, far too much. I need to spend some time separating it into individual chunks, maybe with a base class for commonly-needed methods, so that it's easier to understand.
1. My codebase remains largely undocumented, save for my commitment to descriptive naming. This remains a slowly-exacerbating issue given how enormously boring it is to do such documentation. I need to start devoting a few low-priority pomodoros every sprint to wearing down the documentation backlog. I should also figure out what documentation is important so I can focus only on what matters. That'll probably involve creating a list of important-to-document things.
1. While I'm still interested in the more vertical interpretation of Civ 5, I don't have a clear vision for what that'd look like, or a clear plan for where development should go over the next 5 months. My lack of design experience and lack of interpersonal feedback are making it a lot harder to figure out what I should do. I should probably adhere more closely to the cloning plan for now, implementing features I know I'll need in a fleshed-out experience while I figure out what I want things to look like. I might also consider devoting a sprint specifically to this question, so I know what I want to do.
1. I have not built the project since I began it. Before I begin on Sprint 6's features but after bugfixing, I should build the project and work through any problems that emerge. And from now on I should run weekly builds so I can fix inconsistencies as they appear.
1. There are inconsistencies in the way I'm handling signals that should be addressed. It doesn't make sense to use both Zenject Signals and UniRx Subjects and Observables. I should enforce the use of UniRx on the whole codebase to make things more consistent.

