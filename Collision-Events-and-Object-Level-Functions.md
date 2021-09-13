If you're not already familiar with the [Interface system](https://github.com/Lojemiru/Loj-Hadron-Collider/wiki/Interfaces), I highly recommend you read its page first as Interfaces are necessary to use collision events.

---
# lhc_activate

Activates the Loj Hadron Collider system for the calling instance. Should be used in a Create event.

**Syntax:**
```gml
lhc_activate();
```
**Returns:** N/A

---
# lhc_cleanup

Cleans up memory reserved by the Loj Hadron Collider for the calling instance. Should be used in the Cleanup event; failing to do so **will** result in memory leaks.

**Syntax:**
```gml
lhc_cleanup();
```
Returns: N/A

---
# lhc_move

Performs pixel-perfect movement and Interface-based collision for the calling instance. Should generally be used at the end of a Step event or in an End Step event.

**Syntax:**
```gml
lhc_move(xVel, yVel, [line = false], [precise = false]);
```
**Returns:** N/A

| Argument | Type | Description |
| :--- | :---| :--- |
| xVel | Real | The x-axis velocity, in pixels, to move this step. |
| yVel | Real | The y-axis velocity, in pixels, to move this step. |
| [line] | Bool | Optional. Whether or not to use a single-pixel raycast for the initial collision check. |
| [precise] | Bool | Optional. Whether or not to use precise hitboxes for the initial collision check. |