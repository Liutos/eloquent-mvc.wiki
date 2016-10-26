# Order of calling middlewares
In the configuration file named middlewares under the config/ directory, each line contains a full qualified name of function will be called when a request come in. The calling order is from top to down, each middlewares, except the first one, will be invoked depends on its previous one.

# Calling convention
Every function as middlewares must be the following signature

```lisp
((req eloquent.mvc.request:<request>) (next function) &key config)
```

When a middleware function is called, the parameter next will be filled a function which when is called also, will call the next function under the current one in the configuration file.