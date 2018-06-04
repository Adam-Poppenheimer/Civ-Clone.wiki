# Goals
1. Sensible estuaries for rivers when they make contact with standing water.
1. Sensible behavior for river confluences.
1. Sensible limitations on river flow and placement.
1. The notion of fresh water, provided by lakes and rivers.
1. Regression tests and sensible architecture for the HexMap namespace.

# Risks and Mitigation
1. Going back and redesigning HexGridChunk could end up breaking that module, which could cause more hours of painstaking and fiddly work trying to get everything working again.
1. In the past, I've wasted enormous amounts of time re-architecting code for no reason. If I'm not careful, I might fall into that rabbit hole again and waste hours doing nothing of any consequence.
1. While I do see value in some sort of unit testing or regression testing for HexGridChunk and RiverTriangulator, it's not clear to me what tests have value and what tests don't. That might make it hard to create productive test fixtures.
1. Though I can't be certain with my level of expertise, I think it'll be basically impossible to generate estuary effects with a single triangle. It will be impossible to form sensible river flow for my confluences with a single triangle. Interpolation is a powerful tool, but it's not that powerful. And if I can't handle the problem with a single triangle, how can I handle it?
1. 

# Review

# Retrospective

## What went well?
1. 

## What could be improved?
1. 