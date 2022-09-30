# Usage

Please refer to DOSBox Staging [documentation] for more details. `AUTOTYPE` types the button sequence on your behalf, as if entered manually. It can be used to reliably skip intros, answer Q&A style questions that some games ask on startup, or to script a simple demo.

Syntax: 
```ini
AUTOTYPE [-list] [-w WAIT] [-p PACE] button_1 [button_2 [...]]
```

Typing is initially delayed by the `WAIT` time, which defaults to 2 seconds. The delay between keystrokes is defined by the `PACE` time, which defaults to **0.5 second**. The comma character "," adds an extra delay similar to modern phone numbers.

## Note in case of issue

Keep in mind that if you decide to pick a specific keyboard layout in `dosbox-staging.conf` (e.g. `keyboardlayout = fr` instead of `auto`), keys will be interpreted as expected. Some games or applications may not like that if they expect English/QWERTY characters!

Meaning for instance, the number `1` or the letter `a` from a French keyboard (AZERTY) can be wrongly interpreted as other characters by some game/application working only in English (QWERTY). The `capslock` or `numlock` commands can be handy in this specific case. But in general in case of issue make sure your layout is not confusing the game/application by sending the wrong characters.

### Example 

`AUTOTYPE` can bypass the configuration screens from Sid Meier's Civilization by using the following sequence (using a QWERTY/English keyboard layout):

```console
AUTOTYPE -w 0.5 -p 0.3 1 6 1
```

The same but this time using a French keyboard layout (`keyboardlayout = fr`):
```console
AUTOTYPE -w 0.5 -p 0.3 capslock 1 6 1
```

---

**Note**: the following list is not exhaustive hence feel free to participate by adding more games. 

`Ctrl+F` comes in handy to search for specific title(s).

