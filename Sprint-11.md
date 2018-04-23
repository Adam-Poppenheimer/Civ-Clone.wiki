# Goals
1. A map editor that can set the game into almost any state the simulation could.
1. Console tools to help test and debug the simulation.
1. Resource trading, facilitated by roads.
1. Bugfixing for all existing features.
1. Properly-refreshing UI.

# Risk and Mitigations
1. While I'm sure integration tests would be a very useful way of testing important behavior and preventing regression, it's not clear to me how I'm supposed to build them, what aspects of my architecture are good candidates for such tests, or what tests might be useful. Thus it's possible I could spend many hours building tests that are of no use to me.
   * 
1. I've struggled in the past with adequately testing the full scope of my project, since I usually don't have a complete grasp on everything that could go wrong. Proceeding without a clear plan for figuring out requirements and finding errors could end with me wasting hours doing inefficient ad-hoc testing.
   * 
1. It's not clear to me what console commands I might want, nor how existing developer console tools might work with my architecture. And spending dozens of hours building out an elaborate methods for manipulation could be an enormous waste of time if I never use any of it.
   *
1. My map composition system remains brittle in the face of certain changes to the codebase. I don't currently have a smart way of storing the states of my units, and every time I make any change to the simulation there's a good chance map serialization will break, as well.
   *
1. 

# Review


# Retrospective

## What went well?
1. 

## What could be improved?
1. 