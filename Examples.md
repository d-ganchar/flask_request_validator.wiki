## Headers validation
Headers validation works first. All other parameters will processed _only after successful validation of headers_. Example:

```python
@app.route('/headers')
@validate_params(
    Param('Accept-Language', HEADER, str, rules=[Enum('en-US', 'be-BE')])
)
def headers(valid: ValidRequest):
    return jsonify(valid.get_headers())
```

| Input | Output |
| --- | --- |
| `curl http://localhost:5000/headers` | :red_circle: invalid header Accept-Language. value is required |
| `curl -H 'Accept-Language: test' http://localhost:5000/headers` | :red_circle: invalid header Accept-Language. not allowed, allowed values: en-US\|be-BE |
| `curl -H 'Accept-Language: be-BE' http://localhost:5000/headers` | :green_circle: {"Accept-Language": "be-BE"} |

## Custom validation Rule
In some cases we need to use complex logic or third-party services for validation. You can create a custom validation rule:

```python
class CountryCodeRule(AbstractRule):
    def validate(self, value: str) -> str:
        # do here all what you need...
        data = requests.get(f'https://restcountries.com/v3.1/alpha/{value}').json()
        if isinstance(data, list) and len(data) > 0:
            # correct value
            return value

        raise RuleError(f'invalid country code: {value}')


@app.route('/country/<string:country_code>')
@validate_params(
    Param('country_code', PATH, str, rules=[CountryCodeRule()]),
)
def country(valid: ValidRequest, country_code):
    return jsonify(country_code=country_code)
```

Request / Response examples:

```bash
curl http://localhost:5000/country/by  # {"country_code": "by"}
curl http://localhost:5000/country/unknown_country_code
# {'path': {'country_code': RulesError(RuleError('invalid country code: unknown_country_code'))}}
```

## `AfterParam` hook
In some cases we need additional processing only after all types and values are correct. You can create a custom `AfterParam`:

```python
class VersionAfterParam(AbstractAfterParam):
    def validate(self, value: ValidRequest):
        # do here all what you need...
        data = value.get_json()
        if 'some_flag' in data and int(data['version'][1:]) < 99:
            raise AfterParamError('some_flag is only supported starting from version 99')

@app.route('/version', methods=['POST'])
@validate_params(
    Param('some_flag', JSON, str, required=False),
    Param('version', JSON, str, rules=[Enum('v1', 'v2', 'v99')]),
    VersionAfterParam(),
)
def version(valid: ValidRequest):
    return jsonify(some_flag=valid.get_json().get('some_flag'))
```

Request / Response examples:

```bash
curl -H 'Content-Type: application/json' -d '{"version": "v1", "some_flag": "test"}' http://localhost:5000/version
# some_flag is only supported starting from version 99

curl -H 'Content-Type: application/json' -d '{"version": "v99", "some_flag": "test"}' http://localhost:5000/version 
# {"some_flag": "test"}
```

## `JsonParam` - Nested JSON validation

```python
from flask import Flask, jsonify
    
from flask_request_validator import *
from flask_request_validator import JsonParam as P
from flask_request_validator.error_formatter import demo_error_formatter
from flask_request_validator.exceptions import InvalidRequestError
    
    
app = Flask(__name__)
@app.errorhandler(InvalidRequestError)
def data_error(e):
    #  ⚠️ demo_error_formatter is not supported and has never been supported ⚠️
    # https://github.com/d-ganchar/flask_request_validator/commit/30f7d29ec5856d41a864da7863fd45671b8ecadb#diff-83fc7c7f3729e6e629543ae560c37f852f7ad2d05b37feef306f5f11a8d797c4R8
    return jsonify(demo_error_formatter(e))
    
    
@app.route('/json', methods=['POST'])
@validate_params(P(dict(person=P(
   dict(info=P(
        dict(
            # just string with dt
            dt=[Datetime('%Y-%m-%d')],
            contacts=P(
                dict(
                    # list with strings
                    phones=P([Enum('+375', '+49')], as_list=True),
                    # list with dicts
                    networks=P(
                        dict(name=[Enum('facebook', 'telegram')]), as_list=True,
                     ),
                     # list with strings
                     emails=P([IsEmail()], as_list=True),
                ),
            ),
        )
    )))))
    )
def json(valid: ValidRequest):
    return jsonify({'json': valid.get_json()})
```

call:
```bash
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{"person":{"info":{"dt":"invalid dt","contacts":{"phones":["+375","bad", "+49", "bad2"],"networks":[{"name":"insta"}],"emails":["valid@gmail.com","bad"]}}}}' \
  http://localhost:5000/json

result:

{'json': [JsonError(['root', 'person', 'info', 'contacts', 'phones'], {1: RulesError(ValueEnumError(('+375', '+49'))), 3: RulesError(ValueEnumError(('+375', '+49')))}, True), JsonError(['root', 'person', 'info', 'contacts', 'networks'], {0: {'name': RulesError(ValueEnumError(('facebook', 'telegram')))}}, True), JsonError(['root', 'person', 'info', 'contacts', 'emails'], {1: RulesError(ValueEmailError())}, True), JsonError(['root', 'person', 'info'], {'dt': RulesError(ValueDatetimeError('%Y-%m-%d'))}, False)]}
```

You can use `JsonParam` without `@validate_params`:

```python
json_data = {}
param = JsonParam(...)
valid_data, errors = param.validate(json_data)  # type: List[JsonError]
```

## Files validation
```python
from flask import Flask

from flask_request_validator import *

app = Flask(__name__)

@app.errorhandler(RequestError)
def handler(e):
    return str(e.files), 400

@app.route('/issue/85', methods=['POST'])
@validate_params(
    File(
        mime_types=['application/pdf'],
        max_size=5 * 1000 * 1000,
        name='document',
    ),
    File(
        mime_types=['image/jpeg'],
        max_size=5 * 1000 * 1000,
        name='photo',
    )
)
def issue_85(valid: ValidRequest):
    return str(valid.get_flask_request().files.keys())
```

Request / Response example:
```bash
curl http://localhost:5000/issue/85 -F "document=@/FULL_PATH_TO.torrent"
# {'files': [FileMimeTypeError('document', 'application/octet-stream', ['application/pdf']), FileMissingError('photo')]}
```
