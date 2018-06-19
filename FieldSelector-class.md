The `FormValidator::FieldSelector` class is used mainly to filter the form data into a subset of fields.

Its specification is expected to have one of these values:

- `field_name_regex`: Filters the form to take only those fields whose name matches the given regular expression.
- `field_name`: Takes only the given field from the form.

If no field matched the selector criteria, an empty hashmap will be returned.