## v2 to v3 changes
```
# v2
class AbstractRule(object):
    def validate(self, value):
        """
        :return: only errors
        :rtype: list
        """
        raise NotImplementedError()


# v3
class AbstractRule(object):
    def validate(self, value):
        """
        :return: tuple of value and errors
        :rtype: tupple
        """
        raise NotImplementedError()
```
In v3 we can use `**kwargs`:
```
email_rules = CompositeRule(IsEmail(), MinLength(10), MaxLength(20))
params = [
    Param('email', GET, str, rules=email_rules),
    Param('streets', GET, list),
    Param('meta', GET, dict),
)

# v2
@app.route('/person')
@validate_params(*params)
def route_one(email, streets, meta):
    pass

# v3
@app.route('/person')
@validate_params(*params)
def route_one(**kwargs):
    print(kwargs)
```
See [commit](https://github.com/d-ganchar/flask_request_validator/commit/d4f3054b3630c2001416cdd72edf49da1606e493)

## v3 to v4 changes
### Added nested JSON validation
Example route:

    from flask import Flask, jsonify
    
    from flask_request_validator import *
    from flask_request_validator import JsonParam as P
    from flask_request_validator.error_formatter import demo_error_formatter
    from flask_request_validator.exceptions import InvalidRequestError
    
    
    app = Flask(__name__)
    @app.errorhandler(InvalidRequestError)
    def data_error(e):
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
                            dict(name=[Enum('facebook', 'telegram')]),
                            as_list=True,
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


call:

	curl --header "Content-Type: application/json" \
	  --request POST \
	  --data '{"person":{"info":{"dt":"invalid dt","contacts":{"phones":["+375","bad", "+49", "bad2"],"networks":[{"name":"insta"}],"emails":["valid@gmail.com","bad"]}}}}' \
	  http://localhost:5000/json

result:

	[
	  {
	    "errors": [
	      {
	        "list_items": {
	          "1": "not allowed, allowed values: +375|+49",
	          "3": "not allowed, allowed values: +375|+49"
	        },
	        "path": "root|person|info|contacts|phones"
	      },
	      {
	        "list_items": {
	          "0": {
	            "name": "not allowed, allowed values: facebook|telegram"
	          }
	        },
	        "path": "root|person|info|contacts|networks"
	      },
	      {
	        "list_items": {
	          "1": "invalid email address"
	        },
	        "path": "root|person|info|contacts|emails"
	      },
	      {
	        "keys": {
	          "dt": "expected a datetime in %Y-%m-%d format"
	        },
	        "path": "root|person|info"
	      }
	    ],
	    "message": "invalid JSON parameters"
	  }
	]

You can use `JsonParam` without `@validate_params`:

	json_data = {}
	param = JsonParam(...)
	valid_data, errors = param.validate(json_data)  # type: List[JsonError]