| Game  | Screenshot | Comments  | AUTOTYPE arguments |
|:---|---|:---|:---|
| 4D Sports Boxing | ![4d](https://user-images.githubusercontent.com/1557255/77862028-b2c96980-71cd-11ea-8661-c8de8b12162f.png)  | Skip crack  | `-w 1 -p y` |
| 688 Attack Sub | ![688](https://user-images.githubusercontent.com/85445102/124204023-63fc3500-dade-11eb-9f16-1d34144246c9.png) | Select VGA and Adlib | `-w 1 4 1` |
| AD&D Dragon Strike | ![dragon](https://user-images.githubusercontent.com/1557255/77862032-b78e1d80-71cd-11ea-9d94-103fd71bce80.png)  | Select VGA | `-w 1.5 4` |
| Eye of the Beholder I | ![eye](https://user-images.githubusercontent.com/1557255/77862036-bd83fe80-71cd-11ea-87ad-459e87f2ca5d.png)  | Select VGA, Adlib, and mouse  | `-w 0.1 -p 0.1 4 1 y`  |
| Arkanoid Revenge of Doh | ![ark](https://user-images.githubusercontent.com/1557255/77862041-c8d72a00-71cd-11ea-8927-f863da7fbf92.png) | Confirm controls | `-w 1n` |
| Astérix & Obelix | ![asterix-obelix_title](https://user-images.githubusercontent.com/8100500/111141214-90b62c00-8583-11eb-99e9-7666a04dc4f3.png) | Skip intro screens | `-w 3 -p 2.5 enter enter enter enter , enter` |
| BattleTech I: The Crescent Hawk's Inception | ![btech](https://user-images.githubusercontent.com/1557255/77862043-cc6ab100-71cd-11ea-9eab-7e943df9777b.png)  | Select Tandy, HD, and confirm | `-w 1 2 3 3` |
| Blake Stone: Aliens of Gold | ![bs_aog_000](https://user-images.githubusercontent.com/8100500/89769181-01343080-dafd-11ea-83ae-a1a93f1b97a2.png) | Skip logos | `-w .3 -p 2 enter enter enter enter enter enter` |
| Blake Stone: Planet Strike | ![bs_fire_001](https://user-images.githubusercontent.com/8100500/89769211-0b562f00-dafd-11ea-959d-7aaecc406e88.png) | Skip logos | `-w .3 -p 2 enter enter enter enter enter enter` |
| California Games II | ![cal2](https://user-images.githubusercontent.com/1557255/77862044-d1c7fb80-71cd-11ea-9c3a-b666464d2530.png) | Select VGA  | `-w 1 4` |
| Chip's Challenge | ![chip](https://user-images.githubusercontent.com/1557255/77862045-d55b8280-71cd-11ea-9c75-cc5d5816253b.png)  | Select VGA, Roland, and Keyboard  | `-w 1 4 a k enter` |
| Countdown | ![count](https://user-images.githubusercontent.com/1557255/77862050-db516380-71cd-11ea-9f14-4fa46e35c18f.png)  | Select mouse, SoundBlaster, 220H, and IRQ-7 | `-w 1 1 4 2 4` |
| Crime Wave | ![2020-03-29_14-41](https://user-images.githubusercontent.com/1557255/77862055-e5736200-71cd-11ea-9f9c-dddcfd9c8391.png)  | Skip copy-protection | `-w 1 enter enter` |
| Crusader: No Remorse | ![Crusnoremorse_title](https://user-images.githubusercontent.com/8100500/111141265-a1ff3880-8583-11eb-9fcf-9d8679cab881.jpg) | Skip intro screens | `-w 4 -p 2 enter enter` |
| Disney's Beauty and the Beast | ![beauty](https://user-images.githubusercontent.com/1557255/77862059-e99f7f80-71cd-11ea-8e6f-a59a2e6938d9.png)  | Launch game  | `-w 1.5 f1` |
| DuckTales The Quest for Gold | ![duck](https://user-images.githubusercontent.com/1557255/77862063-ee643380-71cd-11ea-92db-ef9c752a7e34.png)  | Skip crack and use keyboard | `-w 1 enter n` |
| Earthworm Jim | ![ewg](https://user-images.githubusercontent.com/1557255/77862064-f328e780-71cd-11ea-9b8d-b0408f11407d.png)  | Select VGA | `-w 1 2` |
| Elite II Frontier | ![e2](https://user-images.githubusercontent.com/1557255/77862065-f6bc6e80-71cd-11ea-9e8b-8538b9fbd655.png)  | Skip Crack and select Roland MT-32  | `-w 3 enter 1` |
| Elite I Plus | ![e1-2](https://user-images.githubusercontent.com/1557255/77862069-fcb24f80-71cd-11ea-8041-3fb6dcdf1f08.png)  | Select Roland MT-32, VGA, and enter copy-protection | `-w 1 r m 1 1 enter` |
| Epic Pinball | ![epic-pinball](https://user-images.githubusercontent.com/10419911/111160324-442a1b00-859a-11eb-802b-e683f4addd3f.png) | Skip intro screens | `-w 2.15 -p .6 enter enter` |
| F-117A Nighthawk Stealth Fighter 2.0 | ![f117](https://user-images.githubusercontent.com/1557255/77862075-0340c700-71ce-11ea-80c3-b068aaf9a4d1.png)  |   | `-w 2 -p 0.5 n 3` |
| F-19 Stealth Fighter | ![f19](https://user-images.githubusercontent.com/1557255/77862078-0936a800-71ce-11ea-92dc-0339e0fbfc51.png)  |   | `-w 1 n 1` |
| Fascination | ![fasc](https://user-images.githubusercontent.com/1557255/77862079-0d62c580-71ce-11ea-899a-07c86f5235bc.png)  |   | `-w 3 -p 1 enter enter` |
| Fire Power | ![fire](https://user-images.githubusercontent.com/1557255/77862081-105db600-71ce-11ea-909f-69e9d6ff1c21.png)  |   | `-w 1 -p 0.5 e` |
| Jill of the Jungle |  ![jill1_000](https://user-images.githubusercontent.com/8100500/99152360-99fcbe00-26a1-11eb-9422-faa63e28aff5.png) | Use this autotype after you have configured Jill of the Jungle to have the settings as pictured here.  You must configure these settings for each Jill episode, which has its own separate executable:  Jill1.exe, Jill2.exe, and Jill3.exe.  | `-w 1 enter` |
| Jimmy White's Whirlwind Snooker |  ![jimmy](https://user-images.githubusercontent.com/1557255/77862082-13f13d00-71ce-11ea-9b55-274e297e40d7.png) |   | `-w 1 2 2 2` |
| Leisure Suit Larry II | ![lsl2](https://user-images.githubusercontent.com/1557255/77862084-1b184b00-71ce-11ea-9e47-8967597e1c84.png)  |   | `-w 1 -p 0.3 0 7 2 4 enter` |
| KGB (Conspiracy) | ![KGB_title](https://user-images.githubusercontent.com/8100500/111141167-809e4c80-8583-11eb-93ef-18880397829f.png) | Skip intro screens | Launch with `cycles=26800`<br> `-w 2.8 -p 0.8 esc , enter , , , enter enter` |
| Lightspeed | ![ls](https://user-images.githubusercontent.com/1557255/77862088-1f446880-71ce-11ea-9adc-901150b70170.png)  |   | `-w 1 1 5` |
| Lost Dutchman Mine | ![lost](https://user-images.githubusercontent.com/1557255/77862091-22d7ef80-71ce-11ea-88b4-39cdd6b746d6.png)  |   | `-w 1 4` |
| M1 Tank Platoon | ![m1](https://user-images.githubusercontent.com/1557255/77862093-27040d00-71ce-11ea-8736-023a82fe6019.png)  |   | `-w 1 5 3 2 n` |
| Megaman | ![MegaMan](https://user-images.githubusercontent.com/8100500/99152358-96693700-26a1-11eb-85be-9042e12af432.png) | On the config screen, the first two :arrow_right: enable VGA, pressing :arrow_down: 4 times goes to Controls, which then goes :arrow_right: once to set Joystick to "No". Press :arrow_down: again to select Start Game and then press Enter. At the title screen, press Spacebar to start the game. To exit the game entirely, press **F10**. | `-w 1 right right down down down down right down enter space` |
| Megaman III | ![MegaMan3](https://user-images.githubusercontent.com/8100500/99152359-9832fa80-26a1-11eb-916a-2e79af7b0f03.png) | On the config screen, press :arrow_right: only once to enable EGA mode, pressing :arrow_down: 4 times goes to Controls, which then goes :arrow_right: once to set Joystick to "No". Press :arrow_down: again to select Start Game and then press Enter. Press Space 4 times to get past the two intro screens and title screen. To exit the game entirely, press **F10**. | `-w 1 right down down down down right down enter space space space space` |
| Mystic Towers | ![myst](https://user-images.githubusercontent.com/1557255/77862097-2b302a80-71ce-11ea-819b-446afe1b14f3.png)  |   | `-w 1.5 -p 1 1 1 1` |
| Panza Kick Boxing | ![panz](https://user-images.githubusercontent.com/1557255/77862098-2ec3b180-71ce-11ea-85f0-6d795e2d48d2.png)  |   | `-w 2 -p 0.5 f3 f6` |
| Predator 2 | ![pred22](https://user-images.githubusercontent.com/1557255/77862105-3420fc00-71ce-11ea-92f1-d860bbe44e11.png)  |   | `-w 2 -p 0.7 enter g s` |
| Prehistorik 2 | ![prehist](https://user-images.githubusercontent.com/1557255/77862108-384d1980-71ce-11ea-889e-2303cde4ab75.png)  |   | `-w 4 -p 3 enter enter enter enter` |
| Quarantine | ![quar](https://user-images.githubusercontent.com/1557255/77862110-3be0a080-71ce-11ea-9452-b4ced0289ea4.png)  |   | `-w 6 -p 0.3 1 1 1 enter enter` |
| Realms | ![realm](https://user-images.githubusercontent.com/1557255/77862111-3f742780-71ce-11ea-9fcc-160dc5afffd0.png)  |   | `-w 1 3 2 4` |
| Red Storm Rising | ![red](https://user-images.githubusercontent.com/1557255/77862119-43a04500-71ce-11ea-8e88-64b40ef90820.png)  |   | `-w 1 n 4 4` |
| [Rise of the Triad: Dark War](Config-file-examples#rise-of-the-triad-dark-war) | ![rott](https://user-images.githubusercontent.com/8100500/89782724-1d909700-db16-11ea-9ab9-e5713124c99b.png) | Skip logos | `-w 4 -p 1 enter enter enter` |
| Sid Meier's Civilization | ![civ](https://user-images.githubusercontent.com/1557255/77862124-49962600-71ce-11ea-84fe-5cab8afb60aa.png)  |   | `-w 1 -p 0.3 1 5 1` (MT-32) or `-w 1 1 6 1` (to select GM/available via the "sound patch")|
| Stargunner  | ![stargun_000](https://user-images.githubusercontent.com/8100500/90399042-9c4b7e00-e09a-11ea-8a7d-8f5a400febf6.png) |   | `-w .5 -p .3 enter`, then in the Stargunner folder run the following command: `stargun /logo- /intro-` |
| Street Rod 2: The Next Generation | ![street-rod-2-the-next-generation](https://user-images.githubusercontent.com/8100500/89812787-f4393080-db40-11ea-9c53-5cfec4e1ffa2.png)  |   | `-w 1 3 1` |
| Supaplex | ![supa](https://user-images.githubusercontent.com/1557255/77862126-4e5ada00-71ce-11ea-960e-a8dcefa5423a.png)  |   | `-w 10 0 0 0 enter` |
| Super Street Fighter II Turbo | ![sf2](https://user-images.githubusercontent.com/1557255/77862129-5450bb00-71ce-11ea-96b5-f5bf1c920f15.png)  |   | `-w 4 -p 1 g e n e s i s enter` |
| Sword of the Samurai | ![sword](https://user-images.githubusercontent.com/1557255/77862133-59156f00-71ce-11ea-8fb0-09351a384fa4.png)  |   | `-w 2 -p 1 enter n n 1 5` |
| Tetris Classic | ![tetris](https://user-images.githubusercontent.com/1557255/77862136-5dda2300-71ce-11ea-9040-53268f22fd27.png)  |   | `-w 1 1 1 0 enter` |
| The Hitchhiker's Guide to the Galaxy | ![hitch](https://user-images.githubusercontent.com/1557255/77862137-629ed700-71ce-11ea-9cab-c7ac5953d074.png)  |   | `-w 1 y` |
| Tyrian 2000 | ![tyrian2k](https://user-images.githubusercontent.com/10419911/111359406-c2b2b580-868b-11eb-86b1-3eb2ec2053a0.png) | Skip logos | `-w 1.8 enter enter` |
| [Wolfenstein 3D](Config-file-examples#wolfenstein-3d) | ![wolf3d_000](https://user-images.githubusercontent.com/8100500/89782950-706a4e80-db16-11ea-9d2c-1c59cf26708b.png) | Skip logos | `-w .6 -p 1 enter enter enter enter` |
| Wolfenstein 3D: Spear of Destiny | ![spear_000](https://user-images.githubusercontent.com/8100500/89782977-77915c80-db16-11ea-8775-dbdd6ba1a8f5.png) | Skip logos or for CD version bypass password protection | `-w 5 -p 1 enter enter enter` or (CD version) `-w 5.5 -p 0.1 j o s h u a enter` |

[[Top]]

---

[documentation]: https://github.com/dosbox-staging/dosbox-staging/blob/main/README
[Top]: AUTOTYPE-Candidates