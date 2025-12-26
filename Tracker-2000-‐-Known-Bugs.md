### Main application bugs

- The text object's char limit appears to be 78 chars.
  - The rm3 file can become corrupt if you keep pushing new long text on it, to the point that the exe may not open due to a corrupt rm3 file.
  - To fix, in a text editor, edit the rm3 file that the exe is trying to open on startup (the last rm3 you had open).
  - I've seen extra data lines with zeros that need deleting as well, and even some mislabeled x/y lines.

- Setting x/y grid values that are not equal can cause the grid to disappear.
  - Pan around zoomed out and you may see parts of it.  (Imperial and metric.)

- Red in the color picker sets color as gray.

- No pen-width interface in Room or Design even though it is documented and the field exists in the files.
  - It does exist, however, in the Track Definitions Editor Part window.

- Undo does not immediately update/revert inventory.  Inventory will update with the next track edit.

### Track Definitions Editor bugs

- Undo (Ctrl+Z) does nothing in the Track Definitions Editor but will, however, secretly undo anything you had open in the main editor before going into the Track Definitions Editor.

- The Track Definitions Editor's grid is affected by the main Options > Metric setting, but you have no access to the main Metric setting in this mode.  At a minimum, it should have it's own metric setting.  Regardless, considering that all track part dimensions are metric (in the GUI at least), this grid could/should always be metric regardless of the main (room) setting.

- The Interface part type has no lane distance 1 and 2.

- Ctrl+1 and Ctrl+2 will not change the pen color in the Track Definitions Editor if the focus is in the Part window (it only works in the data window) making it a fairly useless keyboard shortcut.
