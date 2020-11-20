## Scope

When an expression tries to fetch the value of a variable.
The interpreter will try to find in the most nearby scope.

```yaml
- block:
    - var:
        name: a
        type: int
        default_value: 1
    - if:
        # The condition is a constant: true. Hence it will be always passed.
        condition:
            const:
                type: bool
                value: true
        # then is also a scope
        then:
            - var:
                name: a
                type: int
                deafult_value: 2
            - call:
                name: io::print
                params:
                    - get: a
```

The result of the print command is `2`.

