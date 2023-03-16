WIP

thanks to [PhilsComputerLab] and @JohnNovak for their great help in getting this section up-to-date.

---
# Introduction

A shader is a computer program that calculates the appropriate levels of light, darkness, and color during the rendering of a 3D scene - a process known as shading. Shaders have evolved to perform a variety of specialized functions in computer graphics special effects and video post-processing, as well as general-purpose computing on graphics processing units. -- [[Wikipedia]]

Using shaders with DOSBox Staging will basically allow users to add scanlines, screen-curvature effect and so forth for the picture to look like the image quality you got on a [CRT screen] from the DOS era.

Screenshots provided below are all integrated shaders bundled with DOSBox Staging. The following settings have been used:

```ini
output   = openglnb
machine  = svga_s3
glshader = crt\<name of shader>
```

**Note**: you can just use `output = opengl`. In any case, it makes zero difference as pretty much all shaders handle both `opengl` and `openglnb` under the hood and ensure the output is 100% identical regardless of which one is set.

For beginners or users unsure of which one to pick first, `easymode`and `fakelottes` are solid choices. Yet some extra comment might help as well to guide your choice.

- `fakelottes` on 4K display, either single- or double-scanned
- `aperture` for single-scanned pre-VGA output on 1080p
- **NO** CRT shader for line-doubled 320x200 VGA or anything above that on 1080p (so just use the default `sharp` shader)


those tweaked shaders i posted above with "retina" in their names are for 4k res; i created them for use on my macbook with a 4k screen. i also have 1080p variants, and these will be showcased in my upcoming PC compatibles shader article (part 1 was the amiga). the situation is a lot trickier on 1080p to avoid artifacts, you need to tweak things differently and use specific scaling factors when the scanlines get denser (e.g. 640x480 and proper double-scanned VGA emulation, which is 640x400 technically)

---

| Shader | EGA | VGA | Comments  |
|  :---  | :---: | :---: | :---  |
| `aperture` | ![aperture_zak] | ![aperture_indy4]

[[Top]]

---

[CRT screen]: https://en.wikipedia.org/wiki/Cathode-ray_tube
[PhilsComputerLab]: https://www.philscomputerlab.com/
[Top]: Shaders
[Wikipedia]: https://en.wikipedia.org/wiki/Shader

[aperture_indy4]: https://user-images.githubusercontent.com/8100500/225610295-82519c7e-8119-483c-84af-d8aa4aca0f64.png
[aperture_zak]: https://user-images.githubusercontent.com/8100500/225609942-9ebbadeb-d282-4d3d-bd1b-f6ac603b6ab8.jpg
