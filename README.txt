<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Youth GPI Kota Baru</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Segoe UI',sans-serif;
}

html{
scroll-behavior:smooth;
}

body{
background:#f5f7fb;
color:#333;
}

/* HEADER */

header{
height:100vh;
background:
linear-gradient(rgba(0,20,80,.80),rgba(0,20,80,.80)),
url("https://images.unsplash.com/photo-1519491050282-cf00c82424b4?q=80&w=2000");
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
padding:20px;
position:relative;
}

header::before{
content:"✝";
position:absolute;
left:40px;
top:20px;
font-size:140px;
opacity:.08;
}

header::after{
content:"✝";
position:absolute;
right:40px;
bottom:20px;
font-size:140px;
opacity:.08;
}

.hero img{
width:170px;
background:white;
border-radius:50%;
padding:10px;
box-shadow:0 0 25px rgba(255,255,255,.3);
}

.hero h1{
font-size:60px;
margin-top:20px;
}

.hero p{
font-size:22px;
margin:15px 0;
}

.btn{
display:inline-block;
padding:15px 35px;
background:#d60000;
color:white;
text-decoration:none;
border-radius:40px;
font-weight:bold;
}

/* NAV */

nav{
background:#001b5e;
position:sticky;
top:0;
z-index:999;
}

nav ul{
display:flex;
justify-content:center;
list-style:none;
}

nav ul li a{
display:block;
padding:18px 25px;
text-decoration:none;
color:white;
font-weight:600;
}

nav ul li a:hover{
background:#d60000;
}

/* SECTION */

section{
padding:80px 10%;
}

.title{
text-align:center;
font-size:40px;
color:#001b5e;
margin-bottom:40px;
}

/* ABOUT */

.about{
background:white;
}

.about p{
max-width:900px;
margin:auto;
line-height:1.8;
text-align:center;
font-size:18px;
}

/* AYAT */

.verse{
background:#001b5e;
color:white;
text-align:center;
}

.verse h2{
color:white;
}

.verse p{
font-size:24px;
font-style:italic;
max-width:900px;
margin:auto;
}

/* GALERI */

.gallery-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.card{
background:white;
border-radius:15px;
overflow:hidden;
box-shadow:0 4px 15px rgba(0,0,0,.1);
}

.card img{
width:100%;
height:220px;
object-fit:cover;
}

.card h3{
padding:15px;
text-align:center;
}

/* INFO */

.info{
background:white;
}

.info-box{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:20px;
}

.box{
background:#f5f7fb;
padding:30px;
text-align:center;
border-radius:15px;
}

.box i{
font-size:40px;
color:#d60000;
margin-bottom:15px;
}

/* FOOTER */

footer{
background:#00103a;
color:white;
text-align:center;
padding:30px;
}

@media(max-width:768px){

.hero h1{
font-size:38px;
}

.hero p{
font-size:18px;
}

.hero img{
width:130px;
}

.title{
font-size:30px;
}

}

</style>
</head>
<body>

<header>

<div class="hero">

<img src="logo.png" alt="Logo Youth GPI">

<h1>YOUTH GPI KOTA BARU</h1>

<p>
Grow In Faith • Build Fellowship • Impact The World
</p>

<a href="#tentang" class="btn">
Kenali Kami
</a>

</div>

</header>

<nav>
<ul>
<li><a href="#tentang">Tentang</a></li>
<li><a href="#ayat">Ayat Tema</a></li>
<li><a href="#galeri">Galeri</a></li>
<li><a href="#kontak">Kontak</a></li>
</ul>
</nav>

<section class="about" id="tentang">

<h2 class="title">✝ Tentang Kami</h2>

<p>
Youth GPI Kota Baru merupakan komunitas pemuda dan remaja Gereja Pentakosta Indonesia Sidang Kota Baru Lampung yang berfokus pada pertumbuhan rohani, persekutuan, pelayanan, dan pengembangan generasi muda agar hidup sesuai dengan Firman Tuhan.
</p>

<br>

<p>
Melalui ibadah youth, retreat, pemuridan, dan berbagai kegiatan pelayanan, kami percaya setiap anak muda dipanggil untuk menjadi terang dan garam dunia serta membawa dampak positif bagi lingkungan sekitarnya.
</p>

</section>

<section class="verse" id="ayat">

<h2 class="title">Ayat Tema</h2>

<p>
" Tetapi kamu akan menerima kuasa, kalau Roh Kudus turun ke atas kamu,
dan kamu akan menjadi saksi-Ku "
</p>

<br>

<h3>Kisah Para Rasul 1 : 8</h3>

</section>

<section id="galeri">

<h2 class="title">Galeri Kegiatan</h2>

<div class="gallery-grid">

<div class="card">
<img src="https://picsum.photos/600/400?1">
<h3>Retreat Youth</h3>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?2">
<h3>Ibadah Pemuda</h3>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?3">
<h3>Persekutuan</h3>
</div>

<div class="card">
<img src="https://picsum.photos/600/400?4">
<h3>Pelayanan</h3>
</div>

</div>

</section>

<section class="info" id="kontak">

<h2 class="title">Informasi</h2>

<div class="info-box">

<div class="box">
<i class="fas fa-church"></i>
<h3>GPI Kota Baru</h3>
<p>Lampung Selatan</p>
</div>

<div class="box">
<i class="fas fa-clock"></i>
<h3>Ibadah Youth</h3>
<p>Sabtu, 19.00 - 21.00 WIB</p>
</div>

<div class="box">
<i class="fab fa-instagram"></i>
<h3>Instagram</h3>
<p>@youthgpikotabaru</p>
</div>

</div>

</section>

<footer>

<h3>✝ Youth GPI Kota Baru ✝</h3>

<br>

<p>
Let's Grow In Faith Together
</p>

</footer>

</body>
</html>
