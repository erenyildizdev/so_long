*This project has been created as part of the 42 curriculum by eryildiz.*

# so_long

`so_long` is a 42 School Common Core project that implements a top-down, tile-based game in C with MiniLibX. The player guides Yoda through a maze, collects every star, and reaches the exit.

## Description

A `.ber` text map defines the board. The program loads and validates the map, checks reachability on a separate grid, and uses the original grid as mutable game state. Movement is driven by keyboard events. Each accepted move updates the grid and redraws the board.

## Features

- Four-direction movement with wall collision checks.
- Collectibles that disappear when the player enters their tiles.
- An exit that ends the game after the last collectible has been picked up.
- Recursive reachability checking from the starting position.
- XPM tile rendering and a movement counter in the terminal.

## Gameplay and Controls

Collect all the stars and move onto the exit. The exit is traversable before the stars are collected. Stepping onto it early keeps the game running, and the exit tile reappears when the player leaves it.

| Control | Action | macOS keycodes |
| --- | --- | --- |
| W or Up Arrow | Move up | `13`, `126` |
| A or Left Arrow | Move left | `0`, `123` |
| S or Down Arrow | Move down | `1`, `125` |
| D or Right Arrow | Move right | `2`, `124` |
| Escape | Close the game | `53` |
| Window close button | Close the game | Window event `17` |

Each directional input prints `step: N` before collision is checked, so bumping a wall increments the counter without changing the player position. Finishing the game prints `YODA` and closes the window. [Movement](so_long/move.c) · [Input and counter](so_long/game_controller.c) · [Win check](so_long/exit.c)

## Technical Architecture

`main` allocates and initializes a `t_game`, then loads and validates the map before initializing graphics. `t_game` holds the live and validation grids, dimensions, player and exit coordinates, the step counter, and the MiniLibX handles. Grid coordinates use `map[y][x]`, with `x` as the column and `y` as the row. [Entry point](so_long/main.c) · [Game state](so_long/so_long.h)

```mermaid
flowchart TD
    A["Check arguments and initialize state"] --> B["Open map, read text, and close file"]
    B --> C["Check tile counts and line separators"]
    C --> D["Split two grids and locate player and exit"]
    D --> E["Check walls, row widths, and reachability"]
    E --> F["Check map size limit"]
    F --> G["Open MiniLibX window, load images, and draw board"]
    G --> H["Register key and close callbacks, then enter the event loop"]
    H --> I["Handle movement and redraw after a legal move"]
    I -->|"Keep playing"| H
    I -->|"Victory"| K["Destroy window, free game state, and exit"]
    H -->|"Escape or window close"| K
```

## Map Format and Validation

Use a rectangular `.ber` text map with LF separators, no empty rows, and no newline after the final row. Input paths starting with `.` are rejected by the entry point. The project checks for one player, one exit, and at least one collectible. [Argument and file handling](so_long/main.c) · [Newline checks](so_long/checker.c)

| Tile | Meaning | Loaded XPM |
| --- | --- | --- |
| `0` | Walkable floor | [br.xpm](so_long/xpm/br.xpm) |
| `1` | Wall | [wall.xpm](so_long/xpm/wall.xpm) |
| `C` | Collectible star | [star.xpm](so_long/xpm/star.xpm) |
| `E` | Exit | [exit.xpm](so_long/xpm/exit.xpm) |
| `P` | Player starting position | [yoda.xpm](so_long/xpm/yoda.xpm) |

`create_map` opens the file, calls `ft_read` to accumulate text in 50-byte chunks, and closes the descriptor. It checks allowed characters and counts, validates newlines, and splits the text into two null-terminated arrays of rows. It derives the width from the last row and then checks the outer walls, row widths, and reachability in that order. `main` applies the limit of 40 columns and 21 rows after validation. Detected map errors report a reason and exit with status 1. [Map validation](so_long/map_check.c) · [Reading and argument checks](so_long/utils.c) · [Coordinates](so_long/coordinat.c)

The following layout illustrates the rules. The player can reach the collectible and the exit through orthogonally adjacent walkable tiles.

```text
11111
1PC01
101E1
10001
11111
```

## Reachability

`ft_flood_fill` starts at the player on the validation copy. It stops at the bounds, walls, and already marked cells. It marks each visited tile as `F`, then recursively explores up, down, left, and right. After the fill, `move_check` rejects a map if the copy still contains a `P`, `C`, or `E`. The live grid keeps its original tiles for rendering and movement.

The fill traverses exit tiles because the game allows early entry and uses the remaining collectibles to decide when to end. This is a reachability check. Route length is a gameplay concern. [Flood fill and validation](so_long/checker.c)

