## List of rules with release versions

| Rule | Release | Description |
| --- | --- | --- |
| `class MyRule(AbstractRule): ...` | &#x1F499; 1 | provide possibility to write a custom rule |
| `CompositeRule(NotEmpty(), MyRule(6), ...)` | &#x1F499; 1 | ability to combine rules |
| `Pattern` | &#x1F499; 1 | value checks at regexp. Works only for `str` values: `Pattern(r'^[a-z-_.]{8,10}$')` |
| `Enum('value1', 'value2')` | &#x1F499; 1 | describes allowed values: `Enum('value1', 'value2')` |
| `MaxLength(6)` /` MinLength(6)` | &#x1F499; 1 | value checks at max / min length. Works for `str` and `list` values |
| `NotEmpty()` | &#x1F49A; 3 | checks that value is not empty. Works for `str` values and removes leading/trailing whitespace automatically |
| `Max(6)` / `Min(6)` | &#x1F49A; 3 | checks that value is less or equal. Works for `int` and `float` |
| `IsEmail()` | &#x1F49A; 3 | checks that value is a valid email address |
| `IsDatetimeIsoFormat()` | &#x1F49A; 3 | checks that value is a `datetime` in ISO format and converts it to `datetime` |
| `Datetime('%Y-%m-%d')` | &#x1F49B; 4 | converts a string to `datetime` |
| `Number()` | &#x1F49B; 4 | numbers |
