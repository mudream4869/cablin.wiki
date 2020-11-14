# Spec of Cablin

## Notation

The **code** is specified using the YAML.

## Identifier

An identifier can contain any char **in the current version**. However, there will be more restrictions in the future version.

## Value and Type

Cablin provides 5 types:

* 32-bits Integer
* 64-bits Integer
* Float
* Boolean
* String

## Module

A module will be a sequence of:

- definition of module-variables
- definition functions
- import

```yaml
- <function def/var def/import>
- <function def/var def/import>
- <function def/var def/import>
# ...
```

## Import

Import a user module or **builtin module**

```yaml
import: <module name>
```

## Function Definition

Function definition requires:

- `name`: An identifier to be its name.
- `params`: List of parameters
- `body`: Function's body a sequence of commands. When calling this function,
  the interpreter will execute commands sequentially.

```yaml
func:
  name: <function name>
  params: # list of parameter
    - name: <variable name 1>
      type: <type name 1>
    - name: <variable name 2>
      type: <type name 2>
      # ...
  body: # list of command
    - <command_1>
    - <command_2>
    # ...
```

## Expression

The interpreter will calculate the expression and get a value.
Here are the types of expression.

### Get variable

Get a variable's value. 

```yaml
get: <variable name>
```

### Constant

Use a constant straightforwardly.

```yaml
const:
  type: <type name>
  value: <value>
```

### Function call

Use the result of the function call.

```yaml
<same as function call command>
```

## Command

### Variable Definition

To define a variable, we need:

- `name`: A identifier for its name
- `type`: Name of its type
- `default_value`: Default value

When this command occur in module scope, it will define a module variable (global variable), which is visible to all the function.

When this command use in a function, it will define a local variable.

```yaml
var:
  name: <variable name>
  type: <type name>
  default_value: <value>
```

### Variable Assignment

Variable assignment will assign the calculate result of source expression to target variable.

```yaml
assign:
  target: <variable name>
  source:
    <expr>
```

### Function Call

Function call will call a function by calculating the result of a list of expressions.

```yaml
call:
  name: <function name>
  params: # list of expresssion
    - <expression_1>
    - <expression_2>
    # ...
```

### If

**If** calculate the result of the expression is `true`, the interpreter will execute the command sequence in `then`, otherwise in `else`.

```yaml
if:
  condition:
    <expression>
  then: # list of command
    - <command_1>
    - <command_2>
    # ...
  else: # list of command
    - <command_1>
    - <command_2>
    # ...
```

### While

While command provides loop-logic.

Before entering a while loop, the interpreter will calculate the condition. If it's true, the interpreter will execute the command sequence in `body`, otherwise no execution.

The body will be executed again and again until the condition become false.

```yaml
while:
  condition:
    <expression>
  body: # list of command
    - <command_1>
    - <command_2>
    # ...
```

### Countinue/Break

**Continue** and **Break** are flow control commands for the While command. Both of them will affect the nearest While command.

**Continue** will jump to the next cycles, While **Break** will jump out of the While command.

```yaml
continue:
break:
```

### Block

Create a scope for variables.

```yaml
block:
  - <command_1>
  - <command_2>
  # ...
```

### Return

Return the calculate result of an expression in a function.

```yaml
return:
  <expression>
```