# File lib/FormValidator/AbstractContext.pm (FormValidator::AbstractContext)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::AbstractContext`](AbstractContext.pm.md)

**Children:**

- [`FormValidator::Contexts::Universal`](Contexts/Universal.pm.md)
- [`FormValidator::Contexts::Queue`](Contexts/Queue.pm.md)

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
  
  A hashmap of arguments for the context. This is specific for every subclass.
  
  Possibly used values are:
  
    
  - `inverted` (boolean)
    
    If defined, will set the initial state of the `Inverted` flag.
    

#### `Check(%args)`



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
#### `_Check(%args)`



The actual verification method, called internally by `Init`.

**Note**

This is an abstract method and must be implemented by its subclasses.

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



Gets whether this context inverts its test (i.e., true when the criteria **isn't** met)

**Returns**

`1` when the test will return true if the criteria **isn't** met, `0` for the usual behaviour.
#### `SetInverted($inverted)`



Sets whether this context inverts its test (i.e., true when the criteria **isn't** met)

**Parameters**

  
- `$inverted`
  
  `1` when the test will return true if the criteria **isn't** met, `0` for the usual behaviour.
  
