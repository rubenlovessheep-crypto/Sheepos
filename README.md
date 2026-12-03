# SheepOS 🐑

SheepOS is a tiny, playful operating system for the **M5Stack Cardputer and Cardputer-Adv**. It turns the pocket-sized ESP32 computer into a home for games, notes, everyday utilities, and a little sheep-themed fun.

> SheepOS is an independent project. M5Stack and Cardputer are trademarks of their respective owners.

## What’s inside

- **Games:** Snake, Pong, Breakout, Tetris, Flappy, 2048, Minesweeper, Wordle, Simon, Sokoban, Tic-Tac-Toe, Connect Four, Reversi, Sudoku, Memory, Mastermind, Invaders, Sheep Runner, Wool Farm, and a text adventure.
- **Everyday apps:** Notepad, to-do list, clock, calendar, weather, journal, countdowns, timers, audio tools, and settings.
- **Tools and experiments:** Flashcards, Morse code, a decision wheel, QR codes, drawing pad, unit conversion, Wi-Fi scanning, infrared remote, and more.
- **microSD storage:** SheepOS keeps its files together in a `/sheepos` folder on the card.

Some features depend on Wi-Fi, extra hardware, or optional libraries. The sketch has `ENABLE_...` switches near the top for optional features.

## Hardware

- M5Stack Cardputer or Cardputer-Adv
- microSD card formatted as FAT32
- USB data cable for uploading the sketch

The Cardputer-Adv has a 56-key keyboard, a 1.14-inch 240 × 135 display, an ESP32-S3-based core, and a microSD slot. See the [M5Stack Cardputer-Adv documentation](https://docs.m5stack.com/en/core/Cardputer-Adv) for device details.

## Downloads

- [Download the Arduino source (`sheepos_4.ino`)](https://github.com/rubenlovessheep-crypto/Sheepos/releases/download/main/sheepos_4.ino)
- [Download the compiled firmware (`sheepos_4.ino.bin`)](https://github.com/rubenlovessheep-crypto/Sheepos/releases/download/main/sheepos_4.ino.bin)

## Build and upload

1. Install the Arduino IDE.
2. Install the **M5Cardputer** library and its dependencies. The sketch also uses libraries such as **IRremote**; exact dependencies can vary with the feature switches and library versions.
3. Open `sheepos_4.ino` in Arduino IDE.
4. Select **M5Stack → M5Cardputer** as the board.
5. Connect the Cardputer with a USB data cable, then compile and upload using Arduino IDE.
6. Insert a FAT32 microSD card and restart the device.

If a library causes a compile error, check the related `ENABLE_...` option near the top of the sketch. For example, the source comments mention setting `ENABLE_IR` to `0` if IRremote causes build errors. `ENABLE_USBKB` and `ENABLE_BLEKB` are off by default and have extra setup requirements documented beside their switches.

> The sketch's own header is the source of truth for the current board and library setup. This README does not claim that every optional feature is enabled or tested on every setup.

## Controls

| Key | Action |
| --- | --- |
| `;` | Up |
| `.` | Down |
| `,` | Left |
| `/` | Right |
| `Enter` | Select |
| `` ` `` (backtick / Esc) | Go back |

Some apps use additional keys; their on-screen prompts provide their controls.

## Data on the microSD card

On first boot, SheepOS creates `/sheepos` and its app folders. Examples include:

- `/sheepos/games` — game data and configuration
- `/sheepos/notes` — notes
- `/sheepos/ir` — saved infrared remote data
- `/sheepos/logs` — device logs
- `/sheepos/config.txt` — settings

Keep a backup of files you care about before changing firmware or formatting the card.

## Project website

A small website for SheepOS is in the `outputs/` folder in this workspace. Copy its contents into the repository root (or publish that folder with GitHub Pages) if you want to use it as the project site.

## License

SheepOS is released under the MIT License.

```text
MIT License

Copyright (c) 2026 [Your Name]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
