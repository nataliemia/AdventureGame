[README.MD](https://github.com/user-attachments/files/36237767/README.MD)
# Adventure Game

A text-based dungeon adventure written in C# and built incrementally over ten lessons (COMP2400 — Project 01, Adventure Game Capstone). The player explores connected rooms, deals with darkness and a Grue, collects and uses items, unlocks a door, pulls a lever, defeats a Goblin, and wins by recovering the Treasure.

## Requirements

- [.NET SDK 10](https://dotnet.microsoft.com/download) (the solution uses the `.slnx` format and targets `net10.0`)
- [Git](https://git-scm.com/downloads)

Check your setup:

```cmd
dotnet --version
git --version
```

## Clone, restore, build, test, run

```cmd
git clone "https://github.com/<your-username>/AdventureGame.git"
cd AdventureGame
dotnet restore
dotnet build
dotnet test
dotnet run --project src/AdventureGame
```

## How to play

The game reads one command per line (case-insensitive) and prints feedback.

| Command | Example | Effect |
| --- | --- | --- |
| `GO <direction>` | `GO EAST` | Move through an exit (`NORTH`, `SOUTH`, `EAST`, `WEST`). |
| `LOOK` | `LOOK` | Describe the current room, its exits, items, doors, levers, creatures and chest. |
| `TAKE <item>` | `TAKE LAMP` | Move an item from the room into your inventory. |
| `DROP <item>` | `DROP OLD COIN` | Move a carried item into the current room. |
| `INVENTORY` | `INVENTORY` | List what you carry. |
| `USE <item> [ON <target>]` | `USE LAMP`, `USE WEAPON ON GOBLIN` | Use a carried item (Lamp, Potion, Weapon). |
| `OPEN <object>` | `OPEN IRON DOOR` | Open a door or chest; locked objects need the matching key. |
| `INTERACT <object>` | `INTERACT LEVER` | Operate a world object such as the Lever. |
| `QUIT` | `QUIT` | End the game. |

Rules worth knowing:

- Unlit rooms (the Archive) hide their contents. Any well-formed command started in darkness wakes the **Grue** and ends the game, except retreating the way you came or switching a carried Lamp back on.
- The **Goblin** guards one exit of the Workshop until you defeat it with the Weapon.
- You win by taking the **Treasure** from the Treasure Chest. The game ends in defeat if the Grue or the Goblin kills you.

## Baseline demonstration route

```text
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
TAKE WEAPON
INTERACT LEVER
GO NORTH
GO EAST
TAKE POTION
USE POTION
USE WEAPON ON GOBLIN
GO EAST
OPEN TREASURE CHEST
TAKE TREASURE
```

World map (arrows show the way the exits connect):

```text
Archive (dark)
    |
 NORTH
    |
Entrance --EAST-- Gallery --EAST (Iron Door)-- Storage
                                                  |
                                             NORTH (after INTERACT LEVER)
                                                  |
                                              Workshop --EAST (Goblin guards)-- Inner Hall
```

## Project structure

```text
AdventureGame/
├── src/AdventureGame/            Game source code
│   ├── Program.cs                Console loop, world setup, Grue and victory rules
│   ├── Room.cs, Player.cs        World graph and player state
│   ├── Item.cs, Lamp.cs, Potion.cs, Weapon.cs
│   ├── Door.cs, TreasureChest.cs, Lever.cs, Goblin.cs
│   ├── ICommand.cs + *Command.cs One class per command (Go, Look, Take, Drop, Inventory, Use, Open, Interact)
│   └── IOpenable.cs, IInteractable.cs, PlayerHealth.cs
├── tests/AdventureGame.Tests/    xUnit tests
├── AdventureGame.slnx            Solution
├── RTM.MD                        GDD requirement traceability matrix
└── README.MD
```

## Object-oriented design

- **Encapsulation:** `Room`, `Player`, `Door`, `Lever` and `TreasureChest` keep their state private and change it only through guarded methods such as `Player.TryMove`, `TryTake` and `Door.TryOpen`.
- **Inheritance:** `Lamp`, `Potion` and `Weapon` derive from `Item`.
- **Interfaces:** `ICommand` (every command), `IOpenable` (`Door`, `TreasureChest`) and `IInteractable` (`Lever`).
- **Polymorphism:** `Program.Main` calls `selected.Execute(...)` on an `ICommand` reference, and `Item.TryUse` is overridden by `Lamp`, `Potion` and `Weapon`.

## Tests

```cmd
dotnet test
```

The test project contains 91 xUnit test methods covering rooms, movement, items, darkness and the Grue, command dispatch, the Lamp, doors, levers, the Goblin, item use and the Treasure Chest. Console-based tests share the `Console I/O` collection so they do not run in parallel.

## Lesson history

Each lesson was committed on its own branch (`lesson-01` … `lesson-10`) with the message `Lesson NN: Implemented and Verified`.

## Requirement traceability

See [RTM.MD](RTM.MD).
