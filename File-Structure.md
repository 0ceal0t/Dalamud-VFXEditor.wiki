## [Base Parameters](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Base/AVFXBase.cs)
These are global settings applied to the entire vfx. Parameters such as `Revised Scale` and `Revised Color` can be used to adjust the size and color of an entire vfx without having to manually change the values of each individual component.

Also of note are the `DrawLayer` parameter, which controls when the vfx is drawn (such as `BeforeSky` or `BeforeCloud`), and the `Clipbox` settings.

## [Scheduler](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Scheduler/AVFXSchedule.cs)
Schedulers control when Timelines are started, and have 2 components: a list of items, and a list of triggers. A scheduler can have an arbitrary number of items, but must have 12 triggers. Both items and triggers follow the same [format](https://github.com/0ceal0t/Dalamud-VFXEditor/blob/main/AVFXLib/Models/Scheduler/AVFXScheduleSubItem.cs):
```
bool Enabled
int StartTime
int TimelineIndex
```
What the triggers represent is not understood, but they are probably each for a specific type of action, such as sheathing a weapon, getting hit, etc. Unused triggers have `TimelineIndex = -1`. Items function like triggers, but will start automatically without any additional input.

## Timeline

## Emitter

## Particle

## Effector

## Binder

## Texture

## Model