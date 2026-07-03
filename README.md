<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Desa Tlekung — Mandaya Aguna | Kecamatan Junrejo, Kota Batu</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,400;0,9..144,500;0,9..144,600;0,9..144,700;1,9..144,500&family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --pine:#1E3A2B;
    --pine-deep:#12241A;
    --moss:#4A6741;
    --citrus:#E8871E;
    --citrus-deep:#C96C10;
    --stone:#F3EFE4;
    --stone-2:#EAE3D2;
    --mist:#8B9A93;
    --ink:#14201A;
    --paper:#FBF9F3;
    --line: rgba(20,32,26,0.12);
    --shadow: 0 20px 50px -20px rgba(18,36,26,0.35);
    --radius: 18px;
  }
  *{box-sizing:border-box; margin:0; padding:0;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Plus Jakarta Sans', sans-serif;
    background:var(--paper);
    color:var(--ink);
    line-height:1.6;
    overflow-x:hidden;
  }
  h1,h2,h3,h4{
    font-family:'Fraunces', serif;
    font-weight:600;
    line-height:1.08;
    letter-spacing:-0.01em;
    color:var(--pine-deep);
  }
  .eyebrow{
    font-family:'JetBrains Mono', monospace;
    font-size:0.72rem;
    letter-spacing:0.14em;
    text-transform:uppercase;
    color:var(--citrus-deep);
    font-weight:500;
  }
  a{color:inherit; text-decoration:none;}
  img{max-width:100%; display:block;}
  .wrap{max-width:1180px; margin:0 auto; padding:0 28px;}
  section{position:relative;}

  /* ---------- NAV ---------- */
  header{
    position:fixed; top:0; left:0; right:0; z-index:100;
    background:rgba(251,249,243,0.85);
    backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
    transition:all .3s ease;
  }
  .nav{
    display:flex; align-items:center; justify-content:space-between;
    max-width:1180px; margin:0 auto; padding:14px 28px;
  }
  .brand{display:flex; align-items:center; gap:10px; font-family:'Fraunces',serif; font-weight:600; font-size:1.15rem; color:var(--pine-deep);}
  .brand-mark{width:34px; height:34px; flex-shrink:0;}
  .nav-links{display:flex; gap:28px; font-size:0.92rem; font-weight:500;}
  .nav-links a{position:relative; padding:4px 0; color:var(--pine-deep); opacity:0.75; transition:opacity .2s;}
  .nav-links a:hover{opacity:1;}
  .nav-links a::after{content:'';position:absolute; left:0; bottom:-2px; width:0; height:2px; background:var(--citrus); transition:width .25s;}
  .nav-links a:hover::after{width:100%;}
  .nav-cta{
    background:var(--pine); color:var(--stone); padding:9px 18px; border-radius:99px;
    font-size:0.85rem; font-weight:600; white-space:nowrap;
  }
  .menu-btn{display:none; background:none; border:none; font-size:1.4rem; color:var(--pine-deep); cursor:pointer;}

  /* ---------- HERO ---------- */
  .hero{
    min-height:100svh;
    display:flex; flex-direction:column; justify-content:center;
    background:
      radial-gradient(ellipse 900px 500px at 15% -10%, rgba(232,135,30,0.16), transparent 60%),
      linear-gradient(180deg, var(--pine-deep) 0%, var(--pine) 55%, #234832 100%);
    color:var(--stone);
    padding:140px 0 90px;
    overflow:hidden;
  }
  .hero-road{
    position:absolute; inset:0; width:100%; height:100%;
    opacity:0.5; pointer-events:none;
  }
  .hero-inner{position:relative; z-index:2;}
  .hero .eyebrow{color:#F0C88A;}
  .hero h1{
    font-size:clamp(3.2rem, 9vw, 6.4rem);
    color:var(--stone);
    margin:14px 0 6px;
  }
  .hero h1 em{font-style:italic; font-weight:400; color:#F0C88A;}
  .hero-sub{
    max-width:560px; font-size:1.08rem; color:rgba(251,249,243,0.82); margin-bottom:34px;
  }
  .hero-loc{
    display:flex; align-items:center; gap:8px; font-size:0.88rem; color:rgba(251,249,243,0.7); margin-bottom:36px;
    font-family:'JetBrains Mono', monospace; letter-spacing:0.02em;
  }
  .stat-row{
    display:flex; flex-wrap:wrap; gap:0; border-top:1px solid rgba(251,249,243,0.18); margin-top:40px; padding-top:28px;
  }
  .stat{flex:1; min-width:130px; padding-right:24px;}
  .stat .num{font-family:'Fraunces',serif; font-size:2.1rem; color:var(--stone); font-weight:600;}
  .stat .label{font-size:0.78rem; color:rgba(251,249,243,0.62); text-transform:uppercase; letter-spacing:0.08em; margin-top:2px;}
  .scroll-hint{
    position:absolute; bottom:28px; left:50%; transform:translateX(-50%);
    font-size:0.72rem; color:rgba(251,249,243,0.55); text-transform:uppercase; letter-spacing:0.12em;
    display:flex; flex-direction:column; align-items:center; gap:8px;
  }
  .scroll-hint .dot{width:1px; height:34px; background:linear-gradient(rgba(251,249,243,0.6), transparent); animation:dotmove 1.8s ease-in-out infinite;}
  @keyframes dotmove{0%{opacity:0; transform:translateY(-6px);}50%{opacity:1;}100%{opacity:0; transform:translateY(6px);}}

  /* ---------- GENERIC SECTION ---------- */
  .section{padding:100px 0;}
  .section-head{max-width:640px; margin-bottom:56px;}
  .section-head h2{font-size:clamp(2rem, 4vw, 2.7rem); margin-top:10px;}
  .section-head p{color:#4B5A50; font-size:1.02rem; margin-top:14px;}
  .band-alt{background:var(--stone);}
  .band-dark{background:var(--pine-deep); color:var(--stone);}
  .band-dark h2, .band-dark h3, .band-dark h4{color:var(--stone);}
  .band-dark .section-head p{color:rgba(251,249,243,0.7);}

  /* ---------- TENTANG ---------- */
  .about-grid{display:grid; grid-template-columns:1.1fr 0.9fr; gap:60px; align-items:start;}
  .about-grid p{color:#354640; margin-bottom:16px; font-size:1rem;}
  .legend-card{
    background:var(--paper); border:1px solid var(--line); border-radius:var(--radius);
    padding:30px; box-shadow:var(--shadow);
  }
  .legend-card .eyebrow{margin-bottom:8px; display:block;}
  .legend-card h4{font-size:1.25rem; margin-bottom:12px;}
  .legend-card p{font-size:0.94rem; color:#4B5A50;}
  .dusun-tags{display:flex; flex-wrap:wrap; gap:8px; margin-top:22px;}
  .dusun-tags span{
    font-family:'JetBrains Mono',monospace; font-size:0.74rem; background:var(--stone-2);
    padding:6px 12px; border-radius:99px; color:var(--pine);
  }

  /* ---------- VISI MISI ---------- */
  .vm-grid{display:grid; grid-template-columns:1fr 1fr; gap:28px;}
  .vm-card{
    background:var(--paper); border:1px solid var(--line); border-radius:var(--radius); padding:36px;
    position:relative; overflow:hidden;
  }
  .vm-card.visi{background:var(--pine); color:var(--stone);}
  .vm-card.visi h3, .vm-card.visi .eyebrow{color:var(--stone);}
  .vm-card.visi .eyebrow{color:#F0C88A;}
  .vm-card h3{font-size:1.5rem; margin:10px 0 16px;}
  .vm-card.visi p{font-size:1.12rem; font-family:'Fraunces',serif; font-weight:400; font-style:italic; line-height:1.5;}
  .misi-list{list-style:none; display:flex; flex-direction:column; gap:14px; margin-top:6px;}
  .misi-list li{display:flex; gap:14px; font-size:0.95rem; color:#354640;}
  .misi-list .n{
    font-family:'JetBrains Mono',monospace; font-size:0.78rem; color:var(--citrus-deep);
    flex-shrink:0; padding-top:2px;
  }

  /* ---------- PETA DUSUN (signature: winding road) ---------- */
  .peta-wrap{position:relative;}
  .road-svg{width:100%; height:auto; display:block;}
  .dusun-grid{
    display:grid; grid-template-columns:repeat(4,1fr); gap:20px; margin-top:-10px; position:relative; z-index:2;
  }
  .dusun-card{
    background:var(--paper); border:1px solid var(--line); border-radius:16px; padding:24px 20px;
    text-align:left; transition:transform .25s ease, box-shadow .25s ease;
  }
  .dusun-card:hover{transform:translateY(-6px); box-shadow:var(--shadow);}
  .dusun-idx{
    font-family:'JetBrains Mono',monospace; font-size:0.7rem; color:var(--mist); margin-bottom:10px; display:block;
  }
  .dusun-card h4{font-size:1.08rem; margin-bottom:8px;}
  .dusun-card p{font-size:0.85rem; color:#5A6960;}

  /* ---------- STRUKTUR PERANGKAT ---------- */
  .org{max-width:900px; margin:0 auto;}
  .org-top{
    max-width:280px; margin:0 auto 26px; text-align:center;
    background:var(--pine); color:var(--stone); border-radius:16px; padding:22px;
  }
  .org-top .role{font-size:0.72rem; text-transform:uppercase; letter-spacing:0.1em; color:#F0C88A; font-family:'JetBrains Mono',monospace;}
  .org-top .name{font-family:'Fraunces',serif; font-size:1.3rem; margin-top:6px;}
  .org-row{display:grid; grid-template-columns:repeat(3,1fr); gap:16px; margin-bottom:16px;}
  .org-card{
    background:var(--stone); border:1px solid var(--line); border-radius:14px; padding:18px; text-align:center;
  }
  .org-card .role{font-size:0.68rem; text-transform:uppercase; letter-spacing:0.08em; color:var(--citrus-deep); font-family:'JetBrains Mono',monospace;}
  .org-card .name{font-weight:600; margin-top:6px; font-size:0.95rem; color:var(--pine-deep);}
  .org-note{
    text-align:center; font-size:0.82rem; color:#5A6960; margin-top:22px;
    border-top:1px dashed var(--line); padding-top:18px;
  }

  /* ---------- WISATA ---------- */
  .wisata-grid{display:grid; grid-template-columns:repeat(3,1fr); gap:24px;}
  .wisata-card{
    border-radius:var(--radius); overflow:hidden; background:var(--paper); border:1px solid var(--line);
    display:flex; flex-direction:column; transition:transform .25s ease, box-shadow .25s ease;
  }
  .wisata-card:hover{transform:translateY(-6px); box-shadow:var(--shadow);}
  .wisata-visual{
    height:170px; position:relative; display:flex; align-items:center; justify-content:center;
  }
  .wisata-visual svg{width:70%; height:70%;}
  .wisata-body{padding:22px 22px 26px;}
  .wisata-body .eyebrow{display:block; margin-bottom:6px;}
  .wisata-body h4{font-size:1.1rem; margin-bottom:8px;}
  .wisata-body p{font-size:0.87rem; color:#5A6960;}

  /* ---------- VIDEO ---------- */
  .video-wrap{
    max-width:920px; margin:0 auto; border-radius:var(--radius); overflow:hidden; box-shadow:var(--shadow);
    aspect-ratio:16/9; background:#000; position:relative;
  }
  .video-wrap iframe{width:100%; height:100%; border:0; position:absolute; inset:0;}
  .video-caption{max-width:920px; margin:16px auto 0; font-size:0.82rem; color:rgba(251,249,243,0.6); text-align:center;}

  /* ---------- UMKM ---------- */
  .umkm-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:18px;}
  .umkm-card{
    background:var(--paper); border:1px solid var(--line); border-radius:16px; padding:22px;
    text-align:left;
  }
  .umkm-card .ic{width:38px; height:38px; margin-bottom:14px;}
  .umkm-card h4{font-size:0.98rem; margin-bottom:6px;}
  .umkm-card p{font-size:0.82rem; color:#5A6960;}

  /* ---------- PENGHASILAN ---------- */
  .income-grid{display:grid; grid-template-columns:repeat(4,1fr); gap:0; border-top:1px solid rgba(251,249,243,0.18); border-left:1px solid rgba(251,249,243,0.18);}
  .income-card{border-right:1px solid rgba(251,249,243,0.18); border-bottom:1px solid rgba(251,249,243,0.18); padding:30px 26px;}
  .income-card .pct{font-family:'Fraunces',serif; font-size:2.4rem; color:#F0C88A;}
  .income-card h4{font-size:1rem; margin:10px 0 8px; color:var(--stone);}
  .income-card p{font-size:0.84rem; color:rgba(251,249,243,0.65);}

  /* ---------- GALERI (illustrated, since no verified photo license available) ---------- */
  .galeri-grid{
    display:grid; grid-template-columns:repeat(4, 1fr); grid-auto-rows:150px; gap:14px;
  }
  .g-item{border-radius:14px; overflow:hidden; position:relative; display:flex; align-items:flex-end; padding:14px;}
  .g-item span{position:relative; z-index:2; color:#fff; font-size:0.78rem; font-weight:600; text-shadow:0 2px 8px rgba(0,0,0,0.4);}
  .g-item.tall{grid-row:span 2;}
  .g-item svg{position:absolute; inset:0; width:100%; height:100%;}

  /* ---------- KONTAK/FOOTER ---------- */
  footer{background:var(--pine-deep); color:rgba(251,249,243,0.75); padding:70px 0 30px;}
  .foot-grid{display:grid; grid-template-columns:1.3fr 1fr 1fr; gap:50px; padding-bottom:50px; border-bottom:1px solid rgba(251,249,243,0.12);}
  .foot-brand{font-family:'Fraunces',serif; font-size:1.4rem; color:var(--stone); margin-bottom:14px;}
  .foot-grid h5{font-size:0.78rem; text-transform:uppercase; letter-spacing:0.1em; color:#F0C88A; margin-bottom:16px; font-family:'JetBrains Mono',monospace; font-weight:500;}
  .foot-grid p, .foot-grid a{font-size:0.9rem; margin-bottom:10px; display:block; color:rgba(251,249,243,0.72);}
  .foot-grid a:hover{color:var(--stone);}
  .foot-bottom{display:flex; justify-content:space-between; padding-top:24px; font-size:0.78rem; color:rgba(251,249,243,0.45); flex-wrap:wrap; gap:10px;}

  .reveal{opacity:0; transform:translateY(24px); transition:opacity .7s ease, transform .7s ease;}
  .reveal.in{opacity:1; transform:translateY(0);}

  @media (max-width: 980px){
    .nav-links{display:none;}
    .menu-btn{display:block;}
    .about-grid{grid-template-columns:1fr; gap:36px;}
    .vm-grid{grid-template-columns:1fr;}
    .dusun-grid{grid-template-columns:repeat(2,1fr);}
    .org-row{grid-template-columns:1fr 1fr;}
    .wisata-grid{grid-template-columns:repeat(2,1fr);}
    .umkm-grid{grid-template-columns:repeat(2,1fr);}
    .income-grid{grid-template-columns:repeat(2,1fr);}
    .galeri-grid{grid-template-columns:repeat(2,1fr);}
    .foot-grid{grid-template-columns:1fr; gap:30px;}
  }
  @media (prefers-reduced-motion: reduce){
    *{animation:none !important; transition:none !important;}
  }
</style>
</head>
<body>

<header>
  <nav class="nav">
    <div class="brand">
      <svg class="brand-mark" viewBox="0 0 40 40" fill="none">
        <circle cx="20" cy="20" r="19" stroke="#1E3A2B" stroke-width="1.5"/>
        <path d="M6 24C10 20 13 27 17 22C21 17 24 25 34 15" stroke="#E8871E" stroke-width="2" stroke-linecap="round"/>
      </svg>
      Desa Tlekung
    </div>
    <div class="nav-links">
      <a href="#tentang">Tentang</a>
      <a href="#visimisi">Visi &amp; Misi</a>
      <a href="#wilayah">Wilayah</a>
      <a href="#perangkat">Perangkat Desa</a>
      <a href="#wisata">Wisata</a>
      <a href="#umkm">UMKM</a>
      <a href="#kontak">Kontak</a>
    </div>
    <a href="#kontak" class="nav-cta">Hubungi Kami</a>
    <button class="menu-btn" id="menuBtn">☰</button>
  </nav>
</header>

<!-- HERO -->
<section class="hero" id="beranda">
  <svg class="hero-road" viewBox="0 0 1200 700" preserveAspectRatio="none">
    <path d="M-50 620 C 150 560, 220 680, 400 600 C 580 520, 620 640, 820 560 C 980 500, 1020 600, 1260 520"
          fill="none" stroke="#F0C88A" stroke-width="2" stroke-dasharray="3 10" opacity="0.55"/>
    <path d="M-50 200 C 200 260, 260 120, 480 190 C 680 250, 760 100, 1000 170 C 1120 210, 1160 140, 1260 180"
          fill="none" stroke="#4A6741" stroke-width="1.4" stroke-dasharray="2 8" opacity="0.4"/>
  </svg>
  <div class="wrap hero-inner">
    <span class="eyebrow">Pemerintah Desa · Kecamatan Junrejo · Kota Batu · Jawa Timur</span>
    <h1>Tlekung, <em>Negeri di Atas Awan</em></h1>
    <p class="hero-sub">Desa dengan dataran tertinggi di Kecamatan Junrejo — berkelok jalannya, sejuk udaranya, hijau kebun jeruknya. Menyimpan air terjun Coban Putri, jejak cerobong kolonial Setum, dan semangat gotong royong empat dusun.</p>
    <div class="hero-loc">📍 Jl. Raya Tlekung No. 126, Kec. Junrejo, Kota Batu — ± 900–1000 mdpl</div>
    <div class="stat-row">
      <div class="stat"><div class="num">4</div><div class="label">Dusun</div></div>
      <div class="stat"><div class="num">±4.100</div><div class="label">Jiwa Penduduk</div></div>
      <div class="stat"><div class="num">1814</div><div class="label">Cikal Bakal Desa</div></div>
      <div class="stat"><div class="num">±5 km</div><div class="label">dari Pusat Kota Batu</div></div>
    </div>
  </div>
  <div class="scroll-hint"><span>Jelajahi</span><span class="dot"></span></div>
</section>

<!-- TENTANG -->
<section class="section" id="tentang">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Tentang Desa</span>
      <h2>Dari jalan berkelok, lahirlah sebuah nama</h2>
    </div>
    <div class="about-grid">
      <div class="reveal">
        <p>Nama <strong>Tlekung</strong> berasal dari kata Jawa <em>mlekang-mlekung</em>, yang berarti jalan berkelok-kelok dengan banyak tikungan. Konon pada tahun 1814, Putri Larmini bersama leluhur dari Solo membuka hutan untuk membangun jalur dari Gading Kulon menuju Desa Seruk — jalan berkelok itulah yang kemudian mengabadikan nama desa ini.</p>
        <p>Terletak di kaki Gunung Panderman dengan dataran tertinggi di wilayah Kecamatan Junrejo, Tlekung tumbuh sebagai desa agraris yang kental dengan nilai gotong royong dan religius, sekaligus perlahan bertransformasi menjadi salah satu destinasi wisata alam Kota Batu tanpa kehilangan jati dirinya.</p>
        <p>Warga Tlekung sebagian besar bertani padi, sayur mayur, jeruk, dan jambu kristal, serta beternak sapi perah — menjadikan desa ini salah satu lumbung hasil bumi bagi Kota Batu.</p>
      </div>
      <div class="legend-card reveal">
        <span class="eyebrow">Empat Dusun</span>
        <h4>Wilayah Administratif</h4>
        <p>Desa Tlekung terbagi menjadi empat dusun yang masing-masing menyimpan cerita asal-usulnya sendiri — dari jalan berkelok, bukit yang digali, hingga kampung di atas puthuk (bukit kecil).</p>
        <div class="dusun-tags">
          <span>Krajan Lor</span>
          <span>Krajan Kidul</span>
          <span>Gangsiran Ledok</span>
          <span>Gangsiran Putuk</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- VISI MISI -->
<section class="section band-alt" id="visimisi">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Arah Pembangunan</span>
      <h2>Visi &amp; Misi Desa</h2>
    </div>
    <div class="vm-grid">
      <div class="vm-card visi reveal">
        <span class="eyebrow">Visi</span>
        <h3>Mewujudkan Desa Tlekung Sejahtera</h3>
        <p>"Terwujudnya peningkatan kesejahteraan masyarakat Desa Tlekung melalui pembangunan di segala bidang, dengan titik berat pada pengembangan potensi wisata, pertanian, dan ekonomi kerakyatan yang berkelanjutan."</p>
      </div>
      <div class="vm-card reveal">
        <span class="eyebrow">Misi</span>
        <h3>Langkah Mewujudkannya</h3>
        <ul class="misi-list">
          <li><span class="n">01</span> Memanfaatkan potensi sumber daya manusia untuk menumbuhkan kesadaran dan kemandirian dalam pembangunan desa yang berkelanjutan.</li>
          <li><span class="n">02</span> Mengembangkan potensi wisata alam, edukasi, dan sejarah secara terpadu bersama masyarakat dan mitra desa.</li>
          <li><span class="n">03</span> Mendorong penguatan sektor pertanian, peternakan sapi perah, dan UMKM sebagai penopang ekonomi warga.</li>
          <li><span class="n">04</span> Menjaga nilai gotong royong, kerukunan beragama, dan kelestarian budaya lokal empat dusun.</li>
          <li><span class="n">05</span> Meningkatkan pelayanan pemerintahan desa yang transparan, partisipatif, dan berbasis data.</li>
        </ul>
      </div>
    </div>
  </div>
</section>

<!-- PETA / WILAYAH -->
<section class="section" id="wilayah">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Pemetaan Wilayah</span>
      <h2>Empat Dusun, Satu Desa Tlekung</h2>
      <p>Nama desa lahir dari jalan yang berkelok — motif itu kami pakai untuk menghubungkan keempat dusun berikut, sesuai urutan letaknya dari utara ke selatan.</p>
    </div>
    <div class="peta-wrap reveal">
      <svg class="road-svg" viewBox="0 0 1120 90" preserveAspectRatio="none">
        <path d="M40 70 C 220 20, 320 90, 500 40 C 640 5, 760 75, 920 30 C 1000 8, 1040 45, 1080 25"
              fill="none" stroke="#E8871E" stroke-width="2.5" stroke-dasharray="1 12" stroke-linecap="round"/>
      </svg>
      <div class="dusun-grid">
        <div class="dusun-card">
          <span class="dusun-idx">01 · UTARA</span>
          <h4>Dusun Krajan Lor</h4>
          <p>Pusat pemukiman utama, lokasi Masjid Al-Ikhlas dan denyut kegiatan keagamaan mingguan warga.</p>
        </div>
        <div class="dusun-card">
          <span class="dusun-idx">02</span>
          <h4>Dusun Krajan Kidul</h4>
          <p>Kawasan permukiman padat penduduk dengan akses utama menuju jalan lintas barat (Jalibar).</p>
        </div>
        <div class="dusun-card">
          <span class="dusun-idx">03</span>
          <h4>Dusun Gangsiran Ledok</h4>
          <p>Dahulu dikenal sebagai Kali Ampo — bukit yang digali menjadi jalan penghubung antar dusun.</p>
        </div>
        <div class="dusun-card">
          <span class="dusun-idx">04 · SELATAN</span>
          <h4>Dusun Gangsiran Putuk</h4>
          <p>Kampung kecil di atas puthuk (bukit), berbatasan dengan kawasan perkebunan dan hutan.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- PERANGKAT DESA -->
<section class="section band-alt" id="perangkat">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Struktur Organisasi</span>
      <h2>Data Perangkat Desa</h2>
      <p>Susunan struktur pemerintahan Desa Tlekung. Kolom nama bersifat templat dan dapat diisi langsung oleh admin desa melalui sistem CMS.</p>
    </div>
    <div class="org reveal">
      <div class="org-top">
        <div class="role">Kepala Desa</div>
        <div class="name">— Nama Kepala Desa —</div>
      </div>
      <div class="org-row">
        <div class="org-card"><div class="role">Sekretaris Desa</div><div class="name">— diisi admin —</div></div>
        <div class="org-card"><div class="role">Kaur Keuangan</div><div class="name">— diisi admin —</div></div>
        <div class="org-card"><div class="role">Kaur Umum &amp; TU</div><div class="name">— diisi admin —</div></div>
      </div>
      <div class="org-row">
        <div class="org-card"><div class="role">Kasi Pemerintahan</div><div class="name">— diisi admin —</div></div>
        <div class="org-card"><div class="role">Kasi Kesejahteraan</div><div class="name">— diisi admin —</div></div>
        <div class="org-card"><div class="role">Kasi Pelayanan</div><div class="name">— diisi admin —</div></div>
      </div>
      <div class="org-row">
        <div class="org-card"><div class="role">Kasun Krajan Lor</div><div class="name">— diisi admin —</div></div>
        <div class="org-card"><div class="role">Kasun Krajan Kidul</div><div class="name">— diisi admin —</div></div>
        <div class="org-card"><div class="role">Kasun Gangsiran Ledok</div><div class="name">— diisi admin —</div></div>
      </div>
      <p class="org-note">Untuk data nama perangkat desa terkini secara akurat, silakan hubungi Kantor Desa Tlekung di Jl. Raya Tlekung No. 126 atau akun Instagram resmi @tlekung.official.</p>
    </div>
  </div>
</section>

<!-- WISATA -->
<section class="section" id="wisata">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Potensi Wisata</span>
      <h2>Destinasi di Desa Tlekung</h2>
      <p>Dari air terjun kembar, cerobong peninggalan kolonial, hingga kebun jeruk yang instagramable — semua berjarak dekat dari pusat Kota Batu.</p>
    </div>
    <div class="wisata-grid">
      <div class="wisata-card reveal">
        <div class="wisata-visual" style="background:linear-gradient(160deg,#1E3A2B,#4A6741);">
          <svg viewBox="0 0 100 100"><path d="M35 10 L40 45 L30 45 Z" fill="#F3EFE4" opacity="0.9"/><path d="M60 5 L67 45 L53 45 Z" fill="#F3EFE4" opacity="0.75"/><rect x="46" y="45" width="10" height="45" fill="#8B9A93" opacity="0.5"/><rect x="26" y="45" width="10" height="45" fill="#8B9A93" opacity="0.35"/></svg>
        </div>
        <div class="wisata-body">
          <span class="eyebrow">Air Terjun</span>
          <h4>Coban Putri</h4>
          <p>Air terjun kembar setinggi 15–20 meter di lembah Gunung Panderman. Tiket sekitar Rp10.000, cocok untuk bermain air bersama keluarga.</p>
        </div>
      </div>
      <div class="wisata-card reveal">
        <div class="wisata-visual" style="background:linear-gradient(160deg,#4A6741,#8B9A93);">
          <svg viewBox="0 0 100 100"><rect x="44" y="15" width="10" height="60" fill="#C96C10"/><rect x="38" y="10" width="22" height="8" fill="#E8871E"/><path d="M20 85 Q50 70 80 85 L80 90 L20 90 Z" fill="#F3EFE4" opacity="0.8"/></svg>
        </div>
        <div class="wisata-body">
          <span class="eyebrow">Cagar Sejarah</span>
          <h4>Setum Tlekung</h4>
          <p>Cerobong kuno peninggalan masa kolonial Belanda di tengah lahan pertanian, kini menjadi ikon wisata sejarah desa.</p>
        </div>
      </div>
      <div class="wisata-card reveal">
        <div class="wisata-visual" style="background:linear-gradient(160deg,#E8871E,#C96C10);">
          <svg viewBox="0 0 100 100"><circle cx="35" cy="40" r="14" fill="#F3EFE4"/><circle cx="60" cy="55" r="16" fill="#F3EFE4" opacity="0.85"/><circle cx="75" cy="30" r="10" fill="#F3EFE4" opacity="0.7"/></svg>
        </div>
        <div class="wisata-body">
          <span class="eyebrow">Agrowisata</span>
          <h4>Kebun Jeruk &amp; Jambu Kristal</h4>
          <p>Wisata petik buah langsung dari kebun — pengalaman edukatif tentang pertanian dataran tinggi khas Tlekung.</p>
        </div>
      </div>
      <div class="wisata-card reveal">
        <div class="wisata-visual" style="background:linear-gradient(160deg,#1E3A2B,#8B9A93);">
          <svg viewBox="0 0 100 100"><path d="M15 60 Q30 40 50 55 Q70 70 85 45" stroke="#F3EFE4" stroke-width="3" fill="none"/><circle cx="50" cy="65" r="20" fill="#F3EFE4" opacity="0.25"/></svg>
        </div>
        <div class="wisata-body">
          <span class="eyebrow">Rekreasi Air</span>
          <h4>Kolam Renang Kaigun</h4>
          <p>Destinasi kolam renang yang terus dikembangkan warga, menjadi salah satu wisata baru yang dinantikan.</p>
        </div>
      </div>
      <div class="wisata-card reveal">
        <div class="wisata-visual" style="background:linear-gradient(160deg,#4A6741,#1E3A2B);">
          <svg viewBox="0 0 100 100"><path d="M25 80 L35 40 L45 80 Z" fill="#F3EFE4" opacity="0.8"/><path d="M45 80 L58 30 L71 80 Z" fill="#F3EFE4" opacity="0.9"/><circle cx="58" cy="22" r="6" fill="#F0C88A"/></svg>
        </div>
        <div class="wisata-body">
          <span class="eyebrow">Glamping</span>
          <h4>Rindang Glamping</h4>
          <p>Kerja sama dengan Perhutani KPH, menawarkan 10 unit glamping berstandar hotel berbintang di tengah hutan pinus.</p>
        </div>
      </div>
      <div class="wisata-card reveal">
        <div class="wisata-visual" style="background:linear-gradient(160deg,#8B9A93,#4A6741);">
          <svg viewBox="0 0 100 100"><rect x="20" y="35" width="60" height="35" rx="4" fill="#F3EFE4" opacity="0.85"/><circle cx="35" cy="30" r="8" fill="#E8871E"/><circle cx="65" cy="30" r="8" fill="#E8871E" opacity="0.7"/></svg>
        </div>
        <div class="wisata-body">
          <span class="eyebrow">Terdekat · 2 km</span>
          <h4>Predator Fun Park</h4>
          <p>Wisata edukasi satwa predator, mudah dijangkau dari Desa Tlekung dan menjadi magnet wisatawan tambahan.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- VIDEO PROFIL -->
<section class="section band-dark">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Video Profil</span>
      <h2>Tlekung dalam Gambar Bergerak</h2>
      <p>Cuplikan Karnaval Budaya Desa Tlekung — dokumentasi kegiatan warga yang merayakan tradisi dan kebersamaan.</p>
    </div>
    <div class="video-wrap reveal">
      <iframe src="https://www.youtube.com/embed/DRbn0N4hoZk" title="Karnaval Budaya Desa Tlekung Kota Batu" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>
    </div>
    <p class="video-caption">Video dokumentasi kegiatan warga (sumber: Batu TV). Tautan dapat diganti admin dengan video profil resmi desa saat tersedia.</p>
  </div>
</section>

<!-- UMKM -->
<section class="section" id="umkm">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Ekonomi Kreatif</span>
      <h2>UMKM Desa Tlekung</h2>
      <p>Usaha rumahan warga yang menopang perekonomian desa, dari olahan susu segar hingga kerajinan lokal.</p>
    </div>
    <div class="umkm-grid">
      <div class="umkm-card reveal">
        <svg class="ic" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#F3EFE4"/><path d="M14 24c0-6 4-10 6-10s6 4 6 10-3 6-6 6-6-1-6-6z" stroke="#1E3A2B" stroke-width="1.6" fill="none"/></svg>
        <h4>Olahan Susu Sapi Perah</h4>
        <p>Susu segar, yoghurt, dan permen susu hasil peternakan warga dusun.</p>
      </div>
      <div class="umkm-card reveal">
        <svg class="ic" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#F3EFE4"/><circle cx="15" cy="18" r="5" stroke="#E8871E" stroke-width="1.6" fill="none"/><circle cx="25" cy="24" r="4" stroke="#E8871E" stroke-width="1.6" fill="none"/></svg>
        <h4>Keripik &amp; Olahan Buah</h4>
        <p>Keripik jeruk, sale, dan sirup jambu kristal produksi kelompok tani.</p>
      </div>
      <div class="umkm-card reveal">
        <svg class="ic" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#F3EFE4"/><path d="M12 26l8-14 8 14z" stroke="#4A6741" stroke-width="1.6" fill="none"/></svg>
        <h4>Kerajinan &amp; Anyaman</h4>
        <p>Produk kerajinan tangan warga sebagai oleh-oleh khas wisatawan.</p>
      </div>
      <div class="umkm-card reveal">
        <svg class="ic" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#F3EFE4"/><path d="M13 24c3-8 11-8 14 0" stroke="#C96C10" stroke-width="1.6" fill="none"/><circle cx="20" cy="16" r="3" fill="#C96C10"/></svg>
        <h4>Kuliner &amp; Warung Wisata</h4>
        <p>Warung kopi dan kuliner lokal di sekitar kawasan Coban Putri dan Setum.</p>
      </div>
    </div>
  </div>
</section>

<!-- SUMBER PENGHASILAN -->
<section class="section band-dark">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Ekonomi Desa</span>
      <h2>Sumber Penghasilan Utama</h2>
      <p>Struktur ekonomi Desa Tlekung ditopang empat sektor utama yang saling melengkapi.</p>
    </div>
  </div>
  <div class="income-grid reveal">
    <div class="income-card"><div class="pct">01</div><h4>Pertanian</h4><p>Padi, sayur mayur, jeruk, dan jambu kristal — komoditas unggulan sebagai "kembang padi" bagi Kota Batu.</p></div>
    <div class="income-card"><div class="pct">02</div><h4>Peternakan Sapi Perah</h4><p>Produksi susu segar yang diolah warga menjadi produk turunan bernilai tambah.</p></div>
    <div class="income-card"><div class="pct">03</div><h4>Pariwisata</h4><p>Retribusi dan ekonomi ikutan dari Coban Putri, Setum Tlekung, dan agrowisata kebun buah.</p></div>
    <div class="income-card"><div class="pct">04</div><h4>UMKM &amp; Jasa</h4><p>Warung, kuliner, dan kerajinan warga yang tumbuh seiring meningkatnya kunjungan wisatawan.</p></div>
  </div>
</section>

<!-- GALERI (ilustrasi khas — bukan foto berhak cipta pihak ketiga) -->
<section class="section" id="galeri">
  <div class="wrap">
    <div class="section-head reveal">
      <span class="eyebrow">Galeri</span>
      <h2>Suasana Tlekung</h2>
      <p>Ilustrasi bergaya khas desa — siap diganti admin dengan foto resmi dokumentasi Pemerintah Desa Tlekung.</p>
    </div>
    <div class="galeri-grid reveal">
      <div class="g-item tall">
        <svg viewBox="0 0 200 300" preserveAspectRatio="xMidYMid slice"><rect width="200" height="300" fill="#1E3A2B"/><path d="M0 220 L60 150 L110 210 L160 120 L200 190 L200 300 L0 300 Z" fill="#4A6741"/><path d="M0 260 L70 230 L140 270 L200 240 L200 300 L0 300 Z" fill="#234832"/></svg>
        <span>Perbukitan &amp; Kebun Terasering</span>
      </div>
      <div class="g-item">
        <svg viewBox="0 0 200 150" preserveAspectRatio="xMidYMid slice"><rect width="200" height="150" fill="#8B9A93"/><path d="M60 20 L90 90 L30 90 Z" fill="#F3EFE4" opacity="0.9"/><rect x="72" y="90" width="18" height="60" fill="#5A6960"/></svg>
        <span>Coban Putri</span>
      </div>
      <div class="g-item">
        <svg viewBox="0 0 200 150" preserveAspectRatio="xMidYMid slice"><rect width="200" height="150" fill="#E8871E"/><circle cx="60" cy="60" r="24" fill="#F3EFE4"/><circle cx="120" cy="90" r="28" fill="#F3EFE4" opacity="0.85"/></svg>
        <span>Kebun Jeruk</span>
      </div>
      <div class="g-item">
        <svg viewBox="0 0 200 150" preserveAspectRatio="xMidYMid slice"><rect width="200" height="150" fill="#4A6741"/><rect x="85" y="20" width="20" height="90" fill="#C96C10"/><rect x="75" y="10" width="40" height="14" fill="#E8871E"/></svg>
        <span>Setum Tlekung</span>
      </div>
      <div class="g-item">
        <svg viewBox="0 0 200 150" preserveAspectRatio="xMidYMid slice"><rect width="200" height="150" fill="#F0C88A"/><path d="M20 100 Q60 60 100 100 Q140 140 180 100" stroke="#1E3A2B" stroke-width="4" fill="none"/></svg>
        <span>Jalan Berkelok Khas Tlekung</span>
      </div>
      <div class="g-item">
        <svg viewBox="0 0 200 150" preserveAspectRatio="xMidYMid slice"><rect width="200" height="150" fill="#12241A"/><circle cx="100" cy="75" r="30" fill="#F3EFE4" opacity="0.2"/><path d="M50 120 Q100 60 150 120" stroke="#F0C88A" stroke-width="3" fill="none"/></svg>
        <span>Kabut Pagi Dataran Tinggi</span>
      </div>
    </div>
  </div>
</section>

<!-- KONTAK / FOOTER -->
<footer id="kontak">
  <div class="wrap">
    <div class="foot-grid">
      <div>
        <div class="foot-brand">Desa Tlekung — Mandaya Aguna</div>
        <p>Jl. Raya Tlekung No. 126, Kecamatan Junrejo, Kota Batu, Jawa Timur.</p>
        <p>Portal resmi ini memuat informasi umum desa. Untuk layanan administrasi, silakan datang langsung ke Kantor Desa Tlekung.</p>
      </div>
      <div>
        <h5>Kontak</h5>
        <a href="tel:081353822249">📞 0813-5382-2249</a>
        <a href="https://instagram.com/tlekung.official" target="_blank" rel="noopener">📷 @tlekung.official</a>
        <a href="#kontak">✉️ desatlekung@kotabatu.go.id</a>
      </div>
      <div>
        <h5>Navigasi</h5>
        <a href="#tentang">Tentang Desa</a>
        <a href="#wisata">Destinasi Wisata</a>
        <a href="#umkm">UMKM</a>
        <a href="#perangkat">Perangkat Desa</a>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© 2026 Pemerintah Desa Tlekung, Kecamatan Junrejo, Kota Batu.</span>
      <span>Dirancang untuk mendukung transparansi &amp; layanan digital desa.</span>
    </div>
  </div>
</footer>

<script>
  // Mobile menu toggle
  const menuBtn = document.getElementById('menuBtn');
  const navLinks = document.querySelector('.nav-links');
  menuBtn.addEventListener('click', () => {
    const open = navLinks.style.display === 'flex';
    navLinks.style.cssText = open ? '' : 'display:flex; position:fixed; top:64px; left:0; right:0; background:#FBF9F3; flex-direction:column; padding:20px 28px; gap:16px; box-shadow:0 12px 24px rgba(0,0,0,0.08);';
  });
  document.querySelectorAll('.nav-links a').forEach(a => a.addEventListener('click', () => {
    if(window.innerWidth <= 980){ navLinks.style.display = 'none'; }
  }));

  // Scroll reveal
  const revealEls = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if(e.isIntersecting){ e.target.classList.add('in'); io.unobserve(e.target); } });
  }, { threshold: 0.12 });
  revealEls.forEach(el => io.observe(el));
</script>
</body>
</html>
