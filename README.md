# Inside a Film Camera

An interactive three.js explainer that follows photons through a cutaway 35mm SLR: off the subject, through the lens and aperture, past the mirror and shutter, and into the silver crystals of the film.

## Run it

Everything is in `index.html`, with no build step. Serve the folder and open the address it prints:

```sh
python3 -m http.server 8000
```

three.js and the fonts load from CDNs, so you need to be online.

## Publish with GitHub Pages

In the repository, go to **Settings > Pages**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.

## Controls

- **Take a picture** plays all eight steps. The film strip jumps to any step.
- **Aperture, shutter speed and focus** change the light paths and the finished picture.
- Drag to orbit and scroll to zoom. Arrow keys change step, and space plays or pauses.

## How it works

- The lens is six thin elements. Each photon's path is traced through them with paraxial optics, so focus, depth of field and the upside-down image come from the ray tracing.
- The picture is built up from traced rays that pass through the moving shutter gap. Exposure follows the f-number and shutter speed.

## What is simplified

- Distances are compressed: the lantern and hills would be much farther away.
- Time is slowed enormously. Light crosses this whole scene in about a nanosecond.
- Each dot stands for a vast number of photons.
- Real glass bends light at both surfaces of each element. Here each element bends it once.
- The film layers are simplified, and the crystals are far larger than life.
