###Conditional comment for Window Phone 7
```html
<!--[if IEMobile 7 ]>    <html class="no-js iem7" manifest="default.appcache?v=1"...> <![endif]-->
<!--[if (gt IEMobile 7)|!(IEMobile)]><!--> <html class="no-js"...> <!--<![endif]-->
```
Conditional comment to add class `iem7` for Window Phone 7

###Mobile viewport optimization
```html
<meta name="HandheldFriendly" content="True">
```
HandheldFriendly tag was used initially by older Palm and Blackberry models as well as browsers like AvantGo.

```html
<meta name="MobileOptimized" content="320"/>
```
Microsoft indroduced MobileOptimized tag for the PocketPC.

```html
<meta name="viewport" content="width=device-width, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no">
```
This is more widely supported by modern smartphones, include but not limited to: iOS, Android, Palm Pre, Blackberry, Windows Phone 7.

###Mobile Internet Explorer ClearType Technology
```html
<meta http-equiv="cleartype" content="on">
```
Mobile Internet Explorer allows us to activate ClearType technology for smoothing fonts for easy reading

