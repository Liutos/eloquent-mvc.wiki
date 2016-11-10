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

# Advanced topics
- Router system. The router system is highly customizable, allows the developers to define new path-info matcher, the arguments passed to the action's function, etc. See [HTTP Routing](https://github.com/Liutos/eloquent-mvc/wiki/HTTP-Routing) for details.
- Middlewares. The middlewares can control the request process flow or change the request or response. This is also customizable. See [Middlewares](https://github.com/Liutos/eloquent-mvc/wiki/Middlewares) for details.