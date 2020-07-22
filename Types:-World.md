# `World`
A static object that represents the Minecraft world.

## Defined Methods
| Method Overflow | Return Value | Description |
| :-- | :-- | :-- |
| SetTime([[string\|Types:-string]] time) | void | Uses the `/time set [time]` command. |
| AddTime([[string\|Types:-string]] time) | void | Uses the `/time add [time]` command. |
| GetTime([[string\|Types:-string]] type) | [[int\|Types:-int]] | Uses the `/time query [type]` command and returns the result. |