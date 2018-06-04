# Goals
1. Sensible estuaries for rivers when they make contact with standing water.
1. Sensible behavior for river confluences.
1. Sensible limitations on river flow and placement.
1. The notion of fresh water, provided by lakes and rivers.
1. Regression tests and sensible architecture for the HexMap namespace.
1. Better trees with more sensible distribution.

# Risks and Mitigation
1. Going back and redesigning HexGridChunk could end up breaking that module, which could cause more hours of painstaking and fiddly work trying to get everything working again.
   * Whether I break HexGridChunk depends on the sorts of changes I make. If most of my changes are renaming operations, 
     code separation, and the usage of interfaces rather than implementations, then there shouldn't be a lot of potential 
     to break geometry. At the very least I can start with those changes and see how they flesh out, moving onto more 
     complex changes only once I've resolved the easier ones. That way, even if I completely destroy my code I can always 
     revert and walk away with something useful. Breaking it up into stages will be important here.
1. In the past, I've wasted enormous amounts of time re-architecting code for no reason. If I'm not careful, I might fall into that rabbit hole again and waste hours doing nothing of any consequence.
   * I can mitigate this problem with task prioritization. I can start by working on the known big culprits: HexGridChunk 
     and RiverTriangulator. Re-architecting, commenting, and streamlining these classes can be a task of Critical 
     priority, while other modules can be Important or even Desirable, placed behind other non-architecture tasks. I can 
     also continue to defer redesigns of classes until I need to modify them. This might be especially relevant to helper 
     classes like HexCellShaderData. While that class lacks tests, that'll be fine as long as I don't need to change it 
     and no bugs appear.
1. While I do see value in some sort of unit testing or regression testing for HexGridChunk and RiverTriangulator, it's not clear to me what tests have value and what tests don't. That might make it hard to create productive test fixtures.
   * I can think back to the struggles I was just experiencing. One of the more vexing challenges I had was figuring out 
     where my conditional code was pushing particular cases. There were several times where I had made false assumptions 
     about where the code was going, or where I was simply staring at and modifying the wrong block of code. Knowing 
     exactly how these classes call into HexGridMeshBuilder might be useful, since that's the primary side-effect of both 
     these classes. I can also create smaller helper classes (perhaps that take into account one or two cases) and make 
     RiverTriangulator's primary responsibility properly calling methods in these helper classes. I can then decide on a 
     case-by-case basis whether building tests for those helper classes is worth it.
1. Though I can't be certain with my level of expertise, I think it'll be basically impossible to generate estuary effects with a single triangle. And I know it's impossible to form sensible river flow for my confluences with a single triangle using any methods I know of. Especially for confluences, that makes it unclear how I'll get a reasonable effect.
1. It's not clear what classes in HexMap should receive test fixtures. Surely RiverTriangulator and HexGridChunk need attention. But does FeatureManager? How about HexCellShaderData? More tests will give me more confidence, but could also waste time.
1. Right now, elevation perturbations can cause river surfaces to appear above the surface of the water. This is fine when rivers are draining into open water, but much less sensible when those rivers are being fed from it. Synchronizing these elevations, plus differing elevations between different river segments, in the general case could lead to a bulky if-then nightmare that's hard to think about and maintain.


# Review

# Retrospective

## What went well?
1. 

## What could be improved?
1. 