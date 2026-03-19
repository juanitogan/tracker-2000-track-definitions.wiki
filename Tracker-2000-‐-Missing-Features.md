# Basic missing features

Features you'd expect in any program but missing here.

In other words, this is to remind one how to use -- or not use -- this program.

- No cursor even though this is a linear editor (you know, like a text editor is linear).
  - Thus, no cursor left/right/insert/delete keyboard shortcuts either.  And, especially, no shortcuts for typing in track pieces (fortunately the "sentences" are pretty short, meaning drag-n-drop is not too painful once you get the hang of dropping on sides of a piece to insert on that side of it.).

- No keyboard shortcuts for toolbar commands.
  - Namely, not having ANY shortcuts for select, pan (move origin), and node edit (move a point) is painful.
  - Some menu commands have keyboard shortcuts... but, meh, these are defaults and/or not used much (not needed).
  - (The arrow keys are sometimes shortcuts for zoom, tab-switching, or scrolling, but that is purely accidental depending on which widget you left the focus on.)

- Cannot create and/or resize rectangles by entering dimensions (except in the New Room Wizard).

- No undo for track-parts drawing (just track-design editing).
  - Undo, where it does exist, is only 8 or 9 deep.

- The grid-size editors on the toolbar are not obvious or well documented.
  - They are the number of grid points per meter (or foot, depending on Metric setting in Options menu).
  - They require Enter or Tab to set the new value after editing (rather than set value on change or focus loss).

- You cannot scroll the track sections window with the mouse wheel.
  (Or mouse-wheel anything except basic controls that have it built-in.)

- No right-mouse-button anything (except lane-length info in the Designer, and cancel/end drawing tool in the Track Def Editor).

- The zoom sliders do not go high enough.  You can, however, type in a higher number.


# Specific missing features

## Main application

- The toolbar for turning borders on and off could be **hugely** improved with 4 toolbar buttons instead of 3: Set Left, Unset Left, Set Right, Unset Right.  Furthermore, while "Inner" and "Outer" may be obvious for curves, these terms are not helpful at all when trying to set straights (confused further by track direction).  Inner/outer is an awkward workflow regardless.  The logic/workflow should be replaced by "Left" and "Right."

- Insert Track adds only a 2-lane track -- even if you started with a 4-lane design (or higher).

## Track Definitions Editor

- Cannot set offsets for parts (for example, a single lane on lane 2), or lanes (chicane parts).
  - Left/right inventory only works for curves (and you cannot draw a 0-degree curve of some length [straights] to cheat it).
  - Using Freeform parts works well for many unusual use cases, including offset parts (except that you cannot put borders on freeform parts).
    - In defining the freeform's hot-spot width and height, you cannot give the hot spot an offset value -- only -x to x (if width is a negative value), and 0 to x (if width is a positive value) -- a very weird kludge versus just replacing width with x left and x right.
    - No left/right inventory option for freeforms either.  You can make freeform curves -- you just can't inventory them like curves.

- The smallest grid setting in the Track Definitions Editor is 0.1 cm (1 mm).  Thus, in order to snap to a finer position (sub-mm), such as a lane at 4.45 cm, you need to set the grid to 4.45 x [___] and snap to it; then, change the grid accordingly for each node edit.

- The smallest angle setting for curves is 0.25 degrees.  This is because angles are stored as a scaled integer (angle × 4; angle × 100 would have been more readable, useful, and just as easy to code for).

- Borders are mysteriously missing from Freeform parts even though they have a rectangular height and width.  Considering you can turn off borders per part, this is an odd feature to leave out for the freeform parts that could take borders.

- Likewise, borders could easily be enable for Interface parts when the two widths are the same... but then you might as well use a Straight part instead and call it an interface.


# Critically missing from the help file

- The Define Tab help does not tell you that to hide the default lane lines, set the Lane Distance to 0 cm.  This is useful for crossovers and chicanes and other unusual pieces.
