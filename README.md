<!DOCTYPE html>
<html>
<head>
<title>My Universe Love ❤️</title>

<style>

body{
margin:0;
overflow:hidden;
background:black;
font-family:Arial;
color:white;
text-align:center;
}

/* 3D Star Field */

#universe{
position:fixed;
width:100%;
height:100%;
perspective:800px;
overflow:hidden;
}

.stars{
position:absolute;
width:2px;
height:2px;
background:white;
box-shadow:
100px 200px white,
200px 400px white,
300px 150px white,
400px 350px white,
500px 100px white,
600px 300px white,
700px 500px white,
800px 250px white;
animation:moveStars 20s linear infinite;
}

@keyframes moveStars{
from{transform:translateZ(0);}
to{transform:translateZ(800px);}
}

.container{
position:absolute;
top:40%;
width:100%;
z-index:2;
}

h1{
font-size:60px;
color:#ff4da6;
}

#text{
font-size:26px;
width:70%;
margin:auto;
}

button{
margin-top:30px;
padding:15px 35px;
font-size:20px;
border:none;
border-radius:30px;
background:#ff4da6;
color:white;
cursor:pointer;
}

button:hover{
transform:scale(1.1);
}

.heart{
position:fixed;
bottom:-20px;
font-size:24px;
animation:float 6s linear infinite;
}

@keyframes float{
0%{transform:translateY(0);}
100%{transform:translateY(-110vh);}
}

</style>

</head>

<body>

<div id="universe">
<div class="stars"></div>
</div>

<div class="container">

<h1>🌌 vini You Are My Universe ❤️</h1>

<p id="text"></p>

<button onclick="love()">Click For Love 💌</button>

</div>

<script>

let message="Tum meri universe ki sabse beautiful star ho. Jab tum meri life me aayi tab se meri duniya aur bhi bright ho gayi. I Love You Forever ❤️";
let i=0;

function typing(){
if(i<message.length){
document.getElementById("text").innerHTML+=message.charAt(i);
i++;
setTimeout(typing,50);
}
}

typing();

function love(){
alert("❤️ You Are My Whole Universe MY LOVE ❤️");
}

/* Floating Hearts */

function createHeart(){
let heart=document.createElement("div");
heart.classList.add("heart");
heart.innerHTML="❤️";
heart.style.left=Math.random()*100+"vw";
heart.style.animationDuration=(Math.random()*3+3)+"s";
document.body.appendChild(heart);

setTimeout(()=>{
heart.remove();
},6000);
}

setInterval(createHeart,300);

</script>

</body>
</html>
