# Goals
1. UI that scales reasonably with the size of the window.
1. All the non-unique buildings in the base game up to the Medieval era.
1. All the non-unique units in the base game up to the Medieval era.
1. The display of icons and images for resources, yields, buildings, units, improvements, abilities, and technologies.
1. Removal of resource distribution to cities, so that happiness is only calculated by the presence of some resource.
1. Global happiness and its proper display.
1. The gradual construction of improvements.
1. Better line-of-sight calculations.
1. The removal of health from the game.

# Risks and Mitigations
1. Adding a fuller complement of units and buildings comes with a bunch of unit- or building-specific tasks. Addressing these in a careless way could make the codebase unmanageable, or else introduce excessive coupling or messy anti-patterns.
   * I've already been considering the Decorator pattern for extending important modules. My codebase is already pretty 
     well-separated, so adding a few pieces of logic here and there might not be that big of a problem. There are certain 
     complex things, like Aqueducts, that I'll need to address. And I'll need to establish some way of defining unit 
     subtypes (cavalry, infantry, boats, and whatnot) that could make my existing unit types (LandMilitary, LandCivilian 
     and whatnot) confusing. I might consider removing the existing unit type property and replacing it with fields like 
     IsAquatic and IsNonCombatant. That'll require changing unit position logic and its test fixture, but shouldn't be too 
     big of an issue.
1. While I have some experience in working with responsive UIs (ones that adapt to the screen size) the amount and complexity of my current UI could make such a responsive design difficult, even with Unity's tools. Given the amount of information I need to display especially in the city display, I might struggle getting everything to fit properly.
   * This'll mostly require a lot of testing, and thus a lot of builds. I've got access to a bunch of different 
     resolutions, so I can at least check my results in a reasonable fashion. I could also make my UI visually simpler. 
     One way of doing that is to focus more heavily on icons as a way of consolidating space. That way, particularly small 
     resolutions won't feel as cramped because there's not as much stuff to read. It'll be an ongoing process, and I'll 
     probably have to flag a fairly generic issue to figure out what the real problems are. But I can always iterate on 
     it. For now, I just need the UI to be functional at different screen sizes.
1. Line-of-sight is not a well thought-out system at the moment, especially if I'm looking to make it prettier and more complete. Making sure that units disappear and that terrain features/elevations block or extend line of sight correctly could prove challenging. The number of special cases could make LineOfSightLogic unwieldy.
   * I can make units appear and disappear from view without interacting with shaders. I can just disable the MeshRenderer 
     for now and worry about circumvention of that system later as the exploits appear. I've got access to some tutorials 
     on line of sight that should be useful starting points. I've already demonstrated to myself that I can modify the 
     code the guide has provided me, so I'll almost certainly be able to repurpose the LOS code.
1. Gradual construction of improvements remains a messy consideration with unusual UI considerations that could lead to a bunch of buggy state-synchronizing code if I'm not careful.
   * I bet a state machine centered around either improvements or some ImprovementProject object might make this simpler. 
     I could keep track of whether a worker is actively working on it, and decrement some TurnsLeft counter every time a 
     round ends while in that state. I could do a similar thing to keep track of whether a worker is currently building an 
     improvement or not. Then all I have to do is check the current states of two state machines and change a number. 
     Transitions might be a bit fiddly, but I can use the same patterns I've been using up to this point to consolidate 
     the logic into a single location. That might help.
1. There are a lot of places where I'd want to use icons of various types. There's a very good chance that I'll forget a bunch of applications that might get buried as the scope of the game expands.
   * Once I've established the general idea of icons and how to display them, I can just flag bugs for missing icons as 
     they appear. As long as I can figure out how to place icons in-line with text (which is probably part of this task) 
     then I can just fill things in as needed. I'll have to make my icon display class relatively context-free, however.

# Review
I've fixed the scaling problems with my UI, added all of the unit content I expect to see in my subset of the game, and am very close to having all the building content, as well. Unfortunately the current implementation isn't particularly well-tested and there seem to be errors all throughout the codebase.

# Retrospective

## What went well?
1. I resolved almost every issue I opened.
1. My architecture proved fairly good at handling extension and the addition of new mechanics. I ended up adding a ton of smaller behaviors quickly and without changing the architecture in any substantial way.
1. TextMesh Pro proved to be a very valuable tool. Though there are still some issues with my use of it that I'll need to resolve, it has been enormously useful for injecting sprites into text in a sensible manner. That plugin ought to make future UI design a lot easier.
1. I managed to fix my UI without much difficulty. It turns out my understanding of Unity's UI system is sufficient to make things responsive to screen size.
1. I've brought the simulation and content of the game much closer to the source material. While I still need to address the considerable problem of missing assets, I've got all the units up to the Medieval era in the game. And I'm very close to adding all the buildings, as well.

## What could be improved?
1. I did not devote time on the last day of the Sprint to either building the project or hunting for and fixing bugs. As such, I don't have a huge amount of certainty in the correctness of my solution. It turns out that I was quite tired by the end of the sprint, which made it difficult to enforce any work beyond the issues I'd set before me. Since this tunnel-vision will likely remain a problem in the foreseeable future, I'm going to try and reverse things. Before I initialize Sprint 9, I'm going to spend some time running through the program in search of bugs and broken unit tests, so that I can address those problems at the beginning of the next sprint. I guess it doesn't matter if tasks overflow, so long as I'm fixing what's broken.
1. I don't think I prioritized this sprint very well. I had no tasks of desirable importance, yet I'm not convinced that all of my important tasks were all that important. Did I really need to implement rough terrain penalties at this stage in development, especially when I don't have basic functions like diplomacy and victory in the game? I did this because I wanted to get unit implementation out of the way, but I don't think that was the smartest plan. I should return to tasks more fundamental to the design itself. Though how I might keep myself from doing something like this in the future remains to be seen.
1. I don't think I tested my implementations thoroughly enough. I considered greenlit unit tests as an indication that the issue is done, but I haven't seen how a lot of the code I've written works in the fully-integrated environment. I need to stop considering issues resolved when their tests are greenlit and force myself to look at how the implementation plays out in the game itself before calling it done.
1. I don't have a good solution for sprite atlasing or for integrating new icons and images into the game. Unity's sprite atlasing system doesn't seem to give direct access to the atlases it generates, and my current solution for getting sprites into TextMesh Pro is fiddly and inefficient. I'll need to figure out how to automate that process so it's easier to drop new icons into the game.
1. It seems like I completely forgot to address the gradual construction of improvements and better line-of-sight calculations. There were no issues that addressed these supposed goals in a meaningful way. Just before I finish initializing a sprint, I should step away from it for a moment and take a bit of a break, then come back to it with fresh eyes and see if my issues are actually addressing the goals of the sprint. Maybe that'll help me catch structural problems with the sprint.