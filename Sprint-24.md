# Goals
   * The Tradition policy tree.
   * The Liberty policy tree.
   * The Honor policy tree.
   * All wonders up to the Medieval era.
   * Golden ages.
   * Great people.

# Risks and Mitigation
1. Social policies and wonders require tons of small mechanical options that'll require tons of small classes and small changes to the codebase. If I'm not careful, those changes could get out of hand and result in a gigantic and hard to understand codebase.
   * I'll need to keep searching for ways of defining behavior in data rather than code, or of creating classes that can 
     be repurposed to handle many different types of modifications. I should endeavor to minimize the number of fields per 
     class and the number of classes overall so that I can keep things more manageable.
1. Addressing social policies as single tasks results in all sorts of organizational and psychological issues that make it difficult to work.
   * I need to break social policies into a bunch of smaller pieces and address those individually, slowly adding 
     functionality to the system and treating each new small piece of the simulation as a separate issue. That should help 
     me focus on the important components of the problem and keep me from glossing over details and ignoring test cases. 
     Plus, having the little green bar increment more often should help with morale.

# Review


# Retrospective

# What went well?

# What could be improved?