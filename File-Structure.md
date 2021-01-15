## [Base Parameters](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Base/AVFXBase.cs)
These are global settings applied to the entire vfx. Parameters such as `Revised Scale` and `Revised Color` can be used to adjust the size and color of an entire vfx without having to manually change the values of each individual component.

Also of note are the `DrawLayer` parameter, which controls when the vfx is drawn (such as `BeforeSky` or `BeforeCloud`), and the `Clipbox` settings.

## [Scheduler](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Scheduler/AVFXSchedule.cs)
Every VFX has exactly 1 Scheduler.

Schedulers control when Timelines are started, and have 2 components: a list of items, and a list of triggers. A scheduler can have an arbitrary number of items, but must have 12 triggers. Both items and triggers follow the same [format](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Scheduler/AVFXScheduleSubItem.cs):
```
bool Enabled
int StartTime
int TimelineIndex
```
What the triggers represent is not understood, but they are probably each for a specific type of action, such as sheathing a weapon, getting hit, etc. Unused triggers have `TimelineIndex = -1`.

Items function like triggers, but will start automatically without any additional input. If you are having trouble viewing a vfx, such as one which was originally used for a cutscene, it can often be useful to disable all the triggers, and instead exclusively use items to start timelines.

## [Timeline](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Timeline/AVFXTimeline.cs)
A timeline consists of a list of items, and a list of clips. Items represent the creation of an emitter, while clips represent other actions, such as deleting particles. Although clips are not well understood, the are probably used for things such as hiding a vfx when a weapon is sheathed.

Clips must be triggered from items using the `ClipNumber` parameter. Usually, items which trigger clips will have `EmitterIndex = -1`. Items are also where emitters are attached to binders and effectors using `BinderIndex`, `EmitterIndex`, and `EffectorIndex`. Items which were originally used for a cutscene or background will usually have `BinderIndex = -1`, which will cause them to not be rendered on player characters, so creating a binder and setting `BinderIndex = 0` can fix this.

## [Emitter](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Emitter/AVFXEmitter.cs)
Emitters, as their name suggests, emit objects (either other emitters, or particles). They are triggered through timeline items, and can be moved in 3D space just like any other object. Unlike particles, emitters themselves are not visible. Emitters can also trigger a sound to play.

When an emitter creates another object, it can influence the properties of its child (such as color, scale, or position). Whether or not an emitter will influence its children is determined by parameters such as `InfluenceCoordScale`.

There are several types of emitters:
* Point
* Cone
* Cone Model (like a cone, but is subdivided across its axes)
* Sphere
* Sphere Model
* Model (any model, where objects can be emitted on its vertices)

### The "Life" Attribute
`Life` controls how long a particle lives, and can be somewhat counter-intuitive. `Life = -1` means that the emitter lives forever, so it's animations will only trigger once. If you want an emitter to continuously loop (that is, die and get re-created), set it a value greater than `-1`.

## [Particle](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Particle/AVFXParticle.cs)
Particles are the visible component of a VFX, and are created exclusively by emitters. They are similar to emitters in that they can be positioned in 3D space.

There are several types of particles:
* Decal
* Decal Ring
* Disc
* Laser
* Light Model
* Line
* Model
* Parameter
* Polygon
* Polyline (line made of [triangles](https://www.codeproject.com/Articles/226569/Drawing-polylines-by-tessellation))
* Powder (used for small particles, such as the dust which some weapons create)
* Windmill
* Quad (a 1x1 square)

Particles can have textures mapped onto them using several different types of nodes (covered later). 

### [Simple Animations](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Particle/AVFXParticleSimple.cs)
Sometimes, a particle does not require complex animations, and can use the `SimpleAnimations` node instead (in order for it to work, the `SimpleAnimationsEnabled`([here](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Particle/AVFXParticle.cs#L47]) attribute must be set to `True`. This is often used for `Powder` particles, which often have very basic animations due to their size and number.

### Particle Textures
There are several types of texture nodes which can be applied to a particle. Most texture nodes will have a `TextureIndex`. This determines which texture will be used as a color, normal map, etc. `TextureColor1` is especially important as it has `MaskTextureIndex`, which determines which parts of the particle will be transparent.

Most texture nodes will also have a `UVSetIndex` (UVSets are discussed later). For more information on how textures works, see [this page](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Textures-and-Colors)

### [UV Sets](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Particle/AVFXParticleUVSet.cs)
UV Sets are contained within particles, and is used to manipulate textures. This primarily involves scaling, rotating, and offsetting a texture. For example, most aura or fire vfxs will use a UV Set to animate a texture so that it "scrolls" across the particle, creating the illusion of a moving flame or energy aura.

## [Effector](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Effector/AVFXEffector.cs)
Effectors apply miscellaneous effects to emitters, particles, or the camera.

There are several types of effectors:
* Point light
* Directional light
* Radial Blur
* Black hole
* Camera quake (if you've ever been annoyed by the screen shake from Holy, this is why)

## [Binder](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Binder/AVFXBinder.cs)
Binders determine where a vfx should be created, and its tracking behavior (should it follow a moving character).

There are several types of binders:
* Point (the most common, attach to a character, for example)
* Camera
* Spline
* Linear

Binders can be attached to caster or target, and have several "property" fields. Properties have the attribute `BinderPointId`, which allows a vfx to be bound to a specific point on a model (such as at the hilt of a sword).

## [Texture](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Texture/AVFXTexture.cs)
Textures are simple paths to `.atex` files within the game, and are used in the texture nodes of particles.

## [Model](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Model/AVFXModel.cs)
Models are relatively straightforward, and contain vertices and index lists just like any other model within the game (more information [here](https://github.com/0ceal0t/Dalamud-VFXEditor/wiki/Models)).

However, some models also have emitter vertices. These are used by `Model` emitters to determine where to emit from and in which order. An example is an emitter which emits particles from each corner of a cube.