# Another Lönn Plugin

## Configuration

Configuration is stored at:
- `%localappdata%\Loenn\Plugins\AnotherLoennPlugin\Settings.conf` (Windows)
- `~/Library/Application Support/Lönn/Plugins/AnotherLoennPlugin/settings.conf` (Mac)
- `~/.config/Lönn/Plugins/AnotherLoennPlugin/settings.conf` (Linux)

### Features

Each feature has an `_enable` toggle; some have additional configuration.

#### `colorgrade_preview` (only if installed)

Adds a menu option to preview the colorgrade set in the map metadata.

#### `parallax_filepicker`

Makes the parallax texture field a filepicker, so you can select images from the graphics dump or mod folders.

#### `room_mover`

Adds a tool to move selected rooms / fillers.

#### `small_room_resize`

Disables the 40×23 minimum room size when resizing rooms while a key is held.

- `modifier`: modifier key (must be a single key like `shift`, `ctrl`, `alt`); `"ctrl"` by default

#### `snap_to_grid`

Adds keybinds to snap selected objects to a configurable grid (relative to the map origin), and to view that grid.

- **`grid_spacing_x`**: pixels between vertical grid lines; `8` by default
- **`grid_spacing_y`**: pixels between horizontal grid lines; `8` by default
- **`hotkey_snapLeft`**: snap the selected items leftwards; `"ctrl + shift + left"` by default
- **`hotkey_snapRight`**: snap the selected items rightwards; `"ctrl + shift + right"` by default
- **`hotkey_snapUp`**: snap the selected items upwards; `"ctrl + shift + up"` by default
- **`hotkey_snapDown`**: snap the selected items downwards; `"ctrl + shift + down"` by default
- **`hotkey_snapNeutral`**: snap the selected items to the nearest grid intersection; `"shift + s"` by default
- **`snapping_mode`**: `"individual"` by default; options are:
  - `"individual"`: snaps each item individually, like in Ahorn
  - `"first"`: snaps first item's position to grid; moves others by same amount
  - `"centroid"`: snaps selection's centre of mass to grid
- **`hotkey_toggle_grid`**: toggle the grid display; `"ctrl + shift + g"` by default

#### `styleground_preview`

Adds menu options to preview the parallax stylegrounds in the selected room.