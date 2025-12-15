# JavaScript - KerstKaart
## Beschrijving
Ik heb een kerstkaart in een canvas gemaakt door gebruik te maken van javascript.
## Demo
![KerstKaart](Kerst.png)
## Code (kerst.html)
```CSharp
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>17.11</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <canvas style=
        "border: 6px solid black"
        height="600"
        width="800"
        id="canvas">
    </canvas>

<script src="kerst.js" defer></script>
</body>

</html>
```
## Code (kerst.js)
```Csharp
const canvas = document.getElementById("canvas");
const g = canvas.getContext("2d");

function BoomGreen(xPos, yPos, width, height){
    g.fillStyle = "green";
    g.beginPath();
    g.moveTo(xPos, yPos);
    g.lineTo(xPos + width / 2, yPos - height);
    g.lineTo(xPos + width, yPos);
    g.closePath();
    g.fill();
    g.stroke();
}

BoomGreen(400,500,300,105);
BoomGreen(408,455,280,90);
BoomGreen(425,410,240,75);
BoomGreen(440,370,210,65);
BoomGreen(450,335,185,49);
BoomGreen(460,305,160,39);
BoomGreen(470,279,139,37);
BoomGreen(480,255,115,37);
BoomGreen(487,230,100,43);

function Ball1(x, y, color, size){

    g.beginPath();
    g.arc(x, y, size, 0, 2 * Math.PI);
    g.closePath();
    g.fillStyle = color;
   
    g.fill();
    g.stroke();
}

Ball1(475,470, "purple", 10);
Ball1(640,480, "pink", 12);
Ball1(570,420, "yellow", 11);
Ball1(660,440, "blue", 9);
Ball1(600,380, "pink", 10);
Ball1(460,390, "purple", 12);
Ball1(500,370, "blue", 10);
Ball1(510,435, "purple", 9);
Ball1(610,445, "purple", 9);
Ball1(580,300, "purplew", 8);
Ball1(530,395, "red", 8);
Ball1(560,345, "yellow", 9);
Ball1(610,350, "red", 8);
Ball1(520,320, "pink", 10);
Ball1(540,500, "blue", 9);
Ball1(420,489, "pink", 9);
Ball1(570,470, "red", 9);
Ball1(500,280, "yellow", 9);
Ball1(530,270, "blue", 8);
Ball1(560,250, "purple", 9);
Ball1(520,240, "pink", 8);
Ball1(485,335, "red", 9);
Ball1(535,360, "red", 8);
Ball1(475,308, "pink", 8);
Ball1(550,290, "red", 7);
Ball1(590,270, "blue", 8);
Ball1(540,210, "red", 8);

function Text(){
   g.font = "54px Arial"; 
   g.fillStyle = "black";
   g.fillText("Merry Christmas",100,140);
}
Text();
```
