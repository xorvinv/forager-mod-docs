# Event List
## OnArrowHit(arrow, inst)
- Called when an arrow hits / touches a instance (Entity).
### Examples
---
## OnDig(x, y)
- Called when the player uses the shovel and digs at a given position / cordinates.
### Example:
```gml
#define OnDig(x, y)
DropItem(x, y, Item.IronOre, 1)
// when the player digs, DropItem() drop 1 IronOre in (x, y).
```

