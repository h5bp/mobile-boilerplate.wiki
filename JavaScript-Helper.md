A JavaScript helper is included in the boilerplate with namespace MBP, it's located at js/mylibs/helper.js.
There are a couple of kick-ass functions that help you to improve mobile user experience. 

### iPhone Scale Bug Fix
**Description:** <br />
MBP.scaleFix is used to fix the iPhone reflow scale bug, read more about it here: [a fix for iphone viewport scale bug](http://www.blog.highub.com/mobile-2/a-fix-for-iphone-viewport-scale-bug/)<br />
**Usage:** <br />
`MBP.scaleFix();`

###Hide URL Bar
**Description:** <br />
MBP.hideUrlBar is used to hide URL bar at the top of mobile Safari on your iOS. The reason to have it is because mobile space is limited, this could help you leverage every pixel on the screen to maximize display area.<br />
**Usage:** <br />
`MBP.hideUrlBar();`

###Fast Buttons **(only use this if you only target webkit browsers, we are still testing out cross-browser support)**
**Description:** <br />
MBP.fastButton is used to make instant responsive buttons, 300ms faster to be exact. (It uses touchstart to detect click event.) <br />
**Usage:**<br />
`new MBP.fastButton(document.getElementById("myBtn"), function() {alert("clicked")});`

###Autogrow textarea
**Description:** <br />
MBP.autogrow is used to make textarea to grow its height while you are entering more lines of text.<br />
**Usage:** <br />
`var lineHeight = 14; new MBP.autogrow(document.getElementById("myBtn"),lineHeight);`

###Splash Screen
**Description:** <br />
iOS and iPad both can use splash screen, but the dimensions are different, MBP.splash is used to auto detect the browser used to render the page and set the corresponding splash screen. <br />
**Usage:** <br />
`new MBP.splash();`

 





