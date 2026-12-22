# Event List
## OnArrowHit(arrow, inst)
- Called when an arrow hits / touches a instance (entity).
## OnDig(x, y)
- Called when the player uses the shovel and digs at a given position / coordinates.
### Example:
```gml
#define OnDig(x, y)
DropItem(x, y, Item.IronOre, 1)
// drops 1 IronOre in the coordinates / position (x, y) when the player digs
```

