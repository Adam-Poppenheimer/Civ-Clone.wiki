# Goals
   * Bugfixing
   * UI improvements
   * Performance improvements
   * QOL improvements
   * Developer tools
   * Documentation

# Risks and Mitigation
1. While I think it's valuable to spend some time cleaning up the codebase, stamping out bugs, and improving the usability of the system, there's a decent chance that improving the general quality of my current implementation won't provide specific enough tasks. That could make it very hard to focus and be productive.
   * I can resolve this issue with the following cycle. First, I can spend some time tinkering around with my codebase 
     looking for problems. That'll generate a bunch of specific issues to fix specific problems. Once I've collected a 
     fairly large collection of these issues, I can switch to resolving those issues that I've discovered. When that 
     collection of issues empties out, I can return to bug searching. That cycle should help with the mental focus side of 
     the issue, at least.
1. I don't have a clear idea of what might be wrong with my current implementation. While I can do ad-hoc bug-hunting to find some problems, it's not clear whether that process will be very fruitful.
   * If my suspicions are correct, there'll be more than enough issues for me to find. I can already think of half a dozen 
     problems with the current implementation that I could start addressing almost immediately. One of reasons I'm doing 
     this sprint is to stabilize what I think is a fairly buggy codebase. If it turns out there aren't enough bugs for me 
     to quash, that's great news.
1. While there are definitely classes (like promotions and policies) that could benefit substantially from some intelligent editor scripts, it's not clear to me how valuable that work will be. I personally won't make much use of them, which means that attending to those tasks could be a waste of time.
   * This goes back to the reason I'm doing any of this: to present a well-constructed product to prospective employers to 
     convince them I can do the work. Good tools for the developer are a big part of that. I need to show not just that 
     I've created the game, but that I've made it easy to continue to build the game. Even if I don't use the tools, it's 
     important that they are there.
1. It's not clear how I'm supposed to document this codebase, or how useful that documentation will be at this point.
   * Part of the documentation is handled by unit tests. It might be useful to describe some of the basic structures I use 
     in the codebase (the distinction between Logic, Canon, and Responder classes, for instance) and to provide a brief 
     description of all the substantial classes. I might also describe how the UI is supposed to work, describing the 
     procedures for setting up a new state or a new panel. I can also do some research on how this is supposed to go. But 
     at this stage in development documentation isn't a big priority. I'll attend to it only if I run out of substantial 
     bugs or need a bit of a break from that grind, but will otherwise leave it on the backburner.

# Review


# Retrospective

## What went well?


## What could be improved?