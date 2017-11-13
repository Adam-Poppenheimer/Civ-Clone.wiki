The 13th of November, 2017 to the 24th of November, 2017

# Product Backlog Tasks
1. The game consists of rounds. Each round gives each player a single turn, Player turns are resolved on at a time.
1. Players can select cities to view details about them.
1. Cities have people that consume food and gather resources, which players can assign to various slots or leave unemployed.
1. Cities generate resources every turn, either for their civilization or themselves.
1. Cities with enough food will grow, producing more people.
1. Cities with enough culture will expand their borders, giving them more territory from which they can extract resources.
1. Buildings and terrain can both offer places for people to work.
1. Cities can produce buildings with production.
1. The map consists of a rectangular hexagonal grid of varying sizes.
1. The map consists of terrain types that modify the game.
1. The map consists of terrain shapes that modify the game.
1. The map consists of terrain features that modify the game.
1. Different hexes produce different resources based on their terrain types, shapes, and features.

# Basic Design
## Story
The story is the overarching premise of the original game, but isn't likely to have much impact at this stage in development.

## Mechanics
There is a single civilization under the player's control. That civilization possesses a single city. This city has most of the basic functionality of a city in Civilization 5: it generates resources, grows new people, assign people to various slots, expand its boundaries, and construct buildings to affect it and its civilization. The map will be simple and predetermined, though it will contain terrain types, shapes, and features. There will be no units and no additional cities. Time will be divided into turns.

## Aesthetics
Utilitarian for now. There will be some visual indication of which terrain is which, and a way to figure out what its shape and features are.

## Technology
The game will be produced in Unity 3D 5.6, with Visual Studio 2015 as an IDE. Version control and project management is mediated by GitHub. The project includes the dependency injection framework Zenject and the mocking framework Moq.

# Risks and Mitigations
1. 

# Review

# Retrospective

## What went well?

## What could be improved?