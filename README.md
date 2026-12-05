# Ex07 Smiley Drawing using HTML5 Canvas
## Date:05\12\2026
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
index.html
```
<!DOCTYPE html>
<html>
<head>
    <title>Drawing Application</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">

        <h2>JavaScript Drawing Application</h2>

        <div class="toolbar">

            <label>Shape:</label>
            <select id="shape">
                <option value="line">Line</option>
                <option value="circle">Circle</option>
                <option value="rectangle">Rectangle</option>
            </select>

            <label>Color:</label>
            <input type="color" id="color" value="#000000">

            <label>Width:</label>
            <input type="range" id="width"
                   min="1" max="20" value="3">

            <button onclick="erase()">Erase</button>
            <button onclick="clearCanvas()">Clear</button>

        </div>

        <canvas id="canvas" width="900" height="450">
        </canvas>

        <p>Choose a shape and drag your mouse to draw.</p>

    </div>

    <script src="script.js"></script>

</body>
</html>
```
script.js
```
let canvas = document.getElementById("canvas");
let ctx = canvas.getContext("2d");

let drawing = false;
let startX, startY;
let savedImage;
let erasing = false;

function getPosition(e) {
    let rect = canvas.getBoundingClientRect();

    return {
        x: (e.clientX - rect.left) * canvas.width / rect.width,
        y: (e.clientY - rect.top) * canvas.height / rect.height
    };
}

canvas.addEventListener("pointerdown", function(e) {
    drawing = true;

    let pos = getPosition(e);
    startX = pos.x;
    startY = pos.y;

    savedImage = ctx.getImageData(
        0, 0, canvas.width, canvas.height
    );

    canvas.setPointerCapture(e.pointerId);
});

canvas.addEventListener("pointermove", function(e) {
    if (!drawing) return;

    let pos = getPosition(e);

    ctx.putImageData(savedImage, 0, 0);

    ctx.beginPath();
    ctx.strokeStyle = document.getElementById("color").value;
    ctx.lineWidth = document.getElementById("width").value;
    ctx.lineCap = "round";

    if (erasing) {
        ctx.clearRect(
            pos.x - 15, pos.y - 15, 30, 30
        );
        return;
    }

    let shape = document.getElementById("shape").value;

    if (shape === "line") {
        ctx.moveTo(startX, startY);
        ctx.lineTo(pos.x, pos.y);
        ctx.stroke();
    }

    else if (shape === "rectangle") {
        ctx.strokeRect(
            startX, startY,
            pos.x - startX,
            pos.y - startY
        );
    }

    else if (shape === "circle") {
        let radius = Math.sqrt(
            Math.pow(pos.x - startX, 2) +
            Math.pow(pos.y - startY, 2)
        );

        ctx.arc(startX, startY, radius, 0, 2 * Math.PI);
        ctx.stroke();
    }
});

canvas.addEventListener("pointerup", function() {
    drawing = false;
    erasing = false;
});

canvas.addEventListener("pointercancel", function() {
    drawing = false;
    erasing = false;
});

function clearCanvas() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
}

function erase() {
    erasing = true;
    document.getElementById("shape").value = "line";
}
```


## OUTPUT

![alt text](<Screenshot 2026-12-05 090855.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
