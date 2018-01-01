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
1. I've never done procedural mesh generation or texture. While I have some ideas of how I might do what I need to do, it's entirely possible I'll find myself in way over my head.
1. Generating a random map is going to require a lot of design work, which I'm not particularly well-equipped to test and iterate upon.
1. Generating a random map might require a lot of complicated algorithms, or knowledge that I don't currently possess.
1. While I've got a plan for serializing sessions of play as they stand, such a system might be very brittle to any changes in the codebase. If I don't build the serialization logic in an extensible way, I'll have to constantly go back and fiddle with it whenever I change something. And I don't have a clear plan for making serialization extensible.
1. 

# Review

# Retrospective

## What went well?

## What could be improved?