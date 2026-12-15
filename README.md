# Halide film lab

A physical colour-negative film simulator that runs in the browser with WebGL 2.

An input image is exposed onto billions of procedurally generated silver-halide crystals in three spectral layers (with halation from light reflected off the film base). The crystals catch photons, develop into dye clouds, and a simulated scanner samples the dye field into pixels. A grey wedge scanned through the same film sets up the print, the way a lab would. Grain, halation, film colour and the characteristic curve come from the simulation rather than from filters.

## Use

Open `index.html` in a browser that supports WebGL 2 with float render targets (current Chrome, Edge, Firefox, Safari). No build step and no dependencies apart from Google Fonts.

Inputs: JPEG/PNG/WebP (sRGB), Radiance `.hdr`, and uncompressed 8/16/32-bit RGB TIFF. Browsers cannot decode camera RAW files, so for scene-linear input, export a linear 16-bit TIFF from your raw converter.

## Hosting with GitHub Pages

Settings → Pages → Build and deployment → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`.

## Background

The crystal model builds on the stochastic Boolean grain model and Monte Carlo filtering of Newson, Delon and Galerne, "Realistic film grain rendering" (Computer Graphics Forum, 2017), extended with photon-counting exposure, three spectral layers, halation, dye clouds and a scanner. Film stock names are invented.
