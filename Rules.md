## List of rules with release versions

| Rule | Release | Description |
| --- | --- | --- |
| `class MyRule(AbstractRule): ...` | &#x1F499; 1.0 | provide possibility to write a custom rule |
| `CompositeRule(Min(6), MyRule(6),...` | &#x1F499; 1.0 | ability to combine rules |
| `Pattern(r'^[a-z-_.]{8,10}$')` | &#x1F499; 1.0 | value checks at regexp. Works only for _str_ values |
| `Enum('value1', 'value2')` | &#x1F499; 1.0 | describes allowed values |
| `MaxLength(6)` /` MinLength(6)` | &#x1F499; 1.0 | value checks at max / min length. Works for _str_ and _list_ values |
| `NotEmpty()` | &#x1F49A; 3.0 | checks that value is not empty. Works for _str_ values and removes leading/trailing whitespace automatically |
| `Max(6)` / `Min(6)` | &#x1F49B; 4.0 | checks that value is less or equal. Works for _int_ and _float_ |
| `IsEmail()` | &#x1F49B; 4.0 | checks that value is a valid email address |
| `IsDatetimeIsoFormat()` | &#x1F49B; 4.0 | checks that value is a `datetime` in ISO format. returns `datetime` instance |
| `Datetime('%Y-%m-%d')` | &#x1F49B; 4.0 | converts a string to `datetime` |
| `Number()` | &#x1F49B; 4.1 | only numbers |
| `IntRule()` | &#x1F49B; 4.3 | only _int_. By default trying to convert _str_ to _int_, to skip: `IntRule(False)` |
| `FloatRule()` | &#x1F49B; 4.3 | only _float_. You can use `delimiters` to convert _str_ into _float_ usage:<br/> `FloatRule({',', ';'})`; input: `'0,69'` , `'0;69'` , `0.69`; output: **0.69**   |
| `BoolRule()` | &#x1F49B; 4.3 | only _bool_. You can use `yes` / `no` args to convert _int_ or _str_ into _bool_ usage:<br/> `BoolRule(yes={1, 'yes'}, no={0, '-'}`; input: `True` , `False` , `0` , `1` , `'-'`, `'yes'`; output: `True` or `False`   |
