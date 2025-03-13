Useful little snippets!

## Last `n` characters
Get the last `n` characters from a string [.NET 8.0+].
```
string vValue = "Hello Mads195";
string vLastThree = value[^3..];
// Output: 195
```
* `^3` means "the 3rd character from the end".
* The `..` (range operator) specifies a range within the string.
* `value[^3..]` means "take everything starting from the 3rd character from the end to the end of the string".
