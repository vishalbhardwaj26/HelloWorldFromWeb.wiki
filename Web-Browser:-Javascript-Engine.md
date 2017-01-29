Javascript Engine
-----------------
 It’s important to differentiate between the layout engines that power a browser by laying out web pages, versus the lower-level JavaScript engine that interprets and executes code. Major browser has a graphical engine and an independent JavaScript engine, so let me focus on JS enginehere:

 - Program or library which interpret & executes JavaScript code.  May be a traditional interpreter, or it may utilize just-in-time compilation to bytecode .
 - Takes your source code, breaks it up into strings (a.k.a. lexes it), takes those strings and converts them into bytecode that a compiler can understand, and then executes it. In other words this engine accepts the JavaScript code that a developer writes and convert it to fast, optimized code that can be interpreted by a browser or even embedded into an application.
 - It's not that simple as I described, JavaScriptCore, for example, has six ‘building blocks’ that analyze, interpret, optimize, and garbage collect JavaScript code. 
 - The JavaScript engine gives developers access to functionality (networking, DOM handling, external events, HTML5 video, canvas and data storage) needed to control the web browser.

####For example, 
First JavaScript engine was created by Brendan Eich at Netscape Communications Corporation for the Netscape Navigator web browser. The engine, code named SpiderMonkey, is implemented in C++. More:

 - Nitro with WebKit; 
 - SpiderMonkey with Gecko; 
 - KJS with KHTML; 
 - Rhino by default has no layout engine. 
 - V8 with Blink in Google Chrome. 

| Browser           | JavaScript Engine                   |
|-------------------|-------------------------------------|
| Netscape, Mozilla | Spidermonkey                        |
| Chrome            | V8                                  |
| Safari         | JavaScriptCore, marketed as "Nitro" |
| IE and Edge       | Chakra                              |
| Node.js       | V8                                  |


The goal of a JavaScript engine’s code parsing and execution process is to generate the most optimized code in the shortest possible time.


### Use case: V8 JavaScript Engine 
 - Open source JavaScript engine developed by The Chromium Project for the Google Chrome web browser
 - Used in many other projects, such as Couchbase, MongoDB, Electron and Node.js.
 - Node.js is an asynchronous, event-driven framework that allows you to use JavaScript on the server-side. Since they are JavaScript-driven tools, they are powered by JavaScript engines.


More References:
 - https://www.html5rocks.com/en/tutorials/internals/howbrowserswork/