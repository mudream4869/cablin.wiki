# Spec of Cablin

## Value and Type

Cablin provides 5 types:

* 32-bits Integer
* 64-bits Integer
* Float
* Boolean
* String

## Module

A module will be the set of:

- definition of module-variables
- definition functions
- import

```yaml
- <function def/var def/import>
- <function def/var def/import>
- <function def/var def/import>
```

## Import

Import a user package or **builtin package**

```yaml
import: <package name>
```

## Function Definition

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

### Get variable

```yaml
get: <variable name>
```

### Constant

```yaml
const:
  type: <type name>
  value: <value>
```

### Function call

```yaml
<same as function call command>
```

## Command

### Variable Definition

```yaml
var:
  name: <variable name>
  type: <type name>
  default_value: <value>
```

### Variable Assignment

```yaml
assign:
  target: <variable name>
  source:
    <expr>
```

### Function Call

```yaml
call:
  name: <function name>
  params: # list of expr
    - <expr_1>
    - <expr_2>
    # ...
```

### If

```yaml
if:
  condition:
    <expr>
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

```yaml
while:
  condition:
    <expr>
  body: # list of command
    - <command_1>
    - <command_2>
    # ...
```

### Countinue/Break

```yaml
continue:
break:
```

### Block

```yaml
block:
  - <command_1>
  - <command_2>
  # ...
```

### Return

```yaml
return:
  <expression>
```