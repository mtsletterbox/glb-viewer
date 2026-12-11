# GLB Viewer

A browser-based viewer for 3D models in glTF and GLB formats.

**Live demo:** [mtsletterbox.github.io/glb-viewer](https://mtsletterbox.github.io/glb-viewer/)

## Use the viewer

Choose **Open…** to select a model, or drag and drop a file into the viewer. `.glb` files are self-contained; `.gltf` models may also need their `.bin` files and textures selected with them. The viewer supports Draco, KTX2, and Meshopt-compressed assets.

Use the mouse or touch controls to orbit, zoom, and pan. **Fit** resets the camera to frame the model. **Shot** downloads a PNG screenshot. Press **F** to fit the model and **G** to toggle the grid.

To load a model hosted at a URL, append it as the `model` query parameter:

```text
https://mtsletterbox.github.io/glb-viewer/?model=https://example.com/model.glb
```

The remote server must allow cross-origin requests (CORS) from the viewer’s origin.

## Run locally

Serve the repository over HTTP, then open it in a modern browser. For example:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000/`. The viewer loads Three.js 0.160.0 and its decoders from unpkg, so an internet connection is required.
