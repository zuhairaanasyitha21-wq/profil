<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Saryulis Maulana | Personal Portfolio</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&display=swap" rel="stylesheet">

<style>
:root {
  --dark: #04050c;
  --dark2: rgba(12,16,38,.78);
  --gold: #ff3b4e;
  --white: #f5f6f8;
  --muted: #a4afbd;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: 'Montserrat', sans-serif;
  background: var(--dark);
  color: var(--white);
  line-height: 1.7;
}

a {
  text-decoration: none;
  color: inherit;
}

.container {
  max-width: 1150px;
  margin: auto;
  padding: 0 25px;
}

/* NAVBAR */

header {
  background: rgba(4,5,12,.9);
  position: sticky;
  top: 0;
  z-index: 1000;
  border-bottom: 1px solid #1c2450;
}

.navbar {
  max-width: 1150px;
  margin: auto;
  padding: 15px 25px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-symbol {
  width: 48px;
  height: 48px;
  border: 2px solid var(--gold);
  color: var(--gold);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 19px;
  font-weight: 800;
  border-radius: 8px;
  transform: skew(-5deg);
}

.logo-text strong {
  display: block;
  font-size: 14px;
  letter-spacing: 1px;
}

.logo-text small {
  font-size: 9px;
  color: var(--gold);
  letter-spacing: 2px;
}

.nav-links {
  display: flex;
  gap: 30px;
  list-style: none;
}

.nav-links a {
  color: #c0c8d3;
  font-size: 12px;
  font-weight: 600;
  transition: .3s;
}

.nav-links a:hover {
  color: var(--gold);
}

.menu-toggle {
  display: none;
  color: var(--gold);
  background: none;
  border: none;
  font-size: 27px;
  cursor: pointer;
}

/* HERO */

.hero {
  min-height: 650px;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  background:
    radial-gradient(circle at 85% 40%, #14255e 0, transparent 35%);
}

.hero-content {
  max-width: 1150px;
  width: 100%;
  margin: auto;
  padding: 90px 25px;
  display: grid;
  grid-template-columns: 1.2fr .8fr;
  align-items: center;
  gap: 50px;
}

.tagline {
  color: var(--gold);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 3px;
  margin-bottom: 22px;
}

.hero h1 {
  font-size: clamp(35px, 5vw, 58px);
  font-weight: 800;
  line-height: 1.2;
  margin-bottom: 15px;
}

.hero h1 span {
  color: var(--gold);
}

.hero h2 {
  font-size: 19px;
  font-weight: 500;
  color: #d0d6df;
  margin-bottom: 20px;
}

.hero p.description {
  color: var(--muted);
  max-width: 540px;
  font-size: 14px;
}

.hero-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 32px;
}

.btn {
  padding: 13px 25px;
  border-radius: 5px;
  background: var(--gold);
  color: var(--dark);
  font-size: 12px;
  font-weight: 800;
  display: inline-block;
  border: 1px solid var(--gold);
  transition: .3s;
  cursor: pointer;
}

.btn:hover {
  background: transparent;
  color: var(--gold);
}

.btn-outline {
  background: transparent;
  color: var(--gold);
}

.hero-photo {
  width: 100%;
  max-width: 360px;
  height: 420px;
  margin: auto;
  border: 1px solid var(--gold);
  padding: 10px;
  border-radius: 8px;
  background: var(--dark2);
}

.hero-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 4px;
}

/* SECTION */

.section {
  padding: 90px 25px;
}

.section-dark {
  background: var(--dark2);
}

.section-title {
  text-align: center;
  margin-bottom: 50px;
}

.section-title p {
  color: var(--gold);
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 3px;
}

.section-title h2 {
  font-size: 30px;
  margin: 10px 0;
  font-weight: 800;
}

.section-title span {
  color: var(--muted);
  font-size: 13px;
}

/* ABOUT */

.about-content {
  max-width: 1050px;
  margin: auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 65px;
}

.about-content h3 {
  font-size: 21px;
  margin-bottom: 20px;
}

.about-content p {
  font-size: 13px;
  color: var(--muted);
  margin-bottom: 17px;
}

.skills {
  background: #10162e;
  padding: 28px;
  border-radius: 8px;
  border: 1px solid #263366;
}

.skill {
  margin-top: 20px;
}

