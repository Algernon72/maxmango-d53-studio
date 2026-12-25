# Maxmango D53 Filter Studio

[**Open Filter Studio**](https://algernon72.github.io/maxmango-d53-studio/)

Build a D53 camera profile in your browser. Preview 36 filters on your own photo, fine-tune the colors, and export a `camera.pro` file. Your photos stay on your device.

[![D53 Filter Studio showing the Instant Photo filter on a dachshund portrait, with six 1970s previews, RGB curves and camera settings](./d53-studio.png)](./d53-studio.png)

## Try the look above

1. Click **Open photo** and choose a JPEG or PNG.
2. Select **1970s** in the filter library, then choose **Instant Photo** for creamy whites and low contrast. Toggle **Original photo** to compare.
3. Open **Fine adjustments** and adjust **Black lift** to soften or deepen the shadows. For more control, choose a channel under **RGB curves**. Click to add a point, drag to move it, or right-click to remove it.
4. Enter a profile name and click **Save a copy**. Find it later under **My profiles** in the same browser.

## Work with camera profiles

Use **Import .pro** to start from an existing D53 profile. Keep a backup of the original before replacing it.

**Export camera.pro** downloads the camera settings, RGB matrix and resulting curves. The file omits the individual curve control points. Save a browser copy if you want to edit those points later.

The preview simulates the RGB matrix and curves. Colors may look different on the camera.

## Run offline

Download [index.html](./index.html) and open it in a modern browser. The editor runs entirely in that file.
