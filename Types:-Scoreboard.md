# `Scoreboard`
Represents the Minecraft scoreboard.

## Defined Methods
| Method Overflow | Return Value | Description |
|---|---|---|
| GetScore([[selector\|Types:-selector]] selection, [[objective\|Types:-objective]] from) | [[int\|Types:-int]] | Copies the selected score. |
| SetScore([[selector\|Types:-selector]] targets, [[objective\|Types:-objective]] storage, [[int\|Types:-int]] from) | void | Sets the selected score to the given value. |
| SetScore([[selector\|Types:-selector]] targets, [[objective\|Types:-objective]] storage, [[selector\|Types:-selector]] selection, [[objective\|Types:-objective]] from) | void | Copies one score to another. |
| SetDisplay([[string\|Types:-string]] display) | void | Sets the scoreboard display to nothing.
| SetDisplay([[string\|Types:-string]] display, [[objective\|Types:-objective]] target) | void | Sets the scoreboard display to the given objective.