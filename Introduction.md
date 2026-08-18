# Introduction

A map is a set of rooms and everything you record about them: how they connect, what is inside
them, and how they are grouped.

The app opens on an empty grid, in Room Mode, ready to draw. Each part of the window is covered in
[Regions](Regions).

[![The app as it opens, with an empty grid in the middle and a panel down each side.](images/app-cold-start.png)](images/app-cold-start.png)

## What a map is made of

A [room](Rooms) is a set of grid cells joined edge to edge. Every room belongs to an [area](Areas).

An area is a named group of rooms. It sets the colors its rooms are drawn in, which is what
separates one part of a map from another.

[Doors, elevators and teleports](Doors-and-transitions) record that two rooms connect. A door sits
on the boundary two rooms share, an elevator joins two rooms facing each other across a gap, and a
teleport joins two rooms anywhere in the project, including rooms on different maps.

[Icons](Icons) mark what is in a room, one to a cell. [Lines](Lines) run across the map
independently of the rooms they cross.

A project holds as many [maps](Maps) as you need, each on its own tab. Areas belong to the project
rather than to a map.

[![A finished map, with rooms grouped into colored areas and icons marking what is in each room.](images/app-window.png)](images/app-window.png)

## Drawing a map

The plus button above the Hierarchy adds an area and waits for a name. New rooms go into whichever
area the toolbar's `Area` control names, and every project begins with one called `World`.

After choosing an area, drag anywhere on the grid. Keep dragging to extend the room: it covers
every cell the pointer passes over, in whatever shape you draw. The room appears in the
[Hierarchy](The-Hierarchy) under its area as you release.

[Room Mode](Room-Mode) carries the rest of the drawing: resizing a room, erasing, and the walls
drawn inside it. The other three modes take over from there. [Door Mode](Door-Mode) connects rooms,
[Markup Mode](Markup-Mode) places icons and draws lines, and [Object Mode](Object-Mode) selects and
moves whatever is already on the map.
