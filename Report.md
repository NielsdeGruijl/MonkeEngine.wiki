# Introduction
The most important system in any game engine is arguably collision detection, it is nearly impossible to create a game without collision playing a huge role. If handled poorly, collision detection can also be the main draw of performance with the most naïve implementation running at O(n^2) complexity.
Because of this I wanted to make sure that the system I implement in my engine would be able to handle many colliders at once without giving up much performance. Having read a blog post about the Sweep and Prune algorithm<sup>[1]</sup> earlier this year had already peaked my interest, and learning that Unity uses that same algorithm convinced me to try it out.


# Sources
[1] [https://leanrada.com/notes/sweep-and-prune/](https://leanrada.com/notes/sweep-and-prune/)