## Graphics and Rendering

`game_init` opens the bundled macOS MiniLibX backend and creates a window sized `width × 64` by `height × 64`. `put_image` loads five 64 × 64 XPM files. A tile at column `x` and row `y` is drawn at pixel coordinates `(x * 64, y * 64)`.

`put_pixel` draws the floor across the whole board and then draws the image for each live tile. It runs once during initialization and after each successful move. Gameplay registers event callbacks through MiniLibX and uses no continuous redraw hook. [Graphics initialization](so_long/game_controller.c) · [Tile rendering](so_long/map.c)

## Game State and Event Handling

The bundled `mlx_key_hook` dispatches on key release. `key_control` sends a directional input through `player_move`, which selects a movement helper by keycode. For a legal target, the helper clears the old `P` tile or restores `E` if the player was standing on the exit. It then updates the position and places `P` on the destination, replacing any `C` there. After the redraw, `coin_check` scans the grid for remaining collectibles and checks whether the player is at the saved exit coordinate.

Escape, window close, and victory call `end_game`. That path destroys the window and frees both grids and the game structure before exiting. The error path frees the game grids and structure. [MiniLibX events](so_long/mlx/mlx_new_window.m) · [Movement](so_long/move.c) · [Completion](so_long/exit.c) · [Teardown](so_long/main.c)

## Implementation Highlights

- **Validation and rendering cost.** For `N = width × height` tiles, a flood fill and its follow-up scan take O(N) time. The worst-case recursion depth is O(N). A successful move also takes O(N) tile work because it redraws the board and rescans for collectibles and player coordinates. The live and validation grids each occupy O(N) memory. [Validation](so_long/checker.c) · [Rendering](so_long/map.c) · [Win check](so_long/exit.c)
- **Input assembly cost.** For `M` input bytes and `H` rows, repeated concatenation in fixed-size reads can take O(M²) time. Splitting the rows can take O(M × H) time because the helper recounts rows and measures the input while copying each row. These bounds describe the source algorithms. [Chunked reads](so_long/utils.c) · [String splitting](so_long/str_utils.c)

## Function Reference

| Function | Responsibility |
| --- | --- |
| `int main(int ac, char **av)` | Allocates state, checks arguments and dimensions, and starts the game. [main.c](so_long/main.c) |
| `void game_start(t_game *so_long)` | Initializes pointers, entity counts, and movement state. [game_controller.c](so_long/game_controller.c) |
| `void arg_check(char *str, t_game *so_long)` | Attempts to check the `.ber` extension. [utils.c](so_long/utils.c) |
| `char *ft_read(int fd)` | Attempts to assemble map text from 50-byte reads. [utils.c](so_long/utils.c) |
| `void create_map(char *s, t_game *so_long)` | Reads the file, builds the two grids, and runs validation. [map_check.c](so_long/map_check.c) |
| `int map_checker(char *map, t_game *so_long)` | Checks the character set and counts players, exits, and collectibles. [map_check.c](so_long/map_check.c) |
| `void line_check(char *str, t_game *so_long)` | Rejects leading, consecutive, or trailing newlines. [checker.c](so_long/checker.c) |
| `void map_loc(t_game *so_long)` | Records dimensions and locates the player and exit. [coordinat.c](so_long/coordinat.c) |
| `void wall_ch(t_game *so_long)` | Checks top, bottom, and side walls. [map_check.c](so_long/map_check.c) |
| `void wall_checker(t_game *so_long)` | Checks row widths and invokes the reachability check. [checker.c](so_long/checker.c) |
| `static void ft_flood_fill(int x, int y, t_game *so_long)` | Marks connected non-wall tiles on the validation copy. [checker.c](so_long/checker.c) |
| `int move_check(char **str)` | Detects unvisited player, collectible, or exit tiles after the fill. [checker.c](so_long/checker.c) |
| `void game_init(t_game *so_long)` | Opens the window, draws the initial board, and starts the event loop. [game_controller.c](so_long/game_controller.c) |
| `void put_image(t_game *so_long)` | Loads the five images used by the tile renderer. [map.c](so_long/map.c) |
| `void put_pixel(t_game *so_long)` | Draws the floor layer and then the current board. [map.c](so_long/map.c) |
| `int key_control(int key, t_game *so_long)` | Handles directional input and Escape. [game_controller.c](so_long/game_controller.c) |
| `int player_move(int key, t_game *so_long)` | Calls the movement helpers to handle the matching direction. [game_controller.c](so_long/game_controller.c) |
| `int move_controler(int x, int y, t_game *so_long)` | Counts the attempted move and rejects a wall destination. [game_controller.c](so_long/game_controller.c) |
| `void coin_check(t_game *so_long)` | Recounts stars and ends the game when the player reaches the exit with none remaining. [exit.c](so_long/exit.c) |
| `int end_game(t_game *so_long)` | Destroys the window, frees game state, and exits. [main.c](so_long/main.c) |
| `void ft_free(t_game *so_long)` | Frees rows, both grids, and the game structure. [checker.c](so_long/checker.c) |
| `void ft_error(t_game *so_long)` | Frees the game state and exits with status 1. [coordinat.c](so_long/coordinat.c) |

