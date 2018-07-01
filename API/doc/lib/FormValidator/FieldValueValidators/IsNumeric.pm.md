# File lib/FormValidator/FieldValueValidators/IsNumeric.pm (FormValidator::FieldValueValidators::IsNumeric)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::FieldValueValidators::IsNumeric`](IsNumeric.pm.md)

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
  
    
  - `integer_only` (boolean)
    
    If set to true (`1`) only integer numbers will be considered valid. Set to false (`0`, default) to allow both integers and decimals as valid values.
    
  - `positive_only` (boolean)
    
    If set to true (`1`) only positive numbers will be considered valid. Set to false (`0`, default) to allow both positives and negatives as valid values.
    

#### `_Init`

Overrides [`FormValidator::AbstractFieldValueValidator::_Init`](../AbstractFieldValueValidator.pm.md)

#### `IntegerOnly()`



Gets whether or not decimal values will be valid or not.

**Returns**

True (`1`) if only integer values will be valid. False (`0`) otherwise.
#### `SetIntegerOnly($integer_only)`



Sets whether or not decimal values will be valid or not.

**Parameters**

  
- `$integer_only` (boolean)
  
  True (`1`) if only integer values should be valid. False (`0`) otherwise.
  
#### `PositiveOnly()`



Gets whether or not negative values will be valid or not.

**Returns**

True (`1`) if only positive values will be valid. False (`0`) otherwise.
#### `SetPositiveOnly($positive_only)`



Sets whether or not negative values will be valid or not.

**Parameters**

  
- `$positive_only` (boolean)
  
  True (`1`) if only positive values should be valid. False (`0`) otherwise.
  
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

