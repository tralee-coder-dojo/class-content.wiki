[Print This Page](https://gitprint.com/tralee-coder-dojo/class-content/wiki/Green-Belt-(Javascript))&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Javascript Yellow Belt|Yellow Belt (Javascript)]]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Javascript Blue Belt|Blue Belt (Javascript)]]&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[[Belt Tasks]]

## Green Belt (Dom Manipulation)
This would be based on one of their existing project (cookie clicker)
- Be able to explain what a `function` does
```javascript
function clickCookie() {
    // Code here
}
```
- Be able to explain what `document.getElementById` does
```html
<p id="score"></p>
```
```javascript
var scoreElement = document.getElementById("score");
```
- Be able to change the text of an html element
```html
<p id="score"></p>
```
```javascript
var scoreElement = document.getElementById("score");
scoreElement.textContent = "Score: 10";
```
- Be able to explain what `cookieElement.style.backgroundColor` does
```html
<div id="cookie"></div>
```
```javascript
var cookieElement = document.getElementById("cookie");
cookieElement.style.backgroundColor = "red";
```
- Be able to explain what the following code does (if too hard then explain what `Math.random()` does)
```html
<div id="cookie"></div>
```
```javascript
var cookieElement = document.getElementById("cookie");
var number1 = Math.floor((Math.random() * 255) + 0);
var number2 = Math.floor((Math.random() * 255) + 0);
var number3 = Math.floor((Math.random() * 255) + 0);
cookieElement.style.backgroundColor = "rgb(" + number1 + "," + number2 + "," + number3 + ")";
```
- Find online what `document.getElementsByTagName()` does and demonstrate how you would use it
```html
<p></p>
```
```javascript
var paragraphs = document.getElementsByTagName("p");
paragraphs[0].textContent = "Found the p tag";
```