.skill-title {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
}

.skill-title span:last-child {
  color: var(--gold);
}

.progress {
  height: 7px;
  background: #263366;
  margin-top: 10px;
  border-radius: 10px;
  overflow: hidden;
}

.progress span {
  display: block;
  height: 100%;
  background: var(--gold);
}

/* PORTFOLIO */

.work-grid {
  max-width: 1100px;
  margin: auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 25px;
}

.work-card {
  background: #10162e;
  border: 1px solid #263366;
  border-radius: 8px;
  overflow: hidden;
  transition: .3s;
}

.work-card:hover {
  transform: translateY(-8px);
  border-color: var(--gold);
}

.work-card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
}

.work-info {
  padding: 22px;
}

.work-info small {
  color: var(--gold);
  font-size: 10px;
  letter-spacing: 2px;
}

.work-info h3 {
  font-size: 17px;
  margin: 8px 0;
}

.work-info p {
  color: var(--muted);
  font-size: 12px;
}

/* KONTAK */

.contact-content {
  max-width: 1000px;
  margin: auto;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 55px;
}

.contact-info h3 {
  font-size: 21px;
  margin-bottom: 25px;
}

.contact-item {
  padding: 15px;
  background: #10162e;
  border-left: 3px solid var(--gold);
  margin-bottom: 15px;
  border-radius: 4px;
}

.contact-item small {
  display: block;
  color: var(--gold);
  font-size: 10px;
  letter-spacing: 1px;
}

.contact-item span {
  font-size: 13px;
  color: #e2e7ed;
}

form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

input, textarea {
  width: 100%;
  padding: 15px;
  background: #10162e;
  border: 1px solid #2c3a73;
  border-radius: 5px;
  color: white;
  font-family: inherit;
  font-size: 12px;
  outline: none;
}

input:focus, textarea:focus {
  border-color: var(--gold);
}

textarea {
  resize: vertical;
}

/* FOOTER */

footer {
  background: #020308;
  border-top: 1px solid #1c2450;
  padding: 30px 20px;
  text-align: center;
}

footer strong {
  color: var(--gold);
}

footer p {
  font-size: 11px;
  color: var(--muted);
}

/* WHATSAPP FLOAT */

.whatsapp {
  position: fixed;
  bottom: 25px;
  right: 25px;
  z-index: 999;
  background: #25d366;
  color: white;
  width: 55px;
  height: 55px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 50%;
  font-size: 25px;
  box-shadow: 0 5px 20px #0005;
}

/* RESPONSIVE */

@media(max-width:768px) {
  .menu-toggle {
    display: block;
  }

  .nav-links {
    display: none;
    position: absolute;
    top: 78px;
    left: 0;
    width: 100%;
    background: var(--dark2);
    flex-direction: column;
    text-align: center;
    padding: 25px;
    gap: 22px;
    border-bottom: 1px solid #2c3a73;
  }

  .nav-links.active {
    display: flex;
  }

  .hero-content {
    grid-template-columns: 1fr;
    text-align: center;
    padding-top: 65px;
    gap: 45px;
  }

  .hero-photo {
    max-width: 270px;
    height: 330px;
  }

  .hero-buttons {
    justify-content: center;
  }

  .about-content,
  .contact-content {
    grid-template-columns: 1fr;
    gap: 30px;
  }

  .work-grid {
    grid-template-columns: 1fr;
  }

  .section {
    padding: 65px 20px;
  }

  .section-title h2 {
    font-size: 25px;
  }
}

