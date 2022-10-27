# mol-frontend-engine → web-frontend-engine v1

## Removal of schema key and update fields as an object

- `schema` key has been removed
- `fields` key is moved to the top level
-  `fields` is changed from array to object
- The key of each field is the `id` of the field

```js
// old
{
	"name": "My Form",
	"id": "my-form",
	"schema": {
		"fields": [
			{
				"id": "field-id",
				//...
			}
		]
	}
}

// new
{
	"name": "My Form",
	"id": "my-form",
	"fields": {
		"field-id": {
			//...
		}
	}
}
```

## validationMode and revalidationMode

- New top-level keys introduced as part of `react-hook-form`
- Optional but have drastic impact to validation behaviours, refer to storybook for more info

```js
// new
{
	"id": "my-form",
	"validationMode": "onSubmit",
	"revalidationMode": "onChange",
	//...
}
```

## fieldType and label

- `type` key of each field has been renamed as `fieldType`
- The values are now in kebab-case, please refer to the respective fields in the storybook for more info
- `title` key has been renamed as `label`

```js
// old
{
	//...
	{
		"type": "TEXT",
		"title": "Name",
		"id": "my-input",
		//...
	}
}
// new
{
	//...
	"my-input": {
		"fieldType": "text",
		"label": "Name",
		//...
	}
}
```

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