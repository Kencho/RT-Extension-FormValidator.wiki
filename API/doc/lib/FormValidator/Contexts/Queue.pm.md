# File lib/FormValidator/Contexts/Queue.pm (FormValidator::Contexts::Queue)

[[_TOC_]]

## API details

### General class information

**Package:** [`FormValidator::Contexts::Queue`](Queue.pm.md)

**Parents:**

- [`FormValidator::AbstractContext`](../AbstractContext.pm.md)

### Functions

#### `new(%args)`

Overrides [`FormValidator::AbstractContext::new`](../AbstractContext.pm.md)



The constructor.

**Parameters**

  
- `%args`
  
  A hashmap of arguments for the context.
  
  Expected values are: 
  
    
  - `queue_id` (integer|string)
    
    The queue id number or name for the queue that this context represents. Defaults to `undef`
    

#### `_Init`

Overrides [`FormValidator::AbstractContext::_Init`](../AbstractContext.pm.md)

#### `_Check(%args)`

Overrides [`FormValidator::AbstractContext::_Check`](../AbstractContext.pm.md)



Checks that the context queue requirements are met.

**Parameters**

  
- `%args`
  
  A hashmap of arguments that are expected to meet the context criteria.
  
  Expected keys are at least: 
  
    
  - `queue_id`
    
    The queue id number or name.
    


**Returns**

`1` if the `queue_id` argument meets the context queue criteria, `0` if it doesn't.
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
  
