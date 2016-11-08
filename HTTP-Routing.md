# Format of routing config
A routing rule is consist of at least three components: a HTTP method, a URI template and a name to the function handled a client request. These components are collected into a list, and all these lists are collected as a complete router rules. Here is an example:

```lisp
((:get "/foobar" com.liutos.paw.controller:foobar)
 (:get (:strict "/bytes") com.liutos.paw.controller:bytes)
 (:get #/"/post/\\w+" com.liutos.paw.controller:get-by-id))
```

When a request comes, the function ELOQUENT.MVC.ROUTER::GET will be called, search in the routing rules, to find a rule whose method and uri-template both matches the corresponding part of request. Then return the action in this rule, as the final handler for this request.

## Syntax about uri-template
The second part in router rule, so called uri-template, has not just one form as string. It can be a string or a list whose first element is one of the following keywords:

```lisp
:normal
:regexp
:strict
```

The keyword :NORMAL, as the default one, means the path-info from a request matches the uri-template, if they're different only at the last slash character. For example, path-info "/foobar/" matches the uri-template "/foobar" in :NORMAL mode.

The keyword :REGEXP, as its name, means the path-info from a request matches the uri-template when the regular expression from uri-template matches the path-info. For example, uri-template "/post/\\w+" can captures "/post/abc" and "/post/def" and many others.

The keyword :STRICT means the uri-template matches a request only when the path-info is the same string as the uri-template. The tail slash is not ignorable in this mode.

In the code above, there's a special notation #/"/post/\\w+". Sequence "#/" is a dispatch reader macro. It's equivalent to the form

```lisp
(:regexp "/post/\\w+")
```

It's useful because regular expressions are used in many cases.

## Customize
The mechanism of matching path-info and uri-template is customizable. This is handled by the generic function PATH-INFO= exported from package ELOQUENT.MVC.ROUTER. Specilized the first parameter to a (eql :keyword) form, a new mode is created. For example, in the source code of Eloquent-MVC, the :STRICT mode is implemented by the following code:

```lisp
(defmethod path-info= ((mode (eql :strict)) (path-info string) (uri-template string))
  "Return true when PATH-INFO is the same as URI-TEMPLATE."
  (string= path-info uri-template))
```