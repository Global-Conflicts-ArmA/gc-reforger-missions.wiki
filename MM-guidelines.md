This page contains some guidelines relating to mission making, it is not a complete list.

### Images

When adding new images (such as preview images for mission headers), you should consider the following:
- Do not do this unnecessarily. It is okay if you add a special preview image for a special mission, or add one that you will use many times, but **you should not add images with every new mission** as they consume a lot of space, which increases upload duration.
- Keep the **resolution as low as possible**. You do not need a 1080p image as scenario pictures only make up a small portion of the screen (at 1440p, only ~950x600 pixels), and are only displayed for a couple of seconds.
- **Do not delete the original** image from the mod, and **import a JPG**, not a PNG. The original image is required for publishing, and should be a JPG for reduced size.
- Make sure image **width and height are divisible by 4**. This is a requirement for DXT compression, without which EDDS file size is going to be significantly larger.
- Make sure to **reimport the image in "To sRGB" colorspace.** This is possible in the import settings on the right, and ensures the image is displayed in the correct colorspace ingame - otherwise, its colors will look off (e. g. unnaturally bright).
- To give a rough order of magnitude, preview images (jpg + edds combined) should usually **not be much larger than a couple hundred KB**.
- If the image is **commonly useful**, like for example for all missions using a certain faction, consider adding it to the public GlobalConflictsMissions/UI/Textures/MissionLoadingScreens/ folder instead.