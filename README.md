# taleem-models

3D anatomy model files for the Taleem Khas app, loaded on demand.

## Whole body: `body.json` and `z-*.glb` (CC BY-SA 4.0)

Adapted from **Z-Anatomy** (<https://www.z-anatomy.com>, <https://github.com/Z-Anatomy>), licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). These files are shared under the same licence.

- Z-Anatomy is itself based on **BodyParts3D** (© The Database Center for Life Science, CC BY-SA 2.1 Japan / CC BY 4.0).
- Cranial nerves and skull foramina: University of Dundee, CAHID, CC BY 4.0.
- The kidneys and the stomach come from **BodyParts3D** (CC BY 4.0), not from Z-Anatomy. The inner ear and Z-Anatomy's kidneys and stomach are left out.

Changes: parts regrouped by layer and body region, simplified, ambient occlusion baked into the
vertex colors, Arabic names added, meshopt compression. Some parts were left out.

`body.json` lists every file (size, sha256) and every part (Arabic and English name, layer, place).
In each file, the vertex color holds: red = ambient occlusion, green + blue × 256 = part number.

## Older files: `manifest.json` and the other `.glb` files (CC BY 4.0)

Built from **BodyParts3D** (© The Database Center for Life Science), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: split into per-region/per-organ
chunks, simplified previews (lod0), meshopt compression. Kept for older versions of the app.
