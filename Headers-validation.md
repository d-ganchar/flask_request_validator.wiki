Headers validation works first. All other parameters will processed _only after successful validation of headers_. Example:

```
@app.route('/headers')
@validate_params(
    Param('Accept-Language', HEADER, str, rules=[Enum('en-US', 'be-BE')])
)
def headers(valid: ValidRequest):
    return jsonify(valid.get_headers())
```

| Input | Output |
| --- | --- |
| `curl http://localhost:5000/headers` | :red_circle: ["invalid header Accept-Language. value is required"] |
| `curl -H 'Accept-Language: test' http://localhost:5000/headers` | :red_circle: ["invalid header Accept-Language. not allowed, allowed values: en-US\|be-BE"] |
| `curl -H 'Accept-Language: be-BE' http://localhost:5000/headers` | :green_circle: {"Accept-Language": "be-BE"} |