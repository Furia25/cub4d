# CUB4D

A software raycasting engine and game written in C. CUB4D grew out of the classic `cub3d` raycasting exercise and extends it far beyond its original scope: variable-height terrain, a physics-driven player, animated tiles, scriptable entities, in-world dialogue, and a declarative, data-driven map description language.

![Language](https://img.shields.io/badge/language-C-blue)
![Platform](https://img.shields.io/badge/platform-Linux%20(X11)-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
- [Controls](#controls)
- [Map Format](#map-format)
- [Architecture](#architecture)
  - [Entity system: object-oriented design in C](#entity-system-object-oriented-design-in-c)
  - [Data-driven parsing](#data-driven-parsing)
  - [Deferred event queue](#deferred-event-queue)
  - [Tile model and collision](#tile-model-and-collision)
  - [Rendering pipeline](#rendering-pipeline)
  - [Player physics and input](#player-physics-and-input)
  - [Error handling and resource management](#error-handling-and-resource-management)
  - [Extending the engine](#extending-the-engine)
- [Project Structure](#project-structure)
- [Bundled Libraries](#bundled-libraries)
- [Profiling](#profiling)
- [Leaderboard](#leaderboard)
- [Authors](#authors)
- [License](#license)

---

## Overview

A raycasting engine in the spirit of *Wolfenstein 3D* casts one ray per screen column through a 2D grid to draw a first-person view. **CUB4D** keeps that foundation (a DDA traversal over a tile grid, rendered through MiniLibX) and adds a third dimension to the world model: every tile carries its own floor and ceiling height. This allows cliffs, platforms, steps, pits and multi-level layouts inside a classic grid map.

On top of the renderer sits a complete game loop: a start and pause menu, a minimap and full-map view, a player with acceleration, jumping, gravity and step-climbing, scripted entities (NPCs, doors, levers, collectibles), and levels described entirely in plain-text `.cub` files.

The codebase is organised around two ideas that are described in detail in the [Architecture](#architecture) section:

- **Entities follow an object-oriented model** implemented in plain C: a common struct with lifecycle function pointers, a type-specific data payload, and a constructor table acting as a factory.
- **Parsing is data-driven**: every map directive, argument, structure and enum is described by static data tables, and a single generic, recursive interpreter validates and converts them. Adding a new directive or entity argument is a matter of declaring data, not writing a new parser.

## Features

**Rendering**
- DDA raycasting engine with textured walls (`NO`, `SO`, `WE`, `EA`) at a 1280x720 window resolution.
- Per-tile floor and ceiling heights with dedicated top and bottom textures, enabling platforming-style terrain.
- Depth-based fog and configurable sky/ambient colour, with an adjustable fog strength per map.
- Animated water tiles (20-frame texture sequence).
- Billboard sprite entities depth-tested against the wall z-buffer.
- Custom bitmap-glyph text renderer with inline per-character effects, used for dialogue and menus.

**Gameplay**
- Smooth movement with acceleration and friction, strafing, and mouse/keyboard camera control.
- Jumping, gravity, automatic step-up on small ledges, and a free-fly mode for debugging and map authoring.
- Falling out of the world triggers a respawn at the spawn point and increments a death counter.
- Interactive entities: NPCs with scripted dialogue, doors and levers that raise or lower terrain, decorative trees, and a goal object that ends the level.
- Minimap overlay and full-screen map view.
- Game states: main menu, in-game and pause.

**Engine and tooling**
- Hand-written, recursive, schema-driven map parser with a nesting-aware tokenizer and descriptive, multi-level error reports.
- Deferred event queue used to apply terrain modifications and bind assets once the base grid has been built.
- No external image library: PNG decoding is provided by the bundled `crazypng`.
- Makefile with automatic header dependency tracking, per-library builds, and verbose/GCC switches.

## Getting Started

### Requirements

- Linux with an X11 server
- `cc` or `gcc` and `make`
- X11 development headers: `libx11-dev`, `libxext-dev`
- `libbsd-dev`
- The math library (`libm`, part of the standard toolchain)

On Debian/Ubuntu:

```bash
sudo apt install build-essential libx11-dev libxext-dev libbsd-dev
```

### Build

```bash
git clone https://github.com/Furia25/cub4d.git
cd cub4d
make
```

All bundled libraries (`libft`, `maths2`, `crazypng`, `mlx`) are compiled automatically.

| Command          | Description                                     |
| ---------------- | ----------------------------------------------- |
| `make`           | Build the `cub4d` executable                    |
| `make clean`     | Remove object files                             |
| `make fclean`    | Remove object files, libraries and the binary   |
| `make re`        | Full rebuild                                    |
| `make VERBOSE=1` | Print the full compiler and library commands    |
| `make GCC=1`     | Build with `gcc -std=gnu99` instead of `cc`     |

The project is compiled with `-O3 -Wall -Wextra -Werror`.

### Run

```bash
./cub4d maps/map.cub
```

The program expects exactly one argument: a path to a `.cub` map file.

Sample maps are provided in the [`maps/`](maps) directory, including `map.cub` (a short narrative level) and `doors.cub` (a showcase of doors, levers and elevated terrain).

## Controls

| Key                  | Action                                  |
| -------------------- | --------------------------------------- |
| `W` `A` `S` `D`      | Move forward / left / backward / right  |
| Mouse                | Look around                             |
| `←` `→`              | Rotate the camera                       |
| `Space`              | Jump                                    |
| `E`                  | Interact (NPCs, levers)                 |
| `G`                  | Toggle gravity                          |
| `↑` `↓`              | Fly up / down (when gravity is off)     |
| `Tab`                | Toggle full map                         |
| `F1`                 | Pause menu                              |
| `Enter`              | Confirm menu selection                  |
| `Esc`                | Quit                                    |

## Map Format

Levels are plain-text `.cub` files made of **directives** followed by a **tile grid**. Lines starting with `#` are comments; lines starting with `##` are comments that are also printed to the console when the map is loaded (used for level titles).

### Directives

| Directive                                   | Description                                                                 |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| `NO` / `SO` / `WE` / `EA <path>`            | Wall texture for each cardinal direction                                    |
| `F r, g, b`                                 | Floor colour                                                                |
| `C r, g, b`                                 | Sky / ceiling colour                                                        |
| `A r, g, b[, strength]`                     | Ambient fog colour and optional fog strength (up to 200)                    |
| `HEIGHT x,y,w,h,ceil[,floor]`               | Set ceiling (and optionally floor) offset for a rectangular tile region     |
| `HEIGHT_PRECISE x,y,w,h,ceil[,floor]`       | Same as `HEIGHT`, with exact sub-tile values                                |
| `ENTITY <TYPE>,{x,y,z},...`                 | Place an entity in the world; trailing arguments depend on the entity type  |

### Tile grid

| Symbol          | Meaning                                         |
| --------------- | ----------------------------------------------- |
| `1`             | Wall                                            |
| `0`             | Walkable ground (grass)                         |
| `2`             | Animated water                                  |
| `N` `S` `E` `W` | Player spawn point and initial facing direction |
| ` ` (space)     | Void                                            |

Maps are validated at load time; invalid files are rejected with an explicit error message.

### Entities

```text
ENTITY NPC,{9.5,4.5,0.95},"{T3~=}Hello, traveller!"
ENTITY TREE,{1.5,7.5,2.8}
ENTITY CAKE,{10.5,22.5,0.85}
ENTITY DOOR,{15.5,16.5,1},[{15,15}],0.4,0.02,true,true,CHAIN
```

| Entity | Extra arguments | Behaviour |
| ------ | --------------- | --------- |
| `NPC`  | `text` (optional string) | Displays a dialogue box on interaction. Text supports inline `{...}` style tags handled by the glyph renderer. |
| `DOOR` | `to_open` (array of `{x,y}` tiles), `offset`, `speed`, `visible` (optional bool), `button` (optional bool), `mode` (optional enum) | Moves the floor and ceiling of the target tiles by `offset` at `speed` per tick. `visible` draws the lever sprite; `button` makes it re-usable and toggles direction on each use. |
| `TREE` | none | Static decorative sprite. |
| `CAKE` | none | Goal object: reaching it ends the level. |

Door `mode` values:

| Mode      | Behaviour                                                     |
| --------- | ------------------------------------------------------------- |
| `DEFAULT` | All target tiles move simultaneously                          |
| `CHAIN`   | Tiles move one after the other, in the order they are listed  |
| `RANDOM`  | Tiles move one after the other, in a freshly shuffled order   |

### Minimal example

```text
##Level 1 - A Short Example

NO assets/textures/tiles/wall_north.png
SO assets/textures/tiles/wall_south.png
WE assets/textures/tiles/wall_west.png
EA assets/textures/tiles/wall_east.png

F 153, 247, 98
C 135, 206, 250
A 135, 206, 250, 2

HEIGHT 3,2,2,2,0.8

1111111111
1N00000001
1000222001
1000000001
1111111111
```

See [`maps/map.cub`](maps/map.cub) and [`maps/doors.cub`](maps/doors.cub) for complete examples.

## Architecture

### Entity system: object-oriented design in C

Entities (NPCs, doors, trees, the goal object, and any future addition) are modelled with the usual building blocks of object-oriented programming, expressed idiomatically in C.

**A common "base class".** Every entity is a `t_entity`: shared state (position, hitbox, sprite sheet, transform, solidity, minimap colour) plus a set of lifecycle callbacks that act as a hand-rolled virtual table:

```c
struct s_entity
{
    t_sprite_sheet  spr;
    t_transform     transform;
    t_vec3          position;
    t_bbox          hitbox;
    uint16_t        state;
    void            (*create)(t_entity*, t_game*);
    void            (*tick)(t_entity*, t_game*);
    void            (*draw)(t_entity*, void *);
    void            (*interaction)(t_entity *, t_game*);
    void            (*destroy)(t_entity*, t_game*);
    void            (*free_data)(void *);
    void            *data;
    /* ... */
};
```

**Polymorphism through function pointers.** The entity manager never inspects an entity's type. Each frame it simply calls `tick` and `draw` on whatever is registered, and `NULL` hooks are legitimate no-ops. A tree sets no `tick`; a door sets no `draw` unless its lever is visible; an NPC overrides `interaction` to open a dialogue box. Behaviour can also change at runtime: a one-shot door clears its own `tick` pointer once its animation has finished, which removes it from the update cost entirely.

**Encapsulated, type-specific state.** Subclass data (for example `t_entity_door_data`, holding target tiles, offsets, shuffle order, animation progress) lives behind the opaque `void *data` member. Its destructor is registered per instance through `free_data`, so `entity_free` can release any entity correctly without knowing what it holds.

**Constructor table as a factory.** A static table indexed by the `t_entity_type` enum describes how to build each kind of entity:

```c
static const t_entity_ctx g_entities_datas[] = {
    [ENTITY_NPC]  = {entity_new_npc,  entity_npc_data,
                     {.name = "NPC Data",  .args = g_argument_npc}},
    [ENTITY_DOOR] = {entity_new_door, entity_door_data,
                     {.name = "DOOR Data", .args = g_argument_door}},
    [ENTITY_TREE] = {entity_new_tree, NULL, {}},
    [ENTITY_CAKE] = {entity_new_cake, NULL, {}}
};
```

Each row provides a *constructor* (allocates the entity and installs its callbacks), an optional *data constructor* (turns parsed map arguments into the entity's private state), and an *argument schema* (what the map file may supply). `entity_instantiate` is the single entry point: it constructs, registers with the manager (which fires the optional `create` hook), then feeds the parsed arguments to the data constructor.

**Managed lifecycle.** Entities are owned by a manager built on the generic `t_vector`. Registration, removal, destruction hooks and ownership transfer (the NPC data constructor takes ownership of the parsed string and nulls the source pointer to prevent a double free) are centralised, which keeps allocation paths consistent and leak-free.

**Example: the door.** A door shows how behaviour is composed from these pieces. Interacting with it marks it active and flips its sprite; its `tick` then walks through the target tiles according to its mode (`DEFAULT`, `CHAIN`, `RANDOM`), shifting each tile's floor and ceiling together by `speed` until `offset` is reached. Since doors manipulate terrain heights rather than a separate "door object", any tile of the map can become a lift, a drawbridge, or a collapsing floor.

### Data-driven parsing

The map parser follows a data-driven design: the *shape* of every input is declared as static data, and generic code interprets that data. There is no per-directive hand-written validation.

**Schemas as data.** An argument is described by a `t_argument` record: a name, a base type (`DT_INT`, `DT_UINT`, `DT_FLOAT`, `DT_STRING`, `DT_ENUM`, `DT_STRUCT`), an optional subtype, optional numeric bounds, an array length, and an `optional` flag. A property (a line-level directive such as `HEIGHT`) is simply a named list of arguments. For instance, the whole definition of the `HEIGHT` directive is:

```c
static const t_argument g_arguments_height[] = {
    {.name = "x",      .type = DT_UINT},
    {.name = "y",      .type = DT_UINT},
    {.name = "width",  .type = DT_UINT},
    {.name = "height", .type = DT_UINT},
    {.name = "ceil_offset",  .type = DT_FLOAT, .limited = true,
        .fl_min = -HEIGHT_LIMIT, .fl_max = HEIGHT_LIMIT},
    {.name = "floor_offset", .type = DT_FLOAT, .limited = true,
        .fl_min = -HEIGHT_LIMIT, .fl_max = HEIGHT_LIMIT, .optional = true},
    {}
};
```

**A generic recursive interpreter.** `parse_datatype` dispatches on the declared type to a small handler (`handle_int`, `handle_float`, `handle_string`, `handle_enum`, ...). Composite types recurse into the same machinery: `handle_struct` parses a `{...}` group against the field list of its subtype, and `handle_array` parses `[...]` by instantiating a per-element template argument and re-entering `parse_datatype`. Arbitrary nesting, such as an array of tile structs inside an entity property, therefore works with no extra code.

**Subtype registry.** Structured and enumerated types are registered in one table, `g_data_subtype_info`, whose rows carry either a list of fields (for structures such as `vec3` and `tile`) or a list of literal names (for enums such as `bool`, `entity_type` and `door_mode`). Adding a new enum is a one-line registry entry; the parser, the validation and the error messages follow automatically.

**Nesting-aware tokenizer.** Lines are split on a delimiter while respecting enclosers (`"..."`, `{...}`, `[...]`) using a small character stack, so commas inside nested structures or quoted dialogue never break tokenisation. Unbalanced or unexpected closers are diagnosed with dedicated error codes (unclosed quote, array or struct, unexpected closing bracket).

**Two-stage parsing for variable-length properties.** The `ENTITY` directive has a fixed head (entity type and position) followed by a tail whose schema depends on the entity type. The line is parsed once against the common schema; the remaining arguments are then re-interpreted against the schema selected from the constructor table (`property_get_vla`). Entity-specific arguments are thus validated by the same machinery with no special-casing in the parser.

**Declarative diagnostics.** Failures are collected in an error queue annotated with nesting depth, offending token and the argument descriptor involved, then reported together with a usage line generated from the property's own schema. Because messages are built from the same tables that drive parsing, they cannot drift out of sync with the grammar.

### Deferred event queue

Some map directives cannot be applied at the moment they are read: terrain edits need the finished tilemap, and entities need loaded textures. The engine solves this with an event queue, a `t_vector` of `{callback, pointer, ownership flag}` records. Parsing pushes events (`apply_height_postload`, `entity_door_postload`, `entity_npc_postload`, ...) and the queue is flushed once the world has been fully built, running each callback in order and releasing owned payloads. This decouples the order of lines in a map file from the order in which engine state becomes valid, and means directives can appear in any order.

### Tile model and collision

Tiles follow a prototype pattern. A static table of archetypes, `g_base_tile_info`, defines each tile kind (type, wall and top/bottom textures, solidity, visibility, default floor and ceiling offsets). Building the map copies the archetype into each live `t_tile`, which then owns mutable `floor` and `ceiling` values. Doors, levers and `HEIGHT` directives modify only those instance values, so terrain can be reshaped at runtime without touching shared data.

Solidity is a bitmask (`SOLID_CEIL`, `SOLID_FLOOR`, `SOLID_WALL`), and collision queries are axis-aligned bounding-box tests against the tilemap (`tilemap_collide_bbox`).

### Rendering pipeline

- **Frame context.** Per-frame projection constants (focal length, FOV, yaw sine and cosine, eye height, aspect ratio) are computed once in a `t_render_context` and shared by every stage, avoiding repeated trigonometry in the inner loops.
- **Column raycasting.** Each screen column runs a DDA traversal. The traversal state (`t_raycast_context`) remembers the previous tile's floor and ceiling heights so that, when a ray crosses a height step, the engine draws the exposed vertical face and the top or bottom surface of the step correctly.
- **Z-buffer.** Walls, floors and ceilings write depth into a shared buffer. Sprites are drawn afterwards and tested against it, so entities are correctly occluded by terrain.
- **Fog and sky pass.** A final post-process reads the same z-buffer: pixels with no geometry (infinite depth) receive the sky colour, and the others are blended toward the fog colour in proportion to depth and the map's fog strength.
- **Texture handling.** Textures are decoded by `crazypng` into RGBA buffers. A missing texture file does not abort the run: the engine logs a warning and substitutes a placeholder texture.

### Player physics and input

- **Movement model.** Input produces a direction vector, normalised and scaled by an acceleration value that ramps up while keys are held and decays with friction when released, so movement has momentum rather than snapping.
- **Axis-separated collision.** X and Y movement are resolved independently, which gives natural wall sliding. If a move is blocked, the engine retries with the hitbox raised by a small step threshold, which implements automatic stair and ledge climbing.
- **Vertical motion.** Gravity is applied as a per-tick velocity change with a terminal-velocity clamp. A grounded check, done with a short downward bounding-box probe, gates jumping. Falling below the world's kill height respawns the player.
- **Input buffering.** Input is stored in a key buffer indexed by an action enum and mapped to physical keys through a single table (`g_keymap`). Each entry tracks held state plus edge-triggered `pressed_once` and `released_once` flags, so one-shot actions (toggle gravity, interact) are cleanly separated from continuous ones (move).

### Error handling and resource management

- Failures propagate through a central `t_error` enumeration and a single `throw_error` path that reports the cause and performs an orderly shutdown through `exit_game`, so every fatal condition tears down windows, images, textures and entities in one place.
- Allocation failures are handled at every site, with ownership rules documented by convention (who frees what, and when a pointer is nulled after transfer).
- Fallible entity setup returns an error code from the data constructor instead of exiting inline, allowing the caller to decide how to unwind.

### Extending the engine

**Adding a new entity type**

1. Add a value to `t_entity_type` and a name to the `entity_type` enum registry.
2. Write a constructor, `entity_new_<name>`, that allocates with `entity_new`, calls `entity_init_basics`, and installs the callbacks the entity needs.
3. If the entity takes map arguments, declare a `t_argument` array and a data constructor that converts the parsed values into its `data` payload.
4. Add one row to `g_entities_datas`.

The entity is then usable from any map with `ENTITY <NAME>,{x,y,z},...`, with full validation and error reporting, without touching the parser.

**Adding a new map directive**

1. Add a `t_property_type` value and its token to `g_property_token`.
2. Declare its arguments as a `t_argument` array.
3. Write a small handler that calls `property_get_inputs` and consumes the validated values, and add it to the dispatch in `interpret.c`.

**Adding a new structured or enumerated argument type**

Add a row to `g_data_subtype_info` with either a field list or a list of literal values. Existing directives and entities can then use it immediately, including as array elements.

## Project Structure

```text
.
├── assets/        Textures: tiles, entities, water frames, GUI, glyph sheet
├── includes/      Project headers
├── libs/          Bundled libraries (libft, maths2, crazypng, mlx)
├── maps/          Sample levels (.cub)
├── src/
│   ├── constants/ Texture tables, colours, parser tokens, subtype registry, key mapping
│   ├── drawing/   Pixel primitives, sprites, glyphs and text rendering
│   ├── entities/  Entity manager, factory and per-type implementations
│   ├── gameloop/  Main loop, player physics, animation, interaction
│   ├── keys/      Key buffer and input handling
│   ├── minimap/   Minimap and full-map rendering
│   ├── parsing/   Tokenizer, schema-driven argument parser, directives, map validation
│   ├── rendering/ Raycasting (DDA), fog, textures, menus, entity rendering
│   ├── tilemaps/  Tile archetypes and tilemap management
│   └── utils/     Vectors, time, files, arrays and misc helpers
├── debug_profilage.bash   Callgrind profiling helper
└── Makefile
```

## Bundled Libraries

| Library     | Purpose                                              |
| ----------- | ---------------------------------------------------- |
| `libft`     | Custom C standard-library replacements and utilities |
| `maths2`    | Vector maths and easing functions                    |
| [`crazypng`](https://github.com/Furia25/crazypng) | Dependency-free PNG decoder providing RGBA pixels |
| `mlx`       | MiniLibX for X11: window, events and image buffers   |

## Profiling

A helper script runs the game under Valgrind's Callgrind and opens the result in KCachegrind when available:

```bash
./debug_profilage.bash
```

The textual report is written to `debug_profilage.txt`. Adjust `EXEC_NAME` at the top of the script to profile a different map.

## Leaderboard

Completion records on the sample map (`maps/map.cub`):

| Player  | Time       | Deaths |
| ------- | ---------- | ------ |
| halnuma | 16:58:626  | 73     |

## Authors

- **Valentin Durand** ([@Furia25](https://github.com/Furia25))
- **Hyacine Alnuma** ([@HyacineAlnuma](https://github.com/HyacineAlnuma))

## License

This project is released under the MIT License. See [`LICENSE`](LICENSE) for details. Bundled third-party code (MiniLibX) remains under its own license.
