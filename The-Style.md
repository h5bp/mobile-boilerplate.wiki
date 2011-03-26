###Mobile helper class and media query
Hardboiled CSS3 Media Queries is a very good Media Queries boilerplate made by Andy Clarke, and it's modified and included in Mobile HTML5 Boilerplate beta. To know what the modification is, read more here (http://www.blog.highub.com/mobile-2/revisit-hardboiled-css3-media-queries/)

```css
/*
 * Media queries for responsive design
 */


/* Smartphones (portrait and landscape) ----------- */
@media only screen and (min-device-width : 320px) and (max-device-width : 569px) {
/* Styles */
}

/* Smartphones (landscape) ----------- */
@media only screen and (min-width : 321px) and (max-device-width : 569px) {
/* Styles */
}

/* Smartphones (portrait) ----------- */
@media only screen and (max-width : 320px) and (max-device-width: 320px) {
/* Styles */
}

/* iPads (portrait and landscape) ----------- */
@media only screen and (min-device-width : 768px) and (max-device-width : 1024px) {
/* Styles */
}

/* iPads (landscape) ----------- */
@media only screen and (min-device-width : 768px) and (max-device-width : 1024px) and (orientation : landscape) {
/* Styles */
}

/* iPads (portrait) ----------- */
@media only screen and (min-device-width : 768px) and (max-device-width : 1024px) and (orientation : portrait) {
/* Styles */
}

/* iPhone 4 and high pixel ratio devices ----------- */
@media
only screen and (-webkit-min-device-pixel-ratio : 1.5),
only screen and (min-device-pixel-ratio : 1.5) {
/* Styles */
}
```
###Prevent text resize in webkit browser
```css
body {
    -webkit-text-size-adjust: none;
	-ms-text-size-adjust: none;
}
```
###Prevent callout
```css
.nocallout {-webkit-touch-callout: none;}
```
###HTML5 contenteditable attribute on mobile
```css
textarea.contenteditable {-webkit-appearance: none;}
```
###S60 3.x and 5.0 devices which animated gif fix
```css
.displaynone{position: absolute; left: -100%;}
```
###Text overflow with ellipsis
```css
.ellipsis {
  text-overflow: ellipsis;
  overflow: hidden;
  white-space: nowrap;
}
```
