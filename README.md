<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>Date?</title>
<style>
body{
font-family:Arial;
background:linear-gradient(135deg,#ff9ec4,#ffd6e7);
text-align:center;
overflow:hidden;
}
h1{
margin-top:80px;
font-size:35px;
color:#fff;
}
button{
padding:15px 35px;
font-size:22px;
margin:20px;
border:none;
border-radius:15px;
cursor:pointer;
transition:0.2s;
}
#yes{
background:#4CAF50;
color:white;
}
#no{
background:#f44336;
color:white;
position:absolute;
}
#msg{
margin-top:30px;
font-size:22px;
color:white;
font-weight:bold;
}
.confetti{
position:absolute;
font-size:30px;
animation:fall 3s linear forwards;
}
@keyframes fall{
0%{transform:translateY(-50px);}
100%{transform:translateY(700px) rotate(720deg);}
}
</style>
</head>
<body>

<h1>ylh tamchi m3aya fi date ❤️</h1>

<button id="yes" onclick="yes()">ah ❤️</button>
<button id="no">la 🖕🏻</button>

<div id="msg"></div>

<script>
let no=document.getElementById("no");
let tries=0;

let messages=[
"wach ana dareb tamara ela lcode o tgoli la",
"hadik ras rokba goli ah ola ntfik",
"wlh ya mok o matgoli ah ta nwadrek",
"iwa db siri 9albi ela la fin jat o ha hiya la 🖕🏻",
];

no.onclick=function(){
tries++;
if(tries<=4){
document.getElementById("msg").innerHTML=messages[tries-1];
}
if(tries>=4){
no.style.display="none";
return;
}
let x=Math.random()*(window.innerWidth-120);
let y=Math.random()*(window.innerHeight-80);
no.style.left=x+"px";
no.style.top=y+"px";
}

function yes(){
document.body.innerHTML="<h1 style='color:white;margin-top:150px;'>Yeeeees! ❤️<br>xhal drabt dyal tamara ela had date</h1>";

for(let i=0;i<150;i++){
let c=document.createElement("div");
c.className="confetti";
c.innerHTML=Math.random()>0.5?"🎉":"❤️";
c.style.left=Math.random()*window.innerWidth+"px";
c.style.top="-20px";
c.style.animationDelay=(Math.random()*2)+"s";
document.body.appendChild(c);
}
}
</script>

</body>
</html>
