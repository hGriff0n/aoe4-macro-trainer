
Implement rallypoint steps as we've validated that these are detectable in the game

### Rally points

A rally point set on a building is a `GE_EntityCommandIssued` with `command` `CMD_RallyPoint` (`EntityCommandType(12)`), the building as `entity`, and a `target` that is a position `{x, y, z}`, a resource node `{entity, bp}` or a squad such as a sheep `{squad, bp}`. A group order gives one event per building. In `game_0029`, the 89 rally events were 51 positions, 20 nodes and 18 squads. A script sets one with `LocalCommand_EntityPos(player, egroup, CMD_RallyPoint, pos)` or `EGroup_SetRallyPoint(egroup, pos)` (a wrapper that takes a position only); `LocalCommand_EntityEntity(player, egroup, CMD_RallyPoint, target_egroup)` may set an entity target, which is untested. `Entity_GetRallyPointPositions(entity)` reads a building's rally points back as positions (`position1`, `position2`, ...). The recorder doesn't read it yet.
