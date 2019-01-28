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
I began by returning to the barbarian unit goals, beginning the sprint with an implementation of Pillage. I took this task as an opportunity to start generalizing my AI code a bit, which led to a barbarian-agnostic influence map system. Working through the Pillage goal also revealed a bunch of problems in my move unit goal, improvements, and my pillage handler that took a fair while to resolve. Particularly, I opted to remove the Animator from Improvement, as using it to select between states was enormous overkill.

After that, I decided to resolve an old problem that I hadn't elevated to importance until very recently: melee combat. It was always frustrating that you couldn't give a move and attack order at the same time, so I decided to provide that functionality to both the player and the AI. But this revealed a bunch of problems with how CombatExecuter was implemented and unit tested that I could not abide by. Thus I ended up spending an entire day refactoring CombatExecuter to make its unit tests simpler and more thorough. Mostly I separated a lot of its logic into more focused classes, which were must easier to test and understand. But it ended up making that section of the codebase much cleaner and easier to extend, so I think it was worth it.

I then returned to the barbarian AI, implementing the Capture Civilian goal. This required me to add an AttackUnitGoal, which revealed some small issues with combat that needed resolution. I needed to add success and fail actions to PerformMeleeAttack to properly handle success and failure declarations on AttackUnitGoal. I also added a class that determines the order in which units get attacked, which should help ensure that military units are attacked before civilian ones. After finishing that goal I added civilian capturing, a fairly simple task given the existence of the PostCombatResponder class.

Next was the Flee goal. I ended up using a logistic curve to prioritize the goal based on ally and enemy presence. It took a bit of time to configure the slope to make sure it acted reasonably, but overall the issue wasn't as challenging as other AI tasks and was resolved in a timely manner.

I rounded out the AI tasks by implementing the last significant barbarian goal: the generalized Attack. This induced a bit of reorganization (particularly the breaking up of a budding God Object), but I managed a basic implementation without much difficulty. I do believe, however, that the current implementation needs tweaking before it can be considered. I would've attended to the tweaking this sprint, but I wasn't sure what, exactly, needed to be done, so I opted to defer it until I've got a better grasp on the problem at hand.

# Retrospective

## What went well?
   *

## What could be improved?
   * 