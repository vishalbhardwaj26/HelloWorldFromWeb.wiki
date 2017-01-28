Web browser 
-----------------------
Web browser application follows a modular approach which made it easy to embed web-browser engines in a variety of applications. For example, the same engine used by a web browser can be used by an email client to display HTML email. This modular approach includes two main parts:

 - Browser engine - takes a URL, and then retrieves the document corresponding to the URL and paints a graphical representation of it in the given rectangle. It also handles links, forms, cookies, client-side scripting.
 - Host Application - provides the menu bar, address bar, status bar, bookmark manager, history and preferences. It embeds the engine and serves as an interface between the user, the engine, and the underlying operating system

Web Browser Engine
------------------
 - Also called as layout engine or rendering engine, 
 - Program that renders marked up content (HTML,XML) & and formatting information (CSS).

####Example:
 1.  Webkit - Rendering engine in Apple's Safari and Google's Chrome web browsers. Current versions of Chromium/Chrome (except iOS version) and Opera are based on Blink, a fork of WebKit.
 2. Gecko, the Mozilla project's open-source web browser engine, is used by Firefox web browser.
 3. Trident, the web browser engine from Internet Explorer. Trident has been superseded by EdgeHTML.



|  Engine  	|          Developer(s)         	| Leading application 	|         Target application(s)         	| Programming language 	|
|:--------:	|:-----------------------------:	|:-------------------:	|:-------------------------------------:	|:--------------------:	|
| Blink    	| Google, Opera, Samsung, Intel 	| Google Chrome       	| Google Chrome & Opera from 15.0       	| C++                  	|
| EdgeHTML 	| Microsoft                     	| Edge                	| Edge                                  	| C++                  	|
| Gecko    	| Netscape/Mozilla Foundation   	| Mozilla Firefox     	| Mozilla Firefox & Mozilla Thunderbird 	| C++                  	|
| Presto   	| Opera Software                	| Opera               	| Opera                                 	| C++                  	|
| Trident  	| Microsoft                     	| Internet Explorer   	| Internet Explorer                     	| C++                  	|
| WebKit   	| Apple, KDE, Nokia             	| Apple Safari        	| Apple Safari                          	| C++                  	|

####More Facts
 - Blink was created by Google by forking WebKit
 - EdgeHTML was created by Microsoft by forking Trident
 - Opera switched to WebKit, then followed Google to Blink
 - WebKit was created by Apple by forking KHTML