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
