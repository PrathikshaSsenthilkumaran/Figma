# Ex08 Event Registration Web Application
## Date:19/12/2026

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
HOME
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="images" src="img/images-1.png" />
<p class="CODING-HACTHON-JOIN" ><span class="text-wrapper" >C</span>
<span class="span" >ODING HACTHON.. JOIN <br/>THE EVENT TO WIN THE <br/>AMOUNT</span></p>
<img class="img" src="img/images-10-1.png" />
<p class="CODING-HACKATHON" >CODING HACKATHON .. JOIN THE HACKTHON TO WIN<br/>THE AMOUNT</p>
<img class="images-2" src="img/images-8-1.png" />
<div class="div" >n</div>
<div class="text-wrapper-2" >LOGIN</div>
<div class="EVENT" >EVENT:25/12/2026<br/>TIMINGS:9AM</div></div>
</body>
</html>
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Iosevka Charon Mono-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Iosevka Charon Mono-Regular";
  src: local("Iosevka Charon Mono-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold Italic", "weight": "600", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold Italic";
  src: local("Inter-SemiBold Italic");
}
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 988px;
  min-height: 1735px;
  position: relative;
}

.android-medium .images {
  position: absolute;
  top: 0;
  left: 0;
  width: 971px;
  height: 1735px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.android-medium .CODING-HACTHON-JOIN {
  position: absolute;
  top: 1166px;
  left: 168px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 45px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper {
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 45px;
  letter-spacing: 0;
}

.android-medium .span {
  font-family: "Iosevka Charon Mono-Regular", Helvetica;
}

.android-medium .img {
  position: absolute;
  top: 494px;
  left: 96px;
  width: 724px;
  height: 483px;
  aspect-ratio: 1.5;
  object-fit: cover;
}

.android-medium .CODING-HACKATHON {
  position: absolute;
  top: 930px;
  left: 136px;
  width: 709px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 25px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .images-2 {
  position: absolute;
  top: 102px;
  left: 518px;
  width: 318px;
  height: 318px;
  aspect-ratio: 1;
  object-fit: cover;
}

.android-medium .div {
  position: absolute;
  top: 1445px;
  left: 340px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 1488px;
  left: 161px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 45px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .EVENT {
  position: absolute;
  top: 1399px;
  left: 183px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
}
EXPLORE PAGE
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="images" src="img/images-2.png" />
<img class="img" src="img/images-8-2.png" />
<img class="images-2" src="img/images-11-1.png" />
<p class="BUILD-INNOVATE-JOIN" >BUILD.INNOVATE.JOIN <br/>500+ DEVELOPERS<br/>TO SHAPE FUTURE<br/>OF TECHNOLOGY</p>
<div class="text-wrapper" >CLICK FOR PROBLEM STATEMENTS</div></div>
</body>
</html>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background: #111;
  color: #111;
  display: flex;
  justify-content: center;
  padding: 16px;
}

.screen {
  width: 100%;
  max-width: 420px; /* Android Medium viewport */
  min-height: 840px;
  background: #ffffff;
  overflow: hidden;
  box-shadow: 0 18px 45px rgba(0, 0, 0, 0.35);
}

/* Top Lavender Section */
.top-banner {
  position: relative;
  height: 250px;
  background:
    linear-gradient(to bottom, rgba(255, 255, 255, 0.15), rgba(255, 255, 255, 0.85)),
    linear-gradient(135deg, #c9b8e8, #8f7ac9);
  display: flex;
  justify-content: flex-end;
  align-items: flex-start;
  padding: 18px;
}

.logo-badge {
  width: 88px;
  height: 88px;
  border-radius: 50%;
  background: #ffffff;
  border: 3px solid #1d4ed8;
  display: grid;
  place-items: center;
  font-weight: 800;
  font-size: 13px;
  color: #1d4ed8;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.15);
}

/* Dark Hero Section */
.hero {
  background: #09090b;
  color: #ffffff;
  text-align: center;
  padding: 28px 20px 34px;
}

.presenter {
  font-size: 11px;
  letter-spacing: 0.22em;
  color: #d4d4d8;
  margin-bottom: 8px;
}

.title {
  font-size: 40px;
  font-weight: 900;
  letter-spacing: 0.06em;
  color: #ef4444;
  line-height: 1.05;
}

.tagline {
  margin-top: 10px;
  display: flex;
  justify-content: center;
  gap: 10px;
  font-size: 12px;
  letter-spacing: 0.18em;
  color: #e4e4e7;
}

.divider {
  color: #ef4444;
}

.duration {
  margin-top: 14px;
  font-size: 12px;
  letter-spacing: 0.16em;
  color: #a1a1aa;
}

/* Details & Categories */
.details {
  padding: 24px 20px 32px;
  background: linear-gradient(to bottom, #ffffff 65%, #ede4f7 100%);
}

.lead {
  font-size: 18px;
  font-weight: 800;
  line-height: 1.3;
  text-transform: uppercase;
  margin-bottom: 16px;
}

.cta-link {
  display: inline-block;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: #09090b;
  text-decoration: underline;
  margin-bottom: 20px;
}

.meta {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  padding: 12px 0;
  border-top: 1px solid #d4d4d8;
  border-bottom: 1px solid #d4d4d8;
  margin-bottom: 20px;
}

.categories h2 {
  font-size: 14px;
  letter-spacing: 0.1em;
  margin-bottom: 12px;
}

.categories ul {
  list-style: none;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

.categories li {
  background: rgba(255, 255, 255, 0.85);
  border: 1px solid #d8b4fe;
  border-radius: 10px;
  padding: 10px 12px;
  font-size: 13px;
  font-weight: 600;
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

/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold Italic", "weight": "600", "style": "italic", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-SemiBold Italic";
  src: local("Inter-SemiBold Italic");
}
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 740px;
  min-height: 1674px;
  position: relative;
}

.android-medium .images {
  position: absolute;
  top: 0;
  left: 0;
  width: 740px;
  height: 1674px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

.android-medium .img {
  position: absolute;
  top: 75px;
  left: 271px;
  width: 445px;
  height: 445px;
  aspect-ratio: 1;
  object-fit: cover;
}

.android-medium .images-2 {
  position: absolute;
  top: 614px;
  left: 0;
  width: 716px;
  height: 401px;
  aspect-ratio: 2;
  object-fit: cover;
}

.android-medium .BUILD-INNOVATE-JOIN {
  position: absolute;
  top: 1073px;
  left: 46px;
  width: 501px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 45px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 1381px;
  left: 17px;
  width: 372px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 30px;
  letter-spacing: 0;
  line-height: normal;
}
page3
<!DOCTYPE html>
<html>
  <head>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta charset="utf-8" />
    <link rel="stylesheet" href="globals.css" />
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <div class="label">
      <p class="CODE-DEBUGGING-WEB">
        <br />*CODE DEBUGGING<br />*WEB DEVELOPMENT <br />*APP DEVELOPMENT <br />*AL AND ML<br />*UI/UX DESIGN<br />*CODING CHALLENGE
      </p>
    </div>
  </body>
</html>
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

/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold Italic", "weight": "600", "style": "italic", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-SemiBold Italic";
  src: local("Inter-SemiBold Italic");
}
.label {
  width: 409px;
  height: 305px;
}

.label .CODE-DEBUGGING-WEB {
  position: fixed;
  top: 418px;
  left: 205px;
  width: 409px;
  font-family: "Inter-SemiBold Italic", Helvetica;
  font-weight: 600;
  font-style: italic;
  color: #000000;
  font-size: 45px;
  letter-spacing: 0;
  line-height: normal;
```


 OUTPUT:
 #![alt text](<Screenshot (92).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully



















