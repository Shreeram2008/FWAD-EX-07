EX-07 JavaScript Drawing Application

AIM:

To design a web application to draw different Shapes using HTML5 Canvas and JavaScript.

DESIGN STEPS:

Step 1:
Create an HTML5 web page with a Canvas element for drawing the shapes.

Step 2:
Set the width and height of the Canvas and define its drawing area.

Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

Step 4:
Use different colors and drawing methods to create the shapes.

Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Smiley Face</title>
<style>
body{font-family:Arial,sans-serif;background:#6a4fd6;text-align:center;padding:20px 10px;color:white}
canvas{background:#e9e4ff;border-radius:12px;max-width:100%}
.buttons{margin-top:14px}
button{font-size:18px;padding:10px 16px;margin:4px;border:none;border-radius:6px;background:pink;color:darkblue;cursor:pointer}
</style>
</head>
<body>
<h1>Smiley Face</h1>
<canvas id="canvas" width="300" height="300"></canvas>
<div class="buttons">
  <button onclick="drawFace('happy')">Happy</button>
  <button onclick="drawFace('sad')">Sad</button>
  <button onclick="drawFace('surprised')">Surprised</button>
  <button onclick="drawFace('wink')">Wink</button>
</div>

<script>
var canvas = document.getElementById("canvas");
var ctx = canvas.getContext("2d");

function drawFace(mood) {
  ctx.clearRect(0, 0, 300, 300);
  ctx.lineWidth = 4;
  ctx.strokeStyle = "black";
  ctx.fillStyle = "black";

  // Face
  ctx.beginPath();
  ctx.arc(150, 150, 120, 0, Math.PI * 2);
  ctx.fillStyle = "gold";
  ctx.fill();
  ctx.stroke();

  // Left eye
  ctx.fillStyle = "black";
  ctx.beginPath();
  ctx.arc(110, 115, mood === "surprised" ? 18 : 14, 0, Math.PI * 2);
  ctx.fill();

  // Right eye (a line when winking)
  if (mood === "wink") {
    ctx.beginPath();
    ctx.moveTo(172, 115);
    ctx.lineTo(208, 115);
    ctx.stroke();
  } else {
    ctx.beginPath();
    ctx.arc(190, 115, mood === "surprised" ? 18 : 14, 0, Math.PI * 2);
    ctx.fill();
  }

  // Mouth
  ctx.beginPath();
  if (mood === "sad") {
    ctx.arc(150, 235, 60, Math.PI * 1.15, Math.PI * 1.85);
  } else if (mood === "surprised") {
    ctx.arc(150, 205, 26, 0, Math.PI * 2);
  } else {
    ctx.arc(150, 160, 70, Math.PI * 0.15, Math.PI * 0.85);
  }
  ctx.stroke();
}

drawFace("happy");
</script>
</body>
</html>
```
OUTPUT
<img width="1763" height="899" alt="image" src="https://github.com/user-attachments/assets/e7d1560f-825f-4995-b520-249dacccc81a" />


RESULT
Thus the program for creating different shapes using HTML5 Canvas graphics is successfully executed.
