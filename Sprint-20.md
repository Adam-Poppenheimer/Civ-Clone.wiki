# Goals
   * Resource distribution that balances civ homelands without oversaturating or undersaturating regions with bonus 
     resources.
   * The ability to enforce continent separation in the Continents map template.
   * A Pangaea map generator, where all players are on a single large continent.
   * An archipelago map generator, where players are scattered in a tangled mass of small and large islands.
   * The notion of ocean regions, which include things like small and large islands and small archipelagos.
   * Some sensible way of displaying farms.
   * The ability to fortify.
   * The ability to pillage.

# Risks and Mitigation
1. I've already expended a lot of thought on region balancing. While I've found a decent number of ways to increase a region's score, I've found very few tolerable ways of decreasing it. It's entirely possible that there aren't adequate solutions for balancing regions, which might make it very difficult to balance the map as a whole.
   * There's a couple of things I can do to resolve this issue. One is to improve the way scoring works. Right now, I'm scoring based on the hypothetical maximum yield of a particular cell assuming all technologies have been researched. I might consider modifying score by considering the yield of a cell at different ages and then taking all of them into account. That'll decrease the value of rivers and fresh water, since fresh water is only useful after Civil Service has been researched. Balancing across an entire homeland @@@@@
1. The way in which I create continents is unpredictable enough that there's no clear solution for interjecting oceans, especially not if I want to ensure deep-water separation between regions of the map.
1. Map generation has not been tested on multiple map types yet. It's entirely possible that the solution I've come up with will be woefully inadequate for pangaea and archipelago maps.
1. It's not entirely clear to me what a balanced map ought to look like, nor how exactly balance plays into the experience of the game. And I can't exactly use rigorous playtesting to figure any of that out.
1. It's not clear to me how extensive island generation system should be. Right now islands don't look particularly good, but it's not clear to me that they're particularly important or that a 3-cell island will ever look particularly compelling.

# Review


# Retrospective

## What went well?

## What could be improved?