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
	
##CSS
* Web browsers display HTML-structured text styled with Cascading Style Sheets (CSS). HTML defines the content, CSS supplies the presentation.
* https://developer.mozilla.org/en-US/docs/Web/CSS/Reference
* https://developer.mozilla.org/en-US/docs/Web/Guide/CSS/Getting_started
* You can set style properties inline using the style attribute. 
   * Inside the quotes, you place one or more property:value pairs, separated by semicolons.
   ```html
   <div style=”width:400px; background:#FF0000; font-size: 18px;”>This is some text.</div>
   ```
* Inline style is a good quick fix, but a better way to style an HTML page is to use an external stylesheet file. This lets you keep a better separation between content and presentation and avoid repeating code. 
   * Create a file like style.css, and link to it in the header of the HTML file.
   ```html
   <link rel="stylesheet" type="text/css" href="style.css">
   ```
   * Inside style.css, you create CSS rules linking a particular selector to one or more property:value pairs.
   ```css
   selector {
      property: value;
      property: value;
      property: value;
   }
   ```
   * A selector may be:
      * A general tag type, specified by p, body, a.
      * A class, specified by “.” and the name of the class. Classes can be applied to multiple elements in an HTML document.
      * An id, specified by “#” and the id. IDs should only be applied to one element in an HTML document.
   ```css
   <p class="key" id="principal">
   p {
     font-size: 14px;
   }
   .key {
     color: green;
   }
   #principal {
     font-weight: bolder;
   }
   ```
   * Selectors can be strung together. They follow the hierarchy of the tree, child rules take precedence over parent rules.
	

##Homework
* [Section 1, Lauren](https://github.com/lmccart/itp-creative-js/wiki/Week-3-Homework-Lauren)
* [Section 2, Dan](https://github.com/lmccart/itp-creative-js/wiki/Week-3-Homework-Dan)