/* TEMA JARING LABA-LABA */
:root{color-scheme:dark;--blue:#2f6bff}
html{background:var(--dark)}
body{background:transparent}
#web{position:fixed;inset:0;width:100%;height:100%;z-index:-1;pointer-events:none}
.btn{color:#fff;box-shadow:0 0 18px rgba(255,59,78,.45)}
.hero h1{text-shadow:3px 3px 0 var(--blue)}
.hero-photo{box-shadow:-12px 12px 40px rgba(47,107,255,.45),12px -12px 40px rgba(255,59,78,.35)}
.progress span{background:linear-gradient(90deg,var(--blue),var(--gold))}
.work-card:hover{box-shadow:0 10px 35px rgba(47,107,255,.45)}
</style>
</head>

<body>

<!-- NAVBAR -->
<header>
<nav class="navbar">

  <a href="#beranda" class="logo">
    <div class="logo-symbol">SM</div>
    <div class="logo-text">
      <strong>SARYULIS MAULANA</strong>
      <small>PERSONAL PORTFOLIO</small>
    </div>
  </a>

  <ul class="nav-links" id="navLinks">
    <li><a href="#beranda">BERANDA</a></li>
    <li><a href="#tentang">TENTANG SAYA</a></li>
    <li><a href="#karya">KARYA</a></li>
    <li><a href="#kontak">KONTAK</a></li>
  </ul>

  <button class="menu-toggle" id="menuToggle"
  aria-label="Buka menu" aria-expanded="false">☰</button>

</nav>
</header>

<!-- BERANDA -->
<section id="beranda" class="hero">

<div class="hero-content">

  <div>
    <p class="tagline">WELCOME TO MY PERSONAL WEBSITE</p>

    <h1>SARYULIS <span>MAULANA.</span></h1>

    <h2>Hanya Mahasiswa Baru dan Amatir</h2>

    <p class="description">
      Selamat datang di website pribadi saya.
      Saya memiliki semangat untuk terus berkembang,
      menciptakan ide kreatif.
    </p>

    <div class="hero-buttons">
      <a href="#karya" class="btn">LIHAT PORTOFOLIO</a>
      <a href="#kontak" class="btn btn-outline">HUBUNGI SAYA</a>
    </div>
  </div>

  <div class="hero-photo">
    <img src=https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSPo426-ftE4ohTGfHjc2mmL71a_t7dzFrqGJ2I3T50vDn3BEQiW4huTtI&s=10
    alt="Foto Saryulis Maulana">
  </div>

</div>
</section>

<!-- TENTANG -->
<section id="tentang" class="section section-dark">

<div class="section-title">
  <p>ABOUT ME</p>
  <h2>Tentang Saya</h2>
  <span>Mengenal lebih dekat siapa saya.</span>
</div>

<div class="about-content">

  <div>
    <h3>Saryulis Maulana</h3>

    <p>
      Saya adalah pribadi yang memiliki semangat untuk
      belajar, berkembang, dan menciptakan sesuatu yang
      memiliki nilai positif.
    </p>

    <p>
      Saya percaya bahwa kedisiplinan,
      kreativitas, dan komunikasi merupakan bagian penting
      dalam membangun kerja sama yang berkualitas.
    </p>

    <p>
      Melalui website ini, saya ingin memperkenalkan diri,
      menampilkan karya, dan menjalin kerjasama dengan mahasiswa lain.
    </p>
  </div>

  <div class="skills">

    <h3>Keahlian Saya</h3>

    <div class="skill">
      <div class="skill-title">
        <span>Web Design</span>
        <span>5%</span>
      </div>
      <div class="progress">
        <span style="width:5%"></span>
      </div>
    </div>

    <div class="skill">
      <div class="skill-title">
        <span>HTML & CSS</span>
        <span>5%</span>
      </div>
      <div class="progress">
        <span style="width:5%"></span>
      </div>
    </div>

    <div class="skill">
      <div class="skill-title">
        <span>JavaScript</span>
        <span>5%</span>
      </div>
      <div class="progress">
        <span style="width:5%"></span>
      </div>
    </div>

  </div>
</div>
</section>

<!-- KARYA -->
<section id="karya" class="section">

<div class="section-title">
  <p>MY PORTFOLIO</p>
  <h2>Karya & Proyek</h2>
  <span>Beberapa contoh karya dan proyek pilihan.</span>
</div>

<div class="work-grid">

  <div class="work-card" onclick="bukaGambar(this)" style="cursor:pointer">
    <img src=https://cdn.imagetourls.com/uploads/tyImg/1aEGvEoCy.jpg
    alt="Website bisnis">
    <div class="work-info">
      <small>PROJECT 01</small>
      <h3>Project CPP</h3>
      <p>Project CPP Air PDAM.</p>
    </div>
  </div>

  <div class="work-card" onclick="bukaGambar(this)" style="cursor:pointer">
    <img src=https://cdn.imagetourls.com/uploads/tyImg/lVYgtT2M.jpg
    alt="Desain kreatif">
    <div class="work-info">
      <small>PROJECT 02</small>
      <h3>Project CPP</h3>
      <p>Project CPP Nilai Kelulusan.</p>
    </div>
  </div>

  <div class="work-card" onclick="bukaGambar(this)" style="cursor:pointer">
    <img src=https://cdn.imagetourls.com/uploads/tyImg/jIsfBH71.jpg
    alt="Aplikasi digital">
    <div class="work-info">
      <small>PROJECT 03</small>
      <h3>Website Profil Pribadi</h3>
      <p>Profil Pribadi Sederhana Saya.</p>
    </div>
  </div>

</div>
</section>
<script>
  // Buat kotak gambar besar
  const lightbox = document.createElement("div");
  lightbox.style.cssText =
    "position:fixed;inset:0;background:rgba(0,0,0,.85);display:none;" +
    "align-items:center;justify-content:center;z-index:9999;cursor:pointer;";
  lightbox.innerHTML = '<img style="max-width:90%;max-height:85vh;border-radius:10px;">';
  document.body.appendChild(lightbox);

  // Fungsi: dipanggil saat kartu diklik
  function bukaGambar(kartu) {
    const gambar = kartu.querySelector("img");
    lightbox.querySelector("img").src = gambar.src;
    lightbox.style.display = "flex";
  }

  // Klik di mana saja atau tekan Esc untuk menutup
  lightbox.addEventListener("click", function () {
    lightbox.style.display = "none";
  });
  document.addEventListener("keydown", function (e) {
    if (e.key === "Escape") lightbox.style.display = "none";
  });
</script>



<!-- KONTAK -->
<!-- KONTAK -->
<section id="kontak" class="section section-dark">

<div class="section-title">
  <p>GET IN TOUCH</p>
  <h2>Mari Bekerja Sama</h2>
  <span>Saya terbuka untuk peluang dan kerja sama profesional.</span>
</div>

<div class="contact-content">

  <div class="contact-info">

    <h3>Informasi Kontak</h3>

    <div class="contact-item">
      <small>EMAIL</small>
      <span>saryulismaulana7@gmail.com</span>
    </div>

    <div class="contact-item">
      <small>WHATSAPP</small>
      <span>082283659409</span>
    </div>

    <div class="contact-item">
      <small>LOKASI</small>
      <span>Indonesia</span>
    </div>

  </div>

  <form id="contactForm">

    <input type="text" id="nama"
    placeholder="Nama lengkap Anda" required>

    <input type="email" id="email"
    placeholder="Alamat email Anda" required>

    <textarea id="pesan" rows="5"
    placeholder="Tuliskan pesan atau kebutuhan proyek Anda..."
    required></textarea>

    <button type="submit" class="btn">
      KIRIM PESAN VIA WHATSAPP
    </button>

  </form>

</div>
</section>

<!-- FOOTER -->
<footer>
  <p>
    © 2026 <strong>Saryulis Maulana</strong>.
    All Rights Reserved.
  </p>
  <p>Personal Portfolio | Designed with Purpose.</p>
</footer>

<!-- FLOATING WHATSAPP -->
<a class="whatsapp"
href="https://wa.me/6282283659409"
target="_blank"
rel="noopener"
aria-label="Hubungi melalui WhatsApp">
  WA
</a>

<!-- JAVASCRIPT -->
<script>

const menuToggle = document.getElementById("menuToggle");
const navLinks = document.getElementById("navLinks");

// Menu mobile
menuToggle.addEventListener("click", () => {

  navLinks.classList.toggle("active");

  const isOpen = navLinks.classList.contains("active");

  menuToggle.textContent = isOpen ? "✕" : "☰";

  menuToggle.setAttribute("aria-expanded", isOpen);

});

// Tutup menu ketika diklik
document.querySelectorAll(".nav-links a").forEach(link => {

  link.addEventListener("click", () => {

    navLinks.classList.remove("active");

    menuToggle.textContent = "☰";

    menuToggle.setAttribute("aria-expanded", "false");

  });

});

// Form WhatsApp
document.getElementById("contactForm")
.addEventListener("submit", function(event) {

  event.preventDefault();

  const nama = document.getElementById("nama").value;
  const email = document.getElementById("email").value;
  const pesan = document.getElementById("pesan").value;

  const nomorWA = "6282283659409";

  const teks =
`Halo Saryulis Maulana!

Nama: ${nama}
Email: ${email}

Pesan:
${pesan}

Saya tertarik untuk bekerja sama.`;

  const url =
  "https://wa.me/" + nomorWA +
  "?text=" + encodeURIComponent(teks);

  window.open(url, "_blank");

});

</script>

<canvas id="web" aria-hidden="true"></canvas>
<script>
(function(){
const c=document.getElementById("web"),x=c.getContext("2d");
const diam=matchMedia("(prefers-reduced-motion: reduce)").matches;
let W,H,titik,tembak=null,mouse={x:-999,y:-999};
function ukur(){
  W=c.width=innerWidth;H=c.height=innerHeight;
  titik=Array.from({length:Math.min(80,W*H/16000)},()=>({x:Math.random()*W,y:Math.random()*H,vx:Math.random()-.5,vy:Math.random()-.5}));
  if(diam)gambar(0);
}
function garis(a,b,d,e,warna){x.strokeStyle=warna;x.beginPath();x.moveTo(a,b);x.lineTo(d,e);x.stroke();}
function jaring(ox,oy,arah,r){
  const n=6,p=(i,j)=>{const s=i/n*Math.PI/2;return[ox+arah*Math.cos(s)*j,oy+Math.sin(s)*j]};
  for(let i=0;i<=n;i++)garis(ox,oy,...p(i,r),"rgba(220,230,255,.25)");
  for(let j=r/6;j<r;j+=r/6){
    x.beginPath();x.moveTo(...p(0,j));
    for(let i=1;i<=n;i++)x.quadraticCurveTo(...p(i-.5,j*.86),...p(i,j));
    x.stroke();
  }
}
function gambar(t){
  x.clearRect(0,0,W,H);x.lineWidth=1;
  const r=Math.min(280,W*.45);
  jaring(0,0,1,r);jaring(W,0,-1,r);
  titik.forEach((a,i)=>{
    a.x+=a.vx*.6;a.y+=a.vy*.6;
    if(a.x<0||a.x>W)a.vx*=-1;
    if(a.y<0||a.y>H)a.vy*=-1;
    for(const b of titik.slice(i+1)){
      const d=Math.hypot(a.x-b.x,a.y-b.y);
      if(d<120)garis(a.x,a.y,b.x,b.y,`rgba(90,135,255,${.35*(1-d/120)})`);
    }
    const m=Math.hypot(a.x-mouse.x,a.y-mouse.y);
    if(m<180)garis(a.x,a.y,mouse.x,mouse.y,`rgba(255,59,78,${1-m/180})`);
  });
  // laba-laba kecil turun naik
  const sx=W*.93,sy=150+Math.sin(t*.0012)*90;
  garis(sx,0,sx,sy,"#aab4d4");
  x.strokeStyle="#ff3b4e";x.fillStyle="#ff3b4e";x.lineWidth=2;
  for(const k of[-1,1])for(let i=0;i<4;i++){
    x.beginPath();x.moveTo(sx,sy+6);
    x.quadraticCurveTo(sx+k*14,sy-8+i*7,sx+k*18,sy-2+i*8+Math.sin(t*.008+i)*2);x.stroke();
  }
  x.beginPath();x.arc(sx,sy+9,7,0,7);x.arc(sx,sy,4,0,7);x.fill();
  if(tembak){
    x.lineWidth=2;
    garis(tembak.ox,0,tembak.x,tembak.y,`rgba(255,255,255,${tembak.a})`);
    for(let i=0;i<8;i++){const s=i*Math.PI/4;garis(tembak.x,tembak.y,tembak.x+Math.cos(s)*22,tembak.y+Math.sin(s)*22,`rgba(255,255,255,${tembak.a})`);}
    tembak.a-=.025;if(tembak.a<=0)tembak=null;
  }
  if(!diam)requestAnimationFrame(gambar);
}
addEventListener("resize",ukur);
addEventListener("pointermove",e=>mouse={x:e.clientX,y:e.clientY});
addEventListener("pointerdown",e=>{if(!diam)tembak={x:e.clientX,y:e.clientY,ox:e.clientX<W/2?0:W,a:1}});
ukur();if(!diam)requestAnimationFrame(gambar);
})();
</script>
</body>
</html>
