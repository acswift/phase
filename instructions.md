
<!-- vim: set foldmethod=marker fmr=###,--- :-->

*[version française](instructions-fr.md)*

# Create Your Own Effects

A Phase color map replaces the color of each pixel with a new value from a **look-up table** ([abbreviated as LUT](https://aftershoot.com/blog/lut/)).

Phase uses `.cube` files, the most common LUT format.

---

### Create Your Effect in Photoshop

1. download [color-map.psd](color-map.psd)

<p align="center">
<img src="images/color-map.png" alt="color-map.psd" height="300">
</p>

2. replace the sample image (optional)  
   *for licensing reasons, a visual defect has been introduced*
3. use an adjustment layer to create your effect  
   - Black & White, Channel Mixer, Color Balance, Color Lookup, Curves, Exposure, Gradient Map, Hue/Saturation, Invert, Levels, Photo Filter, Posterize, Selective Color, Threshold or Vibrance  
   - choose the desired blending mode
4. hide or delete unused adjustment layers
5. go to menu **File › Export › Color Lookup Tables…**
   - grid points: `64 / high`  
   - formats: `cube`

**Paste the `.cube` file into Phase settings.**

<details><summary>Additional Details</summary><br>

Phase uses the `Display P3` color space. In Photoshop:
- Edit › Convert to Profile… › `Display P3`

To export a `.cube` file, the Photoshop file must contain *only* two visible layers:
- a background layer
- an adjustment layer

To convert a regular layer into a background layer:
- Layer › New › Background from Layer

</details>

---
### Pasting a `.cube` File into Phase Settings

To transfer the `.cube` file from your computer to your phone:
- text yourself the file
- email yourself the file
- save the file in iCloud then copy it from the iPhone Files app

Once you've transferred it to your iPhone:
1. long-press the file on your iPhone and select "Copy"
2. in Phase settings, long-press a color map or empty slot and select "Allow Paste"
3. tap the new color map to rename it

---
### Create a Color Map PNG (optional)

*macOS only — for experienced Terminal users*

The color maps found on this site include preview images:

![Yellow color map preview](color-maps/yellow.png)

To give *your* color map a preview image, use the included Python script `embed-lut.py`.

Download the following files *(look for the download ↓ button at the top right)*:
- [aqua.psd](source-files/psd/aqua.psd)
- [embed-lut.py](embed-lut.py)


Open `aqua.psd` in Photoshop and:
1. go to menu **File › File Info…**  
   - `Document Title`: the color map's English name (16 chars max.)
   - `Author`: the color map's French name (optional)
2. in the Properties panel, replace the `aqua` LUT with your own `.cube` file
3. menu File › Save As…, format PNG, with **Include Color Profile** checked  
   (using "Export" removes the color map's name)

You will need the saved PNG image in the next step.

To embed the `.cube` in the PNG, open Terminal and:
1. type `python3 -I ` (with a space at the end)
2. drag these onto the Terminal window, in this order:
   - `embed-lut.py`
   - the `PNG` you saved above
   - the `.cube` file you exported
3. press return in Terminal

The finished color map will appear with the original PNG, with `.lut` added to its name.

*Note: modifying the final PNG in Photoshop will remove its color map information*

---
### Other `.cube` Files

Many websites provide free LUT files:
- [freepresets.com](https://www.freepresets.com/product-category/free-luts-color-lookup-table/)
- [giggster.com](https://giggster.com/guide/free-luts/)

Most `.cube` files will work with Phase — see above for how to copy them to Phase settings.

---

*[Return to main page](https://github.com/acswift/phase)*
