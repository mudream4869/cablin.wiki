# Cablin

Cablin is a schema for GUI scripting.

It should be easy to parse and easy to edit by GUI.

## Small Cablin example in YAML

The code shown below is the **Hello World** script of Cablin.

```yaml
- import: io

- func:
    name: main
    body:
      - call:
          name: io::print
          params:
            - const:
                type: string
                value: Hello world
```

## Demonstration of the example

```yaml
# Import io module, because we need `io::print` function.
- import: io

# Declare the main function.
# The function with the name "main" will be the entrance point when executing the script by the interpreter.
- func:
    name: main
    
    # Body is a list of "command"
    body:
    
      # Call a function which named "print" in io module
      - call:
          name: io::print
          
          # Params describe the parameters pass to the function
          # Here we pass a string "Hello world"
          params:
            - const:
                type: string
                value: Hello world
```

## More examples

* Variable definition and assignment
* If-then-else
* While loop
* Module and Function call
* Define a function
* Make a module
* Local variables and the scope
* Global variables (module variables)