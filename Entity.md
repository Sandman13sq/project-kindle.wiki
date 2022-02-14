# Variables
## Entity Variables

Internal:
- `entityindex` - Represents the position of entity when instanced.  
- `entitytype` - Number that marks class of entity. Value in `EntityType` enum.  
- `entitykind` - Denotes category of entity (enemy, player, etc.). Value in `EntityKind` enum.   
- `entityflag` - Bit field that represents options for entity. See `FL_Entity` enum.  

Update: 
- `state` - Current state of entity. Used in Update().
    - 0 is unused. Positive values note a running state. Negative values note a state that has just been set.
    - When a state is negative, its sign is flipped at the end of the Update() call.
- `xspeed` - Horizontal speed of entity.
- `yspeed` - Vertical speed of entity.

Stats:
- `hitpointsmax` - Number of hits an entity can take.
- `hitpoints` - Remaining hit points.
- `attack` - Amount of damage to deal on contact.
- `energy` - Amount of energy to drop on `Defeat()`
- `radius` - Size of collision.
- `radiusmode` - Type of collision (0 = Circle, 1 = Square).

## Entity Functions
> ### EntitySetTag(tag)
- Registers tag for entity.
