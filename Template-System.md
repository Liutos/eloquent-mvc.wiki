# Overview
The middleware ELOQUENT.MVC.MIDDLEWARE:FILL-TEMPLATE provides a mechanism to generate text response by filling a template. Here's its usage.

# Configuration
The step of filling templates is optional. If an action's response is used to fill a template, write the configuration in file `config/router.lisp`, attached to the target routing rule. The neccessary option is keyword `:template`, whose value must be set to an existing template file.

For example, assumes the project's root is `/tmp/foobar/`, and all template files are placed in directory `/tmp/foobar/template/`, and there's a template file `index.html`. Here's an routing example:

```lisp
((:get "/foobar" foobar:foobar
       :template "index.html"))
```

The return value by applying function `foobar:foobar` would be used as the materials to fill the template from file `/tmp/foobar/template/index.html`, generating a string that would be send back to client.

## Template Syntax
The action of filling templates is based on the library [HTML-TEMPLATE](http://weitz.de/html-template/), see this library for details about template syntax.