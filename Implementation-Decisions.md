# "Logic" classes

# "Canon" classes

# "Responder" classes

# Configuration via ScriptableObjects
Games typically involve a lot of data, not just models and textures and audio files, but also tons of configuration information, especially for system-heavy ones. Games like Civilization 5 define their important game-mechanical entities through non-coding files, sometimes with hundreds of entries, that describe everything from their name and icon to the backswing point of their animations. Which is ideal: data-driven design is a good practice in data-heavy applications.

The de-facto standard for such data in the gaming industry is to use XML files: They're easy, every engine can parse them, you can define arbitrary data structures, and you can even build schema files to check for correctness and detect errors in the data.

Unity presents its own internal solution to data-driven design: The ScriptableObject. These are persistent chunks of data, implemented as classes, that can store information outside of scenes and the normal game object hierarchy yet still be referenced from them and accessed as regular objects and classes. Plus they work with Unity's inspector system, which allows drag-and-drop interfaces, data validation, and custom containers for more complex data. This makes them convenient to use in many contexts, but the fact that they're internal means they can't be modified (at least not easily) after the game has been built. That lack of post-build access would be very troublesome for adding mods to the game, which rely on visible data and non-engine scripts to add new behaviors and mechanics to the game.

Despite the fact that Civ 5 uses XML files, I opted to stick with ScriptableObjects for the sake of simplicity. They're easier to connect to code, they have built-in GUIs, don't require custom schema files for validation, and ultimately did what I needed them to do. The use of ScriptableObjects for data storage and configuration means that the game is essentially unmoddable, but I considered that an acceptable loss given the design goals of the project.

I did make a small modification to the standard workflow for ScriptableObjects, though. By default, Unity allows serialization (and thus design-time modification) only of public fields and properties. This seemed dangerous to me for things like unit definitions, because it meant my code could modify properties that should never be changed during runtime. So instead of passing concrete ScriptableObjects into my codebase, I passed interfaces with read-only properties into the codebase which I then bound to concrete ScriptableObject implementations. To allow this data to be manipulable at design time but not at runtime, I had to manually back these properties with private fields that I flagged with the [SerializeField] attribute to force Unity to keep track of them and add them to the inspector. New versions of Unity and .Net might allow easier serialization of "public get; private set" properties like this, but the versions I began with did not, so this pattern established itself and became the standard.

# Signals and custom events

# Pointer events for game entities

# Interfaces for dependencies used by a single class

# Dependency injection conventions
I'm making very heavy use of a plugin called Zenject to do dependency injection. One of the conventions it has is the notion of an Installer: A place where classes are instantiated and bindings made within particular Containers. Then, any class in that Container can pull in one of the bound dependencies by declaring it as an argument to its constructor or to some sort of Inject() method with the [Inject] attribute on it.

There are a large number of classes suffixed with the word "Installer", often one for every subsystem. These are the classes that set up dependency injection, binding implementations to interfaces, and ensuring single instances of classes that should not have duplicate objects. While different subsystems have different Installers, currently they all funnel into the same Container: One defined for the entire Unity Scene in this single-Scene application. I could've created separate sub-Containers for each of the modules and carefully excluded certain dependencies from certain sections of the codebase, but I opted not to. I figured that the best way of ensuring my codebase didn't become a rat's nest of dependencies was to try and limit the number of dependencies per class and maintain Single Responsibility as much as I could. Thus it was expected problematically-intertwined classes could be identified manually, which seemed acceptable given the scope of the project and the fact that it isn't (and doesn't need to be) turned into a set of modular deployables. It was most convenient to be able to pull in dependencies from different namespaces and decide, based on the diversity of namespaces and number of dependencies, whether something was too interconnected or not.

# Animator as a finite state machine for the UI
Unfortunately, neither the version of Unity nor the version of .Net I began work with had a normal FSM built into them. Finding a .Net library or plugin with one isn't particularly difficult, but working with those that I found for the UI seemed incredibly tedious and fraught with potential for mistakes. I wanted the entire UI for the simulation (and also the Map Editor and menu navigating before play time) to be contained within a set of nested FSMs, with each new screen or set of panels represented by a state. I wanted to be able to manage this FSM, as much as I could, through a GUI so that I could visualize how everything was connecting and make changes relatively easily.

Built-in Unity at the start of development had only a single system that could suffice for this: the Animator component, which needs a FSM to switch and blend between animations and provides a GUI for connecting states. While not designed for UI, using the Animator as a FSM for managing multi-screen UI seems to have been (at least at the time of development) a common strategy among Unity developers, so I adopted this strategy as well.

That decision has a number of consequences. For starters, states in Unity's Animator can have custom components attached to them so long as they implement the StateMachineBehaviour class. But the implementation of these behaviors, and the controller that runs the Animator, means that Zenject's standard dependency injection pipeline doesn't work on them properly. I ended up having to manually add all of the UI Animator's StateMachineBehaviours to Zenject's injection queue to pass dependencies to them. And that turned out to be just about the only way to pass objects from the runtime into the Animator: Unity's inspector doesn't let you drop objects in a scene into an Animation Controller's behaviors, because technically the controllers aren't part of the scene in the same way that ScriptableObjects aren't.

This meant that, in order to pass a specific set of dependencies (like a set of panels to activate when the state was entered) I had to have custom dependency signatures, which required creating an entirely new class. So even though many of the UI states differ only slightly in their behavior, every single one of them has its own class. This ended up creating a bit of namespace pollution that I mitigated in part by placing the states in their own UI.StateMachine namespace. But it undoubtedly violates DRY by repeating many of the same actions over and over. Thankfully most of those actions were fairly simple.

The convention for switching between states was not ideal, either. The main way to pass data into an Animator at runtime is to use a group of Set_() methods (SetTrigger(), SetFloat(), SetBool(), SetInteger()). Strings cannot be passed in. How, then, does one turn user input into state changes within the Animator?

The solution I used was to create a number of Trigger parameters (booleans then set themselves after they're consumed, so they can't cause multiple state changes) with names like "_____ Requested" (Play Mode Requested, Return Requested, Save Cell Editing Requested). When I wanted to flag a state change, I used Animator.SetTrigger(), passing in the parameter's name, and then created simple transitions between the various states that looked for these triggers.

This plan worked fairly well except for one issue: the number of triggers. The Animator Controller I use has 41 triggers, many of which are only used for a single transition between a specific panel and one of its sub-panels. And the names of those triggers have to be synchronized both inside and outside the Animator, another potential source of bugs.

Overall, I think the FSM-based UI I used was acceptable for the project at hand. But its construction was tedious and the potential for bugs was higher than I would've liked. The better solution, I think, would be to use a more rigorous UI tool than the one Unity offers internally, possibly something like WPF. Or I could find/build something that permits the construction of a GUI-based FSM within the scene hierarchy with a more general transition system so I can pass requests into it more cleanly.

# Unit tests over inline-comments


# Design priorities (functionality, clarity, and performance, in that order)
