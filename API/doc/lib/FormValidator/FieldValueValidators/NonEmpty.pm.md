# File lib/FormValidator/FieldValueValidators/NonEmpty.pm (FormValidator::FieldValueValidators::NonEmpty)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::FieldValueValidators::NonEmpty`](NonEmpty.pm.md)

**Parents:**

- [`FormValidator::AbstractFieldValueValidator`](../AbstractFieldValueValidator.pm.md)

### Functions

#### `new()`

Overrides [`FormValidator::AbstractFieldValueValidator::new`](../AbstractFieldValueValidator.pm.md)



The constructor.

**Parameters**

  
- `%args`
  
  A hashmap of arguments for the field value validator.
  
  Optional values are:
  
    
  - `trim_spaces` (boolean)
    
    If set to true (`1`, default) the spaces will be trimmed and considered an empty field. Set to false (`0`) to allow spaces as a valid value.
    

#### `_Init`

Overrides [`FormValidator::AbstractFieldValueValidator::_Init`](../AbstractFieldValueValidator.pm.md)

#### `TrimSpaces()`



Gets whether or not spaces in the value will be trimmed or not.

**Returns**

True (`1`) if the spaces will be trimmed. False (`0`) otherwise.
#### `SetTrimSpaces($trim_spaces)`



Gets whether or not spaces in the value will be trimmed or not.

**Parameters**

  
- `$trim_spaces` (boolean)
  
  True (`1`) if the spaces should be trimmed. False (`0`) otherwise.
  
#### `Validate($field_value, $field_name, %additional_data)`

Overrides [`FormValidator::AbstractFieldValueValidator::Validate`](../AbstractFieldValueValidator.pm.md)



Validates the field value using this validator.

**Parameters**

  
- `$field_value` (scalar)
  
  The value of the field as a scalar.
  
- `$field_name` (string)
  
  The name of the field being validated.
  
- `%additional_data` (hashmap)
  
  Any additional data a rule validator may pass to this field value validator.
  

**Returns**

A pair of values:

  
- `$ok` (boolean)
  
  Whether the validation passed (`1`) or not (`0`).
  
- `@messages` (list of strings)
  
  A list of reasons why, in case the validation didn't pass.
  
#### `Build`

Inherited from [`FormValidator::AbstractFieldValueValidator`](../AbstractFieldValueValidator.pm.md)

