<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jafar Rahmatov Portfolio</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins,sans-serif;
}

body{
background:#0f172a;
color:white;
}

header{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
background:linear-gradient(135deg,#0f172a,#1e293b);
}

header h1{
font-size:70px;
color:#38bdf8;
}

header p{
font-size:25px;
margin-top:10px;
}

section{
padding:60px 8%;
}

h2{
color:#38bdf8;
margin-bottom:25px;
}

.card{
background:#1e293b;
padding:25px;
border-radius:15px;
margin-bottom:20px;
}

.skills{
display:flex;
flex-wrap:wrap;
gap:15px;
}

.skills span{
background:#38bdf8;
color:black;
padding:10px 20px;
border-radius:30px;
font-weight:bold;
}

.projects{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:20px;
}

.project{
background:#1e293b;
padding:20px;
border-radius:15px;
}

.project img{
width:100%;
border-radius:10px;
}

.gallery{
column-count:4;
column-gap:15px;
}

.gallery img{
width:100%;
margin-bottom:15px;
border-radius:15px;
}

footer{
padding:30px;
text-align:center;
background:#020617;
}

@media(max-width:768px){
.gallery{
column-count:2;
}
header h1{
font-size:45px;
}
}
</style>
</head>
<body>

<header>
<h1>Jafar Rahmatov</h1>
<p>Frontend Developer | GitHub Learner | IT Enthusiast</p>
</header>

<section>
<h2>👨‍💻 Men haqimda</h2>

<div class="card">
Salom! Men Jafar Rahmatov. HTML, CSS, JavaScript va GitHub o‘rganaman.
Turli xil saytlar yaratishni, yangi texnologiyalarni va sun'iy intellektni o‘rganishni yaxshi ko‘raman.
</div>
</section>

<section>
<h2>🚀 Ko‘nikmalarim</h2>

<div class="skills">
<span>HTML</span>
<span>CSS</span>
<span>JavaScript</span>
<span>Git</span>
<span>GitHub</span>
<span>Responsive Design</span>
</div>
</section>

<section>
<h2>💻 Yozgan Kodlarim</h2>

<div class="projects">

<div class="project">
<img src="https://picsum.photos/600/400?1">
<h3>YouTube Clone</h3>
<p>HTML va CSS yordamida yaratilgan loyiha.</p>
</div>

<div class="project">
<img src="https://picsum.photos/600/400?2">
<h3>Bolalar Kuni Sayti</h3>
<p>1-Iyun uchun tayyorlangan web sahifa.</p>
</div>

<div class="project">
<img src="https://picsum.photos/600/400?3">
<h3>Portfolio Website</h3>
<p>Shaxsiy portfolio loyihasi.</p>
</div>

</div>
</section>

<section>
<h2>🖼️ Galereya</h2>

<div class="gallery">

<img src="https://picsum.photos/300/500?1">
<img src="https://picsum.photos/300/350?2">
<img src="https://picsum.photos/300/600?3">
<img src="https://picsum.photos/300/450?4">
<img src="https://picsum.photos/300/700?5">
<img src="https://picsum.photos/300/400?6">
<img src="https://picsum.photos/300/550?7">
<img src="https://picsum.photos/300/350?8">
<img src="https://picsum.photos/300/650?9">
<img src="https://picsum.photos/300/450?10">
<img src="https://picsum.photos/300/700?11">
<img src="https://picsum.photos/300/500?12">
<img src="https://picsum.photos/300/600?13">
<img src="https://picsum.photos/300/400?14">
<img src="https://picsum.photos/300/650?15">
<img src="https://picsum.photos/300/500?16">
<img src="https://picsum.photos/300/350?17">
<img src="https://picsum.photos/300/700?18">
<img src="https://picsum.photos/300/450?19">
<img src="https://picsum.photos/300/600?20">

</div>
</section>

<section>
<h2>⚽ Hobbilarim</h2>

<div class="card">
⚽ Futbol<br>
🎬 Kino va multfilm ko‘rish<br>
💻 Dasturlash<br>
🤖 Sun'iy intellekt bilan ishlash
</div>
</section>

<footer>
© 2026 Jafar Rahmatov | Portfolio Website
</footer>

</body>
</html>
