# `Scoreboard`
Represents the Minecraft scoreboard.

## Defined Methods
| Method Overflow | Return Value | Description |
| :-- | --- | :-- |
| GetScore([`selector`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-selector) selection, [`objective`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-objective) from) | `int` | Retrieves the selected score and returns it as a new `int`. |
| SetScore([`selector`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-selector) targets, [`objective`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-objective) storage, int value) |   | Sets the selected score to the given value. |
| SetScore([`selector`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-selector) targets, [`objective`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-objective) storage, [`selector`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-selector) selection, [`objective`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-objective) from) |   | Copies one score to another. |
| SetDisplay([`string`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-string) display) |   | Sets the scoreboard display to nothing.
| SetDisplay([`string`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-string) display, [`objective`](https://github.com/SonicBlue22/MCSharp/wiki/Types:-objective) target) |   | Sets the scoreboard display to the given objective.