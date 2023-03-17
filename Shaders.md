
### Thanks to [PhilsComputerLab] and to John Novak for their great help.

# Introduction

A shader is a computer program that calculates the appropriate levels of light, darkness, and color during the rendering of a 3D scene - a process known as shading. Shaders have evolved to perform a variety of specialized functions in computer graphics special effects and video post-processing, as well as general-purpose computing on graphics processing units. -- [[Wikipedia]]

Using shaders with DOSBox Staging will basically allow users to add scanlines, screen-curvature effect and so forth for the picture to look like on a [CRT screen] from the DOS era.

Screenshots provided below reflect integrated shaders bundled with DOSBox Staging. The following settings have been used:

```ini
output   = openglnb
machine  = svga_s3
glshader = crt\<name of shader>
```

**Note**: you can just use `output = opengl`. In any case, it makes zero difference as pretty much all shaders handle both `opengl` and `openglnb` under the hood and ensure the output is 100% identical regardless of which one is set.

For beginners or if you're unsure which one to try first, `easymode`and `fakelottes` are solid choices. Some extra comment might help as well:

- `fakelottes` on 4K display, either single- or double-scanned
- `aperture` for single-scanned pre-VGA output on 1080p
- **NO** CRT shader for line-doubled 320x200 VGA or anything above that on 1080p (stick to the default `sharp` shader)

---

**Note**: shaders with `retina` in their names are for 4k resolution. John Novak created them for use on a Macbook with a 4k screen.

**Right-click on images and **open in new tab** to get the full resolution version.**

| Shader | EGA | VGA |
|  :---  | :---: | :---: |
| `sharp` (default) | ![default_zak] | ![default_indy4]
| `aperture` | ![aperture_zak] | ![aperture_indy4]
| `caligari` | ![caligari_zak] | ![caligari_indy4]
| `crt-aperture ega-lores-retina` | ![crt-aperture ega-lores-retina_zak] | ![crt-aperture ega-lores-retina_indy4]
| `crt-aperture vga-retina` | ![crt-aperture vga-retina_zak] | ![crt-aperture vga-retina_indy4]
| `easymode` | ![easymode_zak] | ![easymode_indy4]
| `easymode tweaked` | ![easymode tweaked_zak] | ![easymode tweaked_indy4]
| `fakelottes` | ![fakelottes_zak] | ![fakelottes_indy4]
| `fakelottes tweaked` | ![fakelottes tweaked_zak] | ![fakelottes tweaked_indy4]
| `geom` | ![geom_zak] | ![geom_indy4]
| `geom tweaked` | ![geom tweaked_zak] | ![geom tweaked_indy4]
| `hyllian` | ![hyllian_zak] | ![hyllian_indy4]
| `hyllian-updated` | ![hyllian-updated_zak] | ![hyllian-updated_indy4]
| `lottes` | ![lottes_zak] | ![lottes_indy4]
| `lottes-fast` | ![lottes-fast_zak] | ![lottes-fast_indy4]
| `lottes-fast subtlegain` | ![lottes-fast subtlegain_zak] | ![lottes-fast subtlegain_indy4]
| `lottes tweaked` | ![lottes tweaked_zak] | ![lottes tweaked_indy4]
| `mattias` | ![mattias_zak] | ![mattias_indy4]
| `pi` | ![pi_zak] | ![pi_indy4]
| `pi-vertical` | ![pi-vertical_zak] | ![pi-vertical_indy4]
| `yee64` | ![yee64_zak] | ![yee64_indy4]
| `yeetron` | ![yeetron_zak] | ![yeetron_indy4]
| `zfast` | ![zfast_zak] | ![zfast_indy4]
| `zfast-composite` | ![zfast-composite_zak] | ![zfast-composite_indy4]

[[Top]]

---

[CRT screen]: https://en.wikipedia.org/wiki/Cathode-ray_tube
[PhilsComputerLab]: https://www.philscomputerlab.com/
[Top]: Shaders
[Wikipedia]: https://en.wikipedia.org/wiki/Shader

