# Goals
   * Roads
   * A better way of displaying farmland
   * Marshes
   * Flood plains
   * Mountains with ridges and rough surfaces that back away from rivers in a natural-looking manner.

# Risks and Mitigation
1. The current method I use to wrap meshes around the terrain requires a ton of triangles that aren't reduced by LOD changes because they're not part of the mesh. If I keep on using meshes to add features to the map (farmland, marshes, flood plains, roads, etc) then I'm going to end up with a huge and unwieldy number of triangles that'll tank performance.
   * I feel like I could resolve this problem by baking things like culture, roads, flood plain accents, and whatnot into 
     a texture and then sampling that texture in the fragment program of my terrain shader. I'm imagining the following 
     process. Place a camera over a chunk and align it so that its frustrum hugs the boundaries of the chunk tightly. Then 
     render the basic triangulation for that culture (the one that only conforms to contours) and just the culture, 
     ignoring everything else, and place that render into a fairly high-resolution texture. Then figure out how to hand a 
     particular MapChunk its corresponding culture texture so that its fragment program can override the terrain if 
     there's something rendered to the culture texture. There are a few problems with this construction that'll need to be      
     addressed. First is the large number of textures this will force me to load, since every chunk will need to have 
     several textures, and those textures will need to have a fairly large resolution. The second is the need for material 
     instancing, since each terrain object will need its own reference textures and thus each material will require 
     different inputs. The standard terrain shader disables material instancing by default, possibly for a very important 
     reason. There might also be something fancy I can do with stencils. I could do a dead-simple render pass for culture, 
     roads, etc that sets a specific value in the stencil buffer, which I can then interpret to decide how to overwrite 
     the texture in a particular fragment. I have no idea how I'd communicate alpha or color that way, though.
1. Coming up with a reasonable triangulation for farmland is a perennially difficult task and can't be deferred any longer. Past attempts have been difficult and unproductive. If I can't come up with something new and useful, farms will continue to look very poor, which will be a huge problem for the game's visual aesthetics.
   * I don't think there's a clever resolution to this problem. I'll just have to try a lot of things. One thing I've 
     fixated on the past is the idea that farms need to be handled on a per-cell basis. It's possible that resolving farms 
     on a per-cluster basis will be more useful. I'm imagining an algorithm where I divide all cells with farmland into 
     contiguous blocks of farmland, then attempt to seed those blocks with a grid of points, from which I can create the 
     quads of the farm proper. That's something I can try, at least.
1. My original marsh solution made use of my old water solution. This was fine when my water calculations were straightforward, but might not well with the more complex water I'm now using.
   * The use of water with waves was probably unnecessary. I bet I can get away with splotches of a shiny texture that 
     looks like water. Applying splatmaps to my terrain shader seems like a weak play, though if I'm planning on creating 
     the mesh as its own texture that might not be necessary.
1. If I build roads in a naive, case-based fashion, I'll end up having a completely unwieldy number of cases, given the sheer number of possibilities a roaded cell might exhibit. That'll make things hard to unit test and unpleasant to maintain.
   * I might be able to resolve roads by selecting pairs of edges that require roads (so where both cells have roads) and 
     then using that to draw out my Bezier spline. If we're rendering the roads for the whole map all at once, I can 
     imagine building a data structure that contains all of the cell edges that should have roads but don't. I can then 
     take a random cell with unfinished edges, start a spline there, and drive that spline through valid edges until I 
     reach a reasonable endpoint, removing unfinished edges from my data structure along the way. I can give preferential 
     treatment to edges farther away from the last edge the spline passed through, to make straight roads more common. 
     This seems like a reasonable construction, and one without a lot of cases. Though I suspect it'll end up being a lot 
     more complicated than I'm making it out to be.
1. While it would be reasonable to represent roads as splines, if I use the same pattern as rivers I'll end up with a large mesh that crosses chunk boundaries, which could be a problem for refreshing and chunk disabling. Given the likelihood of high triangle count (especially if I use conforming meshes for roads) that could lead to performance issues.
   * Rivers have the same potential problems, though they haven't manifested these issues yet. This shouldn't be much of a 
     problem if I bake roads into textures. And even if I conform them to the mesh, there are probably ways of disabling 
     individual meshes within a single HexMesh that'll serve my chunking needs acceptably. At the very least this seems 
     like a minor problem compared to other issues that might not be relevant in a few weeks. I'll defer my worry.
1. A whole bunch of mountain constructions have produced mediocre results. It's likely that mountains will continue to eat up lots of time, and I might burn away a decent chunk of the sprint if I'm not careful.
   * Mountains should already be deprioritized since I have a functional solution at the moment. And I've got a few ideas 
     for improving the appearance of mountains near rivers. Namely, I'm thinking about using the incircle to inform 
     mountain peak/ridge weights in the face of complex contours. I've got a slightly better idea of what was going wrong 
     now that I've given it some thought.

