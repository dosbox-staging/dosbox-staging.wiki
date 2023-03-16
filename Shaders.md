WIP

thanks to PhilsComputerLab and John Novak

These screenshots are all the integrated shaders with the following settings:
output              = openglnb
machine            = svga_s3
glshader           = crt\name of shader
4K resolution

For the 200p EGA fat scanlike look I feel that easymode and fakelottes are again solid choices. So both of these shaders could be a good recommendation for beginners?
 i'd go with crt/fakelottes on 4K, either single or double scanned
- crt/aperture for single-scanned pre-VGA output on 1080p
- NO CRT shader for line-doubled 320x200 VGA or anything above that on 1080p (so just use the default sharp shader)

you can just use output = opengl. in any case, it makes zero difference as pretty much all shaders handle both opengl and openglnb under the hood and ensure the output is 100% identical regardless of which one is set.

those tweaked shaders i posted above with "retina" in their names are for 4k res; i created them for use on my macbook with a 4k screen. i also have 1080p variants, and these will be showcased in my upcoming PC compatibles shader article (part 1 was the amiga). the situation is a lot trickier on 1080p to avoid artifacts, you need to tweak things differently and use specific scaling factors when the scanlines get denser (e.g. 640x480 and proper double-scanned VGA emulation, which is 640x400 technically)

# Note in case of issue

Keep in mind that if you decide to pick a specific keyboard layout (e.g. `keyboardlayout = de`) instead of `auto`, keys will be interpreted as expected in the _selected language_.

For instance, the number `1` or the letter `a` from a French keyboard (AZERTY) can be wrongly interpreted as other characters by some game/application working only in English (QWERTY). The `capslock` or `numlock` commands can be handy in this specific case. But in general in case of issue make sure your layout is not confusing the game/application by sending the wrong characters.

<details>
  <summary>Click for examples</summary>

## Examples

**Sid Meier's Civilization**

`AUTOTYPE` will select VGA, mouse and MT-32 with the following sequence (`keyboardlayout = auto`):

```console
AUTOTYPE -w 0.5 -p 0.3 1 6 1
```

On a French keyboard layout (`keyboardlayout = fr`) use that sequence instead:
```console
AUTOTYPE -w 0.5 -p 0.3 capslock 1 6 1
```

**Eye of the Beholder I**

`AUTOTYPE` will select VGA, Adlib and mouse (`keyboardlayout = auto`):

```console
AUTOTYPE -w 1.0 -p 2.0 4 1 y
```

On a German keyboard layout (`keyboardlayout = de`) use that sequence instead (thanks @Max833):
```console
AUTOTYPE -w 1.0 -p 2.0 4 1 z
```

</details>

---

**Note**: the following list is not exhaustive hence feel free to participate by adding more games. 

`Ctrl+F` comes in handy to search for specific title(s).

