### SEGMENTS
The last added method is the first listed, just because it's the most reliable.

It's a segment-based algorithm.

Image boundaries are fixed (0 length vectors) and additional **Marks** are placed on each corner. This is done because with this algorithm every pixel must be surrounded by segments.

A web of non-crossed, least-length segments are created between **Marks**.

These segments are translated as [weighted](https://en.wikipedia.org/wiki/Inverse_distance_weighting) vectors  on the vector field.

Next, all other vectors are calculated (inverse distance weighting) using top-left-right-bottom boundaries.

Since it's the slowest algorithm, preview has the worst quality.

### All other methods are point-based.
Names are based on vector strength.
#### CONSTANT
**Marks**/vectors affects the entire space with constant strength.

#### SMOOTH
Vector strength is distance-based, following an inverse [logistic](https://en.wikipedia.org/wiki/Logistic_function) curve bounded between 0 and **Range**.

Curves can be seen using **CONTROL** key.

#### LINEAR
Vector strength is distance-based, following a [line](https://en.wikipedia.org/wiki/Linearity) with maximum at distance 0 and 0 strength at **Range**.

#### When choosing **AUTO** options **Range** is calculated as 6 * Mark length (for **SMOOTH**) and 3 * Mark length (for **LINEAR**).

#### MANUAL options allow the user to define Marks Range.
***
### On every point-based method, 3 different ways can be used to calculate vector field:
* **WEIGHT** - At every pixel, every Marks are [distance weighted](https://en.wikipedia.org/wiki/Inverse_distance_weighting).
* **MAX** - Every Marks are added, but vector length equals the maximum vector length applied.
* **SUM** - Every Marks are added.
