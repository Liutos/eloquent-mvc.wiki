# Installation
Eloquent-MVC is not available on Quicklisp. Follow instructions belowed to install it manually.

1 . Download this repository

```sh
cd /tmp/
git clone 'git@github.com:Liutos/eloquent-mvc.git'
```

2 . Let Quicklisp know how to load this framework

```sh
cd ~/quicklisp/quicklisp/
ln -s /tmp/eloquent-mvc/eloquent-mvc.asd .
```

3 . Load this framework:

```lisp
(ql:quicklisp 'eloquent-mvc)
```