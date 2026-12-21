# Isotope Thermopile

A small browser game about moving through cyclotron containment rooms and powering auxiliary doors with thermal gradients.

## Play

Open `index.html` in a modern browser. No build step or dependencies are required.

## Objective

In each sector, collect the orange ember, carry it to the blue coolant sink, and stand on the thermopile until the seal reaches 100% power. Then move through the door on the right to enter the next sector. Complete all three sectors to finish the run.

The ember cools while carried, so plan a route from the core to the sink. Switching to zero friction lets the technician glide farther and leaves short-lived particle trails. Those trails briefly block movement, so return to high friction for precise navigation.

## Controls

| Key | Action |
| --- | --- |
| WASD or arrow keys | Move |
| Space | Toggle high and zero friction |
| P | Pause or resume |
| R | Restart the current sector |
| Escape | Close the field manual |

On touch screens, use the on-screen direction pad and friction button. A connected gamepad can move with its left stick and switch friction with the A button. The header includes help, sound, and high-contrast controls; effect volume can be adjusted in the field controls panel.

On a gamepad, **A** switches friction and **B** pauses or resumes. Keyboard users can follow the visible focus outline while tabbing through the controls.

Sound, contrast, volume, cleared-run count, and personal-best time are saved in the browser's local storage.

## Files

- `index.html` contains the page and game HUD.
- `style.css` contains the responsive visual layout.
- `script.js` contains the canvas rendering and game rules.
