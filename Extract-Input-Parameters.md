# Introduction

There're some macros defined in package `ELOQUENT.MVC.CONTROLLER` for extracting values and binding them to variables declared by developers, similar to macros such as `WITH-ACCESSORS` or `WITH-SLOTS`. The following is their introduction.

# Macros

## JSON-BODY-BIND

This macro is used for extracting values from incomming HTTP body of request, whose Content-Type is application/json, Its usage is

```lisp
(json-body-bind
    ((extras "extras")
     (uri "uri"))
    request
  ...)
```

A valid form of incomming HTTP body is

```
{
  "extras": 1,
  "uri": "http://example.com"
}
```

The variable `extras` will bind with integer 1 and `uri` with string "http://example.com".

## QUERY-STRING-BIND

This macro is similar to `JSON-BODY-BIND`, except it acts extracting on query string of request. The syntax is the same as above one.

# Advanced Usage

There're some keyword arguments available after the field name in the binding part of `JSON-BODY-BIND` and `QUERY-STRING-BIND`.

## :REQUIREP

If `:requirep` is specified and its value is not NIL, the value extracted from request(no matter JSON or query string) must not be NIL. Otherwise, a HTTP response of status code 400 will be responded.

## :TYPE

By specifying the `:type` keyword parameter, the value extracted will be converted to the target type before binding to a variable. Now this argument supports

### :INTEGER

Use the `PARSE-INTEGER` for generating a integer value from the string extracted from request

## :DEFAULT

If the path specified in binding part could not locate a exsiting value from request, and the variable is nullable, the argument passed to this keyword parameter will be used as the value extracted