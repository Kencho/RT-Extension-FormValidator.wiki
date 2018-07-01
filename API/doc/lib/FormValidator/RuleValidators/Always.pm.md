# File lib/FormValidator/RuleValidators/Always.pm (FormValidator::RuleValidators::Always)

## API details

### General class information

**Package:** [`FormValidator::RuleValidators::Always`](Always.pm)

**Parents:**

- [`FormValidator::AbstractRuleValidator`](../AbstractRuleValidator.pm)

### Functions

#### `new()`

Overrides [`FormValidator::AbstractRuleValidator::new`](../AbstractRuleValidator.pm)



The constructor.

**Parameters**

  
- `%args`
  
  A hashmap of arguments for the rule validator. No values are expected here, but may be used by a superclass.
  
#### `_Init`

Overrides [`FormValidator::AbstractRuleValidator::_Init`](../AbstractRuleValidator.pm)

#### `Validate(%form_data)`

Overrides [`FormValidator::AbstractRuleValidator::Validate`](../AbstractRuleValidator.pm)



Validates the form data using this "always pass" rule.

**See**

`FormValidator::AbstractRuleValidator::Validate` for additional details on this function.
#### `_Applies(%args)`

Overrides [`FormValidator::AbstractRuleValidator::_Applies`](../AbstractRuleValidator.pm)



Checks that the selector requirements are met.

**Note**

Internal function. Do not use from outside of this module.

**Returns**

Always `1` (i.e., always applies).
#### `Build`

Inherited from [`FormValidator::AbstractRuleValidator`](../AbstractRuleValidator.pm)

