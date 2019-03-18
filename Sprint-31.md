# Goals
   * Natural and curving rivers that interface with standing water properly
   * Exploration
   * Visibility
   * Culture boundaries that interact with water, rivers, and the terrain mesh properly
   * A better way of displaying farmland

# Risks and Mitigation
1. I still haven't figured out a way to integrate exploration and visibility into the Terrain system. If I can't manage a solution for that, then this whole exercise will have been moot.
   * I just thought of a solution, something that'll work even if I can't get cell data into the Terrain. I might be able 
     to make an Unexplored texture for my terrains that uses the same processes the Hex Map Guide uses to suppress the 
     appearance of cells. Then I can just paint that texture to my alphamap on unexplored cells. I can do similar things 
     for cells that aren't visible, creating a darkened version of their terrain that I can paint in place of the fully- 
     visible version. I might also be able to throw an opaque cloud mesh or transparent dark-colored mesh over the whole 
     terrain grid in order to obscure or darken things. Neither of those are ideal solutions, but they're at least backups 
     I can use if the Terrain plan fails.
1. Throughout the river process, I've had to juggle a number of factors to make river troughs and surfaces look reasonable. To finish the river process, I'll need to balance standing water height; the base heights of flatlands, hills, and mountains; the height deviation of flatlands, hills, and mountains; river width; heightmap and alphamap resolutions; and the width and location of river surface segments. Balancing all of these factors could prove quite challenging.
   * I don't think there's any way to get around this complexity. I'm simply going to have to do it. I need to improve the 
     appearance of coastlines, anyways. Making them shallower and smoother is important. And if I want to go for the full 
     Civ 5 plan, I could even represent them as separated contours and use some more Bezier Splines to create sandy 
     beaches. But for now, balancing the various factors of my graphics implementation shouldn't be too much to ask.
1. Farmlands are a very important component of the visual aesthetic of the game. But so far I've been unable to come up with a reasonable solution for them. I'm sure I could figure out how to draw rectangles of various sizes on the map, but it's not clear how I'll turn those rectangles into decent-looking farm textures.
   * I remember a lot of my old farmland implementations tried to visualize rows of crops. But it's entirely possible that 
     such a thing is unnecessary. It might be sufficient to grab my Grassland texture and tint it various shades. That'll 
     certainly be better than what I have right now. It's a bit unfortunate that it'll need to be a separate mesh, but 
     that should be fine in the long-run.

# Review

# Retrospective

## What went well?

## What could be improved?