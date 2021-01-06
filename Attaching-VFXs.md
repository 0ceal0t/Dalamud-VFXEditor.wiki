## Status
Each status has a row in the `Status` sheet, which also contains the VFX data (if any) associated with that status. The path for all status VFXs is `vfx/common/eff/`, so `dk05ht_roc0t` would resolve to `vfx/common/eff/dk05ht_roc0t.avfx`.

A `Status` row can have a `StatusHitEffect` entry and a `StatusLoopVfx` entry. These correspond to the effect when the status is initially applied, and the looping effect, respectively. A `StatusLoopVfx` can have up to 3 VFXs associated with it.

```
[Status Sheet]
|
+-- HitEffect -> [StatusHitEffect Sheet] -> VFX
|
+-- LoopEffect -> [StatusLoopVFX Sheet] -> VFX1, VFX2, VFX3
```

## Weapon
Each weapon located in the `Items` sheet has a `ModelMain` and `ModelSub`. These are Quads which represent the model ids and variant for that weapon (and, if `ModelSub` is not `0`, the sub-item such as astrologian's card holder).
```
Gear (non-weapon):
    Main [Id, Variant, -, -] / Sub [-,-,-,-]
Weapon:
    Main [Id, Variant, Secondary Id, -] / Sub [Id, Variant, Secondary Id, -]
```
Whether a weapon has a VFX is determined by an `.imc` file, the path of which is:
```
"chara/weapon/w{Id}/obj/body/b{Variant}/b{Id}.imc";
```

## Action