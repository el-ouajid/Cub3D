# Cub3D

A raycasting engine in C built for the 42 curriculum. It uses a two-dimensional map and a digital differential analyzer (DDA) to render textured walls from the player's point of view.

## Build prerequisites

- A Linux X11 desktop, a C compiler, and Make. On Debian or Ubuntu, install `build-essential`, `xorg`, `libx11-dev`, `libxext-dev`, and `libbsd-dev`.
- [MiniLibX for Linux](https://github.com/42Paris/minilibx-linux), registered at the revision recorded by this repository.
- The original Libft checkout at commit `f9f02a4870e662296cd73dd6a6ffae50ee9e4aa8`. The repository records the commit but is missing its source URL. A full build requires placing the matching source in `libft/`.

## Build and run with Libft available

```sh
git clone https://github.com/el-ouajid/Cub3D.git
cd Cub3D
git submodule update --init -- minilibx-linux

# Place the matching Libft source in libft/ before running make.
make -C minilibx-linux
make
./cub3D maps/good/square_map.cub
```

Run from the repository root so the example map can find its textures. Use **W**, **A**, **S**, and **D** to move, the **left and right arrow keys** to rotate, and **Esc** to close the window.

## Code tour

- [Map parser](Parsing_rendering/) validates geometry, texture paths, and floor and ceiling colors.
- [Raycasting](Raycasting/) contains DDA traversal, textured drawing, and movement.
- [Example maps](maps/good/) and [invalid fixtures](maps/bad/) cover different layouts and parser inputs.
