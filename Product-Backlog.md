## General
1. The game consists of some number of players who each control a civilization.
1. Every civilization has some number of units and cities available to them.
1. Players can only control units and cities that belong to their civilization.
1. The game consists of rounds. Each round gives each player a single turn.
1. Player turns are resolved one at a time.
1. All code, including UI code, is thoroughly unit-tested and documented.
1. The codebase should be clean and well-organized enough for presentation to prospective employers.
1. The tiles possessed by a particular civilization are visually represented on the map.

## Cities
1. Cities generate resources every turn, either for their civilization or themselves.
1. Cities can construct buildings that affect people, cities, and civilizations.
1. Players can purchase tiles with gold in order to speed up expansion.
1. Cities should visually represent the buildings they have on the world map.

## The Map
1. The map consists of terrain types (grasslands, plains, desert, tundra, ice, shallow water, and deep water) that modify the game.
1. The map consists of terrain features(forests, jungles) that lie on top of the terrain and modify the game.
1. The map consists of terrain shapes (flat, hills, mountains) that determine the shape of the given terrain and modify the game.
1. Every hex in every map has a terrain type and a terrain shape, and may or may not have a terrain feature.
1. The map consists of rivers that lie between hexes and provide various effects.
1. The terrain types, shapes, and features of the map are visually reflected so that there is no ambiguity between them.
1. Different hexes produce different resources based on their terrain types, shapes, and features.
1. Players can quickly and easily figure out the yield of a given tile from either the world map or the city selection display.
1. The map should look like a continuous piece of terrain viewed from above, and should have various objects that represent cities, units, improvements, terrain features, and other important gameplay elements that are associated with tiles.
1. The appearance of a given map should be observable at design time.
1. Designers can create maps in the Scene view and easily save them to a persistent format.

## Units
1. There are a few categories of units (land, land auxiliary, naval, naval auxiliary, embarked). These categories affect what sorts of terrain units can occupy.
1. A given hex can only have one unit of a particular category on it.
1. Units of different civilizations that are hostile can attack each-other, dealing damage and possibly destroying each-other.
1. Some units have health and strength, which both determine their combat effectiveness. Other units have only health, and have no combat effectiveness.
1. Units have some number of abilities they can use when selected to affect some change upon the game state.
1. Abilities may or may not cost movement points to activate.
1. Abilities may or may not enable or disable other abilities.

## Production


## War and Combat
1.
## AI
1.
## Technology
1.

## Tile Improvements
1. Improvements can be removed by replacing them with different improvements.

## Map Generation
1. There should be a system that can automatically generate a random map.
1. The map generation system should generate something fairly balanced with features that enable interesting gameplay interactions.
1. Map generation should be configurable both at design and runtime.
1. Generated maps should be valid at both design and runtime.

## Diplomacy
1.

## Victory
1.

## Luxury, Strategic, and Bonus Resources
1.

## Social Policies
1.

## Trade
1.

## Archaeology
1.

## City States
1.

## Wonders
1.

## Espionage
1.

## Religion
1.

## Civilizations
1.

## Barbarians
1.
