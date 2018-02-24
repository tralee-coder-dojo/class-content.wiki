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
# Week 3 (17/11/2017)
## Course content
Started a new project "Raining blocks"
## Code Working at the end of the lesson
### index.html
```html
<!DOCTYPE html>
<html>
	<head>
		<title>Raining Blocks</title>
		<meta charset="utf-8" />
		<link rel="stylesheet" href="style.css" />
	</head>
	<body>
		<h1>Raining Blocks</h1>
		<div id="block-container"></div>
		
		<script src="game.js"></script>
	</body>
</html>
```
### style.css
```css
#block-container {
	width: 500px;
	height: 500px;
	background-color: gray;
	position: relative;
	overflow: hidden;
}
```
### game.js
```javascript
var blockContainerElement = document.getElementById("block-container"); // Gets the container html element
var blocks = []; // Creates an empty blocks array
var counter = 0; // Sets a counter variable to 0 (to have a different id for each block)

function createBlock() {
	counter++; // Increases the counter to have a different id
	var newBlock = document.createElement("div"); // Creates a new div html element
	var yPosition = -20; // Sets the yPosition of the block to -20

	newBlock.style.backgroundColor = "red"; // Changes the background color to red
	newBlock.style.width = "20px"; // Sets the width of the block
	newBlock.style.height = "20px"; // Sets the height of the block
	newBlock.style.position = "absolute"; // Sets the position policy the block should use (so we can move it around)
	newBlock.style.top = "-20px"; // Move the block html element -20px from the top of the blocks container
	newBlock.style.left = "100px"; // Move the block html element 100px from the left of the blocks container
	newBlock.id = "block-" + counter; // Sets a unique id to the block so that we can find it in fall()

	blockContainerElement.appendChild(newBlock); // Adds the element to the blocks container
	
	var blockObject = {id: newBlock.id, yPosition: yPosition}; // Creates a block object to keep track of the position and the id of the block
	blocks.push(blockObject); // Adds the block object to the blocks array
}

function fall() {
	for (var i = blocks.length - 1; i >= 0; i--) { // Traverse the blocks array from the end to the start
		var blockObject = blocks[i]; // Gets the block object at the index i
		var blockElement = document.getElementById(blockObject.id); // Get the block html element on the web page associated with the block object

		blockObject.yPosition++; // Makes the block fall of 1px

		if (blockObject.yPosition >= 500) { // if the complete block goes out of the container
			blockContainerElement.removeChild(blockElement); // remove the block html element
			blocks.splice(i, 1); // remove the block object from the array
		} else {
			blockElement.style.top = blockObject.yPosition + "px"; // change the position of the block html element 
		}
	}	
}

setInterval(fall, 1); // executes fall every ms (1000 refresh per second)

setInterval(createBlock, 500);  // executes createBlock every 500 ms (twice per second)
```
