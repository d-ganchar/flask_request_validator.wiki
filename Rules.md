## List of rules with release versions

* `AbstractRule`(1) - provide possibility to write a custom rule
* `CompositeRule`(1) - ability to combine rules (`CompositeRule(Min(1), Max(3), ...)`)
* `Pattern(r'^[a-z-_.]{8,10}$')`(1) - value checks at regexp. Works only for `str` values
* `Enum('value1', 'value2')`(1) - describes allowed values
* `MaxLength(6)/MinLength(6)`(1) - value checks at max length. Works for `str` and `list` values
* `NotEmpty`(3) - checks that value is not empty. Works for `str` values and removes leading/trailing whitespace automatically
* `Max(6)/Min(6)`(3) - checks that value is less or equal. Works for `int` and `float`
* `IsEmail`(3) - checks that value is a valid email address
* `IsDatetimeIsoFormat`(3) - checks that value is a `datetime` in ISO format and converts it to `datetime`
* `Datetime('%Y-%m-%d')`(4) - converts a string to `datetime`
* `Number()`(4) - numbers