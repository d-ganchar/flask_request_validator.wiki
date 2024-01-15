## How to use

:warning: Examples are using `@app.errorhandler` + `demo_error_formatter`. Demo is just a demo - _`demo_error_formatter` isn't supported_ :warning:

`Param` description:

```
Param(
   name: the name of the request parameter
   param_type: where stored param(GET, FORM, JSON, PATH, HEADER)
   value_type: str, bool, int, float, dict, list - which type we want to have
   required: a bool that indicates whether a value is required, True by default
   default: the default value, None by default. You can use lambda for this arg - default=lambda: ['test']
   rule: the list of rules (see Rule class)
)
```

**Note!**(you can see the example below)
* `bool` should be sent from client as: `1`, `0`, or `true` / `false` in any register
* `list` should be sent from client as `value1,value2,value3`
* `dict` should be sent from client as `key1:val1,key2:val2`

### Example
```
from flask import Flask, jsonify

from flask_request_validator import *
from flask_request_validator.error_formatter import demo_error_formatter
from flask_request_validator.exceptions import InvalidRequestError

app = Flask(__name__)
@app.errorhandler(InvalidRequestError)
def data_error(e):
    # customize error messages as you wish
    # Attention! Demo is just a demo - demo_error_formatter isn't supported
    # see: https://github.com/d-ganchar/flask_request_validator/blob/4.3.1/flask_request_validator/exceptions.py#L221
    return jsonify(demo_error_formatter(e))

@app.route('/json/<string:uid>', methods=['POST'])
@validate_params(
    Param('colors', GET, list),
    Param('values', GET, dict),
    Param('uid', PATH, str, rules=CompositeRule(MinLength(3), MaxLength(5))),
    Param('dt', JSON, str, rules=[Datetime('%Y-%m-%d %H:%M:%S')]),
    Param('status', JSON, str, rules=[Enum('active', 'inactive')]),
    Param('name', JSON, str, rules=[Pattern(r'^[a-z]{4,20}$')]),
)
def json(valid: ValidRequest, uid):
    json_data = valid.get_json()
    json_data['dt'] = json_data['dt'].strftime('%Y-%m-%d')
    return jsonify({
        'get': valid.get_params(),
        'json': json_data,
        'path': valid.get_path_params(),
        'flask_url': valid.get_flask_request().url,
    })
```

:red_circle: Incorrect request:
```
# incorrect request
curl -H "Content-Type: application/json" \                                                                                                                                                                         
     --request POST --data '{}' \
     'http://localhost:5000/json/very_long?colors=green,yellow,blue&values=field1:val1,field2:val2'

# errors
[
  {
    "errors": {
      "dt": "value is required",
      "name": "value is required",
      "status": "value is required"
    },
    "message": "invalid JSON parameters"
  },
  {
    "errors": {
      "uid": "invalid length, max length = 5"
    },
    "message": "invalid PATH parameters"
  }
]
```

:green_circle: Correct request:
```
curl -H "Content-Type: application/json" \
     --request POST \
     -d '{"name":"test","status":"active","dt":"2020-01-02 03:04:05"}' \
     'http://localhost:5000/json/good?colors=green,yellow,blue&values=field1:val1,field2:val2'

# response
{
  "flask_url": "http://localhost:5000/json/good?colors=green,yellow,blue&values=field1:val1,field2:val2",
  "get": {
    "colors": [
      "green",
      "yellow",
      "blue"
    ],
    "values": {
      "field1": "val1",
      "field2": "val2"
    }
  },
  "json": {
    "dt": "2020-01-02",
    "name": "test",
    "status": "active"
  },
  "path": {
    "uid": "good"
  }
}
```

[JFYI](https://github.com/d-ganchar/flask_request_validator/issues/75#issuecomment-846411646): you can move the parameters somewhere(just an example):

    # route_params.user
    USER_PARAMS = [
        Param('name', JSON, str, rules=[Pattern(r'^[a-z]{4,20}$')]),
        # ... other params
    ]
    # in routes:
    from routes_params.user import USER_PARAMS 

    @app.route('/json/<string:uid>', methods=['POST'])
    @validate_params(*USER_PARAMS)
    def json(valid: ValidRequest, uid):
        # ...

## Validation Rules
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

## Additional Information

* How to create a [custom validation Rule](https://github.com/d-ganchar/flask_request_validator/wiki/Examples#custom-validation-rule)
* [Headers](https://github.com/d-ganchar/flask_request_validator/wiki/Examples#headers-validation) validation
* [Nested JSON](https://github.com/d-ganchar/flask_request_validator/wiki/Examples#jsonparam---nested-json-validation) and [Files](https://github.com/d-ganchar/flask_request_validator/wiki/Examples#files-validation) validation
* Post validation [hooks](https://github.com/d-ganchar/flask_request_validator/wiki/Examples#afterparam-hook)
* [Releases](https://github.com/d-ganchar/flask_request_validator/releases) and [Notes](https://github.com/d-ganchar/flask_request_validator/wiki/Notes)