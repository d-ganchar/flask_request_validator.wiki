## Added nested JSON validation
Example route:

	from flask import Flask, jsonify

	from flask_request_validator import *
	from flask_request_validator.error_formatter import demo_error_formatter
	from flask_request_validator.exceptions import InvalidRequestError

	app = Flask(__name__)
	@app.errorhandler(InvalidRequestError)
	def data_error(e):
	    return jsonify(demo_error_formatter(e))


	@app.route('/json', methods=['POST'])
	@validate_params(
	    JsonParam({
	        'person': JsonParam({
	            'info': JsonParam({
	                # just string with dt
	                'dt': [Datetime('%Y-%m-%d')],
	                'contacts': JsonParam({
	                    # list with strings
	                    'phones': JsonParam([Enum('+375', '+49')], as_list=True),
	                    # list with dicts
	                    'networks': JsonParam(
	                        {'name': [Enum('facebook', 'telegram')]},
	                        as_list=True,
	                    ),
	                    # list with strings
	                    'emails': JsonParam([IsEmail()], as_list=True),
	                }),
	            }),
	        }, ),
	    }, )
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

## The reason for incompatibility

* `Rule`'s does not return a list of errors. `Rule` returns a valid value if not raised `RuleError`(or `ListRuleError`). You can find all collected errors using `InvalidRequestError`. See `demo_error_formatter`. Attention! We do not support `demo_error_formatter`. Demo is just a demo. Feel free to suggest a new formatter.
* We no longer have `kwargs` in `routes`(see `ValidRequest` in the example above).
* [error modifications](https://github.com/d-ganchar/flask_request_validator/commit/a0c7718d157d7a749e3f0d046ca636ab3be3ecc9)

