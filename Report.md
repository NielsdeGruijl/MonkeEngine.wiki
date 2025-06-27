# Introduction
The most important system in any game engine is arguably collision detection, it is nearly impossible to create a game without collision playing a huge role. If handled poorly, collision detection can also be the main draw of performance with the most naïve implementation running at O(n<sup>2</sup>) complexity. Because of this I wanted to make sure that the system I implement in my engine would be able to handle many colliders at once without giving up much performance. 

Having read a blog post about the Sweep and Prune (SAP) algorithm<sup>[1]</sup> earlier this year had already peaked my interest, and learning that Unity uses that same algorithm<sup>[2]</sup> convinced me to try it out. Because Unity uses an implementation of spatial partitioning in addition to their SAP I was curious to test the difference in performance of the algorithms with and without distance culling.

### Evaluation Proposal
Implement one-dimensional and two-dimensional sweep and prune in my C++ physics engine and compare FPS between the two versions and the currently implemented naïve approach.

# The algorithm
Sweep and prune is a broad phase collision detection algorithm that uses the separating axis theorem<sup>[3]</sup>. This theorem states that two objects cannot be colliding if there is an axis on which they are not overlapping. To determine this, sweep and prune projects all objects on an axis and takes the minimum bounds of each object along that axis (in case of x-axis, left and right bounds). It then sorts these bounds from low to high and goes through the list in that order. Every time it encounters a minimum boundary it adds that object to a list of touching objects and marks it as overlapping with any other objects already in that list. Every time it encounters a maximum boundary it removes that object from the list. Once it's finished it passes all overlapping pairs to the narrow phase.\
This algorithm can also be applied to multiple axes, in which case it compares the overlapping pairs from each axis before passing them on to the narrow phase.

### Complexity
The sorting is being done using std::sort which guarantees a worst case complexity of O(n log n) and has a best case complexity of O(n) if the list is already sorted correctly. Going through the list of bounds has a complexity of O(n + m), n for the bounds and m for the inner loop of overlaps.\
This gives the overall algorithm a worst case complexity of O(n log n + m) and a best case of O(n + m).

# The tests
I will be running two tests in which I compare the performance of the naive approach, the one-dimensional and two-dimensional sweep and prune.

### The scenario
The tests will be run in a scene filled with objects placed in a grid of 10 rows and an increasing amount of columns: 10, 15, 20, 25, 30, 40, 50.\
The objects will move along the x-axis and their direction will be inversed with each column, creating a pattern of oscillating objects colliding with each other.\
The tests are measured for 1000 FixedUpdate steps, with FixedUpdate running at 50fps.

### Test 1
Each algorithm will run every iteration of the scenario three times, storing every frame duration in a list. At the end of the test these values will be averaged and an average fps will be derived from that number. The 1% low and 0.1% low (fps) will also be calculated by taking the 1% and 0.1% of longest frames respectively and taking the average of those values.

### Test 2
The second test will be ran in a similar fashion, but before the algorithms check for collisions there will be a distance culling pass. Every object will have a circle collider with a radius of the distance from the center point to the top left of the collider. This gave the best performance after performing multiple tests with different radii, reducing it would reduce accuracy of the collision detection and increasing it only reduced performance. Every FixedUpdate step all objects will be checked for overlaps with these circle colliders. A list will be constructed from these overlapping objects and the algorithms will only check this list for collisions.

### Hardware
These tests were run on my home desktop:
- CPU: AMD Ryzen 7 5800x3D
- GPU: AMD Radeon RX 6950XT
- RAM: 32GB DDR4 @ 3200MHz

# Results
## Test 1
![Picture9](https://github.com/user-attachments/assets/89e41f06-3df7-4fa6-9de4-0211f32abf20)
![Picture10](https://github.com/user-attachments/assets/0b1cc46f-d0e6-4224-a0e9-3cccb997e3b0)

### Analysis
The first graph shows a trend of logarithmic decay, this tells us that the more objects are loaded the faster the rate at which performance drops.\
An interesting observation is how the performance of the two-dimensional sweep and prune drops faster and more drastically than the one-dimensional sweep and prune despite starting off with better performance.

The second graph tells a different story, following a trend of exponential decay. The performance decreases at a slower rate the more objects are loaded, the opposite of the first graph.

In both graphs it is clear that the naive approach cannot sustain any more than 150 objects.

## Test 2
![Picture15](https://github.com/user-attachments/assets/5a243d67-02e5-4350-a72e-024b37f929b4)
![Picture14](https://github.com/user-attachments/assets/13b7a2f4-8f54-4aaf-ba86-c030438eb351)

### Analysis
In these charts we see that the distance culling has made a large impact on the performance. From 200 objects and up the performance of both the sweep and prune algorithms greatly improved and the performance of the naive approach improved for all object counts.\
This time the two-dimensional sweep and prune algorithm has the best performance with one-dimensional sweep and prune coming second.

# Conclusion
Looking at these test results one thing becomes immediately clear: distance culling provides the biggest performance increase. On their own every algorithm failed under high object counts, but with distance culling even the naive approach maintained a usable performance up to 500 objects.

In the first test two-dimensional sweep and prune struggled more with object counts over 200 than one-dimensional sweep and prune despite having better performance at lower object counts. The results of the second test lead me to believe this has to do with the larger overhead of sweeping both axes even if there are no overlapping objects. Even though this could be improved in a future version by implementing an early exit if the first axis sweep does not return any overlapping objects, it is simply too many tests to be running at high object counts. Knowing this, the two-dimensional sweep and prune algorithm is best implemented alongside a method of distance culling for the best results.

In conclusion, for a larger project like this engine two-dimensional sweep and prune in combination with distance culling is the most performant solution. It is, however, a lot of work to implement. So for smaller projects with smaller object counts a simple naive solution in combination with distance culling would in most cases be sufficient.

# Sources
[1] Sort, sweep and prune: Collision detection algorithms. (2023, August 5). [https://leanrada.com/notes/sweep-and-prune/](https://leanrada.com/notes/sweep-and-prune/)\
[2] Technologies, U. (n.d.). Physics - Unity Manual. [https://docs.unity3d.com/ru/2019.4/Manual/class-PhysicsManager.html](https://docs.unity3d.com/ru/2019.4/Manual/class-PhysicsManager.html)
[3] Meijer, B. E. (2018). Sweep-Tiling for Continuous Broad Phase Collision Detection in 2D. \
    In [https://fse.studenttheses.ub.rug.nl](https://fse.studenttheses.ub.rug.nl). [https://fse.studenttheses.ub.rug.nl/14295/](https://fse.studenttheses.ub.rug.nl/14295/)

