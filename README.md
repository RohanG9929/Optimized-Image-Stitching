# Optimized Image Stitching

Joins two overlapping photos into one wide image and blends away the seam between them.

### [Project page](https://rohang9929.github.io/image-stitching/)

| Left | Right |
|---|---|
| <img src="https://user-images.githubusercontent.com/103215628/205971675-8a832ef4-e7b8-4049-81b6-a392043ad7c8.jpg" width="240" alt="First photo"> | <img src="https://user-images.githubusercontent.com/103215628/205971698-eb23e6c1-307f-4eae-af4d-961d27ffb842.jpg" width="240" alt="Second photo"> |

**Result**

<img src="https://user-images.githubusercontent.com/103215628/205971705-df6fa842-54d9-44dd-9ca6-e8426ec4b67a.jpg" width="500" alt="The two photos stitched together">

## How it works

1. Find SIFT features in both photos.
2. Match them with FLANN and drop the uncertain ones with Lowe's ratio test.
3. Compute a homography with RANSAC and warp the right photo to line up with the left.
4. Blend the overlap with weights that change across it, which removes the visible seam.
5. Straighten the edges left uneven by the warp.

## Run it

```bash
pip install "numpy<2" "opencv-python<4.11" imutils matplotlib jupyter
jupyter notebook optimisedStitching.ipynb
```

To stitch your own photos, change the two `cv.imread` paths in the notebook. The result is saved to `Images/stitched/`. Tested with Python 3.11.
