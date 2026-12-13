# Cub3D

A C raycasting engine developed as part of the 42 curriculum, rendering a 3D-style view from a two-dimensional map.

## Features
- DDA raycasting and textured walls
- Map parsing and validation
- Player movement and camera rotation
- MiniLibX graphics on Linux

## Build and run
Requires a C compiler, Make, MiniLibX and X11 development libraries. The Makefile links MiniLibX from `minilibx-linux`.

```sh
make
./cub3D path/to/map.cub
```

Replace the example path with a valid map file.

## Technical focus
Raycasting, geometry, input handling, memory management and defensive parsing.
