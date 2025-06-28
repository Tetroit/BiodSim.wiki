# Flocking simulation 

This project compares CPU and GPU performances and explores Compute Shaders on the example of a flocking simulation in 3D.\
The project is made in Unity 2022.3.30f URP.

### Controls

W - Add multiple boids\
S - Delete multiple boids\
D - Add 1 boid\
A - Remove 1 boid

## Justification

Initially, I researched multiple sources of already existing simulations, including tutorials:

- [Sebastian Lague](https://www.youtube.com/watch?v=bqtqltqcQhw&ab_channel=SebastianLague)
- [Wikipedia](https://en.wikipedia.org/wiki/Boids)
- [Ben Eater](https://eater.net/boids) ([code](https://github.com/beneater/boids/blob/master/boids.js))
- [V. Hunter Adams](https://vanhunteradams.com/Pico/Animal_Movement/Boids-algorithm.html)

I also found this scientific paper describing the algorithm:\
[Simulation of the Flocking Behavior of Birds with the Boids Algorithm](https://daughterhusband.com/wp-content/uploads/2015/02/erneholm_carl-oscar_k11044.pdf) by Carl-Oscar Erneholm

The algorithm runs 3 stages for each boid (simulated object):

1. Separation - changes the subject's speed to repel from each nearby boid (in a relatively small radius)
2. Cohesion - changes the subject's speed towards the average speed of the nearby boids
3. Alignment - directs the subject to the average position of the nearby boids.

## Creation process

Goal: 
1. Create a C# and an HLSL implementation for the same algorithm in Unity in 3 dimensions with an AABB bounding box constraint. 
2. Use Unity profiler to collect and analyze CPU vs GPU implementations data.
3. Use Unity profiler to compare GPU implementation behaviour with different amounts of threads allocated.

First, I implemented the C# algorithm with 6 properties:

- speed
- separation factor
- separation radius
- alignment factor
- cohesion factor
- cohesion/alignment radius

and [4 key binds](#Controls)

For simplicity, I keep cohesion and alignment radius equal, since these steps are related in a way.

The algorithm has a centralized BoidManager, which contains data methods and Boids, which have behaviour methods.

Based on this, I've recreated the same algorithm in HLSL. C# script dispatches a compute shader call with an array of boids 
```cpp
struct Boid
{
    float3 position; 
    float3 velocity;
};
```
Then the program collects the result and overrides positions and velocities on C# Boid objects.

I needed a bit of an introduction into how shaders work in Unity, so the GPU implementation took longer.\
I have optimised and generalized it so the code runs as efficiently as possible. The same 6 parameters were implemented. I divided the threads in 1 dimension, such that for $n$ threads, each thread $i$ computes $n + mi$-th boids where $`m \in \mathbb{N} \cup \{0\}`$. 

An enumerator in the script switches between the 2 implementations.

For the further development **space partitioning** can be implemented:
It would store boids in a `Dictionary<int3, List<Boid>>` type of structure (int3 refers to the 3D grid cell coordinate), so the algorithm can only check neighbouring cells (those within certain radius from the current boid's cell) and completely ignore others, reducing $`O(N^2)`$ complexity down to $`O(N*M)`$ where M is the number of boids in the neighbouring cells.

## Evaluation

As the algorithm has $`O(N^2)`$ complexity, the deviation was calculated as residual with quadratic polynomial estimation ($`p(N)`$).

$$d = \sqrt{\frac{\sum_{m=0}^{M} (p(S_m) - S_m)^2}{M - 2}}$$

$`M`$ - total amount of samples
$`S_m`$ - m-th sample argument

### First evaluation proposal

Computation time dependency from workload for the CPU vs GPU implementations. Data was preprocessed by taking the average of 10 samples for each implementation-workload pair.

**GPU:**

A 10-thread linear layout was used.

| N boids | Frame (rendering excluded), ms | CPU Update(), ms | GPU compute, ms |
| --- | --- | --- | --- |
| 256 | 2.374 | 1.966 | 1.0608 |
| 512 | 5.314 | 4.732 | 3.6992 |
| 768 | 10.242 | 9.426 | 8.2017 |
| 1024 | 17.255 | 16.161 | 14.3413 |
| 1280 | 25.554 | 24.448 | 22.6252 |
| 1536 | 36.201 | 34.726 | 32.2575 |
| 1792 | 48.496 | 46.816 | 43.9719 |
| 2048 | 62.047 | 60.001 | 56.906 |

**CPU:**

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

N boids | Frame, ms | CPU Update(), ms
-- | -- | --
128 | 7.031 | 6.424
256 | 24.059 | 23.283
384 | 54.767 | 53.571
512 | 93.963 | 92.631
640 | 155.197 | 152.87
768 | 216.759 | 214.167
Quadratic deviation | 2.505 | 0.195

</html>

Graph representation of GPU vs CPU performance:

![image](https://github.com/user-attachments/assets/8b3194be-7cd6-4219-82da-3167702ab642)

### Second evaluation proposal

Computation time dependency from workload for 16, 64, 256, 1024 threads with GPU implementation.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

N | 16 threads | 64 threads | 256 threads | 1024 threads
-- | -- | -- | -- | --
1024 | 14.13 | 8.01 | 7.14 | 6.58
2048 | 43.83 | 17.43 | 10.67 | 11.27
3072 | 90.98 | 31.85 | 15.63 | 15.52
4096 | 157.43 | 50.83 | 22.91 | 22.12
5120 | - | 74.3 | 31.97 | 30.21
6144 | - | 131.16 | 47.42 | 39.18
7168 | - | 186.46 | 63.85 | 49.07
8192 | - | - | 79.52 | 60.08
Quadratic deviation | 0.29 | 5.67 | 1.10 | 0.34

</html>

Graph representation of performance for GPU implementation with different amounts of threads:

![image](https://github.com/user-attachments/assets/c5780f8d-0825-4d0b-a84b-ce7a8bbd065a)

## Analysis

The algorithm used has $`O(N^2)`$ efficiency as the algorithm checks each boid vs each boid. This is clearly shown on all graphs.

### Evaluation 1

The CPU side is approximately 20 times slower than the GPU side.

### Evaluation 2

The program becomes faster as you use more threads; however, it is important to keep the number of threads relevant to the current workload. This is visible by comparing 256 and 1024 threads. For low workload, 256 works faster, because it saves time allocating and collecting data from the threads, while for high workload, 1024 takes its technical advantage.

This can be confirmed by further analysing the data. The table below shows how much faster each thread amount works than its predecessor.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

N | 64t/16t | 256t/64t | 1024t/256t
-- | -- | -- | --
1024 | 1.76 | 1.12 | 1.08
2048 | 2.51 | 1.63 | 0.94
3072 | 2.85 | 2.03 | 1.00
4096 | 3.09 | 2.21 | 1.03
5120 | - | 2.32 | 1.05
6144 | - | 2.76 | 1.21
7168 | - | 2.92 | 1.30
8192 | - | - | 1.32

</html>

It can be clearly seen that the difference increases with the increasing workload, which suggests that multithreading indeed speeds up the execution. However, it never reaches a 4x efficiency. This might be due to a certain set of GPU architecture constraints, such as input-output delay, memory layout, GPU wavefront, bandwidths, etc.