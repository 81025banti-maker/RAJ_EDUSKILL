<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Raj EduSkill</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>

<style>
*{
  margin:0;
  padding:0;
  box-sizing:border-box;
  font-family:Arial, sans-serif;
}

body{
  background:#f4f6f8;
}

/* HEADER */
header{
  background:linear-gradient(120deg,#020024,#090979,#00d4ff);
  color:white;
  padding:60px 20px;
}

.header-content{
  max-width:1100px;
  margin:auto;
  display:grid;
  grid-template-columns:1fr 1fr;
  align-items:center;
  gap:40px;
}

/* LOGO */
.logo{
  width:90px;
  border-radius:50%;
  margin-bottom:20px;
  animation: glow 2s infinite alternate;
}

@keyframes glow{
  from{box-shadow:0 0 10px #00d4ff;}
  to{box-shadow:0 0 30px #22c55e;}
}

/* TEXT ANIMATION */
.hero-text{
  animation: slide 1.5s ease;
}

@keyframes slide{
  from{transform:translateX(-50px);opacity:0;}
  to{transform:translateX(0);opacity:1;}
}

header h1{
  font-size:36px;
}

header p{
  margin-top:15px;
  line-height:1.6;
}

.btn{
  display:inline-block;
  margin-top:20px;
  padding:12px 28px;
  background:#22c55e;
  color:black;
  text-decoration:none;
  border-radius:30px;
  font-weight:bold;
  animation:pulse 2s infinite;
}

@keyframes pulse{
  0%{transform:scale(1);}
  50%{transform:scale(1.08);}
  100%{transform:scale(1);}
}

/* SECTIONS */
section{
  max-width:1100px;
  margin:auto;
  padding:60px 20px;
  background:#7BA4D0;
}

h2{text-align:center;margin-bottom:30px;}

/* ABOUT */
.about{
  background:white;
  border-radius:20px;
  padding:30px;
  text-align:center;
}

/* SKILLS */
.skills ul{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:15px;
  list-style:none;
  
}

.skills li{
  background:#e0e7ff;
  padding:15px;
  border-radius:15px;
  text-align:center;
  font-weight:bold;
}

/* PRICING */
.pricing{
  background:#eef2f7;
  border-radius:20px;
}

.price-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:20px;
}

.price-box{
  background:#2E5E99;
  padding:25px;
  border-radius:20px;
  box-shadow:0 10px 25px rgba(0,0,0,0.1);
}

.price-box h3{color:#FFFFFF;}
.price-box P{color:#C57C8A;}
.price-box ul{list-style:none;margin-top:10px;}
.price-box li{padding:6px 0;}

.price{
  font-size:20px;
  font-weight:bold;
  margin-top:15px;
  
}

/* CONTACT */
.contact{
  background:white;
  border-radius:20px;
  text-align:center;
}

/* SOCIAL */
.social{
  background:white;
  border-radius:20px;
  text-align:center;
}

.social-links{
  display:flex;
  flex-direction:column;
  gap:15px;
  align-items:center;
}

.social-links a{
  font-size:18px;
  font-weight:bold;
  text-decoration:none;
  display:flex;
  gap:10px;
}

.instagram{color:#e1306c;}
.facebook{color:#1877f2;}
.youtube{color:#ff0000;}

/* FOOTER */
footer{
  background:#020024;
  color:white;
  text-align:center;
  padding:20px;
  margin-top:40px;
}

/* MOBILE */
@media(max-width:768px){
  .header-content{
    grid-template-columns:1fr;
    text-align:center;
  }
}
</style>
</head>

<body>

<header>
  <div class="header-content">
    <div class="hero-text">
      <img src="logo.jpg" class="logo">
      <h1>Hello Businessmen 👋</h1>
      <p>I help your brands grow with creative design, high-converting ads, social media marketing, editing, content ideas and script writing.</p>
      <a class="btn" href="https://wa.me/917004092889" target="_blank">Chat on WhatsApp</a>
    </div>
  </div>
</header>

<section class="about">
<h2>About Me</h2>
<p><b>Rajpratap Mandal</b><br>From Bihar (Araria + Purnia)</p>
</section>

<section class="skills">
<h2>Skills</h2>
<ul>
<li>🎨 Graphic Designing</li>
<li>📱 Social Media Marketing</li>
<li>📢 Ads Campaign Manager</li>
<li>🎬 Video & Photo Editing</li>
<li>💡 Content Ideas</li>
<li>✍️ Script Writing</li>
</ul>
</section>

<section class="pricing">
<h2>Services & Packages</h2>
<div class="price-grid">

<div class="price-box">
<h3>Graphic Designing</h3>
<p class="price">Starting ₹199</p>
</div>

<div class="price-box">
<h3>Social Media Basic</h3>
<p class="price">₹3,000 – ₹5,000</p>
</div>

<div class="price-box">
<h3>Social Media Growth</h3>
<p class="price">₹5,000 – ₹8,000</p>
</div>

<div class="price-box">
<h3>Social Media Premium</h3>
<p class="price">₹10,000 – ₹15,000</p>
</div>

<div class="price-box">
<h3>Content & Script</h3>
<p class="price">₹999 – ₹2,999</p>
</div>

<div class="price-box">
<h3>AI Model Videos</h3>
<p class="price">Starting ₹999</p>
</div>

</div>
</section>

<section class="contact">
<h2>Contact</h2>
<p>📞 7004092889</p>
<a class="btn" href="https://wa.me/917004092889">Chat Now</a>
</section>

<section class="social">
<h2>Follow Me</h2>
<div class="social-links">
<a class="instagram" href="https://instagram.com/raj_eduskill"><i class="fa-brands fa-instagram"></i> Instagram</a>
<a class="facebook" href="https://www.facebook.com/share/1Bf2xDB5AC/"><i class="fa-brands fa-facebook"></i> Facebook</a>
<a class="youtube" href="https://youtube.com/@rajeduskills"><i class="fa-brands fa-youtube"></i> YouTube</a>
</div>
</section>

<footer>
<p>© 2026 | AAPKA BUSINESS TOP PAR</p>
</footer>

</body>
</html>
