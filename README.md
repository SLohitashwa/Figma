# Ex08 Event Registration Web Application
## Date:08/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
html

<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="golden-chefs-emblem" src="img/golden-chef-s-emblem-and-feast-1.png" />
<img class="logo" src="img/logo-1.png" />
<div class="text-wrapper" >Master Chef</div>
<div class="rectangle" ></div>
<div class="div" >Login</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-2" >Register</div></div>
</body>
</html>

<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="golden-chefs-emblem" src="img/golden-chef-s-emblem-and-feast-1.png" />
<div class="text-wrapper" >Master Chef</div>
<div class="text" ></div>
<div class="rectangle" ></div>
<div class="div" >Name</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-2" >Fill the details</div>
<div class="text-wrapper-3" >Gender</div>
<div class="text-wrapper-4" >Email ID</div>
<div class="text-wrapper-5" >Age</div>
<div class="text-wrapper-6" >Register Number</div>
<div class="text-wrapper-7" >Department</div></div>
</body>
</html>

<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="golden-chefs-emblem" src="img/golden-chef-s-emblem-and-feast-1.png" />
<div class="text-wrapper" >Master Chef</div>
<div class="text" ></div>
<div class="div" >Event Details:</div>
<p class="participants-must" >Participants must register before the deadline.<br/><br/>Each participant must prepare their own dish.<br/><br/>Outside prepared food is not allowed.<br/><br/>Maintain cleanliness and hygiene.<br/><br/>Complete cooking within the given time.<br/><br/>Judges&#39; decisions will be final.</p></div>
</body>
</html>


global css

page 1
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Jaro-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Jaro-Regular";
  src: local("Jaro-Regular");
}

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Jaro-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Jaro-Regular";
  src: local("Jaro-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Jersey 10-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Jersey 10-Regular";
  src: local("Jersey 10-Regular");
}

page 2
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Jaro-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Jaro-Regular";
  src: local("Jaro-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Jersey 10-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Jersey 10-Regular";
  src: local("Jersey 10-Regular");
}


css

.iphone-pro-max {
  background-color: #ffffff;
  width: 100%;
  min-width: 683px;
  min-height: 987px;
  position: relative;
}

.iphone-pro-max .golden-chefs-emblem {
  position: absolute;
  top: 0;
  left: 0;
  width: 683px;
  height: 987px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

.iphone-pro-max .logo {
  position: absolute;
  top: 32px;
  left: 38px;
  width: 608px;
  height: 91px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 169px;
  left: 113px;
  width: 570px;
  font-family: "Jaro-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle {
  top: 423px;
  opacity: 0.46;
  position: absolute;
  left: 136px;
  width: 412px;
  height: 71px;
  background-color: #ff0000;
}

.iphone-pro-max .div {
  position: absolute;
  top: 414px;
  left: 268px;
  width: 260px;
  font-family: "Jaro-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle-2 {
  top: 582px;
  opacity: 0.47;
  position: absolute;
  left: 136px;
  width: 412px;
  height: 71px;
  background-color: #ff0000;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 573px;
  left: 231px;
  width: 260px;
  font-family: "Jaro-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

page 2

.iphone-pro-max {
  background-color: #ffffff;
  width: 100%;
  min-width: 683px;
  min-height: 987px;
  position: relative;
}

.iphone-pro-max .golden-chefs-emblem {
  position: absolute;
  top: 0;
  left: 0;
  width: 683px;
  height: 987px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

.iphone-pro-max .text-wrapper {
  position: absolute;
  top: 0;
  left: 113px;
  width: 570px;
  font-family: "Jaro-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text {
  position: absolute;
  top: 357px;
  left: 58px;
  font-family: "Jaro-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .rectangle {
  top: 261px;
  height: 62px;
  position: absolute;
  left: 58px;
  width: 478px;
  background-color: #ffffff;
}

.iphone-pro-max .div {
  position: absolute;
  top: 270px;
  left: 87px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000b2;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .rectangle-2 {
  top: 357px;
  height: 64px;
  position: absolute;
  left: 58px;
  width: 478px;
  background-color: #ffffff;
}

.iphone-pro-max .rectangle-3 {
  top: 455px;
  height: 64px;
  position: absolute;
  left: 58px;
  width: 478px;
  background-color: #ffffff;
}

.iphone-pro-max .rectangle-4 {
  top: 553px;
  height: 64px;
  position: absolute;
  left: 58px;
  width: 478px;
  background-color: #ffffff;
}

.iphone-pro-max .rectangle-5 {
  top: 651px;
  height: 64px;
  position: absolute;
  left: 58px;
  width: 478px;
  background-color: #ffffff;
}

.iphone-pro-max .rectangle-6 {
  top: 749px;
  height: 64px;
  position: absolute;
  left: 58px;
  width: 478px;
  background-color: #ffffff;
}

.iphone-pro-max .text-wrapper-2 {
  position: absolute;
  top: 208px;
  left: 58px;
  font-family: "Jaro-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.iphone-pro-max .text-wrapper-3 {
  position: absolute;
  top: 368px;
  left: 87px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000b2;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .text-wrapper-4 {
  position: absolute;
  top: 756px;
  left: 87px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000b2;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .text-wrapper-5 {
  position: absolute;
  top: 462px;
  left: 87px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000b2;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .text-wrapper-6 {
  position: absolute;
  top: 563px;
  left: 87px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000b2;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.iphone-pro-max .text-wrapper-7 {
  position: absolute;
  top: 658px;
  left: 88px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000b2;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}



```

## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-3.png)
## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
