# Product Backlog Tasks
1. All code, including UI code, is thoroughly unit-tested and documented.
1. The map consists of terrain types (grasslands, plains, desert, tundra, ice, shallow water, and deep water) that modify the game.
1. The terrain types, shapes, and features of the map are visually reflected so that there is no ambiguity between them.
1. The map should look like a continuous piece of terrain viewed from above, and should have various objects that represent cities, units, improvements, terrain features, and other important gameplay elements that are associated with tiles.
1. The appearance of a given map should be observable at design time.
1. Designers can create maps in the Scene view and easily save them to a persistent format.
1. There should be a system that can automatically generate a random map.
1. The map generation system should generate something fairly balanced with features that enable interesting gameplay interactions.
1. Map generation should be configurable at both design- and run-time.
1. Generated maps should be valid at both design and runtime.

# Basic Design

## Story
Still derivative of the original game, and still not a priority.

## Mechanics
In addition to the results of the last sprint, players are presented with either a map created at design time or a randomly generated map created at runtime. They may or may not be able to choose which of these they operate on.

## Aesthetics
Instead of being a grid of polygonal hex tiles, the map of the game should be represented as a continuous terrain. This terrain should map one-to-one to the logical grid the game's mechanics interact with. Tile shape should be represented by the shape of this terrain at particular locations. Tile terrain should be represented by textures painted onto the terrain. These textures should blend smoothly into each-other. Tile features should be represented as visual structures placed on the terrain that are immediately recognizable. Units, cities, and improvements should all be embedded into this terrain and should be immediately recognizable. Buildings should have a visual representation in the cities in which they belong, and designers should be able to assign models to a given building template.

## Technology
The game is built with Unity 3D 5.6, with Visual Studio 2015 as an IDE. Version control and project management is facilitated by GitHub. The project includes Zenject, NUnit, Moq, and UniRx as plugins. It'll also make use of Unity's terrain engine.

# Risk and Mitigations
1. I've never worked with terrains in Unity, which means I've no idea how easy or difficult working through this is going to be.
   * There are a few things I can do to make this problem easier. One is to do research on how terrains are used. Another 
     is to do some experimentation ahead of time to get some idea how this is all supposed to work. This might be a task 
     separate from the codebase entirely. Maybe I should spend some time in a fresh project trying to perform basic 
     operations on terrains at runtime. Once I've done that, I can return to my issues and more accurately estimate how 
     long things will take.
1. I've never done procedural mesh or texture generation. While I have some ideas of how I might do what I need to do, it's entirely possible I'll find myself in way over my head.
   * Unity's Terrain system might have texture generation built into it from the start. But given that the mesh generation 
     I'm doing is in a fairly limited scope, there's things I can do to get decent partial results without too much 
     difficulty. One is to apply a standard heightmap to every tile of a particular shape and terrain type. That'll work 
     fine for hills and mountains, though it might be a problem for water tiles, since their shape depends on the terrain 
     around them. With partial solutions in tow, I can then try more sophisticated things without worrying about ending up 
     empty-handed. I can also do some research ahead of time on how to procedurally generate terrains like this, which'll 
     at least give me some ideas. 
1. Generating a random map is going to require a lot of design work, which I'm not particularly well-equipped to test and iterate upon.
   * How much sophistication I add to this system depends largely on how much time I have left after displaying the 
     terrain. I can start with prefabricated starting locations for each civilization surrounded by interstitial terrain. 
     It's unlikely I'll want anything more sophisticated than that for now, unless I've got a lot of time left over. If I 
     do, I can do some research on how the original designers generated their maps for guidance, or how similar games 
     manage their world generation. Worst case scenario, my attempt will give me a much better idea of the complexity of 
     this task, which'll help me ask more intelligent questions later on down the line.
1. Generating a random map might require a lot of complicated algorithms, or knowledge that I don't currently possess.
   * The easiest way to solve this problem is to learn what's already known. I shouldn't try to derive this information 
     from first principles. I should look for industry standards and existing designs, cloning what'll work for me and 
     iterating whatever else I require.
