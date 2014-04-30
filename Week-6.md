## Mobile 

### Touch Events

## Server Side Programming

Everything we've done this semester has been an example of "client-side" programming.  The JavaScript code we write is executed by the browser itself and runs on the user's local computer.   For controlling the local behavior of a web page this is enough.  However, there are lots of tasks that web applications perform that can only be accomplished with server-side programming.

After all, we have been running server-side programs all along.  Every time we type `python -m SimpleHTTPServer` we are running a simple server program written in python.  What does this server program do?  It takes requests ("Could I please have that index.html file?") and responds to those requests ("Here, enjoy this index.html file!").  This is all this simple HTTP server can do, handle HTTP Requests and serve up files.

We don't need python for this.  We can write server-side programs in all sorts of languages (php, ruby, java, the list goes on) including JavaScript.  For example, here's a simple HTTP Server written in JS.

```
var handleRequest = function (request, response) {
  response.writeHead(200, {'Content-Type': 'text/plain'});
  response.end('Hello World\n');
};

var http = require('http');
var server = http.createServer(handleRequest);
server.listen(8080);
```

This server is even more simple than the python one.  It doesn't even serve any files. No matter what the request might be, the only response ever is "Hello World".  This server is written in JavaScript using [node.js](http://nodejs.org/), a platform for building JavaScript network applications.  We'll be getting to the specifics of how this example works later.

## What do we need server-side programming for?






