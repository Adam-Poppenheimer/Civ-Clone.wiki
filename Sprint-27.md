# Goals
   * A full implementation of the barbarian AI.
   * Some sensible way of displaying farms.
   * All wonders up to the Medieval era.
   * The Liberty policy tree.
   * The Honor policy tree.

# Risks and Mitigation
1. While the architecture for my barbarian AI seems generally fairly solid at encapsulating components of the problem, that encapsulation breaks down when it comes to determining goal utility. As it stands, the utility of each goal is implicitly connected to the utility of every other goal. That could make it difficult to balance the utilities of my goals to create reasonable behavior.
   * 
1. Now that AI is beginning to seem like a more reasonable task, it seems much more feasible that I might add city states and computer-controlled civs to the game. But my barbarian-focused AI code isn't designed in a particularly decoupled fashion, which could make it hard to cleanly repurpose its logic in the future and maintain a larger collection of AI in the face of additions and bugfixes.
   * 
1. I've tried at least twice to build a solution for farms and neither attempt led to a good result. Given the importance of the issue, I can't simply de-prioritize it and defer it until later. I might struggle to come up with even a partial solution to the issue.
   *
1. Culture and rivers both contains unusual triangulation strategies. Their combination (which is necessary to conform cultural boundaries to rivers) might prove messy, buggy, and unwieldy.
   * 

# Review

# Retrospective

## What went well?
   *

## What could be improved?
   * 