# AI Pathfinding Comparison - Unity

![Intro](https://user-images.githubusercontent.com/94614431/233682412-474b4952-8198-4531-80f5-1d9c6bd84aaf.png)

## Description
Pathfinding algorithms have always been used in video games. A pathfinding algorithm is a method used to find the shortest or most efficient path between two points in a graph, network or in our case, an obstacle course! Throughout the years, more and more complex algorithms have been developed, each with it's own pros and cons.

Today, this is what we are exploring in Unity. We are going to put 2 popular pathfinding algorithms head to head, in varying obstacle courses and compare their performance. We are going to look at the time it takes for each algorithm to calculate the fastest path to complete each course, as well as any frame drops we might encounter, during the calculation period.

The 2 algorithms we are comparing are Breadth-First Search (BFS) algorithm and Unity's NavMesh system which uses the famous A* Pathfinding algorithm. The parameters we are taking into account in this test are course length and obstacle density. The courses will be introduced later. Each algorithm we will use for this test, uses it's own different way to calculate the path, so it's to be expected, if they do not come with the same path for each course.

### Evaluation Proposal
Setup obstacle courses with different complexity and use Unity's NavMesh system and a BFS algorithm to compare the time they take to calculate each path, as well measure any performance impact (FPS).
The point of this test is to compare the performance, not the efficiency of each path calculated.

## Introducing The Algorithms
### A* Pathfinding
A* pathfinding algorithm is a graph (set of nodes) traversal algorithm that finds the shortest path between a starting node and a goal node in a weighted graph. A weighted graph is the same set of nodes where each node has a weight or cost associated with it, representing factors such as distance, time, cost, etc). The algorithm maintains a priority queue of nodes to be explored and evaluates each node based on a cost function and a heuristic function.

The cost function determines the cost of moving from one node to another and can be used to incorporate factors such as terrain difficulty or the presence of obstacles. The heuristic function estimates the distance between a node and the goal, which helps the algorithm prioritize exploring nodes that are closer to the goal.

- In our test, we will use Unity's NavMesh system which is a combination of A* and funnel algorithm. The funnel algorithm simplifies the path by removing unnecessary corners.

### Breadth-First Search (BFS)
BFS is another graph traversal algorithm that explores all the nodes of a graph at a given depth level before moving to the next level. It starts from a given starting node and visits all the neighboring nodes at the same level before moving to the next level. In BFS, a queue is used to store the nodes that need to be explored. The algorithm starts by adding the starting node to the queue and marking it as visited. It then removes the first node from the queue and explores all of its unvisited neighbors, adding them to the queue and marking them as visited. The algorithm continues to remove nodes from the queue and explore their neighbors until all reachable nodes have been visited.

### Agent
In the context of AI and game programming, an agent is an entity / object that uses a pathfinding algorithm to navigate through an environment to achieve it's goal.

- Consequently, in our tests we will use a green capsule with the relevant scripts attached, to act as our Agent.

## Obstacle Courses

This test will consist of 4 obstacle courses. A Short-Simple, Short-Complex, Long-Simple, Long-Complex. Short and Long referring to the course length, and Simple and Complex referring to the obstacle density. There are 3 different obstacle types with different shapes and sizes. The green capsule on the top left of each course is our agent and starting point. The yellow sphere on the bottom right is the destination.

### Short-Simple
- 30 x 30 units
- 14 obstacles

