## List of rules with release versions

V1.X.X
***

* `AbstractRule` - provide possibility to write a custom rule
* `CompositeRule` - ability to combine rules (`CompositeRule(Min(1), Max(3), ...)`)
* `Pattern(r'^[a-z-_.]{8,10}$')` - value checks at regexp. Works only for `str` values
* `Enum('value1', 'value2')` - describes allowed values
* `MaxLength(6)/MinLength(6)` - value checks at max length. Works for `str` and `list` values

V3.X.X
***
* `NotEmpty` - checks that value is not empty. Works for `str` values and removes leading/trailing whitespace automatically
* `Max(6)/Min(6)` - checks that value is less or equal. Works for `int` and `float`
* `IsEmail` - checks that value is a valid email address
* `IsDatetimeIsoFormat` - checks that value is a `datetime` in ISO format and converts it to `datetime`

V4.X.X
***
* `Datetime('%Y-%m-%d')` - converts a string to `datetime`
* `Number()` - numbers