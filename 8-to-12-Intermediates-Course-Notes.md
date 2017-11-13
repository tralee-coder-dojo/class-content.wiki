# Week 1 (04/11/2017)
## Course content
[Open classroom course](https://openclassrooms.com/courses/learn-the-basics-of-javascript)
## Course code examples
### First hour (teaching basics)
```html
<!DOCTYPE html>
<html>

<head>
    <title>Cookies</title>
</head>

<body>
    <script>
        var cookies = Number(prompt("Enter a number"));
        cookies = cookies + 1;
        if (cookies > 10) {
            console.log("You have 10 cookies");
        } else {
            console.log("You don't have 10 cookies");
        }
        while (cookies < 30) {
            cookies++;
            console.log(cookies);
        }
        for (var counter = 0; counter < 60; counter++) {
            console.log(cookies);
        }
    </script>
</body>

</html>
```
### Second hour (challenge solution)
```html
<!DOCTYPE html>
<html>

<head>
    <title>Challenge</title>
</head>

<body>
    <script>
        var myNumber = Number(prompt("Enter a number"));
        myNumber = myNumber * 100;
        console.log(myNumber);
        if (myNumber > 500) {
            console.log("My number is greater than 500");
        }
        for (var counter = 0; counter < 30; counter++) {
            console.log(counter);
        }
    </script>
</body>

</html>
```
# Week 2 (13/11/2017)
## Course content
Simple cookie clicker from A to Z (Dojo Clicker) as a progressive approach (coding alongside them).
## Final Code
All files should be in the same folder
### index.html
```html
<!DOCTYPE html>
<html>
	<head>
		<title>Dojo Clicker</title>
		<meta charset="utf-8" />
		<link rel="stylesheet" href="style.css" />
	</head>
	<body>
		<h1>Dojo Clicker</h1>
		<div id="cookie"></div>
		<p id="score">Score: 0</p>
		
		<script src="game.js"></script>
	</body>
</html>
```
### style.css
```css
#cookie {
	width: 200px;
	height: 200px;
	background-color: purple;
}
```
### game.js
```js
var score = 0;
var scoreElement = document.getElementById("score");
var cookieElement = document.getElementById("cookie");

function clickCookie() {
	score = score + 1; //same as score++;
	scoreElement.textContent = "Score: " + score;
	var number1 = Math.floor((Math.random() * 255) + 0);
	var number2 = Math.floor((Math.random() * 255) + 0);
	var number3 = Math.floor((Math.random() * 255) + 0);
	cookieElement.style.backgroundColor = "rgb(" + number1 + "," + number2 + "," + number3 + ")";
}

cookieElement.addEventListener("click", clickCookie)
```
