# Intro
This is a living document to record various thoughts / considerations / attempts and structure of the JSON schema. It serves as a reference for contributors to the JSON schema and the thought processes that gave rise to the schema used today.

# Guiding principles
- Keep structure simple
- Keep schema readable and easy to understand
- Avoid ambiguous keys

# Considerations

## JSON schema standards

There was an intention to make the JSON schema standard-compliant. One candidate is the <a href="https://json-schema.org/" target="_blank" rel="noopener noreferrer">JSON Schema</a> standards. Aside from the benefits described in the website, adhering to the standards will ease the learning curve to pick up our JSON schema and open up to available tools in their ecosystem (e.g. validator).

However after exploring further, it becomes apparent that it is not suitable for our use case.

As per their standards, the type of fields must be either `string`, `number`, `boolean`, `array`, `object` or `null`. In order to adhere to this, we will need to "guess" the intended field from the JSON provided. For example if a field is of `number` type, we can assume it is a number field or if it is an array of strings, it is probably a set of checkboxes / radio buttons / select field. As you can see, having an array of values already presents some sense of ambiguity and it will get more confusing when the fields get more complex. Granted it is possible to introduce an extra key to define what exactly is the field but that causes more confusions and defeats the intention to follow the standards in the first place.

From the way it is structured, it is more suited to define for the eventual submitted values. E.g. a group of checkboxes will submit as an array of strings while an email field will submit as a string. In contrast, we are using the JSON schema to define the structure of the form rather than the submitted values.

# Changes

## mol-frontend-engine → web-frontend-engine v1 (Status: proposal)

<details>
<summary><h3>Proposed changes in JSON</h3></summary>

<table>
	<tr>
		<th>Current Format</th>
		<th>New Format</th>
	</tr>
	<tr>
		<td valign="top">
			<pre>
{
	"name": "My Form",
	"id": "my-form",
	"schema": {
		"fields": [
			{
				"type": "TEXT",
				"id": "name",
				"title": "Name",
				"className": "my-class-name",
				"validation": [
					{
						"required": "My optional error message"
					}
				]
			},
			{
				"id": "my-age",
				"type": "NUMBER",
				"title": "Age",
				"validation": [
					"required",
					{
						"min": [
							1,
							"Min. 1 year old"
						]
					}
				]
			},
			{
				"id": "my-wrapper",
				"className": "col-2",
				"type": "DIV",
				"children": [
					{
						"id": "my-text",
						"title": "Something",
						"type": "TEXT",
						"validation": [
							"required"
						]
					}
				]
			},
			{
				"id": "my-image-upload",
				"type": "IMAGE_UPLOAD",
				"title": "Provide photos of the issue",
				"description": "Max 3 photos",
				"compress": true,
				"dimensions": {
					"width": 1000,
					"height": 1000
				},
				"editImage": true,
				"outputType": "jpg",
				"uploadOnAddingFile": {
					"method": "post",
					"url": "https://www.my.domain/endpoint"
				},
				"maxFiles": 3,
				"maxSizeInKb": 330,
				"accepts": [
					"jpg",
					"png",
					"heic"
				],
				"validation": [
					"required"
				]
			}
		]
	}
}
			</pre>
		</td>
		<td valign="top">
			<pre>
{
	"id": "my-form",
	"validationMode": "onSubmit",
	"revalidationMode": "onChange",
	"fields": {
		"my-name": {
			"fieldType": "text",
			"label": "Name",
			"className": "my-class-name",
			"validation": [
				{
					"required": true,
					"errorMessage": "My optional error message"
				}
			]
		},
		"my-age": {
			"fieldType": "number",
			"label": "Age",
			"validation": [
				{
					"required": true
				},
				{
					"min": 1,
					"errorMessage": "Min. 1 year old"
				}
			]
		},
		"my-wrapper": {
			"className": "col-2",
			"children": [
				{
					"my-text": {
						"fieldType": "text",
						"label": "Something",
						"className": "my-css-class",
						"validation": [
							{
								"required": true
							}
						]
					}
				}
			]
		},
		"my-image-upload": {
			"fieldType": "imageUpload",
			"label": "Provide photos of the issue",
			"description": "Max 3 photos",
			"compress": true,
			"dimensions": {
				"width": 1000,
				"height": 1000
			},
			"editImage": true,
			"outputType": "jpg",
			"uploadOnAddingFile": {
				"method": "post",
				"url": "https://www.my.domain/endpoint"
			},
			"validation": [
				{
					"required": true
				},
				{
					"max": 3,
					"errorMessage": "Max 3 files"
				},
				{
					"maxSizeInKb": 330
				},
				{
					"accepts": [
						"jpg",
						"png",
						"heic"
					],
					"errorMessage": "My optional error message"
				}
			]
		}
	}
}
    		</pre>
    	</td>
    </tr>

</table>
</details>

### `validationMode` and `revalidationMode`

These are new keys introduced as part of `react-hook-form` and are optional keys.

### Remove `schema` key and make `fields` an object

Instead of nesting the list of fields within the `schema`, the `schema` key has been removed and the `fields` key is moved to the top level. `fields` is changed from array to object and the key of each field is the `id` of the field. It is done this way because `id` is a required key and needs to be unique.

### `fieldType` and `label`

This refers to the keys within individual fields. The original `type` and `title` keys are not suitable because they clash with the native HTML attributes. Hence they are renamed as `fieldType` and `label` respectively. `fieldType` values are also changed from upper snakecase to camelcase to maintain consistency with the keys.

### Validation

This refers to the key within individual fields as well. The validation rules are standardised to always be an array of key-value object with an optional `errorMessage` for customisation. All keys that can prevent submission are moved to the `validation` array, this includes custom keys unique to the field, can refer to the `imageUpload` field example above.
