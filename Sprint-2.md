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
   * I might not need to mock these objects. Instead, I can configure and inject them in the same way I've been injecting 
     other dependencies up to this point. I can use Zenject's InjectOptional attribute on all of the serializing fields 
     (things I expect to configure in the editor) to facilitate injection at test time without requiring it at runtime.
     I can keep instantiation to a minimum by using SetUpFixture instead of SetUp, and then test the properties of these 
     objects more directly. It's not ideal, but I probably don't need as much complicated mocking behavior for things like 
     Text, since most method calls to that class result in fairly simple state changes.
1. My current namespace structure feels messy and doesn't facilitate codebase navigation. And if the codebase is already hard to navigate at this stage, it's likely to become unmanageable as the project progresses.
   * I'll spend some time at the outset of the Sprint reorganizing my namespaces to make it easier to navigate to specific 
     classes. At the very least I'll need to split City up into more sub-namespaces, or else remove those namespaces from 
     City altogether and place them directly under Assets.
1. The codebase has a bunch of missing unit tests, which means that I'm not adequately ensuring the necessary behavior of my modules and am thus building on shaky scaffolds.
   * After reorganizing the namespaces I can go back in and fix any of the missing unit tests. That'll be a substantial 
     task for the UI, given that it has almost no tests to speak of, but it's a reasonable price to pay for regression 
     testing and a guarantee of functionality.
1. My UI is currently split between Signals via Zenject/UniRx and my homebrewed state machine system, which means that I'm not organizing my code well under either paradigm. This threatens to turn my UI into spaghetti.
   * I'll need to figure out how to create display closing signals so that I can detach my UI behavior more thoroughly 
     from my simple state machines. I might actually consider using the state machine logic to fire DisplayOpen and 
     DisplayClose signals. Alternatively, I could look for more elaborate UI solutions online, maybe some plugins that 
     handle these tasks more thoroughly.
1. I intentionally set aside player assignment of slots because I didn't have a clear way of implementing it. Adding it in now might substantially increase the complexity of PersonDistributionLogic, or else take up a considerable chunk of development time.
1. Some of my classes have very complex networks of dependencies, which might indicate an overly-coupled architecture that'll cause me problems down the line.
1. Direct input from the player (mouse and keyboard events and the like) is currently coupled to the Input module, which will make classes that rely on such input difficult to test.
1. I'm not sure how to make good use of branches, nor do I have a strong committing discipline. Both of these things might inhibit my ability to use version control in a collaborative context and will make the repository less clean.
1. Percentage-based modifiers to yields and productivity will add a lot of complexity that might bloat or couple my code in undesirable ways.

# Review

# Retrospective

## What went well?

## What could be improved?
