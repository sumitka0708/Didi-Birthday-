<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Didi</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&family=Dancing+Script:wght@600&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
background:linear-gradient(135deg,#FFE8F0,#FFF5F8);
font-family:'Poppins',sans-serif;
display:flex;
justify-content:center;
align-items:center;
min-height:100vh;
padding:20px;
}
.container{
width:420px;
max-width:95%;
background:#fff;
border-radius:25px;
padding:30px 25px;
box-shadow:0 15px 40px rgba(255,143,178,.2);
text-align:center;
overflow:hidden;
}
.page{display:none;animation:fade .5s}
.page.active{display:block}
@keyframes fade{
from{opacity:0;transform:translateY(10px)}
to{opacity:1;transform:translateY(0)}
}
.tag{font-size:10px;color:#FF8FB2;letter-spacing:2px;margin-bottom:10px}
h1{font-family:'Dancing Script',cursive;font-size:30px;color:#333}
.sub{color:#888;font-size:14px;margin:10px 0 20px}
.avatar{
width:90px;
height:90px;
margin:auto;
border-radius:20px;
background:#FFE8F0;
display:flex;
align-items:center;
justify-content:center;
font-size:45px;
}
.envelope{
width:180px;
height:120px;
margin:20px auto;
background:#FFF0F5;
border:2px solid #FFB6C1;
border-radius:12px;
position:relative;
cursor:pointer;
transition:.3s;
}
.envelope:hover{transform:scale(1.05)}
.heart{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
font-size:28px;
color:#FF5C8D;
}
.message-box{
background:#FFF5F8;
padding:20px;
border-radius:15px;
text-align:left;
font-size:14px;
line-height:1.8;
color:#555;
margin:15px 0;
}
.btn{
padding:12px 30px;
border:none;
border-radius:50px;
background:#FF8FB2;
color:#fff;
cursor:pointer;
font-weight:600;
margin-top:15px;
transition:.3s;
}
.btn:hover{
background:#FF5C8D;
transform:scale(1.05);
}
.album-img{
height:200px;
background:#FFE8F0;
border-radius:15px;
display:flex;
justify-content:center;
align-items:center;
font-size:60px;
margin:15px 0;
}
.arrows{
display:flex;
justify-content:space-between;
margin:10px 0;
}
.arrow{
font-size:22px;
cursor:pointer;
color:#FF8FB2;
}
.bouquet{
display:grid;
grid-template-columns:1fr 1fr;
gap:10px;
margin:20px 0;
}
.flower-card{
background:#FFF5F8;
padding:15px;
border-radius:12px;
font-size:12px;
transition:.3s;
cursor:pointer;
}
.flower-card:hover{
background:#FF8FB2;
color:#fff;
}
.flower-emoji{
font-size:24px;
margin-bottom:5px;
}
</style>
</head>

<body>

<div class="container">

<div class="page active" id="home">
<p class="tag">FOR THE BEST SISTER</p>
<h1>Happy Birthday Didi 🎂❤️</h1>
<p class="sub">A little surprise made especially for you</p>

<div class="avatar">👩🎉</div>

<div class="envelope" onclick="goTo('msg')">
<div class="heart">🎁</div>
</div>

<p style="font-size:11px;color:#aaa;">TAP TO OPEN 🎈</p>
</div>

<div class="page" id="msg">
<p class="tag">FOR MY DEAREST DIDI</p>
<h1>Happy Birthday 🎂</h1>
<p class="sub">May your smile always shine ✨</p>

<div class="message-box">
Happy Birthday, Didi! ❤️<br><br>

Today is your special day, and I just wanted to remind you how amazing you are. Thank you for always caring for me, supporting me, and filling our home with happiness.

May God bless you with good health, endless happiness, success, and lots of love.

Have the most wonderful birthday ever! 🎉🎂🎁
</div>

<div style="display:flex;justify-content:center;gap:15px;font-size:32px">
🎂 🎁 🎈
</div>

<button class="btn" onclick="goTo('album')">
SEE OUR MEMORIES →
</button>
</div>

<div class="page" id="album">
<p class="tag">OUR MEMORIES</p>
<h1>Beautiful Moments</h1>
<p class="sub">Memories we'll always cherish ❤️</p>

<div class="album-img" id="albumImg">🎂</div>

<p id="albumText" style="font-family:'Dancing Script';font-size:20px">
Celebrating another beautiful year.
</p>

<div class="arrows">
<span class="arrow" onclick="prevAlbum()">←</span>
<span class="arrow" onclick="nextAlbum()">→</span>
</div>

<button class="btn" onclick="goTo('reasons')">
WHY YOU'RE SPECIAL →
</button>
</div>

<div class="page" id="reasons">
<p class="tag">BEST SISTER EVER</p>
<h1>Why You're So Special</h1>
<p class="sub">With lots of love ❤️</p>

<div class="bouquet">

<div class="flower-card">
<div class="flower-emoji">💖</div>
You always care for everyone.
</div>

<div class="flower-card">
<div class="flower-emoji">😊</div>
Your smile brightens every day.
</div>

<div class="flower-card">
<div class="flower-emoji">🌸</div>
You inspire me every day.
</div>

<div class="flower-card">
<div class="flower-emoji">⭐</div>
You're kind and loving.
</div>

<div class="flower-card">
<div class="flower-emoji">🎂</div>
You make every celebration special.
</div>

<div class="flower-card">
<div class="flower-emoji">🥰</div>
You're simply the best sister.
</div>

</div>

<button class="btn" onclick="goTo('letter')">
READ MY WISHES →
</button>
</div>

<div class="page" id="letter">
<p class="tag">A LETTER FOR YOU</p>

<h1>Dear Didi ❤️</h1>

<div class="message-box">

Happy Birthday to the most wonderful sister! 🎂💖

Thank you for always standing by my side, encouraging me, and making every moment brighter with your love and kindness.

May this birthday bring you endless happiness, good health, success, and all the dreams your heart desires.

May your smile never fade, your heart always stay full of joy, and every coming year be even more beautiful than the last.

You deserve all the happiness in the world.

Happy Birthday once again, Didi! 🎉🎁🎂❤️

</div>

</div>

</div>

<script>
function goTo(id){
document.querySelector(".page.active").classList.remove("active");
document.getElementById(id).classList.add("active");

if(id==="msg"){
for(let i=0;i<20;i++){
let d=document.createElement("div");
d.style=`position:fixed;width:8px;height:8px;background:hsl(${Math.random()*360},90%,70%);border-radius:50%;left:${Math.random()*100}vw;top:-10px;`;
document.body.appendChild(d);
d.animate([{top:"-10px"},{top:"100vh"}],{duration:1500});
setTimeout(()=>d.remove(),1500);
}
}
}

const albumData=[
{img:"🎂",text:"Celebrating another wonderful year of your life."},
{img:"🎈",text:"Every memory with you is precious."},
{img:"🎁",text:"Wishing you endless happiness and success."}
];

let albumIndex=0;

function showAlbum(){
document.getElementById("albumImg").innerHTML=albumData[albumIndex].img;
document.getElementById("albumText").innerHTML=albumData[albumIndex].text;
}

function nextAlbum(){
albumIndex=(albumIndex+1)%albumData.length;
showAlbum();
}

function prevAlbum(){
albumIndex=(albumIndex-1+albumData.length)%albumData.length;
showAlbum();
}
</script>

</body>
</html>
