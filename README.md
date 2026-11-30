
<!-- vim: set foldmethod=marker fmr=###,--- :-->

*[version française](README-FR.md)*


# Phase Color Maps

[Phase](https://apps.apple.com/app/phase-camera/id6759315010) is an iPhone camera app. This page provides additional color maps (effects), plus everything needed to make your own.

<details><summary>More about Phase</summary><br>

**Phase** is an iPhone camera app that takes a radically different approach to controlling the camera hardware.

Where most camera apps try to mimic "real" digital cameras in their interface, Phase embraces the touchscreen nature of the iPhone wholeheartedly.

It's made to be used rapidly, thoughtlessly, and to give you absolute control over the final image without being finicky or having a steep learning curve.

Handy sliders let you change the aspect ratio, brightness, zoom, saturation etc. without having to navigate through complex menus.

And, Phase offers an array of built-in effects. **This page** exists to help you add even more effects and even to create your own!

> [Check out Phase on the App Store](https://apps.apple.com/app/phase-camera/id6759315010)

<p align="center">
  <img src="images/main-capture.png" width="425" alt="Main interface of Phase camera app">
</p>

---

</details>

Phase color maps are LUTs ([Look-Up Tables](https://aftershoot.com/blog/lut/)).

A LUT simply replaces the original color of each pixel with a new color from a (look-up) table of new values.

Depending on how far away the new values are from the old values, a LUT can have a subtle or dramatic effect.

There are several file formats used for LUTs — Phase uses `.cube` files.

> See also [create your own color map](instructions.md)

You can change which color map is active by long-pressing the effects button at the bottom of the screen.

This menu will be shown:

<p align="center">
  <img src="images/menu-capture.png" width="300" alt="Effects menu of Phase camera app">
</p>

---
### Available Color Maps:

![Phase settings, with the list of color maps](images/settings-capture.png)

The PNG images below contain an embedded `.cube` file.

To add one of them to Phase:
- long-press an image below and select "Copy"
- long-press in Phase settings and select "Allow Paste"  
  (you can paste on an existing color map to replace it)

> Changing the blending mode in Phase settings will create different effects

---
*Left: original photo · right: color map*

##### 3 Strip

![](color-maps/3-strip.png "Copy this image, then paste into Phase settings.")

---
##### Alien

![](color-maps/alien.png "Copy this image, then paste into Phase settings.")

---
##### Black & White

![](color-maps/black-white.png "Copy this image, then paste into Phase settings.")

---
##### Bright Life

![](color-maps/bright-life.png "Copy this image, then paste into Phase settings.")

---
##### Color 400

![](color-maps/color-400.png "Copy this image, then paste into Phase settings.")

---
##### FE2F3

![](color-maps/fe2f3.png "Copy this image, then paste into Phase settings.")

---
##### Heat Map

![](color-maps/heat-map.png "Copy this image, then paste into Phase settings.")

---
##### Lomographic

![](color-maps/lomographic.png "Copy this image, then paste into Phase settings.")

---
##### Lush Life

![](color-maps/lush-life.png "Copy this image, then paste into Phase settings.")

---
##### Monochrome

![](color-maps/monochrome.png "Copy this image, then paste into Phase settings.")

---
##### Moody Film

![](color-maps/moody-film.png "Copy this image, then paste into Phase settings.")

---
##### Moody Stock

![](color-maps/moody-stock.png "Copy this image, then paste into Phase settings.")

---
##### Orange Teal

![](color-maps/orange-teal.png "Copy this image, then paste into Phase settings.")

---
##### Portra 400

![](color-maps/portra-400.png "Copy this image, then paste into Phase settings.")

---
##### Roadrunner

![](color-maps/roadrunner.png "Copy this image, then paste into Phase settings.")

---
##### Sea Breeze

![](color-maps/sea-breeze.png "Copy this image, then paste into Phase settings.")

---
##### Spectrum

![](color-maps/spectrum.png "Copy this image, then paste into Phase settings.")

---
##### Yellow

![](color-maps/yellow.png "Copy this image, then paste into Phase settings.")

---
### License

The color maps, Photoshop files and instructions are licensed under [CC BY 4.0](LICENSE): you may use, change and share them, commercially or not, as long as you credit Phase. The script [embed-lut.py](embed-lut.py) is under the MIT license, written out at the top of the file.

Two exceptions keep their own terms:
- the sample photos, licensed from [Vecteezy](https://www.vecteezy.com)
- the LUTs some color maps are based on, credited in [source-files](source-files/README.md)

---

> See also [create your own color map](instructions.md)