| Game  | Version | Screenshot | Comments  | AUTOTYPE arguments <br> `keyboardlayout=auto` |
| :---  |  :---:  |     ---    |   :---    | :--- |
| 4D Sports Boxing | 💾 | ![4D Sports Boxing] | Skip crack  | `-w 1 y` |
| 688 Attack Sub | 💾 | ![688 Attack Sub] | Select VGA and Adlib | `-w 1 4 1` |
| AD&D DragonStrike | 💾 | ![AD&D DragonStrike] | Select VGA | `-w 1.5 4` |
| Arkanoid Revenge of Doh | 💾 | ![Arkanoid Revenge of Doh] | Confirm controls | `-w 1 n` |
| Astérix & Obélix | 💾 | ![Astérix & Obélix] | Skip intro | `-w 3 -p 2.5 enter enter enter enter , enter` |
| BattleTech: The Crescent Hawk's Inception | 💾 | ![BattleTech: The Crescent Hawk's Inception] | Select Tandy, HDD, Start | `-w 1 2 3 3` |
| Blake Stone: Aliens of Gold | 💾 | ![Blake Stone: Aliens of Gold] | Skip logos | `-w .3 -p 2 enter enter enter enter enter enter` |
| Blake Stone: Planet Strike | 💾 | ![Blake Stone: Planet Strike] | Skip logos | `-w .3 -p 2 enter enter enter enter enter enter` |
| California Games II | 💾 | ![California Games II] | Select VGA | `-w 1 4` |
| Chip's Challenge | 💾 | ![Chip's Challenge] | Select VGA, MT-32 and Keyboard | `-w 1 4 a k enter` |
| Countdown | 💾 | ![Countdown] | Select Mouse, SoundBlaster, 220H and IRQ-7 | `-w 1 1 4 2 4` |
| Crime Wave | 💾 | ![Crime Wave] | Bypass protection | `-w 1 enter enter` |
| Crusader: No Remorse | 💿 | ![Crusader: No Remorse] | Skip intro | `-w 4 -p 2 enter enter` |
| Disney's Aladdin | 💾 💿 | ![Disney's Aladdin] | Bypass protection | `-w 0.5 enter` |
| Disney's Beauty and the Beast | 💾 | ![Disney's Beauty and the Beast] | Select Start | `-w 1.5 f1` |
| Disney's Lion King | 💾 💿 | ![Disney's Lion King] | Bypass protection | `-w 2.5 enter` |
| DuckTales: The Quest for Gold | 💾 | ![DuckTales: The Quest for Gold] | Skip crack, select Keyboard | `-w 1 enter n` |
| Earthworm Jim | 💿 | ![Earthworm Jim] | Select VGA | `-w 1 2` |
| Elite Plus | 💾 | ![Elite Plus] | Select MT-32, VGA and bypass protection | `-w 1 r m 1 1 enter` |
| Epic Pinball | 💾 | ![Epic Pinball] | Skip intro | `-w 2.15 -p .6 enter enter` |
| Eye of the Beholder I | 💾 | ![Eye of the Beholder I] | Select VGA, Adlib and mouse  | `-w 0.1 -p 0.1 4 1 y`  |
| F-117A Nighthawk Stealth Fighter 2.0 | 💾 | ![F-117A Nighthawk Stealth Fighter 2.0] |   | `-w 2 -p 0.5 n 3` |
| F-19 Stealth Fighter | 💾 | ![F-19 Stealth Fighter] |   | `-w 1 n 1` |
| Fascination | 💾 | ![Fascination] |   | `-w 3 -p 1 enter enter` |
| Fire Power | 💾 | ![Fire Power] | Select EGA | `-w 1 -p 0.5 e` |
| Frontier: Elite II | 💾 | ![Frontier: Elite II] | Skip crack, select MT-32 | `-w 3 enter 1` |
| Hitchhiker's Guide to the Galaxy, The | 💾 | ![Hitchhiker's Guide to the Galaxy] | Select Color | `-w 1 y` |
| Jill of the Jungle | 💾 | ![Jill of the Jungle] | ⬅️ settings for each episode: `Jill1.exe`/`Jill2.exe`/`Jill3.exe` | `-w 1 enter` |
| Jimmy White's Whirlwind Snooker | 💾 | ![Jimmy White's Whirlwind Snooker] |   | `-w 1 2 2 2` |
| Leisure Suit Larry II | 💾 | ![Leisure Suit Larry II] |   | `-w 1 -p 0.3 0 7 2 4 enter` |
| KGB / Conspiracy | 💿 | ![KGB] | Set `cycles=26800` <br> Skip intro | `-w 2.8 -p 0.8 esc , enter , , , enter enter` |
| Lightspeed | 💾 | ![Lightspeed] |   | `-w 1 1 5` |
| Lost Dutchman Mine | 💾 | ![Lost Dutchman Mine] |   | `-w 1 4` |
| M1 Tank Platoon | 💾 | ![M1 Tank Platoon] |   | `-w 1 5 3 2 n` |
| Megaman | 💾 | ![Megaman] | VGA, No Joystick, start. **F10** to exit. | `-w 1 right right down down down down right down enter space` |
| Megaman III | 💾 | ![Megaman III] | EGA, No Joystick, start. **F10** to exit. | `-w 1 right down down down down right down enter space space space space` |
| Mystic Towers | 💾 | ![Mystic Towers] |   | `-w 1.5 -p 1 1 1 1` |
| Panza Kick Boxing | 💾 | ![Panza Kick Boxing] |   | `-w 2 -p 0.5 f3 f6` |
| Predator 2 | 💾 | ![Predator 2] | Select Keyboard, MT-32, English, Start | `-w 2 -p 0.7 enter g s` |
| Prehistorik 2 | 💾 | ![Prehistorik 2] | Skip intro | `-w 4 -p 3 enter enter enter enter` |
| Quarantine | 💾 | ![Quarantine] | Bypass protection | `-w 6 -p 0.3 1 1 1 enter enter` |
| Realms | 💾 | ![Realms] |   | `-w 1 3 2 4` |
| Red Storm Rising | 💾 | ![Red Storm Rising] |   | `-w 1 n 4 4` |
| [Rise of the Triad: Dark War] | 💾 | ![Rise of the Triad:Dark War] | Skip logos | `-w 4 -p 1 enter enter enter` |
| Sid Meier's Civilization | 💾 | ![Civilization] | Select MT-32 or GM (via "sound patch") | `-w 1 -p 0.3 1 5 1` or `-w 1 -p 0.3 1 6 1` |
| Simpsons, The: Bart vs. the Space Mutants | 💾 | ![Bart vs Space Mutants] | Bypass protection. <br> Before `SIMPGAME.EXE %1` | `-w 7 -p 0.1 1 enter` |
| Stargunner | 💾 💿 | ![Stargunner] | From Stargunner folder run: `stargun /logo- /intro-` | `-w .5 -p .3 enter` |
| Street Rod 2: The Next Generation | 💾 | ![Street Rod 2: The Next Generation] |  | `-w 1 3 1` |
| Supaplex | 💾 | ![Supaplex] |  | `-w 10 0 0 0 enter` |
| Super Street Fighter II Turbo | 💾 | ![Super Street Fighter II Turbo] | Bypass protection | `-w 4 -p 1 g e n e s i s enter` |
| Sword of the Samurai | 💾 | ![Sword of the Samurai] |   | `-w 2 -p 1 enter n n 1 5` |
| Tetris Classic | 💾 | ![Tetris Classic] |   | `-w 1 1 1 0 enter` |
| Tyrian 2000 | 💿 | ![Tyrian 2000] | Skip intro | `-w 1.8 enter enter` |
| [Wolfenstein 3D] | 💾 | ![Wolfenstein3D] | Skip logos | `-w .6 -p 1 enter enter enter enter` |
| Wolfenstein 3D: Spear of Destiny | 💾 | ![Wolfenstein 3D: Spear of Destiny] | Skip logos | `-w 5 -p 1 enter enter enter` |
| Wolfenstein 3D: Spear of Destiny | 💿 | ![Wolfenstein 3D: Spear of Destiny] | Bypass protection | `-w 5.5 -p 0.1 j o s h u a enter` |

