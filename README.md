# Ex09 Event Registration Web Application
## Date:09/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.
import os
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
Layer page
index.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="layer-page" ><img class="sec-logo" src="img/sec-logo-2.png" />
<img class="rectangle" src="img/rectangle-1.svg" />
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper" >Register</div>
<div class="text-wrapper-2" >Login</div>
<div class="text-wrapper-3" >Book Verse</div></div>
</body>
</html>
```
```
style.css
.layer-page {
  background-color: #4fe7f5;
  width: 100%;
  min-width: 675px;
  min-height: 950px;
  position: relative;
}

.layer-page .sec-logo {
  position: absolute;
  top: 2px;
  left: 1px;
  width: 675px;
  height: 139px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.layer-page .rectangle {
  position: absolute;
  top: 368px;
  left: 35px;
  width: 602px;
  height: 476px;
}

.layer-page .div {
  position: absolute;
  top: 459px;
  left: 81px;
  width: 511px;
  height: 101px;
  background-color: #f94a96;
}

.layer-page .rectangle-2 {
  position: absolute;
  top: 635px;
  left: 81px;
  width: 511px;
  height: 95px;
  background-color: #f94a96;
}

.layer-page .text-wrapper {
  position: absolute;
  top: 651px;
  left: 231px;
  width: 246px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.layer-page .text-wrapper-2 {
  position: absolute;
  top: 475px;
  left: 249px;
  width: 197px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.layer-page .text-wrapper-3 {
  position: absolute;
  top: 225px;
  left: 190px;
  width: 447px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}
```
```
selection page
index.html

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="selection-page" ><div class="text-wrapper" >Pick your poison</div>
<div class="div" >Python Programming</div>
<div class="text-wrapper-2" >Data Science Basics</div>
<div class="text-wrapper-3" >Good Girl Bad Blood</div>
<div class="text-wrapper-4" >As Good As Dead</div>
<div class="text-wrapper-5" >Artificial Intelligence</div>
<p class="p" >The Brief History of Time</p></div>
</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot (64).png>)


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
