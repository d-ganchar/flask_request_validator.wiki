## List of rules with release versions

| Rule | Release | Description |
| --- | --- | --- |
| `class MyRule(AbstractRule): ...` | &#x1F499; 1.0 | provide possibility to write a custom rule |
| `CompositeRule(Min(6), MyRule(6),...` | &#x1F499; 1.0 | ability to combine rules |
| `Pattern(r'^[a-z-_.]{8,10}$')` | &#x1F499; 1.0 | value checks at regexp. Works only for `str` values |
| `Enum('value1', 'value2')` | &#x1F499; 1.0 | describes allowed values |
| `MaxLength(6)` /` MinLength(6)` | &#x1F499; 1.0 | value checks at max / min length. Works for `str` and `list` values |
| `NotEmpty()` | &#x1F49A; 3.0 | checks that value is not empty. Works for `str` values and removes leading/trailing whitespace automatically |
| `Max(6)` / `Min(6)` | &#x1F49B; 4.0 | checks that value is less or equal. Works for `int` and `float` |
| `IsEmail()` | &#x1F49B; 4.0 | checks that value is a valid email address |
| `IsDatetimeIsoFormat()` | &#x1F49B; 4.0 | checks that value is a `datetime` in ISO format. returns `datetime` instance |
| `Datetime('%Y-%m-%d')` | &#x1F49B; 4.0 | converts a string to `datetime` |
| `Number()` | &#x1F49B; 4.1 | numbers |
