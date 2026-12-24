<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Kaido - Akaryu | Course en Cours</title>
<link href="https://fonts.googleapis.com/css2?family=Shippori+Mincho+B1:wght@800&family=Zen+Kaku+Gothic+New:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--fond:#050505;--carte:#101012;--texte:#f2eee8;--doux:#a39d96;--rouge:#e0142c;--or:#c9a45c}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--fond);color:var(--texte);font-family:'Zen Kaku Gothic New',Arial,sans-serif;line-height:1.7}
nav{position:sticky;top:0;z-index:5;background:#000d;border-bottom:1px solid var(--rouge);display:flex;flex-wrap:wrap;justify-content:center;gap:4px 22px;padding:12px}
nav a{color:var(--texte);text-decoration:none}
nav a:hover,nav a:focus{color:var(--rouge)}
header{position:relative;overflow:hidden;text-align:center;min-height:88vh;display:grid;place-content:center;padding:40px 20px;background:radial-gradient(circle at 50% 42%,#e0142c 0 min(24vw,170px),#e0142c55 calc(min(24vw,170px) + 2px),transparent 55%),#050505}
header::after{content:"";position:absolute;left:0;right:0;bottom:0;height:28%;background:linear-gradient(105deg,transparent 30%,#c9a45c 30.3% 30.8%,#17171a 31% 69%,#c9a45c 69.2% 69.7%,transparent 70%);clip-path:polygon(44% 0,56% 0,100% 100%,0 100%)}
header>*{position:relative;z-index:1}
h1,h2,.kanji{font-family:'Shippori Mincho B1',serif;line-height:1.2}
h1{font-size:clamp(3.5rem,14vw,8rem);letter-spacing:.08em;text-shadow:0 4px 30px #000}
.kanji{font-size:clamp(1.8rem,6vw,3rem);color:var(--or)}
section{max-width:960px;margin:0 auto;padding:70px 20px;scroll-margin-top:60px}
h2{font-size:2.2rem;border-bottom:1px solid var(--or);padding-bottom:10px;margin-bottom:26px}
h2 span{color:var(--rouge);margin-right:14px}
h3{color:var(--texte)}
.vibreur{height:48px;opacity:.5;background:radial-gradient(circle at 50% 100%,transparent 20px,var(--or) 21px 22px,transparent 23px 32px,var(--or) 33px 34px,transparent 35px) 0 0/68px 48px}
.grille{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}
.zone{background:var(--carte);border:1px solid #2b2b30;border-top:3px solid var(--rouge);color:var(--doux);padding:22px;text-align:center}
.photo{min-height:200px;display:grid;place-content:center}
ol{list-style:none;border-left:2px solid var(--rouge)}
ol li{padding:0 0 26px 22px}
footer{border-top:1px solid var(--rouge);text-align:center;padding:30px;color:var(--doux)}
</style>
</head>
<body>

<nav>
  <a href="#projet">Le projet</a>
  <a href="#equipe">L'équipe</a>
  <a href="#voiture">La voiture</a>
  <a href="#avancement">Avancement</a>
  <a href="#galerie">Galerie</a>
  <a href="#partenaires">Partenaires</a>
  <a href="#contact">Contact</a>
</nav>

<header>
  <p class="kanji" lang="ja">街道</p>
  <h1>KAIDO</h1>
  <p>Notre voiture : <strong>Akaryu</strong> <span lang="ja">赤龍</span>, le dragon rouge</p>
  <p>Projet Course en Cours</p>
</header>
<div class="vibreur"></div>

<section id="projet">
  <h2><span lang="ja" aria-hidden="true">道</span>Le projet</h2>
  <p>Course en Cours est un défi où des élèves imaginent, conçoivent et fabriquent une mini voiture de course, puis la présentent en compétition.</p>
  <br>
  <!-- ZONE 2 : présentation -->
  <div class="zone">Zone 2 : notre établissement, notre classe et nos objectifs</div>
</section>

<section id="equipe">
  <h2><span lang="ja" aria-hidden="true">組</span>L'équipe</h2>
  <!-- ZONE 3 : membres (prénoms seulement) -->
  <div class="grille">
    <div class="zone"><h3>Chef de projet</h3>Prénom et missions</div>
    <div class="zone"><h3>Ingénieur design</h3>Prénom et missions</div>
    <div class="zone"><h3>Ingénieur mécanique</h3>Prénom et missions</div>
    <div class="zone"><h3>Communication</h3>Prénom et missions</div>
  </div>
</section>

<section id="voiture">
  <h2><span lang="ja" aria-hidden="true">龍</span>Akaryu, notre voiture</h2>
  <!-- ZONE 4 : la voiture -->
  <div class="grille">
    <div class="zone photo">Dessins et croquis</div>
    <div class="zone photo">Modèle 3D</div>
    <div class="zone photo">Voiture terminée</div>
  </div>
  <br>
  <div class="zone">Caractéristiques : poids, dimensions, matériaux, vitesse</div>
</section>

<section id="avancement">
  <h2><span lang="ja" aria-hidden="true">歩</span>Avancement</h2>
  <!-- ZONE 5 : copie un bloc <li> pour ajouter une étape -->
  <ol>
    <li><h3>1. Recherches et idées</h3><div class="zone">Date et ce qu'on a fait</div></li>
    <li><h3>2. Conception</h3><div class="zone">Date et ce qu'on a fait</div></li>
    <li><h3>3. Fabrication</h3><div class="zone">Date et ce qu'on a fait</div></li>
    <li><h3>4. Essais</h3><div class="zone">Date et ce qu'on a fait</div></li>
    <li><h3>5. Compétition</h3><div class="zone">Date et résultats</div></li>
  </ol>
</section>

<section id="galerie">
  <h2><span lang="ja" aria-hidden="true">写</span>Galerie</h2>
  <!-- ZONE 6 : remplace le texte par <img src="photo1.jpg" alt="description" style="max-width:100%"> -->
  <div class="grille">
    <div class="zone photo">Photo 1</div>
    <div class="zone photo">Photo 2</div>
    <div class="zone photo">Photo 3</div>
  </div>
</section>

<section id="partenaires">
  <h2><span lang="ja" aria-hidden="true">絆</span>Partenaires</h2>
  <!-- ZONE 7 : sponsors -->
  <div class="zone">Logos et noms de nos partenaires</div>
</section>

<section id="contact">
  <h2><span lang="ja" aria-hidden="true">信</span>Contact</h2>
  <!-- ZONE 8 : contact (adresse de l'établissement ou du professeur) -->
  <div class="zone">Adresse e-mail de l'équipe et réseaux sociaux</div>
</section>

<div class="vibreur"></div>
<footer>Équipe Kaido, projet Course en Cours</footer>
</body>
</html>
