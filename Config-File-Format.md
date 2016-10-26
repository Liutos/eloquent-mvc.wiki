# Format of config file
A file named "eloquent-mvc.yaml" under the directory /config/ is the default configuration file. It's in YAML format, which is easy to read and write by human when using for presenting data(Of course configuration is a kind of data).

The keys supported by this framework and its middlewares are listed below

# application
The value of this key is a map. It defines the aspects of application
## root
The absolute path of the project's directory

# log
This value controls the behavior of package ELOQUENT.MVC.LOGGER
## directory
The absolute path of the directory used to store all log files

# server
The value of this key is a map. It controls the behavior of server by means of CLACK
## port
The port number to be listend by the web server

# static-file
This value controls the aspect of middleware ELOQUENT.MVC.MIDDLEWARE:STATIC-FILE
## prefix
All the request, whose PATH-INFO slot starts with this value, can be handled by this middleware. It will search a file whose name is the same as the suffix under the directory /static/.