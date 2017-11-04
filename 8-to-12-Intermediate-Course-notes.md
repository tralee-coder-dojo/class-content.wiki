# Week 1 (04/11/2017)
## Course content
[Open classroom course](https://openclassrooms.com/courses/learn-the-basics-of-javascript)
## Course code example
```html
<!DOCTYPE html>
<html>

<head>
    <title>Roller Coaster</title>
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

