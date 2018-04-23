# Goals
1. A map editor that can set the game into almost any state the simulation could.
1. Console tools to help test and debug the simulation.
1. Resource trading, facilitated by roads.
1. Bugfixing for all existing features.
1. Properly-refreshing UI.

# Risk and Mitigations
1. While I'm sure integration tests would be a very useful way of testing important behavior and preventing regression, it's not clear to me how I'm supposed to build them, what aspects of my architecture are good candidates for such tests, or what tests might be useful. Thus it's possible I could spend many hours building tests that are of no use to me.
   * I can focus integration tests on specific processes that I think might pose problems. Unit movement is a clear 
     example, since it's both complex and hard to address with unit tests. I can also make my efforts forward-facing; 
     there's not much reason for me to integration test code that's working. Instead, I can attend to code I haven't 
     proven works or on code that's actively broken, and then create integration tests to handle specific cases that I 
     encounter.
1. I've struggled in the past with adequately testing the full scope of my project, since I usually don't have a complete grasp on everything that could go wrong. Proceeding without a clear plan for figuring out requirements and finding errors could end with me wasting hours doing inefficient ad-hoc testing.
   * Playtesting would be a smart way of addressing this, though that remains a psychologically difficult thing to 
     request. I suppose I could figure out some use-cases and try to build acceptance tests (or some similar formal 
     process). That might help me reason about what I need the game to do. And as I find errors I can add new acceptance 
     tests to cover it. Formalizing the tests (even if only in writing) will help me keep track of what I need to be 
     doing.
1. It's not clear to me what console commands I might want, nor how existing developer console tools might work with my architecture. And spending dozens of hours building out an elaborate methods for manipulation could be an enormous waste of time if I never use any of it.
   * As I'm testing, I should make note of everything that takes an inordinate amount of time or every time some aspect of 
     the simulation gets in my way. The most common of these problems can then become console commands that I add to the 
     game. For instance, if I consistently find gradual unit movement to be intrusive, I can build out the code necessary 
     to perform instantaneous movement. And if I don't encounter a clear need for console commands, I can avoid 
     implementing them entirely. This sprint will involve a lot of testing, so I should encounter areas of difficulty 
     fairly quickly.
1. My map composition system remains brittle in the face of certain changes to the codebase. I don't currently have a smart way of storing the states of my units, and every time I make any change to the simulation there's a good chance map serialization will break, as well.
   * Since this hasn't given me a lot of problems yet, it might not be that big of a concern. It doesn't increase the 
     burden of adding state by that much. If it does become a problem, I can try implementing the Private Data pattern and 
     make sure that my private data is serializable. That'll allow me to consolidate serialization concerns in a single 
     place, which should help things.
1. Given the amount of UI or UI-adjacent code and its lack of test coverage, it could be difficult to ensure correct solutions of a lot of the errors I'm facing. It might also be difficult to ensure that the errors never come up again, given the lack of regression tests.
   * If I encounter a bunch of UI or UI-adjacent code that seems like it might have problems, I can always refactor it and 
     add tests to some or all of what remains to ensure correctness. I don't need to be dogmatic about avoiding UI tests. 
     I could also reconsider my earlier stance forbidding UI tests, though I'm hesitant to do so given the problems I was 
     encountering. Even if I reverse that decision, however, I don't think it's worth proactively adding test fixtures to 
     every UI element. I can add them as they become necessary or useful, but retroactive tests won't be nearly as useful 
     as proactive ones.
1. While playmode tests and Zenject's IntegrationTestFixture should help things considerably, my architecture's reliance on mediators and logic separation could make setting up tests time-consuming, thus decreasing their usefulness.
   * I can start by focusing on the most important sections of the codebase, or the ones most likely to break. That should 
     help the cost-benefit analysis even if I can't figure out a fast way to set up tests. Choosing good pieces of the 
     integration to test'll be useful. And I should avoid creating integration tests that overlap with existing unit 
     tests, if such structures arise. At the moment, I've no idea how my architecture will fare in the face of integration 
     testing. Only way to know is to try.

# Review


# Retrospective

## What went well?
1. 

## What could be improved?
1. 