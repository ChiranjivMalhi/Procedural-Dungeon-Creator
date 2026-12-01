# Procedural Dungeon Generator

**Unity · C# · Procedural Content Generation · BSP Partitioning · Runtime Level Generation**

This tool generates multi-floor 3D dungeons from a random seed. It splits a grid into regions with binary space partitioning, places a room in each region, connects them with a minimum spanning tree, and builds the floors, hallways, stairs, walls, and doors at runtime. In the Unity Inspector, you can tune the grid size, room count, room sizes, and spacing, and plug in your own prefabs.

## Source code availability

I'm keeping the source code private in accordance with my Georgia Tech course policy. I'll upload it after the semester ends.

## Demo

https://github.com/user-attachments/assets/3de098fb-283e-42d6-be67-4628a65b1e8c

Save the images in `screenshots/` and uncomment the corresponding Markdown lines to display them on GitHub.

## Getting started

Once the source code is available, follow these steps to run the generator in Unity.

1. Add the script to your Unity project as `DungeonGenerator.cs`.
2. Create an empty GameObject and attach the **Dungeon Generator** component. Start at the scene origin for the first preview.
3. Assign the **Floor Prefab**, **Wall Prefab**, **Door Prefab**, and **Stair Prefab**.
4. Enter Play Mode. The component generates the dungeon in `Start()` and parents all of its tiles, walls, and doors under the GameObject.
5. Exit Play Mode, adjust the Inspector settings, and enter Play Mode again to preview another dungeon. Change **Seed** to get a new layout with the same settings.

The source includes unused `using` directives (`Unity.VisualScripting` and `System.IO`). For a standalone player build, remove them if they cause errors.

## Inspector controls

| Control | What it changes |
|---|---|
| Seed | Reproduces a dungeon with the same settings or generates a different layout. |
| Grid Width and Grid Height | Set the size of the dungeon grid in tiles. |
| Number Of Rooms | Sets how many regions the grid is split into, and so roughly how many rooms are placed. |
| Min Region Size | Sets the smallest region a split can produce. Larger values give fewer, roomier regions. |
| Min Room Size and Max Room Size | Set the range of room widths and heights. Rooms that cannot fit in their region are skipped. |
| Room Padding | Sets the gap kept between a room and the edge of its region, which keeps rooms from touching. |
| Floor, Wall, Door, and Stair Prefabs | The prefabs used to build the dungeon geometry. |

## How it works

1. **Partition the grid.** The generator starts with one region covering the whole grid and repeatedly splits the largest splittable region until it has the requested number of regions. Each split runs along the longer axis, or a random axis for square regions, and respects the minimum region size.
2. **Place rooms.** Each region gets one randomly sized and positioned room, kept inside the region by the room padding. Each room is assigned to the lower or upper floor, with most rooms on the lower floor.
3. **Add pits and treasure.** Rooms large enough to leave a two-tile margin can receive a rectangular pit. Its size is chosen first and its position second, so it always sits inside the room and away from the walls. Rooms without a pit get a treasure position instead.
4. **Connect the rooms.** Prim's algorithm builds a minimum spanning tree over the room centers, so every room is reachable. Rooms on the same floor are joined by an L-shaped hallway. Rooms on different floors are joined by a path with a stair ramp in the middle, with heights interpolated between the two floors. Paths too short to fit a ramp merge the two rooms onto the same floor instead.
5. **Build the geometry.** Floor tiles are instantiated for rooms and hallways, and stair tiles are scaled to match their interpolated height. Walls are placed wherever a tile borders empty space or a change in height, and doors are placed where a room meets a hallway.
