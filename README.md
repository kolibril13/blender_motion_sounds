# blender_enhanced_speaker

## Rigid-body motion sounds

In the Motion Sounds panel, set **Source** to **Selected Rigid Bodies** or **Rigid Body World**. Choose whether sounds trigger when an object's speed or its frame-to-frame acceleration crosses a threshold. Each object triggers once per time above the threshold and can trigger again after its motion falls below it. Thresholds use Blender units per second (velocity) or per second squared (acceleration). The estimate is based on sampled object transforms, not direct collision events.

## Compile addon:

```shell
blender --background --command extension build --source-dir . --output-dir .
```

