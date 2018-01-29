# Goals
1. The Map
   * Implement line-of-sight and fog of war.
1. Aesthetics
   * Add terrain textures to the game.
1. Cities
   * Add happiness, which modifies the number of productive workers available.
   * Add health, which modifies the amount of food generated.
1. Resources
   * Add bonus resources that increase the yield of tiles, permit certain improvements, and provide health.
   * Add strategic resources that are required for the production and maintenance of certain units.
   * Add luxury resources that increase the yield of tiles, permit certain improvements, and provide happiness.
1. Improvements
   * Reintroduce gradual construction of improvements.
   * Add the construction of roads.
1. Diplomacy
   * Add resource trading, facilitated by roads.
   * Add the ability to trade cities and gold.
   * Add war and peace declarations.
1. General
   * Formalize the difference between civilizations (the player can only see and control units belonging to them, can only 
     attack units and cities belonging to civilizations they're at war with).
   * Add serialization and deserialization of maps.
   * Divide rounds into turns, where each turn lets a specific player take actions.

# Risks and Mitigations
1. Map serialization will have to change every time I add a new element to the game that needs to be recorded. If I'm not careful, that'll force me to redesign serialization every time I make a small change to the game, which would waste a lot of time.
   * While the Hex Map guide I've found has a section on serialization, I'll probably avoid using it. I've made good use 
     of DataContractSerializer to perform version-friendly serialization, and I'll probably use that here, as well. I'll 
     have to separate serialization into its own set of classes and do whatever I can to avoid version changing problems. 
     That'll mean things like storing technologies, unit templates, and building templates by name rather than by their 
     properties. And I'll have to come up with solutions to empty fields. Luckily I'm already using the Factory pattern 
     extensively, and my architecture's designed to make it relatively easy to rebuild a map from fairly simple data. 
     Still, I need to be careful and unit test things thoroughly.
1. Fully-featured diplomacy will require computer opponents to make decisions about what deals to make and accept. That'll require AI, which is something I'm not ready to develop.
   * I can simplify this by changing what I'm after. This version of the game can aim for hot-seat multiplayer only, which 
     allows me to avoid AI. I'll need some way of sending, receiving, and handling deal accepts and rejects for that to 
     work, but I won't need to fiddle with the AI. While I'm at it, I should make sure that whatever I use to send off 
     diplomatic offers can be easily consumed by future AI code, so that the diplomacy screen doesn't need to couple 
     itself to the AI.
1. I removed timed construction of improvements because my ability execution system was wonky. That hasn't changed, and if I try to build more complexity into that system it could lead to all sorts of problems.
   * My Ongoing Ability paradigm was confusing, and the logic I used for partially-completed improvements was not 
     brilliant. I can simplify this by adding an intermediate object, something like ImprovementProject, that handles the 
     creation of improvements much like ProductionProject does for units and buildings. That project can be the sole 
     result of a Build Improvement ability. I can provide a new ability that lets a worker add work to an 
     ImprovementProject and have an ImprovementProject progress itself if a worker ends its turn at the project with 
     movement to spare. I could also attach the worker to the project when it uses either of its improvement-building 
     abilities, advance the project while the worker's attached, and then detach it if the worker ever moves. I could use 
     an intermediate Canon class to handle the connection and signals to break it.
1. I've not worked a lot with texture code before. Adding blended textures, therefore, might prove challenging to understand even with the guide I've been using.
   * I'll have to work through things carefully, making sure that I understand what's happening before moving on. If I 
     start getting confused I can always look for other educational sources. I've got to imagine texture blending is a 
     pretty common topic. I doubt I'll have a hard time finding more resources on it.
1. Formalizing civilization differences and changing the structure of the turn will require major changes to systems absolutely core to the game. There's a good chance that it'll lead to enormous problems if my architecture has flaws and I'm not careful.
   * I designed turn execution the way I did for precisely this reason. That's why City isn't coupled to turn 
     incrementation, and why TurnExecuter is a separate class. I don't expect a lot of problems to ripple out from this 
     decision, though it's entirely possible that I introduce bugs in the turn-changing itself. I can solve that through 
     very thorough and careful regression testing and test-driven development. As long as I don't leave anything 
     unspecified I should be able to build something acceptable.
1. If I don't build carefully enough, I'll end up passing half-baked solutions into the next sprint, which'll either eat up development time or continue to propagate and keep causing problems.
   * I'll devote the entirety of the last Friday to searching for and fixing bugs, as well as resolving the build. There 
     will be no feature-development on that day specifically so that I can catch and resolve problems. I can add new 
     features if there's any time left I'll probably need to do that retroactively for Sprint 5, as well, so I'll slot in 
     a few early tasks for quashing bugs before I move on to Sprint 6 features.
1. Some of the goals I've flagged involve small additions to a lot of subsystems. That might make it difficult to determine what effects something like, say, on-map resources has on the codebase, which could make such things difficult to reason about.
   * This might call for the Decorator pattern. I might keep resource-related changes to project validity, improvement 
     validity, happiness, and food inside a MapResources namespace and inject them into various Logic and Canon classes. 
     Doing so could require a major refactor of those classes that might not be worth my time, especially if the new 
     classes only contain a few lines of code. I could also do a half-measure: leave everything as it is and use Decorator 
     for all the new stuff.
1. Line of sight and fog of war are things I've never implemented. Though I have a useful guide for both concepts, if I don't understand how they work I'll be left with a system I don't understand and cannot change.
   * This is another well-walked path for which there are bound to be other guides. I can work carefully through what I 
     have and make sure that I understand things before moving on.
1. I don't have a clear way of visually representing bonus, strategic, and luxury resources on the world map.
   * FeatureManager is the obvious candidate for this, but I'm not particularly fond of that class, nor the way it gets 
     called. I should remove all cell adornment logic from HexGridChunk and put it into FeatureManager, and then decide 
     how to add things like trees, buildings, and resources there.

# Review


# Retrospective
## What went well?

## What could be improved?