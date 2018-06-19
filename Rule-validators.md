Every rule validator should extend `FormValidator::AbstractRuleValidator` or one of its subclasses.

## The default rule validators

- `FormValidator::RuleValidators::Always`: An always-pass rule validator. Included mainly for testing purposes.
- `FormValidator::RuleValidators::SingleField`: A basic validator for rules that involve a single field (e.g., a mandatory field, a field that should be a positive integer...) Takes two parameters:

  - `field_selector`: The specification of a field selector (an instance of `FormValidator::FieldSelector` class). See [FieldSelector](../FieldSelector-class) for details on its specification.
  - `value_validators`: The specification of an array of field value validators (instances of `FormValidator::AbstractFieldValueValidator` subclasses). See the page on [Field value validators](../Field-value-validators) for details on their specification.

  Each field selected by the field selector will have its value validated against every value validator.
