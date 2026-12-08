# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM

smiley.html
```
<html>
    <head>
        <title>surprise</title>
        <style>
        canvas {
            border: 1px solid black;
        }
        </style>
    </head>
    <body>
        <canvas id="surprise" width="1000" height="500"></canvas>
        <script>
        var c = document.getElementById('surprise');
        var ctx = c.getContext('2d');
        ctx.beginPath();
        ctx.arc(500, 200, 150, 0, 2*Math.PI);
        ctx.lineWidth = 10;
        ctx.fillStyle = 'yellow';
        ctx.fill(); 
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(450, 150, 28, 0, 2*Math.PI);
        ctx.fillStyle = 'black';
        ctx.fill();

       
        ctx.beginPath();
        ctx.arc(550, 150, 28, 0, 2*Math.PI);
        ctx.fillStyle = 'black';
        ctx.fill();

       
        ctx.beginPath();
        ctx.arc(500, 250, 50, 0, 2*Math.PI);
        ctx.fillStyle = 'black';
        ctx.fill();
        ctx.font = 'bold 22px Arial';
        ctx.fillStyle = 'black';
        ctx.textAlign = 'center';
        ctx.fillText('JASRA J - 26017472', 500, 430);
        </script>
    </body>
</html>

```

## OUTPUT
![alt text](<Screenshot (50).png>)



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
