<div align="center">

<img src="icon.svg" alt="" width="112">

# Louvre Museum in A-Frame

A 3D scene of the Louvre courtyard on a snowy night.

`A-Frame 1.0` `WebVR` `HTML`

[Walk around it](https://pengpal.github.io/aframe-louvre-museum/)

</div>

<img src="preview.png" alt="The Louvre courtyard at night with the glass pyramid, lit windows and falling snow" width="100%">

We built it by hand in 2020 from basic shapes and a few image textures, with no 3D models.

## Quick start

The page loads images, so open it through a local server. With Python 3:

```sh
git clone https://github.com/pengpal/aframe-louvre-museum.git
cd aframe-louvre-museum
python3 -m http.server
```

Then open `http://localhost:8000`.

## Controls

- Drag to turn the camera.
- Use W, A, S and D to move.
- Press the VR button to open it full screen or in a headset.

## How it works

The whole scene is one HTML file. The buildings and windows are 495 boxes and the roofs and pyramid use 51 triangles, each placed by its own coordinates:

```html
<!-- หิมะ (snow) -->
<a-entity particle-system="preset: snow; color: #d6d7db; particleCount: 5000"></a-entity>

<!-- หน้าต่างชั้นหนึ่ง (first-floor windows) -->
<a-box position="-32 -2 -16.2" scale="1 3 1" color="#fb9c3d"></a-box>
<a-box position="-30 -2 -16.2" scale="1 3 1" color="#fb9c3d"></a-box>
```

Lit windows are orange boxes and dark ones are grey. The snow is 5,000 particles from [aframe-particle-system-component](https://www.npmjs.com/package/aframe-particle-system-component).

## Known issues

- It needs an internet connection, because A-Frame loads from its website.

## Team

[@pengpal](https://github.com/pengpal), [@chayanpx](https://github.com/chayanpx), [@JubjangDevper](https://github.com/JubjangDevper), [@fordntp](https://github.com/fordntp)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/aframe-louvre-museum-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/aframe-louvre-museum-dark.svg" alt="Back to pengpal's profile"></a>
