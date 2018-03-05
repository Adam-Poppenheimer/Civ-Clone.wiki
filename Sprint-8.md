# Goals
1. UI that scales reasonably with the size of the window.
1. All the non-unique buildings in the base game up to the Medieval era.
1. All the non-unique units in the base game up to the Medieval era.
1. The display of icons and images for resources, yields, buildings, units, improvements, abilities, and technologies.
1. Removal of resource distribution to cities, so that happiness is only calculated by the presence of some resource.
1. An indication of the happiness of a particular city.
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

# Retrospective

## What went well?
1.

## What could be improved?
1. 