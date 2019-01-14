# Goals
   * The existence of barbarians, which wander around the map and attack things.
   * Some sensible way of displaying farms.
   * All wonders up to the Medieval era.
   * The Liberty policy tree.
   * The Honor policy tree.

# Risks and mitigation
1. The current implementation of civilizations makes them all player-controlled (effectively simulating a hotseat game). This won't work for a barbarian civilization, since they need to be controlled by some sort of AI. Separating this and figuring out how to switch between player-controlled and AI-controlled civilizations could be a fiddly and messy process if I'm not careful.
   * I might need to add to the codebase the notion of a Player, which GameCore hands control to when it's that player's 
     turn, and which GameCore receives control from when the player is done. How the player receives, handles, and gives 
     back this control will depend on whether it's controlled by a player or an AI. In the case of an AI it can run its 
     sub-processes in code and then call back to GameCore. For a player, it can enable the UI and permit player 
     interaction, and then pressing the End Turn button can return control to GameCore.
1. While barbarians are much simpler than a normal civilization, they'll still require some sort of AI. Given that I've never built an AI of any substance before, I'll be wandering into completely new territory that could present all sorts of unforeseen problems.
   * I should spend some time beforehand studying game AI as it applies to 4X games in particular. I should also review 
     that game AI book I've read but never really applied. I'd imagine flocking behavior might be useful to spread 
     barbarians out across the map from various encampments and towards player cities.
1. I've tried at least twice to build a solution for farms and neither attempt led to a good result. Given the importance of the issue, I can't simply de-prioritize it and defer it until later. I might struggle to come up with even a partial solution to the issue.
   * Right now (and perhaps for the final product, too) I don't need anything near as fancy as what Civ 5 does. It might 
     be that a repeating farm-like texture could work just fine, one which replaces the texture of the ground. That won't 
     give distinct edges to farm plots, but I don't need that right now. I just need some unambiguous indication that a 
     cell is covered in farmland. I might also consider creating a Farmlands mesh that just copies the terrain mesh point- 
     for-point, excluding sections of the map that don't need farms. And then I can do...something with that. That'll at 
     least let me define hard boundaries between farmland and wilderness.
1. Culture and rivers both contains unusual triangulation strategies. Their combination (which is necessary to conform cultural boundaries to rivers) might prove messy, buggy, and unwieldy.
   * I can always clean up culture triangulation as I'm adding in this new functionality. I suspect most of the complexity 
     here will be, as usual, in the corners. So as long as I can properly identify all the cases and separate them into 
     separate methods I should be fine.
1. Building out barbarians means I need to figure out what barbarians are supposed to do. Studying Civ 5 might not provide meaningful answers, since the behavior of barbarians might not become obvious through anything but an intense inspection.
   * Studying them in action might be a bit difficult, since that'll require playing a live game. There might be some 
     analysis online I could make use of. I'm sure somebody's cracked open the game and analyzed the behavior of its 
     barbarian wander algorithm. Alternatively, I could come up with my own policies and strategies. That seems like an 
     acceptable fallback if I can't find requirements in the source material.
1. Right now unit movement is built almost entirely around interaction with the UI. It's not designed to handle movement instructions from deeper in the codebase. While I'm sure unit movement will work for the AI, I've little confidence that it'll work well, particularly when it comes to combat.
   * The combat issue, particularly the melee combat issue, requires some resolution. Units shouldn't have to be adjacent 
     to enemy units in order to attack; they should be able to move and attack in the same action. I might need to add a 
     fast or instant movement mode, one tied to cell visibility most likely. Other than that, I'll just need to see how 
     the system breaks when I start controlling it more directly from the code.
1. It might be difficult and tedious to test my barbarian implementation if I have to play a regular game in order to see how it pans out.
   * I'll need to add faculties to the editor to make it easier to test barbarian spawning, movement, and assaults. 
     That'll include adding barbarian encampments, adding units, and iterating a barbarian turn given a particular map 
     configuration.

# Review
I began with the creation of the Player, a sort of intermediary that stands between GameCore's turn progression and Civilizations. The main goal was to have something that could either call into some AI code or enable/listen to the UI, thereby allowing a distinction between computer-controlled and human-controlled players. That ended up forcing a large number of relatively small changes in the codebase, given how central turn exchange is to the game. I did that ultimately to create the incredibly simple Player class, which is little more than a wrapper for its brain. The architecture is functional but it's not clear how efficient it is.

Next I moved into barbarians, starting with an implementation of Barbarian civilizations, which the simulation treats differently than its traditional counterparts. That involved a considerable number of small changes to the simulation code, but this time for a clearly-valuable reason. Extending the simulation and the UI to handle the differences in city capturing, diplomacy availability, war, great people generation, and map editor options like adding cities or civ destruction. The architecture seemed fairly supportive of these changes, though in retrospect there are several things I forgot like resource requirements and happiness that I should probably incorporate at some point.

After building the barbarian civilization, I moved into completely new territory and started building out the barbarian's AI.

# Retrospective

## What went well?
* 

## What could be improved?
* 