[default_indy4]: https://user-images.githubusercontent.com/8100500/225897478-706c1815-5736-40af-a702-cd34e98b0187.jpg
[default_zak]: https://user-images.githubusercontent.com/8100500/225897487-b6207694-74d9-445a-a027-4fc16f7bdee1.jpg
[aperture_indy4]: https://user-images.githubusercontent.com/8100500/225610295-82519c7e-8119-483c-84af-d8aa4aca0f64.png
[aperture_zak]: https://user-images.githubusercontent.com/8100500/225609942-9ebbadeb-d282-4d3d-bd1b-f6ac603b6ab8.jpg
[caligari_zak]: https://user-images.githubusercontent.com/8100500/225611607-34b6b750-2f40-4d30-83cb-7b17a8241a00.jpg
[caligari_indy4]: https://user-images.githubusercontent.com/8100500/225611840-0114cee7-43df-4457-b048-8f60f5b8c400.png
[crt-aperture ega-lores-retina_indy4]: https://user-images.githubusercontent.com/8100500/225612863-6611cfaf-ef09-4f6d-971d-649c8fef35d4.jpg
[crt-aperture ega-lores-retina_zak]: https://user-images.githubusercontent.com/8100500/225612481-2b1e7751-944e-4a81-b783-f9ab41483724.jpg
[crt-aperture vga-retina_indy4]: https://user-images.githubusercontent.com/8100500/225613811-1598ec50-4939-4608-a4e8-aee058db4074.jpg
[crt-aperture vga-retina_zak]: https://user-images.githubusercontent.com/8100500/225613635-c58e6ab2-423c-4781-b198-767f355a27b4.jpg
[easymode_indy4]: https://user-images.githubusercontent.com/8100500/225614071-e2ba32a2-d122-4d87-ba8a-d2b624a0ef21.png
[easymode_zak]: https://user-images.githubusercontent.com/8100500/225613950-a19ee91e-0ebb-43be-9270-331f6c49d2ab.jpg
[easymode tweaked_indy4]: https://user-images.githubusercontent.com/8100500/225614212-698735a7-0b03-4934-aa52-3897eee535de.png
[easymode tweaked_zak]: https://user-images.githubusercontent.com/8100500/225614185-e1316155-afa6-40f7-81db-f9c68fa1c8ac.jpg
[fakelottes_indy4]: https://user-images.githubusercontent.com/8100500/225614457-436b7011-1ed8-45be-a2b5-889a7a0bfaa3.png
[fakelottes_zak]: https://user-images.githubusercontent.com/8100500/225614425-c7d1205d-61d0-465c-b94d-85c6b4b5e9c9.jpg
[fakelottes tweaked_indy4]: https://user-images.githubusercontent.com/8100500/225614817-5a04575a-529b-4b8e-a345-1639d5cbeb08.png
[fakelottes tweaked_zak]: https://user-images.githubusercontent.com/8100500/225614795-6f0e5f99-80ec-44cd-9a37-fbb293e5da89.jpg
[geom_indy4]: https://user-images.githubusercontent.com/8100500/225615420-bb588add-2814-4ea4-b857-7fa995c419f6.jpg
[geom_zak]: https://user-images.githubusercontent.com/8100500/225615335-3465f54b-9432-4f8c-b05d-2e5fd6bfa3ed.jpg
[geom tweaked_indy4]: https://user-images.githubusercontent.com/8100500/225615644-35bbf2f0-6fa2-41c1-94eb-658c991dbeb3.jpg
[geom tweaked_zak]: https://user-images.githubusercontent.com/8100500/225615631-54d94f67-8711-4981-8204-7588f23356b3.jpg
[hyllian_indy4]: https://user-images.githubusercontent.com/8100500/225615808-fc455c71-408c-4cde-b6a1-d00319debd85.png
[hyllian_zak]: https://user-images.githubusercontent.com/8100500/225615782-9b20dc26-7b6f-4762-a3f3-74c971047113.jpg
[hyllian-updated_indy4]: https://user-images.githubusercontent.com/8100500/225616473-36d897fa-0d4a-4925-b922-7565146b97fc.png
[hyllian-updated_zak]: https://user-images.githubusercontent.com/8100500/225616301-a94fbcd2-b2b6-4ead-b852-e1ce46ff4247.jpg
[lottes_indy4]: https://user-images.githubusercontent.com/8100500/225616583-f81aa1ca-85cc-41d5-ab76-eeafcb3d249b.jpg
[lottes_zak]: https://user-images.githubusercontent.com/8100500/225616604-77c09185-f30f-4667-af6d-89a2fd708b7b.jpg
[lottes-fast_indy4]: https://user-images.githubusercontent.com/8100500/225616987-7879d3fe-c562-4a69-a7bf-1e0b29d364e4.jpg
[lottes-fast_zak]: https://user-images.githubusercontent.com/8100500/225617027-87597884-7601-45ea-8e35-298d1c6ac87b.jpg
[lottes-fast subtlegain_indy4]: https://user-images.githubusercontent.com/8100500/225617380-c7aefc64-c510-40f7-9762-54b34359f078.png
[lottes-fast subtlegain_zak]: https://user-images.githubusercontent.com/8100500/225617261-d2c7104f-89fd-4ddc-910d-7d47aa01b2e8.jpg
[lottes tweaked_indy4]: https://user-images.githubusercontent.com/8100500/225616806-8f9a48f5-6829-437b-be8a-6630c0b94c77.jpg
[lottes tweaked_zak]: https://user-images.githubusercontent.com/8100500/225616788-871e29b0-19bc-43f7-abf1-96bf27beb7da.jpg
[mattias_indy4]: https://user-images.githubusercontent.com/8100500/225617611-d60cb452-60de-4149-9266-f315e9d9ad3a.jpg
[mattias_zak]: https://user-images.githubusercontent.com/8100500/225617702-3dfef9e4-1d9d-4b7f-bdd3-4b3bd3a73e3e.jpg
[pi_indy4]: https://user-images.githubusercontent.com/8100500/225617919-c4f5ee36-88bb-4d7f-a2dc-f6cd48d09d85.png
[pi_zak]: https://user-images.githubusercontent.com/8100500/225617809-e72249cf-3adf-427e-8cd8-f46bcea53180.jpg
[pi-vertical_indy4]: https://user-images.githubusercontent.com/8100500/225618029-8c2dc33e-ae57-4434-a6f3-3ab9a989444d.png
[pi-vertical_zak]: https://user-images.githubusercontent.com/8100500/225618109-a0035ffc-82ea-423b-9dbc-67b589bc7843.jpg
[yee64_indy4]: https://user-images.githubusercontent.com/8100500/225618297-6ccf1ed4-0090-4ddd-bc90-b477cd1fff55.png
[yee64_zak]: https://user-images.githubusercontent.com/8100500/225618190-9606791b-c1d6-49b2-b414-567e202946e3.jpg
[yeetron_indy4]: https://user-images.githubusercontent.com/8100500/225618389-581c25f8-a693-4f5c-ad91-9061ee06d2e7.png
[yeetron_zak]: https://user-images.githubusercontent.com/8100500/225897363-ad8112f7-608f-4527-a484-4c257069a871.jpg
[zfast_indy4]: https://user-images.githubusercontent.com/8100500/225618634-73f7afa0-91f8-43f3-aeb6-82949abe9852.png
[zfast_zak]: https://user-images.githubusercontent.com/8100500/225618709-f1c57d50-4266-4b48-a077-2aa48175f2e3.jpg
[zfast-composite_indy4]: https://user-images.githubusercontent.com/8100500/225618977-eabc3fd8-99e1-456c-afcd-102668f98eaf.png
[zfast-composite_zak]: https://user-images.githubusercontent.com/8100500/225618844-6d46e04e-c5e0-48b7-8156-2ca9b99128c7.jpg