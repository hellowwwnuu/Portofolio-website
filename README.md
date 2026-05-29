# Portofolio-website
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Portfolio | Khusnul Hatimah Azzahra</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: 'Segoe UI', sans-serif;
    }

    body{
      background:#0f172a;
      color:white;
      line-height:1.6;
    }

    header{
      height:100vh;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      background:linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)),
      url('https://images.unsplash.com/photo-1494790108377-be9c29b29330?q=80&w=1200&auto=format&fit=crop');
      background-size:cover;
      background-position:center;
      padding:20px;
    }

    .hero h1{
      font-size:55px;
      margin-bottom:10px;
    }

    .hero p{
      font-size:20px;
      color:#cbd5e1;
    }

    .btn{
      display:inline-block;
      margin-top:25px;
      padding:12px 28px;
      background:#38bdf8;
      color:white;
      text-decoration:none;
      border-radius:30px;
      transition:0.3s;
    }

    .btn:hover{
      background:#0ea5e9;
      transform:scale(1.05);
    }

    section{
      padding:80px 10%;
    }

    h2{
      font-size:35px;
      margin-bottom:25px;
      color:#38bdf8;
    }

    .about,
    .experience,
    .achievement,
    .contact{
      background:#111827;
      margin-bottom:25px;
      padding:35px;
      border-radius:20px;
      box-shadow:0 0 20px rgba(0,0,0,0.3);
    }

    .card{
      background:#1e293b;
      padding:20px;
      border-radius:15px;
      margin-top:15px;
    }

    footer{
      text-align:center;
      padding:30px;
      background:#020617;
      color:#94a3b8;
    }

    @media(max-width:768px){
      .hero h1{
        font-size:38px;
      }

      h2{
        font-size:28px;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="hero">
      <h1>Khusnul Hatimah Azzahra</h1>
      <p>Mahasiswa | Creative Designer | Digital Enthusiast</p>
      <a href="#about" class="btn">Lihat Portfolio</a>
    </div>
  </header>

  <section id="about">
    <div class="about">
      <h2>Tentang Saya</h2>
      <p>
        Saya adalah seorang mahasiswa yang memiliki minat besar di bidang desain digital,
        pengembangan website, dan kreativitas visual. Saya dikenal sebagai pribadi yang
        disiplin, inovatif, dan senang mempelajari teknologi baru untuk meningkatkan
        kemampuan diri.
      </p>
    </div>

    <div class="experience">
      <h2>Pengalaman Kerja</h2>

      <div class="card">
        <h3>UI/UX Designer - Creative Studio Indonesia</h3>
        <p>2023 - 2024</p>
        <p>
          Mendesain tampilan aplikasi mobile dan website modern untuk berbagai klien UMKM
          dan startup digital.
        </p>
      </div>

      <div class="card">
        <h3>Social Media Specialist - Digital Media Agency</h3>
        <p>2022 - 2023</p>
        <p>
          Mengelola strategi konten media sosial dan meningkatkan engagement hingga 70%.
        </p>
      </div>
    </div>

    <div class="achievement">
      <h2>Pencapaian & Karir</h2>

      <div class="card">
        <p>🏆 Juara 1 Lomba Desain Website Nasional 2024</p>
      </div>

      <div class="card">
        <p>🌟 Top 10 Mahasiswa Kreatif Bidang Teknologi Digital</p>
      </div>

      <div class="card">
        <p>🚀 Berhasil membuat lebih dari 30 project website modern</p>
      </div>
    </div>

    <div class="contact">
      <h2>Kontak</h2>
      <p>Email: khusnulazzahra@email.com</p>
      <p>Instagram: @khusnulazzahra</p>
      <p>LinkedIn: linkedin.com/in/khusnulazzahra</p>
    </div>
  </section>

  <footer>
    <p>© 2026 Khusnul Hatimah Azzahra | Portfolio Website</p>
  </footer>

</body>
</html>
