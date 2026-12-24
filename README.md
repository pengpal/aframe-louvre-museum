# Louvre Museum in A-Frame

A 3D scene of the Louvre courtyard on a snowy night. I built it in 2020 with [A-Frame](https://aframe.io/), using basic shapes and a few image textures.

![The Louvre courtyard at night with the glass pyramid, lit windows and falling snow](preview.png)

## Look around

- Drag to turn the camera.
- Use W, A, S and D to move.
- Press the VR button to open it full screen or in a headset.

## Run it

The page loads images, so open it through a local server. With Python 3:

```sh
git clone https://github.com/pengpal/aframe-louvre-museum.git
cd aframe-louvre-museum
python3 -m http.server
```

Then open `http://localhost:8000`. You need an internet connection because A-Frame loads from its website.
