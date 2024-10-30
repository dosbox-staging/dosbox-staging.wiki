# Input emulation tests

This page lists games and programs that have been affected by the input emulation; be it at the DOS or SDL level.

They're handy to regression test input-related PRs and release candidates.

## Keyboard

- **Ford Fiesta Werbespiel**: At the `name:` prompt, the game expects to read `CRLF` after pressing Enter to processed. [FIESTA.ZIP](https://github.com/user-attachments/files/17528178/Ford.Fiesta.Werbespiel.FIESTA.ZIP) 

- **MegaZeux**: After letting the intro play, `P` should start game play and `Enter` should bring up the menu during game play.

- **Gods** (by Bitmap Brothers): Input sould not jam or excessively queue up keystrokes.  

- **Tyrian**: Input in the menus is typically quite sensitive so use short and light taps. If problems occur, the menu selection jumps multiple positions making it nearly impossible to control.

- **Pinball Fantasies**: Play the game for a while using the shift keys, and notice that the left pinball paddle has a tendency to get stuck in the "up" position. There's [confirmation here that this is an SDL related bug](https://www.vogons.org/viewtopic.php?t=31641). This hasn't been fixed yet.

 
