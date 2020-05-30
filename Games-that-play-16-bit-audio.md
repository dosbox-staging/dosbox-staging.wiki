References:
* https://github.com/dosbox-staging/dosbox-staging/issues/407
* https://www.vogons.org/viewtopic.php?t=54670

The only games that need `sbtype = sb16` or `gus` are the 41 games below that play 16-bit audio.

| Game    | Year | Internal Sound Data | PCM Output Format | Audio Engine/Library | Comments |
|     :---:    |     :---:      |     :---:      |     :---:      |     :---:     |     :---:     |
| Pepper's Adventures in Time | 1993 | | 16-bit mono @ 11kHz & 22kHz    | SOL | Requires updated AUDBLAST.DRV |
| Eco Quest 2: Lost Secret of the Rainforest | 1993 |  | 16-bit mono @ 11kHz & 22kHz     | SOL | Requires updated AUDBLAST.DRV |
| Freddy Pharkas: Frontier Pharmacist | 1993 |  | 16-bit mono @ 11kHz & 22kHz    | SOL | Requires updated AUDBLAST.DRV |
| Gabriel Knight: Sins of the Fathers | 1993 |  | 16-bit mono @ 11kHz      | SOL |  |
| Leisure Suit Larry 6: Shape Up or Slip Out | 1993 |  | 16-bit mono @ 11kHz & 22kHz     | SOL |  |
| Police Quest IV: Open Season | 1993 |  | 16-bit mono @ 11kHz     | SOL |  |
| Slater and Charlie Go Camping | 1993 |  | 16-bit mono @ 11kHz & 22kHz    | SOL | Requires updated AUDBLAST.DRV |
| Quest for Glory IV: Shadows of Darkness | 1993 |  | 16-bit mono @ 11kHz & 22kHz    | SOL |  |
| Rise of the Triad: Dark War | 1994 | 8-bit @ 11kHz  | 16-bit mono @ 11kHz  | Apogee Sound System |  |
| Freddy Pharkas: Frontier Pharmacist (CD) | 1994 |  | 16-bit mono @ 11kHz & 22kHz    | SOL |  |
| Gabriel Knight: Sins of the Fathers (CD) | 1994 |  | 16-bit mono @ 22kHz      | SOL |  |
| Leisure Suit Larry 6: Shape Up or Slip Out (CD) | 1994 |  | 16-bit mono @ 22kHz  | SOL |  |
| King's Quest VII: The Princeless Bride | 1994 |  | 16-bit mono @ 22kHz  | SOL |  |
| Police Quest IV: Open Season (CD) | 1994 |  | 16-bit mono @ 11kHz     | SOL |  |
| Quest for Glory IV: Shadows of Darkness (CD) | 1994 |  | 16-bit mono @ 11kHz & 22kHz    | SOL |  |
| Under a Killing Moon | 1994 | 16-bit @ 22kHz (MIDI music) | 16-bit stereo @ 22kHz  | HMI SOS |  |
| Wing Commander III: Heart of the Tiger | 1994 | 16-bit @ 22kHz (MIDI music) | 16-bit mono @ 22kHz | HMI SOS | 16-bit status applies to FMV only. Gameplay mixing/output is 8-bit stereo @ 11kHz. |
| Command & Conquer | 1995 | ADPCM mono @ 22kHz | 16-bit mono @ 22kHz  | HMI SOS |  |
| Crusader: No Remorse | 1995 |  | 16-bit stereo up to 44.1kHz | Asylum Sound System | Requires v1.06 ASYLUM.DLL and 16-bit DMA selection. Mixing/output rate defined in CRUSADER.CFG (22kHz default) |
| Fade to Black | 1995 |  | 16-bit stereo @ 22kHz  | Miles AIL/MSS |  |
| FX Fighter | 1995 |  |16-bit mono @ 22kHz  |  |  |
| Fade to Black | 1995 |  | 16-bit stereo @ 22kHz  | Miles AIL/MSS |  |
| Fade to Black | 1995 |  | 16-bit stereo @ 22kHz  | Miles AIL/MSS |  |
| Fade to Black | 1995 |  | 16-bit stereo @ 22kHz  | Miles AIL/MSS |  |
| Fade to Black | 1995 |  | 16-bit stereo @ 22kHz  | Miles AIL/MSS |  |