# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
07/12/26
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
```
<html>
<head>
    <title>Smiley</title>
     <style>
        canvas{
            border: 4px solid rgb(218, 32, 144);
        }
    </style>
</head>
<body>
    <h2>Smiley</h2>
    <canvas id="emoji" width="500" height="600"></canvas>
    <script>
        var c = document.getElementById('emoji');
        var ctr = c.getContext('2d');

        ctr.beginPath();
        ctr.arc(200, 200, 155, 0, 2 * Math.PI);
        ctr.fillStyle = 'pink';
        ctr.fill();
        ctr.beginPath();
        ctr.arc(140, 140, 20, 0, 2 * Math.PI);
        ctr.fillStyle = 'black';
        ctr.fill();
        ctr.beginPath();
        ctr.arc(260, 140, 20, 0, 2 * Math.PI);
        ctr.fillStyle = 'black';
        ctr.fill();
        ctr.beginPath();
        ctr.arc(200, 230, 62, 0, Math.PI);
        ctr.fillStyle = 'Lavender';
        ctr.fill();
        ctr.font = "25px Arial";
        ctr.fillStyle = "black";
        ctr.fillText("RAJA SELVI G", 100, 440);
        ctr.fillText("26005966", 110, 490);

    </script>
</body>
</html>

```
## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
