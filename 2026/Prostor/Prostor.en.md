---
title: "Prostor - a graphics engine for AI agents"
author: Kright
date: 2026-12-27
last_modified_at: 2027-01-02
tags: [prostor]
image: /assets/images/2026/Prostor/islands.jpg
---

I've made my graphics engine Prostor public: [github.com/Kright/Prostor](https://github.com/Kright/Prostor). It's in Scala 3 and Vulkan 1.3, runs on Windows, Linux and Steam Deck, MIT license.

![A plane over islands at sunset](img/islands.jpg)

The idea is this: you tell the LLM what game you want, give it the engine, and it makes an open world with beautiful graphics right away.

It's not a whole game engine. There's no physics or sound in it, you write the game loop yourself, and Prostor draws the world.

What the engine can do and how to run it is on [its page](https://kright.me/en/prostor/), and here - where it came from and why it's for agents.

# Where it came from

For my car sim game I [rewrote the renderer on Vulkan](../Делаю демо с автомобилем и корректной физикой 5/Делаю демо с автомобилем и корректной физикой 5.en.md), and it came out well. I wanted the same kind of renderer, but separate from the game, so that you could take it into any project.

The code was written by Claude agents, and I decided what the engine should be like and looked at the result. From the first document to publication it took five days. It came out to about 70 thousand lines of code and another 85 thousand lines of tests.

# Why "for agents"

An LLM doesn't see the screen and can't "play it and have a look". So the engine is made so that it can check its own work:

- The game runs without a window and saves a frame to a png. The agent opens the picture and looks at what came out
- Errors are visible right away: if a model wasn't found, there's a magenta box in its place. And `app.explain(node)` explains in words why an object isn't on the screen
- A running program answers questions over MCP: take a shot from any point, find out the brightness of a pixel or the time of each pass
- The documentation has a page "I want X - look here" with a line of code for every wish. These lines are compiled in the tests, so they don't go stale

It's convenient for people too.

# A test on an agent seeing the engine for the first time

I gave a fresh agent only the documentation and the library and asked it to make a game: an off-roader, hills, a forest, a lake, a village, time goes from noon to evening, you have to find five beacons. And make it beautiful.

The first picture where you could already drive showed up after 8.5 minutes. It got beautiful after about 20 minutes. After 27 minutes the game could be played through to the end.

![The agent's game in the daytime](img/trial-afternoon.jpg)

![The same game in the evening, in the village](img/trial-village.jpg)

The sky, the clouds and the light worked out almost right away. But nature is worse: the engine has no ready-made grass, trees, roads or lakes, and the agent copied about half of the code from the examples or wrote it itself. So after the first version I'll get to work on nature.

And a few minutes after sunset everything turns pink, the color of the sunset sky:

![Pink dusk](img/trial-pink-dusk.jpg)

# Speed

Frame time on the GPU, in the daytime with shadows and MSAA 4x:

| | RTX 4080 | RTX 4080, three monitors | GTX 1650 in a laptop | Steam Deck |
|---|---|---|---|---|
| A road through a forest | 0.8 ms | 2.5 ms | 6.4 ms | 8.3 ms |
| A dense town | 0.2 ms | 1.1 ms | 1.1 ms | 2.6 ms |

One monitor here is 1280x800, three together are 7680x1440.

The picture is smoothed by honest MSAA. There's no TAA, upscaling or denoisers, so nothing gets blurry or leaves trails.

The JVM garbage collector doesn't get in the way: the longest ZGC pause while loading a world was 0.04 ms, on Steam Deck too.

# What the code looks like

A floating box you can fly around:

```scala
package mygame

import me.kright.gametools.pga3d.Pga3dPoint
import me.kright.prostor.engine.*
import me.kright.prostor.engine.camera.FlyingCamera
import me.kright.prostor.model.*

import scala.util.Using

@main def hello(options: String*): Unit = {
  Using.resource(new ProstorApp("Hello", 1280, 720, HeadlessRun.of(options)))(playHello)
}

def playHello(app: ProstorApp): Unit = {
  val stone = Material("stone", baseColor = LinearColor(0.35, 0.33, 0.3), roughness = 0.8)
  val paint = Material("paint", baseColor = LinearColor(0.8, 0.2, 0.04), roughness = 0.4)
  app.build("floor")(Model(SolidMesh.box("floor", -10, -0.2, -10, 10, 0, 10), stone))
  val box = app.build("box")(Model(SolidMesh.box("box", -0.5, -0.5, -0.5, 0.5, 0.5, 0.5), paint))
  val camera = new FlyingCamera(Pga3dPoint(0, 2, -5))
  camera.lookAt(Pga3dPoint(0, 0.8, 0))
  val eye = new AppEye(app)

  while (app.nextFrame()) {
    eye.follow()
    camera.fly(app.input, app.dt)
    app.scene.move(box.root, Placement.at(0, 1 + 0.2 * Math.sin(2 * app.time), 0, yaw = 0.6 + app.time))
    app.draw(app.look(camera.pose))
  }
}
```

The math inside is geometric algebra from my library [KrightGameTools](https://github.com/Kright/KrightGameTools).

# What's next

This is the very first version, the API will still change. The commands to run it and the list of what's not there yet are on [the engine's page](https://kright.me/en/prostor/), and new notes about it will show up there too.

If something's missing or broken, write in the [issues](https://github.com/Kright/Prostor/issues).

# 2027-01-02

The first version had neither ready-made nature nor sound, now they're there. There's still no physics.

What's new:

- Nature: an island or mountains with woods, grass, stones and water can be made in one call. The grass bends in the wind and under the wheels
- Roads with bridges, embankments and banked turns. The ground under a road levels itself
- Sound. Engines, tires, a propeller and wind are computed on the fly, without recordings. Houses muffle the sound, a street and a tunnel answer with an echo, and with headphones you hear where it comes from
- The car example now has a whole old town, and the windows light up as it gets dark

![A drift on the square of the old town](img/drift.jpg)

The engine can also draw any place on Earth from an OpenStreetMap map: houses, streets, trees, cars and people. This is still experimental. Here's Belgrade:

![Belgrade from an OpenStreetMap map](img/city.jpg)

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), heights: [Terrain Tiles](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).

How to run the flight over a city is on [the engine's page](https://kright.me/en/prostor/#try).
