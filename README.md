# Portfolio-Batman

A Batman-themed portfolio site. The hero section has a cursor-following
reveal effect: hover over the cowl and a mask punches a hole through it,
showing the layer underneath (`#identity` in `index.html`, currently set to
`assets/batlogo.jpg` as a placeholder).

## Adding your own face to the reveal

This copy ships without a personal photo. To restore the "face behind the
mask" effect with your own picture:

1. Generate the composite image: open ChatGPT (or any image model) and use
   `assets/batman.jpg` as reference, with a prompt like:

   > Put my real face onto this Batman picture. Match the lighting, skin
   > tone, clothing collar, and head/body proportions so it looks like a
   > single real photo, not a collage.

   Attach a clear photo of your face along with the Batman reference image.

2. Save the result as `assets/me.jpg`.

3. In `index.html`, change:

   ```html
   <img id="identity" src="assets/batlogo.jpg" alt="Your Name">
   ```

   back to:

   ```html
   <img id="identity" src="assets/me.jpg" alt="Your Name">
   ```

4. Open `index.html` in a browser and hover over the hero image to preview
   the reveal effect before publishing.

## Running locally

No build step — just open `index.html` in a browser, or serve the folder
with any static server (e.g. `npx serve`).
