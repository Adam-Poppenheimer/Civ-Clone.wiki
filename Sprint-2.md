# Product Backlog Tasks

1. Cities generate resources every turn, either for their civilization or themselves.
1. Cities can construct buildings that can affect people, cities, and civilizations.
1. Cities have people that consume food and gather resources, which players can assign to various slots or leave unemployed.
1. Cities will automatically assign their people to slots if left to their own devices.
1. The game consists of some number of players who each control a civilization.
1. Players can quickly and easily figure out the yield of a given tile from either the world map or the city selection display.
1. All code, including UI code, is thoroughly unit-tested and documented.
1. The codebase should be clean and well-organized enough for presentation to prospective employers.

# Basic Design

## Story
The story remains the overarching premise of the original game, and is still not a priority at this point in development.

## Mechanics
There is a single civilization under the player's control. The player can create cities on any hex of a static hexagonal grid. Cities grow their population, expand their borders, produce resources for themselves and their cities, and construct buildings. Buildings can provide static yield, worker slots, or some modifications to the city or civilization that possesses them. Players have full control over the assignment of people to slots. They can also instruct the governor of any particular city to auto-assign workers to maximize various types of yield. Governors will not override slots the player has designated be filled manually.

## Aesthetics
Still utilitarian. There should exist only visual indicators of important information.

## Technology
The game is built with Unity 3D 5.6, with Visual Studio 2015 as an IDE. Version control and project management is facilitated by GitHub. The project includes Zenject, Moq, and UniRx as plugins.

# Risks and Mitigations

1. I don't have a clear way of mocking UI objects like Text, Button, Slider, or Dropdown, which might make it more difficult to unit test my UI properly.
   * 
1. 

# Review

# Retrospective

## What went well?

## What could be improved?
