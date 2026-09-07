# Local patches to external repos

`KAMP/` in this config dir is a symlink to `~/Klipper-Adaptive-Meshing-Purging/Configuration`
(a separate git checkout, not managed by Moonraker's update_manager).

- `kamp-line-purge-clamp.patch` — clamps the KAMP purge line so the line and its
  string-break move stay inside `position_max` (objects centred near X/Y max
  previously aborted PRINT_START with "Move out of range").
  Re-apply after a fresh KAMP clone with:  `git -C ~/Klipper-Adaptive-Meshing-Purging am <this file>`
