# Goals
   * A full implementation of the barbarian AI.
   * Some sensible way of displaying farms.
   * All wonders up to the Medieval era.
   * The Liberty policy tree.
   * The Honor policy tree.

# Risks and Mitigation
1. While the architecture for my barbarian AI seems generally fairly solid at encapsulating components of the problem, that encapsulation breaks down when it comes to determining goal utility. As it stands, the utility of each goal is implicitly connected to the utility of every other goal. That could make it difficult to balance the utilities of my goals to create reasonable behavior.
   * This might be an unavoidable complexity. I like the fact that BarbarianUnitBrain (and, in fact, the rest of the 
     codebase) is agnostic to the number and types of goals right now. In theory I could centralize the utility 
     calculations, creating a UnitGoalUtilityLogic class, but that would create a class that would need a direct coupling 
     to all the goal brains to intelligently select between them, or else do something similarly unpleasant. It might be 
     smart to defer any action on this front until it becomes a very clear problem. It's entirely possible I'm worrying 
     about nothing. But if problems do arise, a single utility logic class seems like the next best way to go, despite its 
     problems. 
1. Now that AI is beginning to seem like a more reasonable task, it seems much more feasible that I might add city states and computer-controlled civs to the game. But my barbarian-focused AI code isn't designed in a particularly decoupled fashion, which could make it hard to cleanly repurpose its logic in the future and maintain a larger collection of AI in the face of additions and bugfixes.
   * I've already decoupled unit commands and their execution from the barbarian AI. That's certainly a start. It's 
     possible that I could establish a more generic UnitBrain in place of BarbarianUnitBrain, and a corresponding 
     IUnitGoalBrain interface to replace the IBarianGoalBrain class I've already got. Most of the Barbarian goals are 
     specific to the subsystem's needs, but I might be able to generalize the Wait Until Healed, Flee, and Attack Units 
     goals, depending on how my hypothetical city states and AI opponents want to manage their units. Since I don't know 
     what those hypothetical classes need, I can't know for sure where the generalization will come in. But I can probably 
     facilitate future changes by continuing to separate my code and making sure everything's in small, decoupled chunks. 
     That'll make it easier to change things in the future, since I'll be able to grab individual units of behavior and 
     generalize them.
1. I've tried at least twice to build a solution for farms and neither attempt led to a good result. Given the importance of the issue, I can't simply de-prioritize it and defer it until later. I might struggle to come up with even a partial solution to the issue.
   * I think the mitigation for this issue from Sprint 26 still holds. Switching out the terrain texture for farms and 
     doing nothing else is a reasonable first pass. Good-looking farms can be a stretch goal if I get to it, or if the 
     fading farms look particularly bad.
1. Culture and rivers both contains unusual triangulation strategies. Their combination (which is necessary to conform cultural boundaries to rivers) might prove messy, buggy, and unwieldy.
   * The mitigation from Sprint 26 has some value here. There might be a more intensive re-architecting in store for 
     triangulation. I need to put terrain mesh triangulation under some amount of unit tests at some point. Culture 
     bumping up against rivers might be a good time to try some things to clean the HexMap namespace up and extend test 
     coverage at least a little bit.

# Review

# Retrospective

## What went well?
   *

## What could be improved?
   * 