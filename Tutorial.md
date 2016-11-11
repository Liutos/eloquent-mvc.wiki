# Overview
This tutorial aims to develop a smallest web application in Eloquent-MVC.

# Create a project
The function `ELOQUENT.MVC.PROJECT:MAKE-PROJECT` can be used to create a project's directory. If the target project's name is `"foobar"` and its parent directory is `"/tmp/"`, the following code can create the project for you:

```lisp
(eloquent.mvc.project:make-project #P"/tmp/foobar")
```

# Define an action
In Eloquent-MVC, a function called by dispatcher when handling a request is an action. The most simple action is a function receives a HTTP request, and sends a string response.

In the `foobar` project, write the following code in file `foobar.lisp` and press `C-c C-e` to compile it:

```lisp
(defun foobar (request)
  (declare (ignorable request))
  (request.mvc.response:respond
   "Hello, world!"))
```

This function can be tested as followed:

```lisp
(foobar nil)
```

The return value is an instance of class `ELOQUENT.MVC.RESPONSE:<RESPONSE>`, and it would be send back to client in proper form.

# Define a routing rule
In Eloquent-MVC, a routing rule would be looked up when a HTTP request came, and if the action of the first rule matched a request would be invoked, to generate a response for the client. All the routing rules are defined in file `router.lisp` under directory `config/`. Here's an example:

```lisp
((:get "/foobar" foobar::foobar))
```

The rule aboved explained as belowed:
1 . `:get` is the HTTP method GET;
1 . `"/foobar"` is the pattern a request must be matched;
1 . `foobar::foobar` is the action

Therefor, an HTTP GET request with path `/foobar` would be handled by action `foobar::foobar`.

# Configuration
The final step before starting an Eloquent-MVC-based project is to write its configuration. The configuration is written in the file "eloquent-mvc.yaml" under the directory "config/" of project, in YAML format. Here's a simple sample:

```
application:
  root: /tmp/foobar/
log:
  directory: /tmp/foobar/log/
server:
  port: 8087
  server: hunchentoot
static-file:
  prefix: /assets/
```

The document about configuration is here: https://github.com/Liutos/eloquent-mvc/wiki/Config-File-Format

## Start the web server
Finally, the project can be startted now. Run the following code in the REPL:

```lisp
(eloquent.mvc.loader:load "/tmp/foobar/")
```

The CLACK:CLACKUP, the base of Eloquent-MVC, will start the web server, HUNCHENTOOT, listened on port number 8087, and wait for incomming HTTP request. Before testing, the directory for storing log files must be created manually. Run the following command in your favorite shell:

```sh
mkdir /tmp/foobar/log
```

And now you can go to http://localhost:8087/foobar to see the message generating by FOOBAR.