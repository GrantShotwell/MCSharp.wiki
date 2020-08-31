# `string`

## Defined Methods
| Method Overflow | Return Value | Description |
| :-- | :-- | :-- |
| Format() | [[string\|Types:-string]] | Equivalent to [string interpolation](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/interpolated) in C#. |

## Examples
```c#
// Format() Example //
int x = 0;

Chat.Tellraw("@a", "{{x}} is replaced with {x}.".Format());
// "{x} is replaced with 0."

Chat.Tellraw("@a", "{{x + 1}} is replaced with {x + 1}".Format());
// "{x + 1} is replaced with 1."
```