##Defining the viewport minimum scale and maximum-scale for Android and iPhone
The scale of the viewport defines the level of zoom applied to the web page. Viewport properties allow you to specify the scale of your web page in the following way which will make the page not scalable:
```html
<meta name="viewport" content="minimum-scale=1.0, maximum-scale=1.0" />
```
http://developer.android.com/guide/webapps/targeting.html

##Defining the viewport target density
To prevent the Android Browser and WebView from scaling your web page for different screen densities, set the target-densitydpi viewport property to device-dpi. When you do, the page is not scaled. Instead, the page is displayed at a size that matches the current screen's density.
```html
<meta name="viewport" content="target-densitydpi=device-dpi" />
http://developer.android.com/guide/webapps/targeting.html

```
##Automatic sizing
As an alternative to specifying the viewport dimensions with exact pixels, you can set the viewport size to always match the dimensions of the device screen, by defining the viewport properties height and width with the values device-height and device-width, respectively.
```html
<meta name="viewport" content="width=device-width" />
```
http://developer.apple.com/library/safari/#documentation/appleapplications/reference/SafariHTMLRef/Articles/MetaTags.html

##Make a web application run in full-screen mode
```html
<meta name="apple-mobile-web-app-capable" content="yes">
```
http://developer.apple.com/library/safari/#documentation/appleapplications/reference/SafariHTMLRef/Articles/MetaTags.html

##Set the style of the status bar for a web application
```html
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
```
http://developer.apple.com/library/safari/#documentation/appleapplications/reference/SafariHTMLRef/Articles/MetaTags.html

