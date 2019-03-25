### Render Options have impact on quality and render time.

From top to bottom:

* **DURATION** - Self-explanatory, in seconds.
* **MIX DURATION** - During this interval, images are mixed (linear blend). With a 6 seconds DURATION and a 4 seconds MIX, images are deformed but not blended at the first and last second. A linear blend is done between the 2nd and the 5th second.
* **FPS** - Frames per second.
* **STEPS** - To improve quality, intermediate frames can be rendered. With 3 STEPS, 2 additional images are rendered between each of the final images.
* **CYCLES** - To reduce artifacts, several samples can be taken on each frame render. With 2 CYCLES, the original image is treated as if it was 2 times bigger (that means each pixel is calculated 2*2=4 times). A little expensive option.
* **RENDER VIDEO/IMAGES** - Choose output.

The number of frames/images rendered will be **DURATION * FPS * STEPS**.

The number of frames/images saved will be **DURATION * FPS**.