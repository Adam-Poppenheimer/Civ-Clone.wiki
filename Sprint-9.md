# Goals
1. A diplomacy system. (critical)
1. War and peace declarations. (critical)
1. All the non-unique buildings in the base game up to the Medieval era. (critical)
1. All technologies up to the Medieval era. (critical)
1. Better line-of-sight calculations (important)
1. Gradual construction of improvements. (important)
1. The ability to trade cities and gold. (desirable)
1. The ability to exchange resources and gold per turn. (desirable)
1. Experience and promotions. (desirable)

# Risk and Mitigations
1. The diplomacy system will require behavior that advances and gets executed in a very asynchronous way. It might be several minutes before a particular diplomatic dispatch gets responded to. Simulating that exchange of messages in a way that works for both human and AI opponents could prove very difficult, especially if I make bad design decisions at the core of the system.
   * I might be able to use the Command pattern. When a civilization offers another a deal, it can create a Command object 
     that contains all the behavior necessary to execute that deal. That object can then be injected into a queue in the 
     diplomacy system reserved for the receiving civilization. Players can then use UI to analyze the deal and accept it 
     (at which point the Command object is executed) or reject it (at which point some RejectOffer method is called). I 
     can resolve counter-offers by creating entirely new offers (perhaps using the UI to cover up this fact).
1. As in previous sprints, gradual construction of improvements could prove a fiddly and buggy exercise as it has in the past. If I can't come up with a clean solution it might negatively impact my unit control UI.
   * As suggested in the previous sprint, I can use a state machine on Improvement or some ImprovementProject class. I can 
     add to that the state machine already in use by Unit to determine when an improvement is being constructed and 
     whether a particular unit is constructing it. Making sure these two machines are synchronized might lead to some 
     fiddly UI, but it's at least a start.
1. Promotions will require a number of passive buffs that apply to certain units, as well as promotion trees for each type of unit. With the current implementation, that'll stand alongside a number of properties inherent to unit templates. That separation might be unnecessarily confusing.
   * Civ 5 implements most of its special unit behavior through promotions that come with the unit when it's built. It 
     might be wise to do the same thing. I can add a StartingPromotions property to IUnitTemplate and then build a number 
     of IPromotion implementations that cause certain changes in the unit. I'll need to modify classes like 
     CombatModifierLogic so that they iterate through promotions. That might require a Chain of Responsibility-like 
     structure to handle different types of promotions, not to mention a bunch of code rewrite. But it could lead to a 
     more general way of applying special properties to units.
1. I have reason to believe that my codebase is fairly buggy. The more I extend it, the more distance I'll place between broken implementations and the bugs I discover they cause, which could make it more difficult to debug things in the future. Not to mention the fact that I'll have a lot more code, and a lot more systems built upon shaky foundations.
   * I already need to focus more on testing my solutions. Running through the full integration should force me to come 
     into contact with larger pieces of the codebase, which should cause me to run into more errors. I can incorporate 
     resolving those bugs into the sprint itself. And besides, I still have a bunch of unit tests covering my simulation's 
     important pieces. It's unlikely that the whole codebase is fundamentally broken. 
1. I'm not confident in the quality of the subsystem that assigns resources to particular civilizations. And since resource trading will rely upon that class, it's possible that building resource trading now will lead to a buggy mess.
   * Resource trading isn't a high priority right now, so a buggy mess (or no implementation at all) might be an 
     acceptable outcome. As long as ongoing trade deals know how to reserve and unreserve copies of resources when they 
     begin and end, resource assignment should work just fine. I'll need to figure out how to deal with sudden losses of 
     resources (if a city gets captured, say) but I should be able to handle that from within either 
     ResourceAssignmentLogic or some ongoing trade manager (that listens to ResourceUnassigned events, say).

# Review
I managed to address every issue except gradual construction of improvements, promotions, and experience. I did not build the program, nor did I engage in a period of debugging at the end of the sprint. I now have a fairly effective diplomacy system, with gold, trading, city trading, and the notion of war and peace, as well as a utilitarian UI. I've added the desired technologies and units to the game, plus a bunch of specialized behavior the original simulation wasn't covering (like civil-service's bonus to food production or certain buildings requiring adjacency to water). And I've improved the way in which line-of-sight and  cell yields are calculated

# Retrospective

## What went well?
1. My diplomacy system turned out to be a lot easier than I'd expected. My use of a Command-like pattern, coupled with gradual building through something akin to Composite, has made sending, receiving, rejecting, and executing deals fairly straightforward. I'll still need to figure out active deals, but that should be fairly straightforward.
1. I've made my yield generation logic a lot cleaner by separating out individual components (cell yield, building yield, and whatnot). I've also managed to remove some unproductive state synchronization on WorkerSlot.
1. I've removed most of the invocations to DestroyImmediate from my codebase. In addition to removing a severe bug with Animator that was causing the program to crash, my runtime now clears itself considerably faster.
1. I've successfully established a lot more of the content I'll need for my final product.
1. Resource visibility was easier than I thought it was. Controlling feature appearance through FeatureManager made this task a lot easier than it would be otherwise. In fact, I might use a similar technique when it comes to showing or hiding units.
1. Having to deal with and rebuild my old unit tests has shown me how much I've improved in building test fixtures, and how important it is to have an intelligent plan for implementing them. 

## What could be improved?
1. Some of my classes (particularly BuildingValidityLogic) seem like they're becoming unwieldy. I might consider refactoring them into more comprehensible pieces so that the codebase is easier to work with and understand.
1. Some of my Template classes have gained a lot of members. If this becomes I problem, I might consider replacing a lot of those properties with a GetProperty() method or a series of GetType classes (GetInt, GetString, GetResourceSummary). Doing so will decrease the size and increase the flexibility of my Template interfaces at the cost of compile-time error-checking. It's at least something to consider.
1. I continue to find it very difficult to make myself extensively build and debug what I've made. I'm usually so ready to be done with my work by the end of the sprint that I don't have the patience to do even ad-hoc QA. I'll need to find some intelligent way of holding myself to that requirement, or else find a way to test the code that's easier for me to stick to.
1. The UI I built for my diplomacy sub-system is functional but neither intuitive nor attractive. I'll definitely need to improve it substantially in the near future.