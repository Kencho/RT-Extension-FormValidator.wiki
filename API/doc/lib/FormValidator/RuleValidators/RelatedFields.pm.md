# File lib/FormValidator/RuleValidators/RelatedFields.pm (FormValidator::RuleValidators::RelatedFields)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::RuleValidators::RelatedFields`](RelatedFields.pm.md)

**Parents:**

- [`FormValidator::AbstractRuleValidator`](../AbstractRuleValidator.pm.md)

### Functions

#### `new()`

Overrides [`FormValidator::AbstractRuleValidator::new`](../AbstractRuleValidator.pm.md)



The constructor.

**Parameters**

  
- `%args`
  
  A hashmap of arguments for the rule validator.
  
  Required values are:
  
    
  - `master_field_selector` (hashref)
    
    The specification (i.e., arguments dictionary) to instantiate a `FormValidator::FieldSelector` object used to select the master fields to apply this rule on.
    
  - `slave_field_selector` (hashref)
    
    The specification (i.e., arguments dictionary) to instantiate a `FormValidator::FieldSelector` object used to select the slave fields to apply this rule on.
    

#### `_Init(%args)`

Overrides [`FormValidator::AbstractRuleValidator::_Init`](../AbstractRuleValidator.pm.md)



Initialization method.

**Note**

Don't override, as it initializes internal attributes. Instead, call it from the subclasses initializers using `$self->SUPER::_Init(%args)`

**Parameters**

  
- `%args`
  
  A hashmap of arguments for the rule validator.
  
  Required values are:
  
    
  - `master_field_selector` (hashref)
    
    The specification (i.e., arguments dictionary) to instantiate a `FormValidator::FieldSelector` object used to select the master fields to apply this rule on.
    
  - `master_value_conditions` (listref of hashrefs)
    
    The specification (i.e., arguments dictionary) to instantiate a list of `FormValidator::AbstractFieldValueValidator` object used to validate the master fields this rule applies to.
    
  - `slave_field_selector` (hashref)
    
    The specification (i.e., arguments dictionary) to instantiate a `FormValidator::FieldSelector` object used to select the slave fields to apply this rule on.
    
  - `slave_value_validators` (listref of hashrefs)
    
    The specification (i.e., arguments dictionary) to instantiate a list of `FormValidator::AbstractFieldValueValidator` object used to validate the slave fields this rule applies to.
    


**See also**

  
- `FormValidator::AbstractContext` for details on other arguments.
  
#### `Validate(%form_data)`

Overrides [`FormValidator::AbstractRuleValidator::Validate`](../AbstractRuleValidator.pm.md)



Validates the form data using this related fields rule.

**See**

`FormValidator::AbstractRuleValidator::Validate` for additional details on this function.
#### `Build`

Inherited from [`FormValidator::AbstractRuleValidator`](../AbstractRuleValidator.pm.md)

#### `_Applies(%args)`

Inherited from [`FormValidator::AbstractRuleValidator`](../AbstractRuleValidator.pm.md)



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
