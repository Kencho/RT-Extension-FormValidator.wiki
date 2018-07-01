# File lib/FormValidator/FieldSelector.pm (FormValidator::FieldSelector)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::FieldSelector`](FieldSelector.pm.md)

### Functions

#### `Build`

#### `new()`



The constructor.
#### `_Init`

#### `FieldNameRegex()`



Gets the field name regex of this selector.

**Returns**

A string with the current field name regex.
#### `SetFieldNameRegex($field_name_regex)`



Sets the field name regex of this selector.

**Parameters**

  
- `$field_name_regex` (string)
  
  A string with the new field name regex.
  
#### `FieldName()`



Gets the field name of this selector.

**Returns**

A string with the current field name.
#### `SetFieldName($field_name)`



Sets the field name of this selector.

**Parameters**

  
- `$field_name` (string)
  
  A string with the new field name.
  
#### `Filter(%form_data)`



Filters the form data so only the fields specified by this selector remain.

**Parameters**

  
- `%form_data` (hashmap)
  
  The form data to filter.
  

**Returns**

The filtered form data.
#### `_FilterByNameRegex(%form_data)`



Filters the form data using this instance's name regex.

**Parameters**

  
- `%form_data` (hashmap)
  
  The form data to filter.
  

**Returns**

The filtered form data.
#### `Matches($field_name)`



Tests a field's name against this selector.

**Parameters**

  
- `$field_name` (string)
  
  The field's name to test.
  

**Returns**

`1` if `$field_name` matches the selector's rules; `0` otherwise.
#### `_MatchesNameRegex($field_name)`



Tests whether the field name matches this selector's field name regex.

**Parameters**

  
- `$field_name`
  
  The field name to test against this selector.
  

**Returns**

`1` if the name matches the selector's field name regex; `0` otherwise.
#### `_MatchesName($field_name)`



Tests whether the field name matches this selector's field name.

**Parameters**

  
- `$field_name`
  
  The field name to test against this selector.
  

**Returns**

`1` if the name matches the selector's field name; `0` otherwise.
