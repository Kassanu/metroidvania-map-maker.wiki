# Room Mode

Drawing rooms on the grid, changing their shape, and the walls drawn inside them.

## Drawing a room

`Left click` and `drag` on the grid to start drawing a room. Every cell you pass over while holding left click becomes part of the room. The room is made when you release and pressing `Esc` before you release abandons it.

[![A drag across empty grid paints an L-shaped room, which appears when the pointer is released.](images/room-mode-draw-a-room.gif)](images/room-mode-draw-a-room.gif)

### Choosing the area

You can choose which area newly drawn rooms are assigned to by changing the toolbar's `Area` control.

[![The Area control is set to a second area, and the next room drawn appears in that area's color.](images/room-mode-choose-an-area.gif)](images/room-mode-choose-an-area.gif)

Extending a room that already exists keeps that room's own area, not whatever the control is set to.

[![A room is drawn, the Area control is switched to another area, and extending the room leaves it in its original color.](images/room-mode-extend-keeps-its-area.gif)](images/room-mode-extend-keeps-its-area.gif)

Areas are made in [the Hierarchy](The-Hierarchy).


### Changing the brush size

The `Brush` control adjusts the size of the brush when drawing a room. Press `[` to make it smaller and `]` to make it larger, or use the buttons in the toolbar.

[![The Brush control is raised to three cells and one drag paints a band three cells wide.](images/room-mode-brush-size.gif)](images/room-mode-brush-size.gif)

## Extending a room

`Left click` and drag from inside a room out onto the empty cells beside it and they join that room.

[![A drag from inside a room onto the empty cells beside it adds those cells to the room.](images/room-mode-extend-a-room.gif)](images/room-mode-extend-a-room.gif)

## Extending a room into another

A stroke that crosses into another room takes it. The room you started the stroke in keeps its name, notes and area, and the room you crossed into is deleted, its cells becoming part of the first.

Before you release, the rooms about to be taken are highlighted, you can press `Esc` to abandon the current action.

[![A drag from one room into a neighboring room highlights that room, and on release the two are a single room.](images/room-mode-absorb-a-room.gif)](images/room-mode-absorb-a-room.gif)

## Erasing cells

`Right click` and `drag` erases the cells the pointer passes over. Turning on `Erase` in the toolbar allows you to erase with `Left click`.

Erasing every cell of a room deletes the room.

[![A right drag removes a room's cells one after another until the last one goes and the room is gone.](images/room-mode-erase-cells.gif)](images/room-mode-erase-cells.gif)

Erasing the cells that join one part of a room to another leaves two rooms, both with the original name, notes and area.

[![Erasing the cells joining the two halves of a room leaves two rooms, both listed in the Hierarchy.](images/room-mode-split-a-room.gif)](images/room-mode-split-a-room.gif)

## Selecting a room

Clicking any cell of a room selects the room. A selected room shows resize handles on its outer walls and points on the vertices inside it for drawing inner walls.

Handles show for one room at a time. Pressing `Esc` clears the selection.

[![A selected room with resize handles along its outer walls and points on the vertices inside it.](images/room-mode-selected-room.png)](images/room-mode-selected-room.png)

## Resizing a room

Hover over a straight outer wall two cells or longer and the pointer becomes a resize cursor. Drag outward to add rows or columns to the room, or inward to remove them. While resizing a room you can press `Esc` to abandon the action.

[![A room's right wall is dragged outward to add a column, then dragged back inward to remove one.](images/room-mode-resize-a-room.gif)](images/room-mode-resize-a-room.gif)

Dragging outward across another room takes only the cells it covers, not the whole room.

[![A room's wall is dragged across a gap and over a second room, taking the cells it covers.](images/room-mode-resize-into-a-room.gif)](images/room-mode-resize-into-a-room.gif)

Dragging inward removes whatever was in the cells it passes, including any icons and inner walls.


[![A wall is dragged inward over cells holding an icon and an inner wall, and both are removed with the cells.](images/room-mode-shrink-removes-contents.gif)](images/room-mode-shrink-removes-contents.gif)

## Drawing inner walls

Hover over a vertex inside a room and the pointer becomes a crosshair. Drag from one vertex to another and a wall is drawn along the grid edges between them.

[![Moving the pointer inside a room reveals the vertex points near it, and a drag between two of them draws a wall.](images/room-mode-draw-an-inner-wall.gif)](images/room-mode-draw-an-inner-wall.gif)

An inner wall cannot be drawn across rooms.

An inner wall is deleted when either of the cells it sits between is removed.

[![A cell beside an inner wall is erased, and the wall is removed with it.](images/room-mode-wall-follows-its-cells.gif)](images/room-mode-wall-follows-its-cells.gif)

`Right click` a wall to erase it.

[![A right click on an inner wall removes it.](images/room-mode-erase-an-inner-wall.gif)](images/room-mode-erase-an-inner-wall.gif)

### Wall styles

Choose a style from the toolbar's `Wall` control before you draw. `Solid` is an ordinary wall. `Dotted` is drawn as a broken line. `Doorway` leaves a gap in the middle for a passage through.

[![One room carrying three inner walls, one in each style: a solid line, a broken line and a line with a gap at its center.](images/room-mode-wall-styles.png)](images/room-mode-wall-styles.png)

Drawing over a wall with a different style selected changes that wall to the new style.

[![A solid inner wall is drawn over with the Dotted style chosen and becomes a broken line.](images/room-mode-restyle-an-inner-wall.gif)](images/room-mode-restyle-an-inner-wall.gif)

## Locking what a press does

Room Mode works out what a press means from what is under the pointer, so one gesture draws, resizes or draws a wall depending on where it starts. The toolbar's `Lock` control turns that off when you want a stroke to do one thing only.

`Auto` is the default and works everything out as described above.

`Cells` draws, extends and erases only. Walls and edges stop being targets, so a drag from a wall extends the room instead of resizing it, and a drag from a corner draws cells instead of a wall.

[![With Lock set to Cells, a drag draws a room and a drag between two vertices paints cells instead of a wall.](images/room-mode-lock-cells.gif)](images/room-mode-lock-cells.gif)

`Resize` allows only resizing, and `Vertex` only inner walls. Under either of those a press anywhere else selects the room and does nothing more: pressing inside a room changes no cells, and pressing empty grid draws nothing.

[![With Lock set to Vertex, a drag across empty grid draws nothing and a drag between two vertices draws a wall.](images/room-mode-lock-vertex.gif)](images/room-mode-lock-vertex.gif)
