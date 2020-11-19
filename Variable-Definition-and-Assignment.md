In Cablin, a variable should be **defined** before using it.

## Define a Variable

* Define an integer variable which name is `a` and the default value is `1`.

```yaml
- var:
    type: int
    name: a
    default_value: 1
```

* Define a string variable which name is `b` and the default value is `Hello string`

```yaml
- var:
    type: string
    name: b
    default_value: Hello string
```

## Assign a Variable with a Value


* `a = a + b`:

The Cablin interpreter doesn't support infix expression currently. Instead, it provides a built-in function `op::plus`. Input two values, and return their sum.

Hence, in the `source`, we call function `op::plus` and get `a + b`. 

```yaml
- assign:
    target: a
    source:
      call:
        name: op::plus
        params:
          - get: a
          - get: b
```