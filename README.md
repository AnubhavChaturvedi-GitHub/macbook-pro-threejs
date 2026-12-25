<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/banner-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/banner-light-phone.svg">
  <img alt="MacBook Pro in Three.js: A laptop made of numbers. No 3D file, no pictures. One web page draws a MacBook Pro you can turn, open and close." src=".github/readme/banner-light.svg" width="100%">
</picture>

<img alt="One HTML file" src=".github/readme/pill-one-html-file.svg" height="26"> <img alt="three.js" src=".github/readme/pill-three-js.svg" height="26"> <img alt="No build step" src=".github/readme/pill-no-build-step.svg" height="26"> <img alt="GLB for Blender" src=".github/readme/pill-glb-for-blender.svg" height="26">

<img alt="The laptop, half open, on a light floor. Everything is drawn by code: keys, screen, dock icons" src=".github/readme/hero.webp" width="100%">

Everything in this picture is code: the light, the wallpaper, the icons, the letters on the keys. The page loads no model and no image.

## Start

```bash
git clone https://github.com/AnubhavChaturvedi-GitHub/macbook-pro-threejs.git
open macbook-pro-threejs/index.html
```

Drag to turn. Move the slider to close the lid. The buttons change the size (14 or 16 inch) and the colour (Space Black or Silver). You need internet once, because three.js comes from a public server.

<img alt="The page itself: the 16 inch laptop in silver, and the small panel with size, colour and lid angle" src=".github/readme/silver.webp" width="100%">

## How it works

<picture>
  <source media="(min-width: 640px) and (prefers-color-scheme: dark)" srcset=".github/readme/how-dark.svg">
  <source media="(min-width: 640px) and (prefers-color-scheme: light)" srcset=".github/readme/how-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/how-dark-phone.svg">
  <source media="(prefers-color-scheme: light)" srcset=".github/readme/how-light-phone.svg">
  <img alt="How it works: 1. Sizes: A small list holds both laptops, in centimetres. 2. Paint: Code paints the screen, the dock icons and all 78 key letters. 3. Build: The body is cut out, then keys, ports and hinge go in. 4. Move: One slider turns the lid from 0 to 130 degrees." src=".github/readme/how-light.svg" width="100%">
</picture>

Want to change something? Open `index.html` and look for `SPECS`. One unit is one centimetre. Change a number, reload, and the whole laptop is built again.

## Take it into Blender

`MacBook Pro.glb` (44 MB) has the 14 inch laptop in both colours. For your own export, start `python3 export-receiver.py`, open the page, and paste `export-glb.js` into the browser console. The file goes to your Desktop.

## Good to know

- **It looks right, but it is not a measuring tool.** The rounded edges make the 14 inch body about 2.6 mm too big on each side. Some small parts are measured by eye.
- The clock on the screen always says 9:41, and the calendar icon always 29 July.
- Stop `export-receiver.py` after the export. While it runs, any web page can send it a file.
- This is a study, not connected to Apple. MacBook Pro and the Apple logo belong to Apple.

There is no licence file yet. If you want to use the model in your own work, please ask in an issue. Built with [three.js](https://threejs.org) (MIT).

---

<sub>The disc on top is a row of still drawings and one line of CSS. <a href="https://github.com/AnubhavChaturvedi-GitHub">See how it moves</a>. Made by Anubhav Chaturvedi in Bengaluru, India · <a href="https://www.youtube.com/@NetHyTech">YouTube</a> · <a href="https://www.linkedin.com/in/anubhav-chaturvedi-/">LinkedIn</a></sub>
