# Requirement Traceability Matrix (RTM)

Adventure Game — COMP2400 Project 01 capstone. Each row traces a GDD requirement to the code that implements it and the tests or manual scenarios that check it.

## How to finish this matrix

Every status below starts as **IMPLEMENTED—UNVERIFIED** because it records what the code is expected to do. Before submitting:

1. Run `dotnet build`, `dotnet test`, and `dotnet run --project src/AdventureGame`.
2. Perform the manual scenarios listed in the table (the baseline route in `README.MD` covers most of them).
3. For each requirement whose checks passed, change **Status** to `VERIFIED` and write what you observed in **Observed evidence** (for example, the date, the test class result, or the console output you saw).
4. Leave anything that failed or that you did not check as `IMPLEMENTED—UNVERIFIED` or `PARTIAL`, with a note.

## Matrix

| Requirement | Required behavior | Implementation / artifacts | Verification (automated; manual) | Status | Observed evidence |
| --- | --- | --- | --- | --- | --- |
| AGB-FR-001 | The dungeon contains multiple interconnected rooms. | `Room`, reciprocal `Room.Connect`, world graph built in `Program.Main` | `RoomTests`, `RoomConnectionTests`; manual `GO` through all rooms | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-002 | Describe a visible room and its relevant contents. | `Program.ShowRoom(Player)` (exits, items, doors, interactables, goblins, chest) | `DoorTests`, `LeverTests`, `GoblinTests`, `TreasureChestTests` (captured display); manual `LOOK` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-003 | Move through an available exit with `GO <direction>`. | `Player.TryMove`, `GoCommand` | `PlayerTests`, `DoorTests`, `GoblinTests`; manual movement | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-004 | Reject unavailable movement and keep the current room. | `Player.TryMove` (missing exit, invalid direction, closed door, Goblin guard) | `PlayerTests`, `RoomConnectionTests`, `DoorTests`, `GoblinTests`; manual `GO UP`, `GO NORTH` from Entrance | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-005 | Conceal a dark room's description and contents without active light. | `Room.IsLit`, `Program.HasLight`, `Program.ShowRoom(Player)` | `DarknessStateTests`, `LampTests`; manual entry to the Archive with and without the Lamp | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-006 | The Grue interrupts well-formed unsafe commands in darkness; retreat and Lamp reactivation are safe. | Grue block in `Program.Main`, `Player.ReturnDirection`, `ICommand.DescribeInterruptedAttempt` | `GrueCommandTests`; manual unsafe `GO`/`TAKE` in the Archive, `GO SOUTH` retreat | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-007 | A carried Lamp toggles with `USE LAMP`; an active Lamp lights its room, carried or dropped. | `Lamp`, `Lamp.Toggle`, `Program.HasLight` | `LampTests`, `ItemUseTests`; manual Archive scenarios | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-008 | A room may contain zero or more collectible items. | `Room.Items`, `PlaceItem`, `RemoveItem`, `FindItem`, `Item` | `ItemTests`, `TakeTests`; manual `LOOK` in Gallery | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-009 | The player can take an item from the current room. | `Player.TryTake`, `TakeCommand` | `TakeTests`, `CommandDispatchTests`; manual `TAKE` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-010 | The player can carry multiple items and view inventory. | `Player.Inventory`, `InventoryCommand`, `Program.ShowInventory` | `TakeTests`; manual `INVENTORY` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-011 | The player can drop a carried item into the current room. | `Player.TryDrop`, `DropCommand` | `TakeTests`, `LampTests`; manual `DROP` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-012 | The player can use carried items that support `USE`. | `UseCommand`, `Item.TryUse` | `ItemUseTests`, `LampTests`; manual `USE` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-013 | Item use differs by type: Lamp toggles, Potion heals when Wounded, Weapon defeats a local Goblin. | `Lamp`, `Potion`, `Weapon` overriding `Item.TryUse` | `ItemUseTests`, `GoblinTests`; manual `USE POTION`, `USE WEAPON ON GOBLIN` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-014 | Locked doors require a compatible key; closed doors block passage. | `Door`, `Room.AttachDoor`, `Player.TryMove` | `DoorTests`; manual `GO EAST` from Gallery before and after unlocking | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-015 | `OPEN <object>` checks carried items; the matching key unlocks without being consumed. | `OpenCommand`, `IOpenable`, `Door.TryOpen`, `TreasureChest.TryOpen` | `DoorTests`, `TreasureChestTests`; manual `OPEN IRON DOOR` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-016 | Opening an unlocked object works; opening an open object changes nothing. | `Door.TryOpen`, `TreasureChest.TryOpen` | `DoorTests`, `TreasureChestTests`; manual repeated `OPEN` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-017 | `INTERACT` activates supported objects; the Lever opens a passage once. | `Lever`, `IInteractable`, `InteractCommand` | `LeverTests`, `InteractableTests`; manual `INTERACT LEVER` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-018 | Rooms can contain zero or more creatures. | `Goblin`, `Room.Goblins`, `Room.PlaceGoblin` | `GoblinTests`; manual `LOOK` in Workshop | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-019 | The Goblin guards one exit until defeated. | `Goblin.TryBlockPassage`, `Player.TryMove` | `GoblinTests`; manual `GO EAST` in Workshop | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-020 | A defeated Goblin no longer guards or harms the player. | `Weapon.TryUse`, `Room.RemoveGoblin` | `ItemUseTests`, `GoblinTests`; manual `USE WEAPON ON GOBLIN` then `GO EAST` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-021 | A locked Treasure Chest initially contains the Treasure. | `TreasureChest` | `TreasureChestTests`; manual `LOOK` in Inner Hall | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-022 | Treasure cannot be taken until the chest is unlocked and opened. | `TreasureChest.TryOpen`, `Room.PlaceItem` | `TreasureChestTests`, `GrueCommandTests`; manual early `TAKE TREASURE` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-023 | Obtaining the Treasure wins the game. | Victory check in `Program.Main` | `GrueCommandTests` (victory scenario); manual full route | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-024 | Death by Goblin or Grue ends play in defeat. | `Player.Defeat`, `Player.IsDefeated`, Grue block in `Program.Main` | `GrueCommandTests`, `GoblinTests`; manual unsafe command in the dark, second Goblin strike | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-FR-025 | `QUIT` ends play voluntarily. | QUIT branch in `Program.Main` | `GrueCommandTests`, `InputTests`; manual `QUIT` and end of input | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-NFR-001 | The game uses a text interface. | Console loop in `Program.Main` | Manual run | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-NFR-002 | Commands give clear feedback. | Messages from `Player`, `Door`, `Lever`, `TreasureChest`, `Goblin` and commands | Message assertions across the test classes; manual run | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-NFR-003 | Input handling is robust (case, blanks, malformed commands, end of input). | `Program.NormalizeInput`, `ICommand.HasValidArguments` | `InputTests`, `CommandDispatchTests`, `GrueCommandTests`; manual malformed input | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-NFR-004 | Demonstrations are repeatable. | Deterministic world; each run builds a fresh dungeon | `GrueCommandTests` (scripted `Play` runs); manual re-runs | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-NFR-005 | The application builds and is suitable for verification. | `AdventureGame.slnx`, two projects, `README.MD` | `dotnet restore`, `dotnet build`, `dotnet test` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-NFR-006 | Grue narration is context-sensitive. | `ICommand.DescribeInterruptedAttempt` per command | `GrueCommandTests`; manual unsafe commands in the dark | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-RULE-001 | Every physical item occupies a valid location. | `Room` and `Player` collections, `PlaceItem`/`RemoveItem` | `TakeTests`, `ItemTests` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-RULE-002 | TAKE and DROP move the original item reference. | `Player.TryTake`, `Player.TryDrop` | `TakeTests`, `LampTests` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-RULE-003 | State changes persist until another action changes them. | Persistent room graph, collections, door, lever, chest and goblin state | `DoorTests`, `LeverTests`, `TreasureChestTests`, `GoblinTests` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-RULE-004 | Unsupported actions fail with normal feedback. | `Item.TryUse` default behavior, command target checks | `ItemUseTests`, `GrueCommandTests` | IMPLEMENTED—UNVERIFIED | _record result here_ |
| AGB-RULE-005 | Capabilities differ among objects. | `Item` subclasses, `IOpenable`, `IInteractable` | `ItemUseTests`, `InteractableTests`, `TreasureChestTests` | IMPLEMENTED—UNVERIFIED | _record result here_ |

## Bonus (not implemented)

| Item | Status | Notes |
| --- | --- | --- |
| Dungeon Map Feature: `MAP` command | NOT IMPLEMENTED | Optional bonus in the capstone rubric; the lessons do not include it. |
