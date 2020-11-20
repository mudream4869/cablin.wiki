
If-branch logic can be comprehended as the c++ code:

```cpp
if (condition) {
   // ...
}
```

The code shown below will execute the `then` part if the variable `c` is true.
The `then` part only contains a function calling command which calls the print function to print variable `a`.

```yaml
- if:
    condition:
      get: c
    then:
      - call:
          name: io::print
          params:
            - get: a
```

The structure of `else` is similar.

```yaml
- if:
    condition:
      get: c
    then:
      - call:
          name: io::print
          params:
            - get: a
    else:
      - call:
          name: io::print
          params:
            - get: b 
```
