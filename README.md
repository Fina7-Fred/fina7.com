<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FINA7 Patrimoine</title>
  <style>
    :root {
      --primary:#0f2a44;
      --secondary:#bfa15a;
      --light:#f5f7fa;
      --dark:#1c1c1c;
    }
    * { box-sizing: border-box; margin:0; padding:0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Arial, sans-serif;
      line-height:1.6;
      color:var(--dark);
      background:var(--light);
    }
    header {
      background:var(--primary);
      color:white;
      padding:1.2rem 2rem;
      display:flex;
      justify-content:space-between;
      align-items:center;
      flex-wrap:wrap;
    }
    header h1 { font-size:1.4rem; }
    nav button {
      background:transparent;
      border:1px solid white;
      color:white;
      margin-left:.5rem;
      padding:.3rem .7rem;
      cursor:pointer;
    }
    section {
      padding:3rem 2rem;
      max-width:1100px;
      margin:auto;
    }
    h2 { color:var(--primary); margin-bottom:1rem; }
    .services {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:1.5rem;
    }
    .card {
      background:white;
      padding:1.5rem;
      border-radius:12px;
      box-shadow:0 4px 10px rgba(0,0,0,.08);
    }
    footer {
      background:var(--primary);
      color:white;
      text-align:center;
      padding:1.5rem;
      font-size:.9rem;
    }
    @media(max-width:600px){
      header { text-align:center; }
      nav { margin-top:1rem; }
    }
  </style>
</head>
<body>

<header>
  <h1>FINA7 Patrimoine</h1>
  <nav>
    <button onclick="setLang('fr')">FR</button>
    <button onclick="setLang('en')">EN</button>
    <button onclick="setLang('zh')">中文</button>
  </nav>
</header>

<section id="home"></section>
<section id="about"></section>
<section id="services"></section>
<section id="founder"></section>
<section id="contact"></section>

<footer>
  © 2025 FINA7 Patrimoine · Mentions légales · Privacy Policy · 隐私政策
</footer>

<script>
const content = {
  fr:{
    home:`<h2>Conseil en Gestion de Patrimoine & Fiscalité Internationale</h2><p>FINA7 Patrimoine accompagne ses clients dans la gestion, l'optimisation et la transmission de leur patrimoine dans un contexte international, notamment entre la Chine, l'Union Européenne et les États-Unis.</p>`,
    about:`<h2>À propos</h2><p>Cabinet de conseil français fondé par Frédéric Atlan, spécialisé en fiscalité internationale, double nationalité et transmission patrimoniale.</p>`,
    services:`<h2>Nos services</h2><div class='services'><div class='card'><h3>Fiscalité internationale</h3><p>Optimisation fiscale UE / USA / Chine.</p></div><div class='card'><h3>Transmission & héritage</h3><p>Planification successorale transfrontalière.</p></div><div class='card'><h3>Double nationalité</h3><p>Analyse des obligations fiscales.</p></div></div>`,
    founder:`<h2>Frédéric Atlan</h2><p>Fondateur et président de FINA7 Patrimoine, expert en gestion de patrimoine et fiscalité internationale.</p>`,
    contact:`<h2>Contact</h2><p>Saint-Germain-en-Laye, France<br>Email: contact@fina7patrimoine.com</p>`
  },
  en:{
    home:`<h2>Wealth Management & International Tax Advisory</h2><p>FINA7 Patrimoine provides cross-border wealth and tax advisory services between China, the European Union and the United States.</p>`,
    about:`<h2>About Us</h2><p>French advisory firm founded by Frédéric Atlan, specialized in international taxation and wealth planning.</p>`,
    services:`<h2>Services</h2><div class='services'><div class='card'><h3>International Tax Planning</h3><p>EU / USA / China tax strategies.</p></div><div class='card'><h3>Succession Planning</h3><p>Cross-border inheritance solutions.</p></div><div class='card'><h3>Dual Citizenship</h3><p>Tax compliance & optimization.</p></div></div>`,
    founder:`<h2>Frédéric Atlan</h2><p>Founder & President of FINA7 Patrimoine, expert in international wealth management.</p>`,
    contact:`<h2>Contact</h2><p>Saint-Germain-en-Laye, France<br>Email: contact@fina7patrimoine.com</p>`
  },
  zh:{
    home:`<h2>财富管理与国际税务咨询</h2><p>FINA7 财富顾问专注于中、欧、美之间的跨境财富管理与税务规划。</p>`,
    about:`<h2>关于我们</h2><p>由 Frédéric Atlan 创立的法国财富管理与国际税务咨询公司。</p>`,
    services:`<h2>服务项目</h2><div class='services'><div class='card'><h3>国际税务规划</h3><p>欧盟 / 美国 / 中国税务优化。</p></div><div class='card'><h3>继承与传承</h3><p>跨境继承解决方案。</p></div><div class='card'><h3>双重国籍</h3><p>税务义务与优化建议。</p></div></div>`,
    founder:`<h2>Frédéric Atlan</h2><p>FINA7 财富顾问创始人，国际财富与税务专家。</p>`,
    contact:`<h2>联系方式</h2><p>法国 圣日耳曼昂莱<br>邮箱: contact@fina7patrimoine.com</p>`
  }
};

function setLang(lang){
  document.getElementById('home').innerHTML = content[lang].home;
  document.getElementById('about').innerHTML = content[lang].about;
  document.getElementById('services').innerHTML = content[lang].services;
  document.getElementById('founder').innerHTML = content[lang].founder;
  document.getElementById('contact').innerHTML = content[lang].contact;
}

setLang('fr');
</script>

</body>
</html>
# fina7.com
Expertise en gestion de patrimoine et fiscalité internationale
