# Camera Lens Systems

104 real-time lens and camera effects in a 3D scene, with Unreal Engine as the benchmark. Every effect says whether Unreal has it built in, needs a plugin, variable or keyed animation, or needs your own material.

**Play it:** https://dstewart3919.github.io/camera-lens-systems/

## What is in it

- **Three scenes:** a street at night, the same street at sunset, and a lens test chart.
- **Focus and bokeh:** thin-lens depth of field, rack focus, tilt-shift, split diopter, aperture blades, cat's eye, swirl, anamorphic ovals.
- **Light:** image-based ghosts, ghosts traced through two lens designs, diffraction starbursts computed by Fourier transform, streaks, three kinds of bloom, lens dirt.
- **Lens faults and glass:** distortion, fisheye, colour fringing, rain, frost, cracks, half-underwater, mud, blood and snow.
- **Shutter, sensor and film:** motion blur, rolling shutter, long exposures, auto exposure and white balance, grain, VHS, film looks.
- **Vision and monitoring:** night vision, thermal, infrared, scope, false colour, zebra stripes, histogram and waveform.
- **18 whole lenses:** ready-made stacks of effects.

## Controls

Tap to focus, drag to look, pinch or scroll to zoom, WASD and Q/E to move. The three rings set focus, aperture and focal length. Arrow keys step through the effects. **Compare** slides between the bare picture and the lens. **Copy for Unreal** writes a Python script for a Cine Camera (not yet tested inside Unreal).

## Files

Plain scripts, WebGL2, no build step and no libraries. Open `index.html`.

| File | What it holds |
| --- | --- |
| `index.html` | Page, styles and controls |
| `scene.js` | Procedural street, café table, cars and test chart |
| `shaders.js` | Every shader |
| `trace.js` | Lens designs and the flare ghost tracer |
| `effects.js` | The effects, whole lenses and Unreal setting names |
| `app.js` | Render pipeline, camera, controls |

To add an effect, add an entry to `FX` in `effects.js` and the uniform it sets to `NEUT` in `app.js` and the matching shader.
