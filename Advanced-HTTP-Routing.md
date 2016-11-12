# Overview
This document describes the advanced usage of routing system.

# URI-template
The mode of a URI-template, such as `:normal`, is customizable. Developers're able to create new mode, only need to specialize the generic function `ELOQUENT.MVC.ROUTER:PATH-INFO=` for the new mode. For example, the following code defines a new mode, called `:foobar`, which would be matched only when the request's path is `/foobar`:

```lisp
(defmethod eloquent.mvc.router:path-info= ((mode (eql :foobar)) (path-info string) (uri-template string))
  (declare (ignorable uri-template))
  (string= path-info "/foobar"))
```