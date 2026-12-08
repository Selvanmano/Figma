# Ex08 Event Registration Web Application
## Date: 08.12.26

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
login

index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login" ><img class="sec-logo" src="img/sec-logo-01as-1.png" />
<div class="text-wrapper" >login:</div></div>
</body>
</html>

style.css
.login {
  background-color: #000000;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  display: flex;
  flex-direction: column;
  gap: 157px;
}

.login .sec-logo {
  margin-left: 8px;
  width: 394px;
  height: 79px;
  margin-top: 22px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.login .text-wrapper {
  margin-left: 80px;
  width: 98px;
  height: 50px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

event
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="event" ><div class="iphone" ><img class="screenshot" src="img/screenshot-2026-12-07-150647-1.png" />
<div class="text-wrapper" >Music Event</div></div>
<div class="singing-guitar" >Singing<br/><br/>Guitar<br/><br/>Drumming<br/><br/>Keyboard<br/><br/>Piano<br/><br/>Violin<br/><br/>Flute<br/><br/>Dancing<br/><br/>DJ</div></div>
</body>
</html>

style.css

.event {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.event .iphone {
  position: absolute;
  top: 0;
  left: 0;
  width: 402px;
  height: 874px;
  background-color: #ffffff;
}

.event .screenshot {
  position: absolute;
  top: 0;
  left: 0;
  width: 402px;
  height: 874px;
  aspect-ratio: 0.63;
  object-fit: cover;
}

.event .text-wrapper {
  position: absolute;
  top: 48px;
  left: 104px;
  width: 246px;
  font-family: "Inria Serif-Bold", Helvetica;
  font-weight: 700;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.event .singing-guitar {
  position: absolute;
  top: 141px;
  left: 19px;
  width: 376px;
  font-family: "Inria Serif-Bold", Helvetica;
  font-weight: 700;
  color: #f2d3d3;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

registraton
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="registration" ><img class="screenshot" src="img/screenshot-2026-12-07-142558-1.png" />
<div class="text-wrapper" >Music Event Registration Form</div>
<p class="full-name-email" >Full Name<br/><br/>2.Email Address<br/><br/>3.Mobile Number<br/><br/>4.Age<br/><br/>5.Gender<br/><br/>6.College / Organization Name<br/><br/>7.Event Name<br/><br/>8.Music Category<br/><br/>Singing<br/>Instrumental<br/>Solo Performance<br/>Group Performance<br/>DJ</p></div>
</body>
</html>

style.css
.registration {
  background-color: #ffffff;
  width: 100%;
  min-width: 398px;
  min-height: 874px;
  position: relative;
}

.registration .screenshot {
  position: absolute;
  top: 0;
  left: 0;
  width: 398px;
  height: 874px;
  aspect-ratio: 0.69;
}

.registration .text-wrapper {
  position: absolute;
  top: 85px;
  left: 33px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 22px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .full-name-email {
  position: absolute;
  top: 178px;
  left: 33px;
  width: 281px;
  font-family: "Inria Serif-Regular", Helvetica;
  font-weight: 400;
  color: #ffd6c2;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}





## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (139)" src="https://github.com/user-attachments/assets/ac46455c-3f1e-461a-b823-96e1dbb7cf82" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
