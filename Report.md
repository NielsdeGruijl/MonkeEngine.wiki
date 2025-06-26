# Introduction
The most important system in any game engine is arguably collision detection, it is nearly impossible to create a game without collision playing a huge role. If handled poorly, collision detection can also be the main draw of performance with the most naïve implementation running at O(n<sup>2</sup>) complexity. Because of this I wanted to make sure that the system I implement in my engine would be able to handle many colliders at once without giving up much performance. 

Having read a blog post about the Sweep and Prune(SAP) algorithm<sup>[1]</sup> earlier this year had already peaked my interest, and learning that Unity uses that same algorithm convinced me to try it out. Because Unity uses an implementation of spatial partitioning in addition to their SAP I was curious to test the difference in performance of the algorithms with and without distance culling.

### Evaluation Proposal
Implement 1D and 2D sweep and prune in my C++ physics engine and compare FPS between the two versions and the currently implemented naïve approach.

# The tests
I will be running two tests in which I compare the performance of the naive approach, the one-dimensional SAP and two-dimensional SAP.
### The scenario
The tests will be run in a scene filled with objects placed in a grid of 10 rows and an increasing amount of columns: 10, 15, 20, 25, 30, 40, 50. \n
The objects will move along the x-axis and their direction will be inversed with each column, creating a pattern of oscillating objects colliding with each other. \n
The tests are measured for 1000 FixedUpdate steps, with FixedUpdate running at 50fps.\n

### Test 1
Each algorithm will run every iteration of the scenario three times, saving the frame duration every frame. At the end of the test the frame durations will be averaged and an average fps will be derived from that value. The 1% low and 0.1% low (fps) will also be calculated by taking the 1% and 0.1% of longest frames respectively and taking the average of those values.

### Test 2
The second test will be ran in a similar fashion, but before the algorithms check for collisions there will be a distance culling pass. Every object will have a circle collider with a radius of the distance from the center point to the top left of the collider. This gave the best performance after performing multiple tests with different radii, reducing it would reduce accuracy of the collision detection and increasing it only reduced performance. Every FixedUpdate step all objects will be checked for overlaps with these circle colliders, a list will be constructed from these overlapping objects and the algorithms will only check for collisions for these objects.


# Sources
[1] [https://leanrada.com/notes/sweep-and-prune/](https://leanrada.com/notes/sweep-and-prune/)