![ShortSimpleDemo](https://user-images.githubusercontent.com/94614431/233692938-e234ca0c-097c-4687-babb-ef2d1067e589.png)

### Short-Complex
- 30 x 30 units
- 35 obstacles

![ShortComplexDemo](https://user-images.githubusercontent.com/94614431/233693194-ff4f005c-5049-4152-8377-b1cf0a4f5aaa.png)

### Long-Simple
- 300 x 300 units
- 1800 obstacles

![LongSimpleDemo](https://user-images.githubusercontent.com/94614431/233693484-22d826f0-01ee-4c8d-b747-8888e35c8092.png)

### Long-Complex
- 300 x 300 units
- 5700 obstacles

![LongComplexDemo](https://user-images.githubusercontent.com/94614431/233693669-e374c88d-228a-4ae5-b058-6ec010020166.png)


## Conducting The Tests
- For simplicity, from now on I will use the term "Agent" in order to describe a certain algorithm's behavior.

In order to gather the results, we need to record the time it takes for each Agent to calculate each path, as well as record any frame drops we might encounter during the calculation period. In order to record the time, I have modified the scripts to start a timer and the calculation of the path on the press of a button. When the Agent calculates it's path, the timer stops. For the calculation of FPS drops, I will take the average FPS before calculating the path and compare that number to the FPS during the calculation period. I will conduct each test 10 times and gather the results. The game will run on steady 71 FPS.

##  Result Analysis

![Time](https://user-images.githubusercontent.com/94614431/233712805-21f6867e-47dd-41dc-a1bb-9cf7f967961f.png)

![FPS](https://user-images.githubusercontent.com/94614431/233712818-33adaf41-7391-4706-a0f6-7243b7f1cbbb.png)


It is not surprising that both Agents passed the Short courses with relative ease, with BFS performing just barely better. They were both really close, both in calculation time and in performance impact. For both Short courses, the FPS drop difference is only 1 frame, which is negligible. However, it is important to note the BFS's consistency in calculation time.

When it comes to the Long courses, things take a turn. Both Agents seem to have struggled, each in a different way. It's extremely surprising though, that desipte the NavMesh Agent taking 20 times longer to calculate the path, than the time it took to calculate the Short courses, the BFS Agent took the exact same time as before. On the other hand, the NavMesh Agent had a consistent and relatively small FPS drop, whilst the BFS Agent had an astonishing average FPS drop of 53.

It is interesting that both Agents seemed to have a harder time in the Long-Simple than in the Long-Complex. My thought on that is that due to the Long-Simple path's smaller number of obstacles, the number of nodes that needed to be checked increased, thus resulting in a harder course.

In order to get more accurate results, I am going to conduct another round of tests. However, the Agents will now start in the middle of each course. This way, we can see whether the pathfinding methods benefit from this, due to their nature of finding the path, or even have drawbacks.

![Agent in the middle example](https://github.com/6Ekamia/AI_Pathfinding_Comparison/assets/94614431/200d3b9e-f191-42b1-a3ab-1483628ea5de)

## Test 2 Result Analysis

![Time2](https://github.com/6Ekamia/AI_Pathfinding_Comparison/assets/94614431/94384754-fc29-472d-9489-8988edd4d35b)

![FPS2](https://github.com/6Ekamia/AI_Pathfinding_Comparison/assets/94614431/774e6f89-f147-4d0d-aaab-f8bd8806ff7b)


It seems like in the short courses both agents performed pretty much the same as they did in the first run of tests. However, on the long courses, the BFS agent seems to have slowed down when it comes to calculation time, while still presenting a huge frame drop, especially on the Long Simple course.

Even though it is clear that the NavMesh agent suffered a bit more from FPS drops, it performed way better in the Long courses than it did previously.

## Conclusion
Both of the algorithms that we have compared are incredibly efficient. It should be mentioned that even though the paths they took were not identical, they were all very close to each other with minor differences which are negligible when it comes to navigating the fastest path. These tests were meant to give insight on which one is better for smaller scale navigation environments and which one for larger scale.

In my opinion, when it comes to smaller scale, even though the BFS algorithm barely performed better, I would choose NavMesh. This is because NavMesh is way easier to implement and Unity makes it incredibly simple to tweak it's settings. When it comes to large scale environments, it is personal preference on whether you want to give up FPS for faster calculation time or not. It also highly depends on the game. If you care more about performance, you should go with NavMesh, as the FPS drops on the Long courses are negligible compared to BFS. However, if you care about execution time and do not worry about FPS, then BFS is definitely the way to go.