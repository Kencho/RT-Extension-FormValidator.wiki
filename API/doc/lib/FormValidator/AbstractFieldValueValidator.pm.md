# File lib/FormValidator/AbstractFieldValueValidator.pm (FormValidator::AbstractFieldValueValidator)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::AbstractFieldValueValidator`](AbstractFieldValueValidator.pm.md)

**Children:**

- [`FormValidator::FieldValueValidators::IsNumeric`](FieldValueValidators/IsNumeric.pm.md)
- [`FormValidator::FieldValueValidators::NonEmpty`](FieldValueValidators/NonEmpty.pm.md)

### Functions

#### `Build`

#### `new(%args)`



The abstract constructor.

**Note**

This ensures that this class won't be constructed itself. Instead, users must instantiate its subclasses directly.
#### `_Init(%args)`



Initialization method.

**Note**

Don't override, as it initializes internal attributes. Instead, call it from the subclasses initializers using `$self->SUPER::_Init(%args)`

**Parameters**

  
- `%args`
  
  A hashmap of arguments for the field value validator. This is specific for every subclass.
  
#### `Validate($field_value, $field_name, %additional_data)`



Validates the field value using this validator.

**Note**

This is an abstract method and must be implemented by its subclasses.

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
  