1. While I've got a plan for serializing sessions of play as they stand, such a system might be very brittle to any changes in the codebase. If I don't build the serialization logic in an extensible way, I'll have to constantly go back and fiddle with it whenever I change something. And I don't have a clear plan for making serialization extensible.
   * One way of making serialization extensible is to delegate some of the logic to the object being serialized. For 
     instance, adding a SerializeToMap() method to City means that City is responsible for managing its own serialization. 
     But that seems very, very messy given my current architecture, where a lot of the properties I'd like to serialize 
     are not managed by city (Civilization ownership, for instance). Another is to create a CitySerializer class that 
     knows how to store the data of a particular City persistently. That way, if I ever change a class in Cities I'll only 
     need to modify CitySerializer. I'll also need to make sure not to store only the bare minimum amount of information 
     required to regenerate various objects. Units, for instance, should store the names of their templates rather than 
     the statistics of those templates. They should be regenerated from a template of the same name, possibly with default 
     behavior when such a template doesn't exist. That way data can change somewhat without affecting the serialization 
     system.
1. Map generation will be a complex affair, and I can only speak to some aspects of it now. If I don't set up my map generating system in a modular way, so that I can add and remove individual logical components, then I'll end up with a rat's nest of logic that's impossible to maintain.
   * I've been thinking about a way of generating maps that divides the world into a number of sub-regions, and keeps on 
     dividing those sub-regions into smaller sub-regions until the system reaches some atomically-sized element that it 
     can build with. Those sub-regions might be a reasonable way of programmatically dividing the problem, as well. I can 
     leave the sub-regions very simple to begin with and elaborate upon them (possibly with nested sub-regions) as 
     development advances. That might keep complexity down and facilitate extension later on.
1. Displaying water on the map might pose a particular challenge. I can't render it with a terrain matrix alone, and I'm not sure how well Unity's water system will work for my purposes.
   * I can begin by resorting to a tried-and-true method. If I create a single plane of water, then all I need to do to 
     carve out lakes and oceans is to lower the elevation of particular parts of the map so they drop below that plane. 
     That shouldn't be too difficult, as long as I can figure out how to carve out tiles properly.
1. There's all sorts of detail that should be present in the final product that aren't a priority at this time. If I lose myself in getting every little thing to look perfect, I could waste weeks or months of development time while other, more important issues languish.
   * I'll need to keep in mind why I'm doing this task now and not later. I need two things quite badly: the ability to 
     design maps, and the ability to see what's going on. If I focus on the practical aspects especially of communicating 
     data visually, I should be able to avoid polishing things unnecessarily.
1. While I know how to use LineRenderer to draw effective 2D lines, it's not clear to me how I'll represent the culture boundaries of various cities when I've got a 3D map viewed from a non-orthogonal angle. It'll be even more complicated to draw that line if it needs to conform to the terrain.
   * LineRenderer might cover this case automatically. It does permit 3D lines, but unfortunately seems to draw 
     billboards, which won't work for my needs. I could give in an purchase a line-drawing solution (I think I've seen 
     Vectrosity bouncing around the web) that might help my cause. Figuring out the positions on the terrain map to draw 
     the cultural boundaries will require figuring out the elevation of various points between hex vertices. I can reduce 
     that to figuring out intervening points on a line, and then use logic I built in Blobgistics to highlight coherent 
     regions of culture. I'll need to do some research before I commit to a plan.


# Review
With substantial assistance from Catlike Coding's Hex Map Guide, I've made considerable progress. My map now looks like a map, with different terrains, forests, elevation, water, rivers, and roads, not to mention a full map editor so I can actually build maps. I've integrated the code from the guide into my codebase fairly completely and everything seems to be in working order. Units are now pathfinding around submerged tiles, up slopes, and through forests correctly. I don't have map serialization working and I didn't even begin on map generation, but overall things are going quite well.

