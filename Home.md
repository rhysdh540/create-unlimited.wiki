# Train Configs
## `placementChecks`
Whether to check for valid placement when placing train tracks. Essentially allows for the placement of "illegal" tracks. Default: `ON`.

Settings:
- `ON`: placement checks are always active.
- `SURVIVAL_ONLY`: placement checks are disabled if the player is in creative mode, else they are enabled.
- `OFF`: placement checks are always disabled.

| ![Picture of placementChecks set to ON](https://github.com/rhysdh540/create-unlimited/assets/98863820/6e1d22a1-a8a4-4bfb-89f6-bc500640e1ed) | ![Picture of placementChecks set to OFF](https://github.com/rhysdh540/create-unlimited/assets/98863820/5c6649ee-714a-4614-880c-507c0254679e) |
|:---:|:---:|
| *`placementChecks` set to `ON`* | *`placementChecks` set to `OFF`* |

## `extendedDriving`
Changing this value changes the maximum angle between track edges that can be recognized as a connection, effectively allowing for more "cursed" turns to be driven over. Lower values correlate with looser restrictions. Setting `extendedDriving` to `0` may cause some issues with trains turning on curves that they shouldn't; hence, I recommend setting this to a value slightly above `0`, such as `0.01`. Default: `0.875`.

| ![Picture of extendedDriving set to 0.875](https://github.com/rhysdh540/create-unlimited/assets/98863820/c097ea62-34dd-4a1d-a49c-00d43ebfad57) | ![Picture of extendedDriving set to 0.01](https://github.com/rhysdh540/create-unlimited/assets/98863820/e745edc4-e1f6-4824-9273-86d28d9926bd) |
|:---:|:---:|
| *`extendedDriving` set to `0.875`* | *`extendedDriving` set to `0.01`* |
