The [Game Hypervisor](https://github.com/Pheonix-org/SplashX6/blob/master/master/core/src/com/shinkson47/SplashX6/game/GameHypervisor.kt) is one of the fastest growing and most commonly mutated places in the project.

It's the control centre for API calls to interact with the games systems, acting as a wrapper for common functions, and an overall game manager. It's also one of the few places that should interact with the GameData directly.

Some of the things it's in charge of include : 
 - Creating, saving and loading a game
 - Preparing the gaming environment (Screen, audio, etc)
 - Unloading and disposing of the game and environment.
 - Selecting and interacting with units
 - Executing turns
 - Hooking events on turns
 - Sending instructions to the camera
 - Misc game utilities.


## Hypervisor API Reference

### Unit API

These controls allow you to manipulate the player's in-game units.

#### Select a unit

Selecting a unit makes it the context for all other unit calls. This means that this must be called before other `unit_` calls to specify which unit they will operate on.

```Kotlin
unit_select(index : Int)
unit_select(unit : Unit)
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |

| Parameter    | Description                |
| :--------    | :------------------------- |
| `index`      | The index of a unit in `GameData#units`. |
| `unit`       | A unit that exists in `GameData#units`.  |


#### Get the selected unit.

Returns the selected unit, or null.

```Kotlin
unit_selected()
```

#### Set a unit's destination

Selects an isometric map co-ordinate that the unit would like to travel to.

Sets the selected units destination to the Control Mode's cursor.

```Kotlin
unit_setDestination()
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |
| `REQ_UNIT_SELECTED` |

| Side effect  | Description                |
| :--------    | :------------------------- |
| Recalculate path | The modified unit will automatically recalculate its pathfinding nodes to the new destination. |
| Select 'travel' action | Automatically selects the travel to destination unit action. |


#### View a unit

Moves the perspective or control mode camera to focus on the selected unit using `camera_moveToTile()`.

```Kotlin
unit_view()
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |
| `REQ_UNIT_SELECTED` |


#### View a units destination

Moves the perspective or control mode camera to focus on the selected unit's destination, using `camera_moveToTile()`.

```Kotlin
unit_viewDestination()
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |
| `REQ_UNIT_SELECTED` |

#### Select a unit's action

Change the action that a unit performs at the end of the player's turn.

```Kotlin
unit_selectAction()
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |
| `REQ_UNIT_SELECTED` |

#### Disband unit.

Removes the unit from `GameData#units`.

```Kotlin
unit_disband()
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |
| `REQ_UNIT_SELECTED` |

#### Test if unit can enter a tile

Checks if the selected unit can enter the tile at `x, y`, based on the unit's travel abilities, and what at that co-ordinate in the world.

```Kotlin
unit_canEnter(x : Int, y : Int) : Boolean
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |
| `REQ_UNIT_SELECTED` |

| Parameter    | Description                |
| :--------    | :------------------------- |
| `x`      | X position of the tile to check |
| `y`      | Y position of the tile to check |
| return | True if the selected unit can enter that tile, else false. |


#### Update the in-game unit window.

A meta call which will update the 'unit' utility window to show any changes to units.

```Kotlin
unit_updateUnitWindow()
```

| API Condition       |
| :--------           |
| `REQ_IN_GAME`       |
| `REQ_UNIT_SELECTED` |

| Parameter    | Description                |
| :--------    | :------------------------- |
| `x`      | X position of the tile to check |
| `y`      | Y position of the tile to check |
| return | True if the selected unit can enter that tile, else false. |

TODO
API validation,
naming convention