---
layout: default
title: Hordes in Unreal Engine 5
---

*Examination project by Nevzad Elezovic, Yrgo*

<div class="stats">
  <div class="stat"><span class="num">500+</span><span class="label">zombies at once</span></div>
  <div class="stat"><span class="num">85 FPS</span><span class="label">with 500 zombies</span></div>
  <div class="stat"><span class="num">~6×</span><span class="label">faster than baseline</span></div>
  <div class="stat"><span class="num">5</span><span class="label">versions tested</span></div>
</div>

## Contents
1. [Introduction](#introduction)
2. [Research Question](#research-question)
3. [Research](#research)
4. [Knowledge Sharing](#knowledge-sharing)
5. [Results](#results)
6. [Reflection](#reflection)

---

## Introduction

Everyone remembers their first breathtaking moment in gaming, whether it was beating that impossible game or winning their first-ever battle royale. My moment was in Days Gone, when hundreds of Freakers, the game's zombies, charged at me at the same time, and I had to evade all of them. It was terrifying but also fascinating. Later, as a programmer, I kept coming back to one question. How can a game handle so many enemies at once without the frame rate falling apart?

My name is Nevzad Elezovic, and I study game programming at Yrgo in Gothenburg. I found my passion for games at an early age, and today I love exploring game systems and how they work under the hood.

I wanted this project to be challenging but also a great learning experience, so recreating a horde like the one in Days Gone felt like the perfect way to combine AI, animation, and optimization in one project.

This project matters because most developers are not big studios like Bend Studio. Small teams, indie developers, and students rarely have the time or resources to build custom engine solutions. Yet they want large hordes that run smoothly, and they want to know which optimizations make the biggest difference.

To answer this, I will identify what costs the most in performance by testing different optimization techniques across five versions of the same zombie, from a standard AI character to a hybrid horde of 500 enemies. Everything is built mainly in Blueprints, so the results are useful even for developers who do not work in C++.

## Research Question

My main question for this project is: **How can game performance be optimized to handle hundreds of AI enemies at the same time, like the hordes in Days Gone?**

To answer it, I broke it down into four sub-questions, each with its own hypothesis:

**1. How many AI enemies can a standard setup handle before the frame rate drops below 60 FPS?**  
I expect the frame rate to drop below 60 FPS somewhere around 30 enemies, mainly because the CPU will be the bottleneck.

**2. How much does AI LOD improve performance?**  
I expect a clear improvement, but not a drastic one.

**3. How much does cheaper rendering at a distance improve performance?**  
I expect this to provide the biggest improvement, since it removes most of the animation and draw-call cost from the CPU.

**4. Which combination gives the best balance between behavior and performance?**  
I expect the hybrid version, with full AI up close and instanced meshes far away, to give the best balance.

The questions build on each other. The first one sets a baseline and shows where a standard setup starts to struggle. The second and third test two different parts of the cost: how the enemies think and move, and how they are animated and drawn. The last question combines the results into one solution and looks at what the player might lose in behavior along the way.

A clear answer is needed because the documentation explains each technique, but rarely shows how much each one actually helps. Without measurements, developers have to guess where to start optimizing, and small teams cannot afford to waste that time.

## Research

Large hordes are not new to game development. Before I built my own solution, I looked at how a shipped game handles it, how the industry thinks about large crowds in general, and which tools Epic Games provides in UE5.

Bend Studio released Days Gone in 2019; it's an open-world zombie survival game where you plan your next move carefully, or it could go south. I felt like the game was a good starting point for this kind of project since its hordes could contain up to 500 entities or more. At GDC 2018, the studio showed how the game’s different AI units interact, how they are spawned to improve the player experience, and how human enemies form different squads. Later, in another GDC talk in 2021, they talked about how these squads are coordinated in combat. Days Gone showed me how the enemy doesn't need to be equally smart; it just needs to feel alive to the player.

A common idea in the gaming industry is that detail should depend on distance. An enemy right in front of you should have the detail turned on to the max, as well as the AI and animations; the further away they are, the less detail they will get. Rendering is the next problem to tackle; drawing separate objects generally costs a lot in performance, and Unreal Engine reduces this cost by combining identical meshes into fewer draw calls. Instancing takes this even further by drawing the meshes at the same time in one sweep. Bryan Dudash (Nvidia) used instancing to animate nearly 10,000 characters at 30 fps on hardware from 2008.

Behavior can also be simplified, as Craig Reynolds demonstrated in 1987 with his boids model. Instead of calculating complex individual pathfinding and decision-making for each enemy, distant crowds could rely on three simple rules to make believable group movement: separation, alignment, and cohesion.

Unreal Engine already contains several tools built on these ideas. Mass Entity is an example of that tool; it can show the full actor, a simplified actor, or an instanced mesh, and switch them effortlessly depending on the distance to the player. For animation, we have update rate optimizations that can reduce how often skeletal meshes update, and an animation budget allocator that sets a fixed CPU budget for animation and lowers the update rate of less important meshes first. For rendering, we got a newer tool called Instanced Skinned Mesh Component.

My hybrid solution follows the same core idea as Mass. However, Mass is mainly built for C++, and I wanted to test how far I can go with Blueprint. The first plan was to bake Animation into textures and render them as static meshes, but I wanted it to feel a bit more alive and fluid, so I went with ISKM and animation bank so I can call which animation I want to play. I also used URO directly since it fit my project without changes.

In the end, my project sits between a simple Blueprint setup and Epic’s Mass framework. It borrows the industry’s core principles, but keeps them simple enough for a small team to use.

## Knowledge Sharing

I built this project in small steps; I tested everything in the same map with the same scenario: start the game, press Enter to choose what type to use and how many. I also added an FPS counter to check the frames, but alongside that, I used the Stat Unit, which is a console command that shows frames, threads, and GPU timings in milliseconds.

Before I could test any enemies, I needed the player to feel good to control. I started with the weapon; I added the first-person shooter rifle to the right hand of the mannequin. also made it possible to aim down sights, added an aim offset so the player could look up and down while aiming, slowed the player down a bit when aiming, and I shoot with a simple line trace from the camera to the zombie

#### Version A – Baseline

Zombie type A was my starting point on this whole journey. This was my baseline for every enemy type that I make in this project. It’s a simple character blueprint with an AI Controller and a Behavior Tree that just follows the player. Early on, I noticed that the AI Controllers were not destroyed when the zombie died, so they just kept piling up in the background. I fixed it relatively quickly with Event Possessed and Event Destroyed. It taught me that a performance problem is not always where you expect it to be.

#### Version B – Collision

Version B was focused on the collision of the character, but also the movement. I turned off physics interaction and overlap events, and made it so only the weapon and line trace can collide with the zombie. On the movement part, I enabled NavWalking for better AI performance by skipping heavy collision checks. Also lowered the tick interval to 0.1 seconds.

#### Version C – AI LOD

Another optimization I did was AI LOD. In version C, each zombie checks the distance between the player and itself every 0.5 seconds, with a small random delay on BeginPlay so all the zombies don't update in the same frame. Based on the distance, the enemy is placed in one of three levels: near, medium, or far. The change only affects when it moves up or down on these levels. Near runs the AI at full rate, while medium updates the movement and AI less often. Far, however, stops the Behavior Tree entirely and just uses a simple MoveTo every 2 seconds, with its capsule collision turned off. When it gets back to medium distance, the BT restarts.

#### Version D – Animation

D is where the animation optimization takes place. It’s following the same principles as the AI LOD; zombies far away update their animations less often depending on the actual LOD level. That's why zombies far away can look a bit choppy. I also replaced the death ragdoll with a real death animation triggered by an animation montage.

#### Version E – Hybrid

Zombie E is the final version; it takes all of the above but makes it even better by mixing instances into the pot. A BP_HordeManager keeps track of every zombie in the level. Only the closest 40 are Zombie D; the rest are all drawn with an instanced skinned mesh component and play their animation using an animation bank. The benefit is that hundreds of enemies can be drawn at once instead of one by one. When a distant enemy gets close enough, the manager swaps the instance for a real one; when you move far away, it reverses.

## Results

![The final hybrid horde with 600 zombies (version E)](assets/images/horde-e-600.jpg)

*The final hybrid horde with 600 zombies (version E).*

The final version can run hordes up to 500 and more with a stable frame rate of 60+ on my laptop with an RTX 3060 and an i7-11800H. Compared with 13 FPS on the standard setup, that is about six times faster. All tests were run in Standalone at 1280×720, with the game restarted before every test, every zombie gathered around the player, and the same camera angle for a fair comparison.

![Average FPS per version](assets/images/fps-chart.png)

*Average FPS for each version and number of zombies.*

| Version       | 50  | 100 | 200 | 300 | 500 |
|---------------|----:|----:|----:|----:|----:|
| A – Baseline  | 88  | 52  | 30  | 21  | 13  |
| B – Collision | 84  | 55  | 30  | 21  | 13  |
| C – AI LOD    | 101 | 65  | 36  | 23  | 13  |
| D – Animation | 116 | 78  | 47  | 32  | 21  |
| E – Hybrid    | 116 | 107 | 101 | 97  | **85** |

*Average FPS per version.*

![Game thread time per version](assets/images/game-thread-chart.png)

*Time spent on the game thread per frame. Lower is better. The dashed line shows the 16.7 ms needed for 60 FPS.*

### Answers to the sub-questions

**1. How many enemies can a standard setup handle?**

![Version A with 500 zombies at 13 FPS](assets/images/a-500-baseline.jpg)

Version A stays above 60 FPS with 50 zombies but drops to 52 FPS with 100. The limit is somewhere between 50 and 100 enemies, and the game thread is clearly the bottleneck in my case.

**2. How much does AI LOD help?**

![Version C with 100 zombies at 65 FPS](assets/images/c-100-ai-lod.jpg)

Compared with version B, version C lowers the game thread time by 10–22 % with 50–300 zombies. With 500 zombies, the effect almost disappears, since most of them are close to the player and still run full AI.

**3. How much does cheaper rendering at a distance help?**

![Version D vs version E with 500 zombies](assets/images/d-vs-e-500.jpg)

The most of all. Compared with version D, version E lowers the game thread time by 43–75 %, and the gap grows with the size of the horde. With 500 zombies, the number of draw calls drops from about 3,100 in D to about 450 in E.

**4. Which combination gives the best balance?**

The hybrid in version E. It stays above 60 FPS all the way up to 500 zombies and still keeps full AI for the zombies closest to the player.

### What did not work as expected

Version B gave no measurable improvement over version A. In B, I turned off collision on the capsule and kept collision on the mesh, only for the weapon and the line trace, but this did not touch the part of the game that cost the most. The game thread time stayed almost the same, which shows that movement and collision were not the bottleneck in my project.

### Did I reach the goal?

Yes. Version E handles 500 zombies at 85 FPS, well above the goal of 60 FPS.

### Details

<div class="gallery">
  <figure class="wide">
    <img src="assets/images/e-swap.gif" alt="Zombies switching from instances to real actors as the player gets close">
    <figcaption>Version E: instances turn into real actors as the player gets close.</figcaption>
  </figure>
  <figure>
    <img src="assets/images/e-collision-debug.jpg" alt="Collision debug view in version E">
    <figcaption>Collision view: only the closest zombies are real actors.</figcaption>
  </figure>
  <figure>
    <img src="assets/images/d-death-animation.gif" alt="Zombie playing the death animation after being shot">
    <figcaption>Version D: death animation instead of ragdoll.</figcaption>
  </figure>
  <figure>
    <img src="assets/images/player-ads.gif" alt="Player aiming down sights and looking up and down">
    <figcaption>Aim down sights with aim offset.</figcaption>
  </figure>
  <figure>
    <img src="assets/images/player-shoot.gif" alt="Player shooting">
    <figcaption>Player shooting.</figcaption>
  </figure>
</div>

## Reflection

Looking back at the results, the biggest improvement didn't come from making each zombie cheaper but from how the horde is built and drawn. Every zombie from A - D is a fully AI character, so the cost comes from the quantity of them; sure, they are going to look the best and the most realistic but going to tank the performance and make the game unplayable. So the best of both worlds is going to be my hybrid with the instances; we will still get the illusion that all of them are real since the manager will switch to the nearest one, which is always the real one. We can further optimize the performance by lowering the number of real enemies even more.

Most of my hypotheses held up: AI LOD clearly improved performance since distant zombies updated their movement and AI less often; it gave results, but not drastic ones. Cheaper rendering at a distance gave the biggest improvement, and hybrid gave the best balance. However, I underestimated the standard setup by a lot, thinking it could not handle more than 30, but in reality it held until somewhere between 50 and 100. I think I underestimated it mainly because I had often heard that Unreal Engine is poorly optimized, especially in discussions about recent games with performance problems. My results made me realize that it depends less on the engine itself and more on how the project is built.

When I first started the project, I thought the hardest part would be the optimization itself. Instead, it was making everything feel smooth and look good. The visual side took more time than expected, especially getting the animations right for both the player and the enemy, how the player was holding the rifle, etc. The optimization part went surprisingly well.

If I had to start over, I would start working on the hybrid from earlier since it took the most time and made the biggest difference. That would probably have given me more time to polish it so that version E could handle more zombies. I would also plan to use Unreal Insights from the start to also get the 1% low in my testing.

There are several ways to take this project further. Epic’s mass framework would be an interesting comparison, as would the Animation Budget Allocator and Significance Manager, which I left out just to stay on the blueprint side. The horde could also be tested in a real-world scenario with real obstacles and more varied behavior, like in Days Gone.

When I first saw Days Gone, I wondered how a game could handle so many enemies at once; now that I'm done with this project, I have my answer to that question.