# Review
I began the sprint by fixing some major bugs I'd introduced in the last sprint. The first was preventing culture from displaying, the second destroying rivers through LOD changes that simplified the triangulation of rivers too quickly. I spent several hours working through these before moving onto the new.

After resolving these bugs I started on the biggest result of the sprint, something I've been calling Terrain Baking. I ended up following the strategy presented in risk mitigation to pre-calculate the results of my culture triangulation, store the data in a texture, and then use that texture to alter my terrain. This turned out to be a very complex but very effective technique.

I ended up creating a TerrainBaker class to satisfy this purpose not just for Culture but later for roads, marshes, oases, and farmland. This class uses an orthographic camera to render bake targets from above and then stores the frame in a pair of RenderTextures: one for land and one for water. That process turned out to be fairly complex because I needed to prevent certain textures (like Farmland) from rendering on top of water and also needed to prevent them from rendering on the land beneath the water. The current design uses several render passes to handle this.

Assigning individual textures to my materials turned out to be fairly simple. My worries about material instancing turned out to be unfounded because my Terrains are already incapable of using them. Material instancing only works on sets of identical meshes that differ only by transforms and per-vertex data like UVs or color. Since my meshes will never follow that, they can never make use of material instancing. So I opted to simply create new runtime instances of my Terrain and Water materials for each chunk and manually attach new RenderTextures to them. I don't yet know if that's an inefficient play since I haven't gotten to explore this system in a production environment, but it seems like it's not causing problems at the moment.

The shaders for my various objects simultaneously became simpler and more complex. I was able to resolve visibility and exploration from all of the meshes I baked into the Terrain, since visibility is already being handled by the Terrain shader. That reduced the per-fragment math burden considerably. But the strange nature of my render also required me to venture into spaces I hadn't explored much before. Z testing, blending behavior, and the stencil buffer all became important aspects of these shaders, especially once I started baking all of my terrain-conforming meshes to a single texture. The blending behavior in particular has proven troubling and is remains unfinished.

It turns out there were also some complexities with chunk boundaries, particularly in relation to water. The current triangulation will often produce water meshes that extend beyond the boundaries of the chunk by as much as half of the circumradius of a hex cell. It took a while to figure out how to calibrate the cameras to account for this shortcoming, though it turns out to have been very important. A lot of meshes extend beyond the bounds of the Terrain object.

Once Terrain Baking was in place, I was able to use it to resolve all sorts of other triangulation tasks much more efficiently. The first one I addressed was roads. I spent a bit more than a day trying to figure out how to work roads. I managed a solution with Bezier curves that handles road triangulation on a cell-by-cell basis and thus works well with chunking. My current triangulation code is both fairly simple and also very case-light, which was one of the main design goals for the graphics revamp. It produces a reasonable but fairly regular triangulation that'll need some improvements in the future. And it produces some odd-looking results when hills are involved. In the future I might want to flatten the terrain mesh when it's beneath a road, but that was considered a low priority and was ignored.

After roads, I moved onto the perennial issue of farmlands. It continued to be a somewhat vexing task, but I eventually figured out a triangulation strategy that suited my needs. I assembled cells with farmland into contiguous blobs, created a titled bounding box around it, and then divided that box into rectangular cells. I did this by creating two sets of lines parallel to an edge of the bounding box and orthogonal to each-other. I ensured a pseudo-random distance between neighboring lines in each set.

Once I had these lines, I assembled candidate quadrilaterals by intersecting a pair of lines from each set. I checked to see if all of the vertices of this quadrilateral were somewhere in the farm blob I had. If they were, I added that quadrilateral to my Farmland mesh with a random farm color and a randomly-chosen row direction defined through UV coordinates.

Textures and colors proved to be somewhat troublesome for my farm solution, and I'm still not satisfied with how they look. The way in which I handle randomness causes my farm blobs to change radically whenever new farmland is added, which is not ideal. There isn't quite enough randomness in the shape of my quads, and the texture I'm using to add details to my farm needs some work. But I think I've got the basics of my farmland solution working.

After declaring my farmland solution acceptable for now, I moved onto another issue that'd been causing me problems for a while: MapChunk refreshing. My original solution was incredibly inefficient since it forced unnecessary recalculations whenever anything changed. It also revealed details of map rendering to other parts of the codebase that ended up causing undesirable coupling. So I completely revamped how refreshing works. I removed all refresh methods from IHexCell and created a single Refresh method on MapChunk that accepts a TerrainRefreshType flag and creates separate coroutines for each type of refresh. I then created a TerrainRefreshResponder class that listens to the simulation and requests only the necessary refresh operations.

This process has vastly increased the efficiency of a lot of different operations. Changing terrain and shape is still fairly inefficient, and rivers remain painfully slow. But creating cities, expanding culture, adding roads, improvements, refreshing visibility and exploration, rendering farms, and adding marshes and oases are now much faster, mostly because they don't force an update of the underlying Terrain object any longer.
 
# Retrospective

## What went well?

## What could be improved?