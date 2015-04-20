Fields can be defined by creating a JSON file in the `fields` folder.

This JSON file is an array of "field arrays", which contain the following keys:
 - `keys` : an array of strings to use as the field keys
 - `value` : the value of the field.

For example, a JSON file containing:
```json
[
	{
		"keys": ["c", "red"],
		"value": "\u00A7c"
	},
	{
		"keys": ["d", "pink"],
		"value": "\u00A7d"
	}
]
```
will define the fields `c` and `red` to the value `\u00A7c` and fields `d` and `pink` to the value `\u00A7d`.