I've not iterated on the appearance of cities at all, nor have I started rendering cultural boundaries, though I have ideas for both of these things (with techniques I've learned from the guide). I also need to start using real textures instead of flat colors to render my map, though that'll have to come later.

# Retrospective

## What went well?
1. I went through the Hex Map Guide way faster than I expected. The game looks much better than I thought it would after 2 weeks of work.
1. The new elevation-centric model for map design has filled my head with all sorts of ideas about what this game might become. I'm probably going to start pulling away from cloning Civilization 5 and head towards my own design, which has me excited to advance the project.
1. I've learned a pretty solid amount about procedural meshes, geometry, shaders, and animated textures. I'm much more aware of the importance of UV coordinates and how to apply noise intelligently to the game using Perlin Noise and Hash Maps. I even have some better ideas about how to reason with geometry by making sure that all new values are derived from existing, mathematically salient ones.
1. I've found an excellent resource for extending my knowledge about all sorts of game programming concepts. I'll almost certainly return to the Hex Map Guide to help flesh some more things out, and will likely peruse the other tutorials (especially those on graphical concepts) that Catlike Coding has produced.
1. My UI system is proving reasonably extensible. The Animation system's support for sub-machines and graphical representation of transitions is giving me enough control to do what I need it to.

## What could be improved?
1. Flagging map generation as an important goal was a foolish prospect. I don't even know what a pre-designed map should look like, let alone how to generate good maps programmatically. This leads me to believe that I can't just prioritize tasks. I also need to figure out what things I can reasonably accomplish given the current state of the project.
1. The product backlog is not helping my cause. I'm populating it only as I need it, only with tasks I think I need at the moment. Most of the things I declare are either weirdly specific or not of clear value. And it's not helping me reason in a long-term sense about the project. I need to develop a more effective way of charting a longer-term course, or at least reasoning about problems on a multi-sprint scale. I'll spend some time before initiating Sprint 5 coming up with something.
1. Once again, I ran into the task-apathy problem I've been encountering for a while. Mostly this happened because a large amount of the work I budgeted was simply invalid; I shouldn't have worked on the map generation tasks anyways. I also raced through the Hex Map Guide a lot faster than I'd anticipated, which left me without much of meaning to do. I can solve this by choosing more relevant tasks that aren't reliant upon each-other or future work.
1. I'm beginning to wonder where exactly I should be applying unit tests. They take up so much time that I should only build them if I think they're going to help me. I should probably focus my unit testing on core gameplay logic, or important aspects of the simulation. Unit testing geometry (like I was considering for the HexMap namespace) sounds like a disastrous time. I'm not sure if unit testing the UI is a smart play, either. I should try going lighter on the tests for a while, or ignoring tests in certain namespaces, to see if this dearth of regression testing causes any problems. If it does, it'll give me a sense of how important unit testing is. If not, it'll show me that I'm wasting my time.
1. It's not clear to me how thoroughly I understand the geometry behind my hex map, nor how important it is to understand it fully. I likely know enough to continue working with it, adding new things as necessary, though probably not enough to re-engineer it quickly from memory. I might need to go back later and study the guide again to continue iterating on it.
1. I didn't address persistence at all during this sprint. It completely slipped away from me. However, it's not clear that persistence is a good use of my time at the moment, given that I'm still working through basic mechanical tasks. Regardless, I ignored a meaningful task on my product backlog, which shouldn't happen.
1. My goals during this sprint changed considerably, and that reflected in some of the decisions I started making. I've almost completely removed terrain shapes from the game and am already preparing for the divergence from Civilization 5. I don't know whether I should permit goal changes in the middle of a sprint (which risks a loss of focus) or whether I should stick to the goals I set out ahead of time (which risks creating a brittle process). I'm leaning towards the latter as being a safer decision. Either way, I need to choose some organizational paradigm and stick with it. The half-measure I used now caused me to diverge from my intended goals but still tread water waiting for the sprint to end so I could change them. The midpoint is not a great place to be.