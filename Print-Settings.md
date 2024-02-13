Regular Voron print setting are known to work well.

General Settings
----------------

| Setting | Value | Description |
| ------------ | ----- | ----------- |
| Layer height | `0.2mm` | |
| Line width   | `0.4-0.45mm` |
| Supports     | No | No supports are needed. The flow chamber, main chamber and the lid have their own supports in the model. You should use those and disable supports in your slicer. |
| Walls | `3` | Usually sufficient for all non-moving parts. |
| Infill | `15%` | Usually sufficient for all non-moving parts. |

Lid
---

| Setting | Value | Description |
| ------- | ----- | ----------- |
| Walls   | `4-5` | The lid requires rigidity to compress the foam cord and extra walls are required here. |

Compression Latches
-------------------

Print the compression latches vertically so that the compression force is in the layer direction or they will split.

![Compression latches print direction](https://github.com/nevermore3d/StealthMax/assets/2123767/d7ac27e8-6c30-4c7d-83ca-3edf4020f5ca)


| Setting | Value | Description |
| ------- | ----- | ----------- |
| Walls   | `6-7` | Compression latches are put under a lot of stress and require extra walls. |
| Gap fill [SS]   | **OFF** | Makes them easier to break apart |
| Bridge type [SS]   | **Layer Height** | Makes them easier to break apart |


Filter Basket
-------------

When printing the filter basket be mindful of how the overhangs are planned. Check how your sliced intends to build them and check for mid-air overhangs. Double crosses over an overhang in rapid succession as shown below may heat the lower layer above its glass transition temperature and result in sag.

![Double line on overhang in the Filter Basket](https://github.com/nevermore3d/StealthMax/assets/2123767/c1d9a916-8daa-4218-bdc1-9cdab6c4d2fa)