The checkout contains one gameplay variant. It prints the counter to the terminal. Enemy patrols, sprite animation, and an on-screen counter are absent.

## Project Structure

```text
.
├── README.md
└── so_long/
    ├── Makefile
    ├── so_long.h
    ├── main.c
    ├── checker.c
    ├── coordinat.c
    ├── exit.c
    ├── game_controller.c
    ├── map.c
    ├── map_check.c
    ├── move.c
    ├── str_utils.c
    ├── utils.c
    ├── map.ber
    ├── mlx/
    └── xpm/
```

The nested `so_long/` directory contains the game sources and executable build. `mlx/` contains the bundled graphics library, and `xpm/` contains the tracked tile artwork.

## Instructions

The checked-in build targets macOS. It requires a toolchain with `make`, a `gcc` command that can link macOS frameworks, and C and Objective-C support for the bundled MiniLibX. The project compiles the game with `-Wall -Wextra -Werror -g`, builds `mlx/libmlx.a` through its sub-Makefile, and links with `-L./mlx -lmlx -framework AppKit -framework OpenGL`. [Game Makefile](so_long/Makefile) · [MiniLibX Makefile](so_long/mlx/Makefile)

From the repository root, enter the game directory and run Make. The Bash shell selection matches the redirection used by the MiniLibX build recipe.

```sh
cd so_long
make -j1 SHELL=/bin/bash
```

| Target | Effect |
| --- | --- |
| `all` or `so_long` | Builds the `so_long` executable and its MiniLibX archive dependency. |
| `clean` | Removes the game objects and invokes MiniLibX cleanup, which removes its objects and archive. |
| `fclean` | Runs cleanup and removes the game executable. |
| `re` | Cleans and rebuilds. Run `make -j1 SHELL=/bin/bash re` to keep those steps in order. |

## Usage Example

From the game directory, run the executable with the tracked [map.ber](so_long/map.ber). This working directory also lets the program find its relative `xpm/` paths.

```sh
./so_long map.ber
```

The map stored in Git has 25 columns, 13 rows, seven collectibles, and a reachable exit. With successful loading, it would produce a 1600 × 832 window. Use WASD or the arrow keys to collect all seven stars and enter the exit. Escape or the window close button exits early. The map parser expects the LF line endings stored in Git. A CRLF checkout introduces characters outside the accepted tile alphabet.

## Testing and Verification

The repository has one example map and no automated game tests. Static review checked its committed tile layout and reachability, the configured dimensions of the five loaded images, and the event and render paths. The Windows review environment lacks the required macOS SDK and graphical backend, so compilation, graphical behavior, and memory behavior remain unverified.

On a compatible host, a smoke check can cover the sample map, wall collisions, the terminal counter, collectible removal, exit behavior before and after collecting every star, and the Escape and window-close paths.

## Known Limitations

- The loader can encounter undefined behavior before validation. It uses an uninitialized accumulation pointer and writes outside the read buffer after EOF. Read and allocation failures are also incompletely handled.
- The extension check can accept invalid names. Side walls are checked before row widths, so a malformed short row can be indexed out of bounds. The map size limit is checked after recursive traversal.
- The game frees grid allocations and destroys its window on normal exit. Loaded images and the MiniLibX context are not explicitly released by the game, and initialization failures can leave partially created graphics resources.

## Technical Skills

- Tile-based rendering and grid-to-pixel coordinate conversion in C.
- MiniLibX window management and event callbacks.
- Text parsing, structural validation, and recursive graph traversal.
- Collision checks, mutable game state, and manual resource management.

## Resources

- [Game state and interfaces](so_long/so_long.h)
- [Map validation](so_long/map_check.c) and [reachability](so_long/checker.c)
- [MiniLibX interface](so_long/mlx/mlx.h) and [game build rules](so_long/Makefile)

AI assistance was used to review the local subject and source code, prepare this README and its diagrams, and check the documentation against the repository.

## Author

**Eren Yıldız**
