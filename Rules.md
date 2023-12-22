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
| `Datetime('%Y-%m-%d')` | &#x1F49B; [4.0](https://github.com/d-ganchar/flask_request_validator/releases/tag/v4.0.0) | [#59](https://github.com/d-ganchar/flask_request_validator/issues/59) |
| `Number()` | &#x1F49B; [4.1](https://github.com/d-ganchar/flask_request_validator/releases/tag/v4.1.0) | [#65](https://github.com/d-ganchar/flask_request_validator/commit/b01b6de82bfbbf888448410088296f698eb85db6#diff-236257b347f2d255e260081e2980f584367de9fc7999ba32c08e47e4f7edcad5R143) |
| `IntRule()`, `FloatRule()`, `BoolRule()` | &#x1F49B; [4.3](https://github.com/d-ganchar/flask_request_validator/releases/tag/v4.3.0) | [#83](https://github.com/d-ganchar/flask_request_validator/issues/83) |
| `File()`, `FileChain()` | &#x1F49B; [4.3](https://github.com/d-ganchar/flask_request_validator/releases/tag/v4.3.0) | [#85](https://github.com/d-ganchar/flask_request_validator/issues/85) |
