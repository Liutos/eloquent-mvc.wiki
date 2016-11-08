# Overview
This is a tutorial on how to use the Eloquent-MVC to develop a web application.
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