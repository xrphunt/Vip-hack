<!DOCTYPE html>
<html>
<head>

<meta charset="UTF-8">
<title>VIP PERIOD TOOL</title>

<style>

body,html{
margin:0;
padding:0;
height:100%;
overflow:hidden;
background:black;
font-family:Arial;
}

iframe{
width:100%;
height:100%;
border:none;
}

#tool{
position:fixed;
top:65%;
left:50%;
transform:translate(-50%,-50%);
z-index:9999;
}

/* VIP BUTTON */

#core{
width:75px;
height:75px;
border-radius:50%;
border:4px solid #00ffcc;
display:flex;
align-items:center;
justify-content:center;
background:black;
color:white;
font-weight:bold;
cursor:pointer;
box-shadow:0 0 20px #00ffcc;
}

/* RESULT POD */

.pod{
position:absolute;
width:150px;
background:#001a22;
border:1px solid #00ffcc;
border-radius:12px;
padding:10px;
text-align:center;
color:white;
opacity:0;
transition:0.4s;
}

#tool.open .pod{
opacity:1;
}

#pod1{ transform:translate(-160px,-80px); }
#pod2{ transform:translate(0,-160px); }
#pod3{ transform:translate(160px,-80px); }

/* INPUT */

input{
width:90%;
padding:7px;
margin:5px;
background:black;
border:1px solid #00ffcc;
color:white;
text-align:center;
}

/* BUTTON */

button{
width:100%;
padding:8px;
background:#ff0077;
border:none;
color:white;
font-weight:bold;
cursor:pointer;
border-radius:6px;
}

/* LOGIN BOX */

#loginBox{
position:absolute;
bottom:120px;
background:#001a22;
padding:20px;
border-radius:12px;
border:2px solid #ff0077;
display:none;
width:180px;
text-align:center;
box-shadow:0 0 12px #ff0077;
}

#loginBox input{
width:90%;
padding:10px;
margin-bottom:10px;
border-radius:6px;
}

</style>

</head>

<body>

<iframe src="https://hgnice.cc/#/register?invitationCode=385641610427"></iframe>

<div id="tool">

<div id="pod1" class="pod">

<div>Signal</div>
<div id="signal">---</div>

</div>

<div id="pod2" class="pod">

<div>Timer</div>
<div id="timer">30</div>

</div>

<div id="pod3" class="pod">

<div>Result</div>

<div id="final">---</div>

<input id="period" placeholder="Period (ex: 932)">

<input id="num" placeholder="Number (1-9)">

<button onclick="run()">RUN</button>

</div>

<div id="loginBox">

<input type="password" id="pass" placeholder="Password">

<button onclick="login()">Unlock</button>

</div>

<div id="core">VIP</div>

</div>

<script>

let password="786512";
let unlocked=false;

let tool=document.getElementById("tool");
let core=document.getElementById("core");
let loginBox=document.getElementById("loginBox");

/* BUTTON CLICK */

core.onclick=function(){

if(!unlocked){

loginBox.style.display=(loginBox.style.display=="block")?"none":"block";

}else{

tool.classList.toggle("open");

}

};

/* LOGIN */

function login(){

let p=document.getElementById("pass").value;

if(p===password){

unlocked=true;

loginBox.style.display="none";

alert("Unlocked");

startTimer();

}else{

alert("Wrong Password");

}

}

/* CALCULATE */

function run(){

let period=document.getElementById("period").value;

let num=parseInt(document.getElementById("num").value);

let last=period.slice(-2);

let sum=parseInt(last[0])+parseInt(last[1]);

let final=sum-num;

let signal="";

if(final>=0 && final<=4){

signal="SMALL";

}else if(final>=5 && final<=9){

signal="BIG";

}else{

signal="AVOID";

}

document.getElementById("signal").innerText=signal;
document.getElementById("final").innerText=final;

}

/* TIMER */

function startTimer(){

setInterval(function(){

let now = new Date();
let seconds = now.getSeconds();

/* 30 second cycle */

let remaining = 30 - (seconds % 30);

if(remaining == 30){
remaining = 30;
}

document.getElementById("timer").innerText = remaining;

},1000);

}

/* DRAG SYSTEM */

let drag=false;
let offsetX,offsetY;

core.addEventListener("mousedown",startDrag);
core.addEventListener("touchstart",startDrag);

function startDrag(e){

drag=true;

let x=e.touches?e.touches[0].clientX:e.clientX;
let y=e.touches?e.touches[0].clientY:e.clientY;

offsetX=x-tool.offsetLeft;
offsetY=y-tool.offsetTop;

document.addEventListener("mousemove",moveDrag);
document.addEventListener("touchmove",moveDrag);

document.addEventListener("mouseup",stopDrag);
document.addEventListener("touchend",stopDrag);

}

function moveDrag(e){

if(!drag) return;

let x=e.touches?e.touches[0].clientX:e.clientX;
let y=e.touches?e.touches[0].clientY:e.clientY;

tool.style.left=(x-offsetX)+"px";
tool.style.top=(y-offsetY)+"px";

}

function stopDrag(){

drag=false;

}

</script>

</body>
</html>
