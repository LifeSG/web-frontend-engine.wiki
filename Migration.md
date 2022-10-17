# mol-frontend-engine → web-frontend-engine v1

## Validation schema

-   All validation rules are now key-value objects
-   Error message is optional and defined via `errorMessage` key

```js
// old
{
	//...
	"validation": [
		"required",
		{ "email": "invalid email" },
		{ "min": [0, "my error message" ] }
	]
}

// new
{
	//...
	"validation": [
		{ "required": true },
		{ "email": true, "errorMessage": "invalid email" }
		{ "min": 0, "errorMessage": "my error message" }
	]
}