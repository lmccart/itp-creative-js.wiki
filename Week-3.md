##HTML
* Primary task of web browser is to display HTML objects in a window.
HyperText Markup Language (HTML) is the core language of nearly all Web content. Most of what you see on screen in your browser is described, fundamentally, using HTML. More precisely, HTML is the language that describes the structure and the semantic content of a Web document. 
* HTML uses a pre-defined set of elements to identify content types. Elements contain one or more "tags" that contain or express content. Tags are surrounded by angle brackets, and the "closing" tag (the one that indicates the end of the content) is prefixed by a forward slash. Some examples include `<html>`, `<head>`, `<body>`, `<img>`, `<title>`, `<p>`, `<div>`, `<a>`, `<br>`, `<em>`, `<h1>`, `<h2>`, `<canvas>`, `<embed>`.
   * http://www.simplehtmlguide.com/cheatsheet.php
   * https://developer.mozilla.org/en-US/docs/Web/HTML
* document object -- HTML document
* window object -- window or frame that displays the document. 
   * Also serves as the global object and global execution context for client-side JavaScript code.
   * Has built-in self-referential property “window” and “self” (the two are interchangeable, window is a little more common).
   * Because window is the highest global object, all global vars are actually properties of window. The following statements are equal:
   ```
   var x = 10;
   window.x = 10;
   ```
   * Generally you are working in one window or frame. It is possible to write JS applications that span multiple windows. For these, global variables in one window are not accessible from other windows.
* There are a few other built-in objects besides document and window, including navigator, history, location, frames[], screen. You don’t need to do much with these now, but just FYI.
		

##Homework
* [Section 1, Lauren](https://github.com/lmccart/itp-creative-js/wiki/Week-3-Homework-Lauren)
* [Section 2, Dan](https://github.com/lmccart/itp-creative-js/wiki/Week-3-Homework-Dan)