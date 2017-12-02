[Print This Page](https://gitprint.com/tralee-coder-dojo/class-content/wiki/JavaScript)

## Yellow Belt (Simple javascript)
- Be able to create a variable and explain what it does
```javascript
var cookies;
```
- Be able to display something in the console (`F12` or `Ctrl+Shift+I` for developer tools)
```javascript
var cookies = 10;
console.log(cookies);
```
- Be able to change the value of the variable and display it
```javascript
var cookies = 10;
cookies = 12;
console.log(cookies);
```
- Be able to create an if statement (with else) and describe it
```javascript
var cookies = 10; // Change this value
if (cookies > 10) { 
    console.log("you have more than 10 cookies");
} else {
    console.log("You have less than 12 cookies");
}
```
- Be able to create a while or a for loop
```javascript
var counter;
while (counter < 30) {
    counter++;
    console.log(counter);
}

for (var counter = 0; counter < 60; counter++) {
    console.log(counter);
}
```
- Be able to find how to use a switch case online (and explain it)
```javascript
var cookies = 10;
switch(cookies) {
    case 10:
        console.log("You have exactly 10 cookies");
        break;
    case 1:
        console.log("You have exactly one cookie");
        break;
    default:
        console.log("default");
        break
}
```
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