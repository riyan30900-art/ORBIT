# ORBIT — A Journey Through Space

An immersive, interactive 3D journey through our solar system.

## Explore

- Eight planets, represented in a live 3D scene.
- Animated orbital paths and rotating worlds.
- Select a planet from the navigation or click it in the scene.
- Discover key facts: diameter, orbital period, distance from the Sun and known moons.
- Pause the motion, orbit the camera, zoom in and return to the global view.
- Responsive interface for desktop and mobile.

## Run locally

This project uses native JavaScript modules and [Three.js](https://threejs.org/) from jsDelivr. Because modules are loaded in the browser, serve the folder through a local HTTP server rather than opening `index.html` directly.

For example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Once deployment finishes, the site will be available at:
   https://riyan30900-art.github.io/ORBIT/

## Credits

Built with Three.js. Planetary reference values are rounded educational figures; moon counts can change as new discoveries are confirmed.
