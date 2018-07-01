# File lib/FormValidator/Contexts/Universal.pm (FormValidator::Contexts::Universal)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::Contexts::Universal`](Universal.pm.md)

**Parents:**

- [`FormValidator::AbstractContext`](../AbstractContext.pm.md)

### Functions

#### `new()`

Overrides [`FormValidator::AbstractContext::new`](../AbstractContext.pm.md)



The constructor.

**Parameters**

  
- `%args`
  
  A hashmap of arguments for the context. No values are expected here, but may be used by a superclass.
  
#### `_Init`

Overrides [`FormValidator::AbstractContext::_Init`](../AbstractContext.pm.md)

#### `_Check(%args)`

Overrides [`FormValidator::AbstractContext::_Check`](../AbstractContext.pm.md)



Checks that the context requirements are met.

**Returns**

Always `1` (although it will be negated if `Inverted`, i.e., no context meets the criteria).
#### `Build`

Inherited from [`FormValidator::AbstractContext`](../AbstractContext.pm.md)

#### `Check(%args)`

Inherited from [`FormValidator::AbstractContext`](../AbstractContext.pm.md)



Checks that the context requirements are met.

**Note**

Don't override this method, as it does some common operations (like inverting the result when applicable). Override `_Init` instead.

**Parameters**

  
- `%args`
  
  A hashmap of arguments that are expected to meet the context criteria.
  
  Expected keys are: 
  
    
  - `action`
    
    The action this validation is called against (e.g., `Item/Create`, `Item/Update`).
    
  - `queue_id`
    
    The queue id number or name.
    


**Returns**

`1` if the arguments meet the context criteria, `0` if they don't.
#### `Inverted()`

Inherited from [`FormValidator::AbstractContext`](../AbstractContext.pm.md)



Gets whether this context inverts its test (i.e., true when the criteria **isn't** met)

**Returns**

`1` when the test will return true if the criteria **isn't** met, `0` for the usual behaviour.
#### `SetInverted($inverted)`

Inherited from [`FormValidator::AbstractContext`](../AbstractContext.pm.md)



Sets whether this context inverts its test (i.e., true when the criteria **isn't** met)

**Parameters**

  
- `$inverted`
  
  `1` when the test will return true if the criteria **isn't** met, `0` for the usual behaviour.
  
