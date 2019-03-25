### The first task of the renderer is to create a vector field 
A vector for each pixel is calculated, based on the designed Marks.

This is done independently for each image.

Different methods produce different vector fields.

Dephormer can work with one single image, but usually two images are used. Marks are inverted to calculate the second image vector field.

### After the vector field creation, images are rendered.
Each pixel will follow the vector path.

To prevent "Black Holes" (zones with no final pixels), each new frame is drawn over the previous one. Even so, tweaking Render Options is sometimes necessary to minimize artifacts.

### Finally, the two sets of images (in case there are two original images) are blended.
***
Render is threaded and can be cancelled at any time.

A non-threaded low-quality **Preview** with ten frames can be activated. Must be deactivated to continue editing.

Render only occurs where the two images overlap. When you move or resize images, you can notice that **Render Box** resizes to avoid empty zones.