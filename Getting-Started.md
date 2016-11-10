# Overview
This document introduces how to use Eloquent-MVC to develop a web application in simple way.
## Installing Eloquent-MVC
This framework is not available on Quicklisp yet, so it must be installed into system manually. Follow the instructions belowed:

1 . Download this repository. For example, run the following commands

```sh
cd /tmp/
git clone 'git@github.com:Liutos/eloquent-mvc.git'
```

2 . After downloading, there's a directory named eloquent-mvc, and there's a file named eloquent-mvc.asd under it. In order to use this framework, it must be awared by the Quicklisp. Now creates a symbolic link in the project directory of Quicklisp. Run the following commands

```sh
cd ~/quicklisp/quicklisp/
ln -s /tmp/eloquent-mvc/eloquent-mvc.asd .
```

3 . Now the Quicklisp is able to find and load this framework. Switch to a running SLIME environment, enter the following code and press the enter key:

```lisp
(ql:quicklisp 'eloquent-mvc)
```

## Create a project
The Eloquent-MVC provides a function for creating a project satisfied the structure conventions quickly. This function, ELOQUENT.MVC.PROJECT::MAKE-PROJECT, is built on the QUICKPROJECT:MAKE-PROJECT. Assumes we're going to start a project named "foobar", under the directory "/tmp/", run the following Common Lisp code:

```lisp
(eloquent.mvc.project::make-project "/tmp/foobar")
```

## Write the first function
Now let's write a function for processing request in the project "foobar". In the directory /tmp/foobar/, there's a file "foobar.lisp". Write the following code in this file:

```lisp
(defun foobar (request)
  (request.mvc.response:respond
   "Hello, world!"))
```

Press `C-c C-e` in Emacs to compile this form. The parameter REQUEST is ignorable, so the function FOOBAR can be called as followed:

```lisp
(foobar nil)
```

The value returned is displayed as an unreadable object. It's an instance of class ELOQUENT.MVC.RESPONSE:<RESPONSE>, and the dispatcher module in Eloquent-MVC can handle it correctly.

## Define router
The Eloquent-MVC needs an instruction to find a proper function when a HTTP request income, this instructions is called router rules. The router rules are defined in the file "router.lisp" under the directory "config/" of the project. Here it is:

```lisp
((:get "/foobar" foobar::foobar))
```

This rule means when a HTTP request, whose method is GET and path is "/foobar" or "/foobar/", will be passed as the parameter to function FOOBAR::FOOBAR. And the return value of calling this function will be send back to the client in proper form.

The document about the router system is here: https://github.com/Liutos/eloquent-mvc/wiki/HTTP-Routing

## Configuration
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

# Advanced topics
- Router system. The router system is highly customizable, allows the developers to define new path-info matcher, the arguments passed to the action's function, etc. See [HTTP Routing](https://github.com/Liutos/eloquent-mvc/wiki/HTTP-Routing) for details.
- Middlewares. The middlewares can control the request process flow or change the request or response. This is also customizable. See [Middlewares](https://github.com/Liutos/eloquent-mvc/wiki/Middlewares) for details.