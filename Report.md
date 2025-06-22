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
Then the program collects the result and overrides positions and velocities on C# Boid objects.

I needed a bit of an introduction into how shaders work in Unity, so the GPU implementation took longer.\
I have optimised and generalized it so the code runs as efficiently as possible. The same 6 parameters were implemented. I divided the threads in 1 dimension, such that for $n$ threads, each thread $i$ computes $n + mi$-th boids where $`m \in \mathbb{N} \cup \{0\}`$. 

An enumerator in the script switches between the 2 implementations.

## Evaluation

For the first evaluation I am comparing CPU vs GPU computation time. 

### GPU:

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

### CPU:

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/pchyo/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/pchyo/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">


N boids | Frame, ms | CPU Update(), ms
-- | -- | --
128 | 7.031 | 6.424
256 | 24.059 | 23.283
384 | 54.767 | 53.571
512 | 93.963 | 92.631
640 | 155.197 | 152.87
768 | 216.759 | 214.167



</body>

</html>



![image](https://github.com/user-attachments/assets/c6e4ef35-e318-4cbf-8e06-73738483cb70)

## Analysis