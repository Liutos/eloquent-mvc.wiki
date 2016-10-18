# Format of routing config
A routing rule is consist of three components: a HTTP method, a URI template and an function name to handle client request. These components are separated by space characters. Here is an example:

> GET /post/{post_id} com.liutos.paw.controller.post:get

When a request come, the router will search a routing rule list, find a rule matching both HTTP method and path of the request, and finally provide a suitable function's name for handling this request.