# File lib/FormValidator/AbstractRuleValidator.pm (FormValidator::AbstractRuleValidator)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::AbstractRuleValidator`](AbstractRuleValidator.pm.md)

**Parents:**


**Children:**

- [`FormValidator::RuleValidators::RelatedFields`](RuleValidators/RelatedFields.pm.md)
- [`FormValidator::RuleValidators::Always`](RuleValidators/Always.pm.md)
- [`FormValidator::RuleValidators::SingleField`](RuleValidators/SingleField.pm.md)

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
  
  A hashmap of arguments for the rule validator. This is specific for every subclass.
  
#### `Validate(%form_data)`



Validates the form data using this rule.

**Note**

This is an abstract method and must be implemented by its subclasses.

**Parameters**

  
- `%form_data` (hashmap)
  
  The whole form data as a hashmap.
  

**Returns**

A pair of values:

  
- `$ok` (boolean)
  
  Whether the validation passed (`1`) or not (`0`).
  
- `@messages` (list of strings)
  
  A list of reasons why, in case the validation didn't pass.
  
#### `_Applies(%args)`



Determines whether the rule applies to a certain set of arguments or not.

**Note**

This is an abstract method and must be implemented by its subclasses.

**Note**

Internal function. Do not use from outside of this module.

**Parameters**

  
- `%args`
  
  A hashmap of arguments that are expected to meet the selection criteria.
  

**Returns**

`1` if the arguments meet the selection criteria, `0` if they don't.
