# Flocking simulation 
$\mathbb{N} = \{{ a \in \mathbb{Z} : a > 0 \}}$
This project compares CPU and GPU performances on the example of flocking simulation.\
Project is made in Unity 2022.3.30f URP.

### Controls:

W - Add multiple boids\
S - Delete multiple boids\
D - Add 1 boid\
A - Remove 1 boid

## Creation process
Initially, I researched multiple sources of already existing simulations, including tutorials:

- [Sebastian Lague](https://www.youtube.com/watch?v=bqtqltqcQhw&ab_channel=SebastianLague)
- [Wikipedia](https://en.wikipedia.org/wiki/Boids)
- [Ben Eater](https://eater.net/boids) ([code](https://github.com/beneater/boids/blob/master/boids.js))
- [V. Hunter Adams](https://vanhunteradams.com/Pico/Animal_Movement/Boids-algorithm.html)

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

The algorithm has a centralized BoidManager, which contains data methods and Boids, which have behaviour methods.

Based on this, I've recreated the same algorithm in HLSL. C# script dispatches a compute shader call with an array of boids 
```cpp
struct Boid
{
    float3 position; 
    float3 velocity;
};
```

I needed a bit of an introduction into how shaders work in Unity, so the GPU implementation took longer.\
I have optimised and generalized it so the code runs as efficiently as possible. The same 6 parameters were implemented. I divided the threads in 1 dimension, such that for $n$ threads, each thread $i$ computes $n + mi$-th boids where $`m \in \mathbb{N} \cup \{0\}`$. Then the program collects the result and overrides positions and velocities on C# Boid objects.

An enumerator in the script switches between 2 implementations.

## Evaluation


## Analysis