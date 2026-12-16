# Halide film lab

A physical colour-negative film simulator that runs in the browser with WebGL 2.

An input image is exposed onto billions of procedurally generated silver-halide crystals in three spectral layers (with halation from light reflected off the film base). The crystals catch photons, develop into dye clouds, and a simulated scanner samples the dye field into pixels. Every crystal on the frame is evaluated exactly once per scan, so each pixel holds the true average dye density of its patch of film. A grey wedge scanned through the same film sets up the print, the way a lab would. Grain, halation, film colour and the characteristic curve come from the simulation rather than from filters.

## Use

Open `index.html` in any modern browser. With WebGL 2 (Safari 15+, Chrome, Edge, Firefox) it renders on the GPU using only standard 8-bit render targets. Without usable WebGL 2 (for example, Chrome with hardware acceleration off) it switches automatically to a CPU renderer that runs the same crystal model across all cores in Web Workers; expect roughly a minute for a full 35 mm frame on an 8-core machine. No build step and no dependencies apart from Google Fonts.

Inputs: JPEG/PNG/WebP (sRGB), Radiance `.hdr`, and uncompressed 8/16/32-bit RGB TIFF. Browsers cannot decode camera RAW files, so for scene-linear input, export a linear 16-bit TIFF from your raw converter.

## Hosting with GitHub Pages

Settings → Pages → Build and deployment → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`.

## Background

The crystal model builds on the stochastic Boolean grain model and Monte Carlo filtering of Newson, Delon and Galerne, "Realistic film grain rendering" (Computer Graphics Forum, 2017), extended with photon-counting exposure, three spectral layers, halation, dye clouds and a scanner. Presets emulate Kodak Portra 160/400/800, Gold 200, UltraMax 400, Ektar 100, Tri-X 400, Fujifilm Pro 400H, Superia 400, C200, CineStill 800T/50D and Ilford HP5 Plus from each stock's published character; they are not measured from the real films.