[[Top]]

---

[documentation]: https://github.com/dosbox-staging/dosbox-staging/blob/main/README
[Top]: AUTOTYPE-Candidates
[Rise of the Triad: Dark War]: Config-file-examples#rise-of-the-triad-dark-war
[section]: DOS-commands#AUTOTYPE
[Wolfenstein 3D]: Config-file-examples#wolfenstein-3d

[4D Sports Boxing]: https://user-images.githubusercontent.com/1557255/77862028-b2c96980-71cd-11ea-8661-c8de8b12162f.png
[688 Attack Sub]: https://user-images.githubusercontent.com/85445102/124204023-63fc3500-dade-11eb-9f16-1d34144246c9.png
[AD&D DragonStrike]: https://user-images.githubusercontent.com/1557255/77862032-b78e1d80-71cd-11ea-9d94-103fd71bce80.png
[Arkanoid Revenge of Doh]: https://user-images.githubusercontent.com/1557255/77862041-c8d72a00-71cd-11ea-8927-f863da7fbf92.png
[Astérix & Obélix]: https://user-images.githubusercontent.com/8100500/111141214-90b62c00-8583-11eb-99e9-7666a04dc4f3.png
[Bart vs Space Mutants]:https://user-images.githubusercontent.com/8100500/193402863-2d046c38-1794-4301-baa5-a7cb8c081c64.gif
[BattleTech: The Crescent Hawk's Inception]: https://user-images.githubusercontent.com/1557255/77862043-cc6ab100-71cd-11ea-9eab-7e943df9777b.png
[Blake Stone: Aliens of Gold]:https://user-images.githubusercontent.com/8100500/89769181-01343080-dafd-11ea-83ae-a1a93f1b97a2.png
[Blake Stone: Planet Strike]: https://user-images.githubusercontent.com/8100500/89769211-0b562f00-dafd-11ea-959d-7aaecc406e88.png
[California Games II]: https://user-images.githubusercontent.com/1557255/77862044-d1c7fb80-71cd-11ea-9c3a-b666464d2530.png
[Chip's Challenge]: https://user-images.githubusercontent.com/1557255/77862045-d55b8280-71cd-11ea-9c75-cc5d5816253b.png
[Civilization]: https://user-images.githubusercontent.com/1557255/77862124-49962600-71ce-11ea-84fe-5cab8afb60aa.png
[Countdown]: https://user-images.githubusercontent.com/1557255/77862050-db516380-71cd-11ea-9f14-4fa46e35c18f.png
[Crime Wave]: https://user-images.githubusercontent.com/8100500/193849234-841bc365-b757-404b-9d3a-435ef4effa38.png
[Crusader: No Remorse]: https://user-images.githubusercontent.com/8100500/193849141-e711877a-e9b0-4631-ba4a-3a9d703d6a04.png
[Disney's Aladdin]: https://user-images.githubusercontent.com/8100500/193403537-bddda994-33d5-4806-b580-fa08a2c31f18.png
[Disney's Beauty and the Beast]: https://user-images.githubusercontent.com/1557255/77862059-e99f7f80-71cd-11ea-8e6f-a59a2e6938d9.png
[Disney's Lion King]: https://user-images.githubusercontent.com/8100500/193404375-d2763e2c-aeda-40c7-bc76-4fc3b516dc68.jpg
[DuckTales: The Quest for Gold]: https://user-images.githubusercontent.com/1557255/77862063-ee643380-71cd-11ea-92db-ef9c752a7e34.png
[Earthworm Jim]: https://user-images.githubusercontent.com/1557255/77862064-f328e780-71cd-11ea-9b8d-b0408f11407d.png
[Elite Plus]: https://user-images.githubusercontent.com/1557255/77862069-fcb24f80-71cd-11ea-8041-3fb6dcdf1f08.png
[Epic Pinball]: https://user-images.githubusercontent.com/10419911/111160324-442a1b00-859a-11eb-802b-e683f4addd3f.png
[Eye of the Beholder I]: https://user-images.githubusercontent.com/1557255/77862036-bd83fe80-71cd-11ea-87ad-459e87f2ca5d.png
[F-117A Nighthawk Stealth Fighter 2.0]: https://user-images.githubusercontent.com/1557255/77862075-0340c700-71ce-11ea-80c3-b068aaf9a4d1.png
[F-19 Stealth Fighter]: https://user-images.githubusercontent.com/1557255/77862078-0936a800-71ce-11ea-92dc-0339e0fbfc51.png
[Fascination]: https://user-images.githubusercontent.com/1557255/77862079-0d62c580-71ce-11ea-899a-07c86f5235bc.png
[Fire Power]: https://user-images.githubusercontent.com/1557255/77862081-105db600-71ce-11ea-909f-69e9d6ff1c21.png
[Frontier: Elite II]: https://user-images.githubusercontent.com/1557255/77862065-f6bc6e80-71cd-11ea-9e8b-8538b9fbd655.png
[Hitchhiker's Guide to the Galaxy]: https://user-images.githubusercontent.com/8100500/193849054-14a8f7a5-c6e3-4d8c-88ad-3bf20e7fef87.png
[Jill of the Jungle]: https://user-images.githubusercontent.com/8100500/99152360-99fcbe00-26a1-11eb-9422-faa63e28aff5.png
[Jimmy White's Whirlwind Snooker]: https://user-images.githubusercontent.com/1557255/77862082-13f13d00-71ce-11ea-9b55-274e297e40d7.png
[Leisure Suit Larry II]: https://user-images.githubusercontent.com/1557255/77862084-1b184b00-71ce-11ea-9e47-8967597e1c84.png
[KGB]: https://user-images.githubusercontent.com/8100500/193848777-afabd569-2de0-4fd0-a549-5a0b7e8df542.png
[Lightspeed]: https://user-images.githubusercontent.com/1557255/77862088-1f446880-71ce-11ea-9adc-901150b70170.png
[Lost Dutchman Mine]: https://user-images.githubusercontent.com/1557255/77862091-22d7ef80-71ce-11ea-88b4-39cdd6b746d6.png
[M1 Tank Platoon]: https://user-images.githubusercontent.com/1557255/77862093-27040d00-71ce-11ea-8736-023a82fe6019.png
[Megaman]: https://user-images.githubusercontent.com/8100500/99152358-96693700-26a1-11eb-85be-9042e12af432.png
[Megaman III]: https://user-images.githubusercontent.com/8100500/99152359-9832fa80-26a1-11eb-916a-2e79af7b0f03.png
[Mystic Towers]: https://user-images.githubusercontent.com/1557255/77862097-2b302a80-71ce-11ea-819b-446afe1b14f3.png
[Panza Kick Boxing]: https://user-images.githubusercontent.com/1557255/77862098-2ec3b180-71ce-11ea-85f0-6d795e2d48d2.png
[Predator 2]: https://user-images.githubusercontent.com/1557255/77862105-3420fc00-71ce-11ea-92f1-d860bbe44e11.png
[Prehistorik 2]: https://user-images.githubusercontent.com/8100500/193836599-a13db2fa-9a75-4a36-8219-d99a55786f12.jpg
[Quarantine]: https://user-images.githubusercontent.com/8100500/193842666-497b8576-7d76-4c3b-b3ac-acefd8aef5da.gif
[Realms]: https://user-images.githubusercontent.com/1557255/77862111-3f742780-71ce-11ea-9fcc-160dc5afffd0.png
[Red Storm Rising]: https://user-images.githubusercontent.com/1557255/77862119-43a04500-71ce-11ea-8e88-64b40ef90820.png
[Rise of the Triad:Dark War]: https://user-images.githubusercontent.com/8100500/89782724-1d909700-db16-11ea-9ab9-e5713124c99b.png
[Stargunner]: https://user-images.githubusercontent.com/8100500/90399042-9c4b7e00-e09a-11ea-8a7d-8f5a400febf6.png
[Street Rod 2: The Next Generation]: https://user-images.githubusercontent.com/8100500/193836698-6644ea4b-b0c5-4c47-a15f-f22c847875ba.gif
[Supaplex]: https://user-images.githubusercontent.com/1557255/77862126-4e5ada00-71ce-11ea-960e-a8dcefa5423a.png
[Super Street Fighter II Turbo]: https://user-images.githubusercontent.com/1557255/77862129-5450bb00-71ce-11ea-96b5-f5bf1c920f15.png
[Sword of the Samurai]: https://user-images.githubusercontent.com/1557255/77862133-59156f00-71ce-11ea-8fb0-09351a384fa4.png
[Tetris Classic]: https://user-images.githubusercontent.com/1557255/77862136-5dda2300-71ce-11ea-9040-53268f22fd27.png
[Tyrian 2000]: https://user-images.githubusercontent.com/10419911/111359406-c2b2b580-868b-11eb-86b1-3eb2ec2053a0.png
[Wolfenstein3D]: https://user-images.githubusercontent.com/8100500/89782950-706a4e80-db16-11ea-9d2c-1c59cf26708b.png
[Wolfenstein 3D: Spear of Destiny]: https://user-images.githubusercontent.com/8100500/89782977-77915c80-db16-11ea-8775-dbdd6ba1a8f5.png