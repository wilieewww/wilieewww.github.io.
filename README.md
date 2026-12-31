<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#40251f">
<title>Happy New Year ♡</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Quicksand:wght@400;500;600;700&family=Courier+Prime:wght@400;700&family=Sacramento&family=Bodoni+Moda:ital,opsz,wght@1,6..96,500&display=swap');

:root {
  --chocolate: #40251f;
  --dark-brown: #2c1916;
  --brown: #67443d;
  --pink: #d99aa8;
  --soft-pink: #edc3cb;
  --light-pink: #f7e2e4;
  --cream: #fff0e8;
  --white: #fff9f5;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: 20px;
}

body {
  background: url("img/fondo.jpg") repeat center;
  color: var(--chocolate);
  font-family: 'Quicksand', sans-serif;
  padding: 30px 24px;
  overflow-x: hidden;
}

/* INTRO */

.intro-screen {
  width: min(680px, 100%);
  min-height: 570px;
  margin: 30px auto;
  padding: 54px 42px;
  display: none;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 24px;
  text-align: center;
  background: #f7e2e4;
  border: 1px solid #edc3cb;
  box-shadow: 0 12px 38px rgba(25, 12, 10, 0.22);
  color: #493b3d;
  font-family: Georgia, "Times New Roman", serif;
}

.intro-screen.active {
  display: flex;
}

.intro-gif-space {
  width: min(290px, 75%);
  height: 210px;
  display: grid;
  place-items: center;
  overflow: hidden;
}

.intro-gif-space img {
  display: block;
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.intro-gif-placeholder {
  width: 100%;
  height: 100%;
  display: grid;
  place-items: center;
  border: 1px dashed #d9c9cc;
  color: #a58b91;
  font: 13px Arial, sans-serif;
  letter-spacing: .04em;
}

.intro-screen h1 {
  margin: 0;
  color: #654b52;
  font-size: clamp(28px, 5vw, 40px);
  font-weight: normal;
  font-family: Georgia, "Times New Roman", serif;
}

.intro-message {
  max-width: 490px;
  margin: 0;
  font-size: 17px;
  line-height: 1.8;
}

.intro-small-note {
  margin: -10px 0 0;
  color: #a58b91;
  font-size: 13px;
  letter-spacing: .04em;
}

.intro-button {
  margin-top: 8px;
  padding: 13px 29px;
  border: 1px solid #8e6d76;
  background: #8e6d76;
  color: #fff;
  font: 14px Georgia, "Times New Roman", serif;
  letter-spacing: .08em;
  cursor: pointer;
  transition: background .2s ease, color .2s ease;
}

.intro-button:hover,
.intro-button:focus-visible {
  background: #fff;
  color: #8e6d76;
  outline: none;
}

/* WEBSITE VISIBILITY */

.site {
  display: none;
  width: 100%;
  max-width: 1500px;
  margin: auto;
}

.site.visible {
  display: block;
}

/* GENERAL */

a {
  color: inherit;
  text-decoration: none;
}

img {
  max-width: 100%;
}

button {
  font-family: inherit;
}

/* HEADER */

header {
  background:
    linear-gradient(rgba(44,25,22,.35),rgba(44,25,22,.55)),
    url("img/oppp.jpg") center 30% / cover no-repeat;
  color: var(--cream);
  text-align: center;
  padding: 75px 20px;
  border: 5px double var(--pink);
  outline: 2px solid var(--chocolate);
  outline-offset: 4px;
  margin-bottom: 0;
}

.tiny {
  font-size: 11px;
  letter-spacing: 3px;
  margin-bottom: 12px;
}

header h1 {
  font-family: 'DM Serif Display', serif;
  font-size: clamp(36px,5vw,62px);
  font-weight: normal;
}

header p {
  font-size: 14px;
  margin-top: 12px;
}

/* LACE */

.lace-divider {
  display: block;
  width: 100%;
  height: 65px;
  margin: 0 0 5px;
  padding: 0;
  background-image: url("img/encaje.png");
  background-repeat: repeat-x;
  background-position: left top;
  background-size: 229px 65px;
}

.lace-top {
  margin: 0;
  transform: rotate(180deg);
}

/* THREE COLUMNS */

.layout {
  display: grid;
  grid-template-columns:
    minmax(200px,250px)
    minmax(0,1fr)
    minmax(250px,310px);
  gap: 24px;
  align-items: start;
}

.column {
  display: flex;
  flex-direction: column;
  gap: 22px;
  min-width: 0;
}

/* BOXES */

.widget,
.post {
  background: var(--white);
  border: 1px solid var(--pink);
  padding: 20px;
  box-shadow: 3px 3px 0 var(--soft-pink);
  min-width: 0;
}

.widget h3,
.post h2 {
  font-family: 'DM Serif Display',serif;
  font-weight: normal;
  color: var(--chocolate);
  margin-bottom: 12px;
}

.widget h3 {
  font-size: 21px;
  border-bottom: 1px dashed var(--pink);
  padding-bottom: 8px;
}

.post h2 {
  font-size: clamp(24px,2.2vw,30px);
}

.post p,
.widget p {
  font-size: 16px;
  line-height: 1.8;
  overflow-wrap: break-word;
}

.small-note {
  font-size: 14px;
  color: var(--brown);
  font-style: italic;
}

/* PHOTOS */

.photo-frame {
  width: 100%;
  overflow: hidden;
  background: var(--light-pink);
  border: 3px double var(--pink);
  padding: 5px;
  margin: 12px 0;
}

.photo-frame img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.profile-photo { height: 210px; }
.main-photo { height: clamp(220px,27vw,340px); }
.memory-photo { height: 220px; }

.gallery {
  display: grid;
  grid-template-columns: repeat(2,minmax(0,1fr));
  gap: 10px;
  margin: 14px 0;
}

.gallery .photo-frame {
  height: 145px;
  margin: 0;
}

/* DECORATIONS */

.decoration {
  text-align: center;
  color: var(--pink);
  letter-spacing: 5px;
  margin: 15px 0;
}

.favorite-list {
  list-style: none;
  font-size: 13px;
  line-height: 2.2;
}

/* CUSTOM MUSIC PLAYER — ORIGINAL */

.vinyl-player {
  background: #f8e6e4;
  border: 2px solid var(--pink);
  outline: 1px solid var(--chocolate);
  outline-offset: 2px;
  padding: 13px;
  text-align: center;
  box-shadow: 3px 3px 0 var(--soft-pink);
}

.vinyl-cover {
  width: 100%;
  aspect-ratio: 1/1;
  overflow: hidden;
  border: 4px double var(--pink);
  background: var(--soft-pink);
  padding: 4px;
}

.vinyl-cover img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.vinyl-info {
  margin: 14px 0;
  text-align: left;
}

.vinyl-label {
  color: #a56c77;
  font-size: 10px;
  letter-spacing: 2px;
}

.vinyl-info h4 {
  color: var(--chocolate);
  font-family: 'DM Serif Display',serif;
  font-size: 20px;
  font-weight: normal;
  margin-top: 5px;
}

.vinyl-info p {
  color: var(--brown);
  font-size: 16px;
  margin-top: 3px;
}

.vinyl-progress {
  margin: 15px 0 8px;
}

#seek-bar {
  width: 100%;
  accent-color: #75443f;
  cursor: pointer;
}

.vinyl-times {
  display: flex;
  justify-content: space-between;
  color: var(--brown);
  font-size: 10px;
}

.vinyl-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 17px;
  margin: 15px 0;
}

.vinyl-controls button {
  border: 1px solid #b77d87;
  background: var(--soft-pink);
  color: var(--chocolate);
  width: 34px;
  height: 34px;
  border-radius: 9px;
  font-size: 17px;
  cursor: pointer;
  box-shadow: 2px 2px 0 var(--pink);
  transition: .2s;
}

.vinyl-controls .main-play {
  width: 45px;
  height: 42px;
  background: var(--chocolate);
  color: var(--cream);
  font-size: 18px;
}

.vinyl-controls button:hover {
  transform: translateY(-2px);
}

.vinyl-controls button.active {
  background: var(--chocolate);
  color: var(--cream);
}

.player-section-label {
  color: #a56c77;
  font-size: 10px;
  letter-spacing: 2px;
  text-align: left;
  margin: 16px 0 8px;
}

.vinyl-categories {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  justify-content: center;
  margin: 12px 0;
}

.vinyl-category {
  border: 1px solid var(--pink);
  background: #fff3ed;
  color: var(--brown);
  border-radius: 15px;
  padding: 7px 9px;
  font-size: 9px;
  font-weight: 700;
  cursor: pointer;
  transition: .2s;
}

.vinyl-category:hover,
.vinyl-category.active {
  background: var(--brown);
  color: var(--cream);
}

.vinyl-song-list {
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-top: 10px;
}

.song-option {
  border: none;
  background: #fff3ed;
  color: var(--brown);
  padding: 9px;
  text-align: left;
  font-size: 11px;
  cursor: pointer;
  transition: .2s;
}

.song-option:hover,
.song-option.active {
  background: var(--brown);
  color: var(--cream);
}

.player-message {
  color: var(--brown);
  font-size: 11px;
  min-height: 16px;
  margin-top: 8px;
}

.vinyl-footer {
  color: #a56c77;
  font-family: 'DM Serif Display',serif;
  font-size: 12px;
  font-style: italic;
  margin-top: 15px;
}

/* SPOTIFY */

.spotify-container {
  width: 100%;
  min-width: 0;
  margin-top: 14px;
  overflow: hidden;
  border-radius: 12px;
}

.spotify-container iframe {
  display: block;
  width: 100%;
  height: 450px;
  border: none;
  border-radius: 12px;
}

/* FOOTER */

footer {
  margin-top: 35px;
  background: var(--chocolate);
  color: var(--cream);
  text-align: center;
  padding: 28px;
  border: 3px double var(--pink);
  font-size: 12px;
  line-height: 2;
}

footer span {
  color: var(--soft-pink);
}

/* ABOUT HER */

#mini-music {
  background: transparent;
  border: none;
  box-shadow: none;
  padding: 0;
}

#mini-music h3 {
  color: #F7D3DF;
}

#about {
  position: relative;
  overflow: hidden;
  background: linear-gradient(rgba(255,249,245,.94),rgba(255,240,232,.96));
  border: 1px solid var(--pink);
  outline: 1px dashed var(--soft-pink);
  outline-offset: -6px;
  padding: 19px 16px;
}

#about .about-topline {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 6px;
  margin-bottom: 13px;
  color: #a56c77;
  font-family: 'Courier Prime', monospace;
  font-size: 9px;
  letter-spacing: 1px;
}

#about .about-title {
  text-align: center;
  font-family: 'DM Serif Display', serif;
  font-size: 27px;
  font-weight: normal;
  line-height: 1.2;
  margin-bottom: 3px;
  border: none;
  padding: 0;
}

#about .about-subtitle {
  text-align: center;
  color: #a56c77;
  font-family: 'Sacramento', cursive;
  font-size: 25px;
  line-height: 1.4;
  margin-bottom: 12px;
}

#about .about-photo-wrap {
  position: relative;
  padding: 7px;
  background: #f8e6e4;
  border: 1px solid var(--pink);
  margin: 0;
}

#about .about-photo-wrap::before,
#about .about-photo-wrap::after {
  content: "♡";
  position: absolute;
  z-index: 2;
  color: var(--pink);
  font-size: 17px;
}

#about .about-photo-wrap::before {
  top: -10px;
  left: -7px;
}

#about .about-photo-wrap::after {
  bottom: -10px;
  right: -7px;
}

#about .profile-photo {
  height: 210px;
  margin: 0;
  border: 3px double var(--pink);
  background: var(--cream);
}

#about .about-caption {
  text-align: center;
  color: var(--brown);
  font-family: 'Courier Prime', monospace;
  font-size: 10px;
  margin-top: 0;
  letter-spacing: .5px;
}

#about .about-intro {
  text-align: center;
  font-size: 13px;
  line-height: 1.8;
  margin: 13px 0;
}

#about .about-label {
  display: flex;
  align-items: center;
  gap: 7px;
  color: #a56c77;
  font-family: 'Courier Prime', monospace;
  font-size: 10px;
  font-weight: bold;
  letter-spacing: 1px;
  margin: 5px 0 9px;
}

#about .about-label::after {
  content: "";
  flex: 1;
  border-top: 1px dashed var(--pink);
}

#about .about-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

#about .about-tag {
  padding: 5px 8px;
  border: 1px solid #e5b7c0;
  background: #fff0f0;
  color: var(--brown);
  font-family: 'Courier Prime', monospace;
  font-size: 10px;
}

#about .about-profile-card {
  background: #40251f;
  border: 1px solid #67443d;
  border-radius: 8px;
  padding: 13px;
}

#about .about-data {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 9px 12px;
}

#about .about-data-item {
  min-width: 0;
  border-bottom: 1px dotted #e6bdc4;
  padding-bottom: 6px;
}

#about .about-data-item span {
  display: block;
  color: #edc3cb;
  font-family: 'Courier Prime', monospace;
  font-size: 9px;
  letter-spacing: 1px;
  margin-bottom: 3px;
}

#about .about-data-item strong {
  display: block;
  color: #fff0e8;
  font-size: 12px;
  font-weight: 700;
  overflow-wrap: anywhere;
}

#about .about-name {
  text-align: center;
  margin: 0;
  padding: 2px 4px;
  position: relative;
}

#about .about-name::before,
#about .about-name::after {
  content: "୨୧";
  display: block;
  color: var(--pink);
  font-size: 10px;
  letter-spacing: 5px;
}

#about .about-name span {
  display: block;
  font-family: 'Bodoni Moda', serif;
  font-style: italic;
  font-weight: 500;
  font-size: clamp(35px, 4vw, 45px);
  line-height: 1.15;
  letter-spacing: -2px;
  color: #75443f;
  text-shadow: 1px 1px 0 #edc3cb;
  padding: 0;
}

#about .about-name small {
  display: block;
  color: #a56c77;
  font-family: 'Courier Prime', monospace;
  font-size: 9px;
  letter-spacing: 3px;
  margin-top: 2px;
}

#about .about-current {
  background: var(--chocolate);
  color: var(--cream);
  padding: 12px;
  text-align: center;
}

#about .about-current span {
  display: block;
  color: var(--soft-pink);
  font-family: 'Courier Prime', monospace;
  font-size: 9px;
  letter-spacing: 2px;
  margin-bottom: 5px;
}

#about .about-current strong {
  font-family: 'DM Serif Display', serif;
  font-size: 17px;
  font-weight: normal;
}

#about .about-signature {
  text-align: center;
  color: #a56c77;
  font-family: 'Sacramento', cursive;
  font-size: 25px;
  margin-top: 14px;
}

#about .about-bottom {
  text-align: center;
  color: #a56c77;
  font-family: 'Courier Prime', monospace;
  font-size: 9px;
  letter-spacing: 1px;
  margin-top: 12px;
}

#about > .decoration {
  margin: 3px 0;
  line-height: 1.2;
}

/* LETTER */

.letter-post {
  width: 100%;
  margin-top: 24px;
}

/* RESPONSIVE */

@media(max-width:1100px) {
  body { padding: 22px 16px; }

  .layout {
    grid-template-columns:
      minmax(175px,220px)
      minmax(0,1fr)
      minmax(210px,250px);
    gap: 16px;
  }

  .widget,.post { padding: 15px; }
  .profile-photo { height: 175px; }
  .gallery .photo-frame { height: 115px; }
  #about .profile-photo { height: 175px; }
}

@media(max-width:900px) {
  .layout {
    grid-template-columns: repeat(2,minmax(0,1fr));
    gap: 18px;
  }

  .main-column {
    grid-column: 1/-1;
    grid-row: 1;
  }
}

@media(max-width:600px) {
  body { padding: 14px 10px; }

  .intro-screen {
    min-height: 540px;
    padding: 38px 22px;
  }

  .intro-gif-space { height: 185px; }
  .intro-message { font-size: 16px; }

  header { padding: 45px 12px; }
  header h1 { font-size: 38px; }

  .layout { grid-template-columns: 1fr; }

  .main-column {
    grid-column: auto;
    grid-row: auto;
  }

  .widget,.post { padding: 16px; }

  .main-photo { height: 240px; }
  .profile-photo { height: 220px; }
  .memory-photo { height: 190px; }
  .gallery .photo-frame { height: 120px; }

  footer { padding: 22px 12px; }

  #about .profile-photo { height: 220px; }
  #about { padding: 20px 17px; }
  #about .about-name span { font-size: 48px; }
}
  /* CENTRADO DE LAS PANTALLAS INICIALES */

body:has(.intro-screen.active) {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 24px;
}

.intro-screen {
  margin: 0 auto;
}

@media (max-width: 520px) {
  body:has(.intro-screen.active) {
    padding: 14px;
  }
}
</style>
</head>

<body>

<!-- PANTALLA 1 -->
<main class="intro-screen active" id="welcome-screen">
  <div class="intro-gif-space">
    <img src="img/cinnamonroll.gif" alt="Cinnamoroll"
         onerror="this.style.display='none'; this.nextElementSibling.style.display='grid';">
    <div class="intro-gif-placeholder" style="display:none;">GIF DE CINNAMOROLL</div>
  </div>

  <h1>Happy New Year ♡</h1>
  <p class="intro-small-note">before the new year begins...</p>

  <button class="intro-button" type="button"
          onclick="showScreen('message-screen')">
    A little something for you
  </button>
</main>

<!-- PANTALLA 2 -->
<section class="intro-screen" id="message-screen">
  <div class="intro-gif-space">
    <img src="img/flores.gif" alt="Flores"
         onerror="this.style.display='none'; this.nextElementSibling.style.display='grid';">
    <div class="intro-gif-placeholder" style="display:none;">GIF DE FLORES</div>
  </div>

  <h1>For you, with love ♡</h1>

  <p class="intro-message">
    Espero que este nuevo año te traiga momentos hermosos, pequeñas razones para sonreír y todo lo que tu corazón ha estado deseando.
  </p>

  <p class="intro-message">
    Gracias por ser alguien tan linda y especial. Espero que nunca olvides cuánta luz traes a las vidas de quienes te rodean.
  </p>

  <p class="intro-message">
    I'm really glad I get to know you.
  </p>

  <button class="intro-button" type="button" onclick="enterWebsite()">
    ENTER THE WEBSITE ♡
  </button>
</section>

<!-- BLOG ORIGINAL -->
<div class="site" id="main-website">

<div class="lace-divider lace-top" aria-hidden="true"></div>

<header>
  <div class="tiny">A LITTLE PLACE MADE WITH LOVE</div>
  <h1>Happy New Year My Dear ♡</h1>
  <p>A tiny corner of the internet, made just for you.</p>
  <div class="decoration">୨୧ ♡ ୨୧</div>
</header>

<div class="lace-divider" aria-hidden="true"></div>

<div class="layout">

<!-- LEFT COLUMN -->
<aside class="column">

<section class="widget" id="about">
  <div class="about-topline">
    <span>♡ PERSONAL BLOG</span>
    <span>EST. [2027]</span>
  </div>

  <h3 class="about-title">୨୧ her little universe</h3>
  <p class="about-subtitle">The prettiest girl in the world.</p>

  <div class="about-photo-wrap">
    <div class="photo-frame profile-photo">
      <img src="img/pperfil.jpg" alt="Fotografía de perfil">
    </div>
  </div>

  <div class="decoration">୨୧ ── ♡ ── ୨୧</div>

  <div class="about-name">
    <span>Jenifer</span>
  </div>

  <div class="about-label">GET TO KNOW HER</div>

  <div class="about-profile-card">
    <div class="about-data">
      <div class="about-data-item">
        <span>NICKNAME</span>
        <strong>Jenini</strong>
      </div>

      <div class="about-data-item">
        <span>AGE</span>
        <strong>15</strong>
      </div>

      <div class="about-data-item">
        <span>BIRTHDAY</span>
        <strong>31/01/11</strong>
      </div>

      <div class="about-data-item">
        <span>ZODIAC</span>
        <strong>Aquarius</strong>
      </div>
    </div>
  </div>

  <div class="about-label">A FEW THINGS SHE LOVES</div>

  <div class="about-tags">
    <span class="about-tag">♡ Skateboarding</span>
    <span class="about-tag">♫ Lisa</span>
    <span class="about-tag">✧ Coraline</span>
    <span class="about-tag">୨୧ Tgswiiwagaa</span>
    <span class="about-tag">♡ Miraculous</span>
  </div>

  <div class="about-label"></div>
  <div class="about-signature">one of a kind ♡</div>

  <div class="about-bottom">
    THANK YOU FOR VISITING HER PAGE · ୨୧
  </div>
</section>

<!-- MUSIC PLAYER: ORIGINAL MARKUP -->
<section class="widget" id="mini-music">
  <h3>♫ Currently playing</h3>

  <div class="vinyl-player">
    <div class="vinyl-cover">
      <img id="track-cover" src="img/cddd.jpg" alt="Portada de la canción">
    </div>

    <div class="vinyl-info">
      <span class="vinyl-label">NOW PLAYING ♡</span>
      <h4 id="track-title">V12</h4>
      <p id="track-artist">LISA</p>
    </div>

    <audio id="audio-player" preload="metadata"></audio>

    <div class="vinyl-progress">
      <input type="range" id="seek-bar"
             min="0" max="100" value="0"
             aria-label="Progreso de reproducción">

      <div class="vinyl-times">
        <span id="current-time">0:00</span>
        <span id="duration">0:00</span>
      </div>
    </div>

    <div class="vinyl-controls">
      <button id="previous-track" aria-label="Anterior">◂</button>
      <button id="play-pause" class="main-play"
              aria-label="Reproducir">▶</button>
      <button id="next-track" aria-label="Siguiente">▸</button>
      <button id="shuffle-track" aria-label="Aleatorio"
              title="Reproducción aleatoria">⤨</button>
    </div>

    <div class="player-section-label">CHOOSE YOUR ARTIST ♡</div>

    <div class="vinyl-categories">
      <button class="vinyl-category" data-category="blackpink">BLACKPINK</button>
      <button class="vinyl-category active" data-category="lisa">LISA</button>
      <button class="vinyl-category" data-category="jisoo">JISOO</button>
      <button class="vinyl-category" data-category="jennie">JENNIE</button>
      <button class="vinyl-category" data-category="rose">ROSÉ</button>
      <button class="vinyl-category" data-category="all">ALL ♡</button>
    </div>

    <div class="player-section-label">SONG LIST ♡</div>

    <div class="vinyl-song-list" id="song-list"></div>

    <p class="player-message" id="player-message">
      V12 is ready to play ♡
    </p>

    <div class="vinyl-footer">Made with ♡ just for you</div>
  </div>
</section>

<section class="widget">
  <div class="photo-frame">
    <img src="img/skate.jpg" alt="Little reminder">
  </div>
</section>

</aside>

<!-- CENTER COLUMN -->
<main class="column main-column" id="home">

<article class="post">
  <p class="small-note">WELCOME TO YOUR LITTLE CORNER ♡</p>
  <h2>So, this is all yours...</h2>

  <div class="photo-frame main-photo">
    <img src="img/opp.jpg" alt="Fotografía principal">
  </div>

  <p>
    Feliz Año Nuevo, corazón. Te hice este pequeño detalle, ya que no puedo darte uno físico. Solo quiero expresar una vez más mis sentimientos y darte las gracias por darme la oportunidad este año de poder estar junto a ti. Doy gracias al universo por haberte conocido. Este año fue muy especial gracias a ti.
  </p>

  <div class="decoration">♡ ୨୧ ♡</div>

  <p class="small-note">
    Made with affection, and with you in mind.
  </p>
</article>

<article class="post" id="interests">
  <p class="small-note">01 — THINGS YOU LOVE</p>
  <h2>A collection of your little worlds</h2>

  <p>
    Biennn, ya es primero de enero y ha sido casi medio año desde la primera vez que hablamos. Ha sido la primera Navidad y el primer Año Nuevo que pasamos juntas y solo con eso lo hace muchísimo más especial. Eres lo mejor que me pasó en 2026. Un año que lo planeé muy aburrido, tú lo hiciste muy emocionante. En ocasiones, cuando no tenía ganas de ir al colegio, lo único que me motivaba era verte. Nunca serían suficientes las disculpas por haberlo arruinado la primera vez y estoy agradecida por darme la oportunidad de volver a ser tu amiga. Nunca olvides que eres muy especial para mí, aunque a veces me comporte como una tonta y te haga dudar. Te quiero, te adoro y hasta el día que me lo permitas estaré contigo. Cada día armando un poco más de confianza y cariño. Me haces la persona más feliz del mundo dándome los buenos días, eres la razón de un millón de sonrisas y te has convertido en parte de mi vida. Eres tan increíble, linda, graciosa, maravillosa... No hay palabras suficientes para describirte. Gracias por ser tú. Gracias por hablarme, por escucharme y hacerme reír.
  </p>
</article>

<article class="post" id="memories">
  <p class="small-note">02 — </p>
  <h2>偏爱</h2>

  <div class="photo-frame memory-photo">
    <img src="img/real.jpg" alt="Un recuerdo especial">
  </div>

  <p>
    Cada canción linda me hace pensar en ti, cada vez que pasa algo en mi vida pienso en contártelo, cada vez que estoy feliz, triste o enojada pienso en ti. Pienso en ti todo el tiempo. Quisiera contarte todo y a la vez nada. Da miedo ser intensa. Veo cualquier cosa que mínimamente has dicho que te gusta y no puedo evitar que vengas a mi mente. Siento que mi mente vive en un constante bucle de pensamientos donde, sin importar cuántas vueltas dé, siempre termino pensando en ti.
  </p>

  <div class="decoration">✧ ♡ ✧</div>
</article>

</main>

<!-- RIGHT COLUMN -->
<aside class="column" id="music">

<section class="widget">
  <h3>♫ 爱</h3>

  <p>
    A collection of songs that deserve their own little corner here.
  </p>

  <div class="spotify-container">
    <iframe
      src="https://open.spotify.com/embed/playlist/4hCLnjdFNRyAdeKpIg73Nn?utm_source=generator&theme=0"
      width="100%"
      height="450"
      allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
      loading="lazy"
      title="Our little playlist">
    </iframe>
  </div>
</section>

<section class="widget">
  <p>
    Cada día pesado y deprimente, aunque evitaba hablarte, un pequeño mensaje tuyo lo hacía más ligero. Prometí no ser tan difícil y dejar de huir cada vez que algo está mal conmigo. No quiero que cosas como esa hagan que te alejes de mí. Eres lo suficientemente importante para querer mejorar en eso y que te quedes conmigo.
  </p>
</section>

<section class="widget">
  <div class="gallery">
    <div class="photo-frame">
      <img src="img/izquierda.jpg" alt="Galería 1">
    </div>
    <div class="photo-frame">
      <img src="img/conizq.jpg" alt="Galería 2">
    </div>
    <div class="photo-frame">
      <img src="img/condere.jpg" alt="Galería 3">
    </div>
    <div class="photo-frame">
      <img src="img/derecha.jpg" alt="Galería 4">
    </div>
  </div>
</section>

<article class="post">
  <h2>So...</h2>

  <p>
    Espero que este año tengamos muchos más momentos, salgamos, nos tomemos fotitos y hagamos muchos recuerdos juntas. Tengamos más Navidades y Años Nuevos. Espero que sigas estando en mi futuro.
  </p>

  <div class="decoration">୨୧</div>
</article>

<section class="widget">
  <div class="photo-frame">
    <img src="img/note.jpg" alt="A little note">
  </div>

  <div class="decoration">♡</div>
</section>

</aside>
</div>

<!-- FULL WIDTH LETTER -->
<article class="post letter-post" id="letter">
  <div class="photo-frame memory-photo">
    <img src="img/final.jpg" alt="Imagen para la carta">
  </div>

  <div class="decoration">♡ ୨୧ ♡</div>

  <p class="small-note">
    TANKIU POR LEER HASTA AQUÍ MHWAMHWA FELIZ 2027
  </p>
</article>

<footer>
  <p>Made with <span>♡</span> and a little bit of magic.</p>
  <p>For you, always in this little corner of the internet.</p>
  <span>୨୧ ───────────── ୨୧</span>
</footer>

</div>

<script>

/* INTRO SCREENS */

function showScreen(screenId) {
  document.querySelectorAll('.intro-screen').forEach(screen => {
    screen.classList.remove('active');
  });

  document.getElementById(screenId).classList.add('active');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function enterWebsite() {
  document.querySelectorAll('.intro-screen').forEach(screen => {
    screen.classList.remove('active');
  });

  document.getElementById('main-website').classList.add('visible');
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

/* =====================================
   CUSTOM MP3 PLAYER
===================================== */

/*
  All MP3 files must be inside the "music" folder.
  File names must match the names below.
*/

const tracks = [

  // BLACKPINK

  {
    title: "As If It's Your Last",
    artist: "BLACKPINK",
    file: "music./blackpink-1.mp3",
    category: "blackpink"
  },
  {
    title: "Ready For Love",
    artist: "BLACKPINK",
    file: "music./blackpink-2.mp3",
    category: "blackpink"
  },
  {
    title: "Forever Young",
    artist: "BLACKPINK",
    file: "music./blackpink-3.mp3",
    category: "blackpink"
  },

  // LISA

  {
    title: "V12",
    artist: "LISA",
    file: "music./lisa-1.mp3",
    category: "lisa"
  },
  {
    title: "Moonlit Floor (Kiss Me)",
    artist: "LISA",
    file: "music./lisa-2.mp3",
    category: "lisa"
  },
  {
    title: "Dream",
    artist: "LISA",
    file: "music./lisa-3.mp3",
    category: "lisa"
  },

  // JISOO

  {
    title: "Your Love",
    artist: "JISOO",
    file: "music./jisoo-1.mp3",
    category: "jisoo"
  },
  {
    title: "Earthquake",
    artist: "JISOO",
    file: "music./jisoo-2.mp3",
    category: "jisoo"
  },
  {
    title: "Hugs & Kisses",
    artist: "JISOO",
    file: "music./jisoo-3.mp3",
    category: "jisoo"
  },

  // JENNIE

  {
    title: "Seoul City",
    artist: "JENNIE",
    file: "music./jennie-1.mp3",
    category: "jennie"
  },
  {
    title: "Less Than a Lover",
    artist: "JENNIE",
    file: "music./jennie-2.mp3",
    category: "jennie"
  },
  {
    title: "FALLEN ANGEL",
    artist: "JENNIE",
    file: "music./jennie-3.mp3",
    category: "jennie"
  },

  // ROSÉ

  {
    title: "Gone",
    artist: "ROSÉ",
    file: "music./rose-1.mp3",
    category: "rose"
  },
  {
    title: "Number One Girl",
    artist: "ROSÉ",
    file: "music./rose-2.mp3",
    category: "rose"
  },
  {
    title: "APT.",
    artist: "ROSÉ",
    file: "music./rose-3.mp3",
    category: "rose"
  }

];

/* ELEMENTS */

const audio = document.getElementById("audio-player");
const playButton = document.getElementById("play-pause");
const seekBar = document.getElementById("seek-bar");
const shuffleButton = document.getElementById("shuffle-track");

const title = document.getElementById("track-title");
const artist = document.getElementById("track-artist");

const currentTime = document.getElementById("current-time");
const duration = document.getElementById("duration");

const songList = document.getElementById("song-list");
const playerMessage = document.getElementById("player-message");

const categoryButtons =
  document.querySelectorAll(".vinyl-category");

/* STATE */

let currentTrack = 3;
let currentCategory = "lisa";
let shuffleEnabled = false;
let playQueue = [];
let queuePosition = 0;
let isSeeking = false;

/* GET TRACKS BY CATEGORY */

function getCategoryTracks(category) {

  if (category === "all") {
    return tracks.map((track, index) => index);
  }

  return tracks
    .map((track, index) => ({track, index}))
    .filter(item => item.track.category === category)
    .map(item => item.index);

}

/* SHUFFLE */

function shuffleArray(array) {

  const shuffled = [...array];

  for (let i = shuffled.length - 1; i > 0; i--) {

    const j = Math.floor(Math.random() * (i + 1));

    [shuffled[i], shuffled[j]] =
      [shuffled[j], shuffled[i]];

  }

  return shuffled;

}

/* FORMAT TIME */

function formatTime(seconds) {

  if (!Number.isFinite(seconds)) return "0:00";

  const minutes = Math.floor(seconds / 60);
  const secs = Math.floor(seconds % 60);

  return `${minutes}:${String(secs).padStart(2, "0")}`;

}

/* UPDATE CATEGORY BUTTONS */

function updateCategoryButtons() {

  categoryButtons.forEach(button => {

    button.classList.toggle(
      "active",
      button.dataset.category === currentCategory
    );

  });

}

/* UPDATE SHUFFLE BUTTON */

function updateShuffleButton() {

  shuffleButton.classList.toggle(
    "active",
    shuffleEnabled || currentCategory === "all"
  );

}

/* RENDER SONG LIST */

function renderSongList() {

  songList.innerHTML = "";

  const visibleTracks = getCategoryTracks(currentCategory);

  visibleTracks.forEach((trackIndex, position) => {

    const track = tracks[trackIndex];

    const button = document.createElement("button");

    button.className = "song-option";
    button.dataset.track = trackIndex;

    button.textContent =
      `${String(position + 1).padStart(2, "0")}. ${track.title}`;

    button.classList.toggle(
      "active",
      trackIndex === currentTrack
    );

    button.addEventListener("click", () => {

      const positionInQueue = playQueue.indexOf(trackIndex);

      if (positionInQueue !== -1) {
        queuePosition = positionInQueue;
      }

      loadTrack(trackIndex, true);

    });

    songList.appendChild(button);

  });

}

/* UPDATE SONG SELECTION */

function updateSongSelection() {

  document.querySelectorAll(".song-option").forEach(button => {

    button.classList.toggle(
      "active",
      Number(button.dataset.track) === currentTrack
    );

  });

}

/* LOAD TRACK */

function loadTrack(index, autoplay = false) {

  if (!tracks[index]) return;

  currentTrack = index;

  const track = tracks[currentTrack];

  title.textContent = track.title;
  artist.textContent = track.artist;

  audio.src = track.file;
  audio.load();

  playButton.textContent = "▶";
  playButton.setAttribute("aria-label", "Reproducir");

  seekBar.value = 0;
  currentTime.textContent = "0:00";
  duration.textContent = "0:00";

  updateSongSelection();

  if (autoplay) {

    audio.play().catch(() => {

      playerMessage.textContent =
        "Couldn't play this file. Check the MP3 name ♡";

    });

  } else {

    playerMessage.textContent =
      track.title + " is ready to play ♡";

  }

}

/* SELECT CATEGORY */

function selectCategory(category) {

  currentCategory = category;

  const categoryTracks = getCategoryTracks(category);

  if (category === "all") {

    shuffleEnabled = true;
    playQueue = shuffleArray(categoryTracks);

    playerMessage.textContent = "All songs · Shuffle ♡";

  } else {

    playQueue = shuffleEnabled
      ? shuffleArray(categoryTracks)
      : categoryTracks;

    playerMessage.textContent =
      category.toUpperCase() + " · 3 songs ♡";

  }

  queuePosition = 0;

  updateCategoryButtons();
  updateShuffleButton();
  renderSongList();

  loadTrack(playQueue[queuePosition], true);

}

/* NEXT TRACK */

function nextTrack() {

  if (!playQueue.length) return;

  queuePosition++;

  if (queuePosition >= playQueue.length) {

    queuePosition = 0;

    if (currentCategory === "all" || shuffleEnabled) {

      playQueue = shuffleArray(
        getCategoryTracks(currentCategory)
      );

    }

  }

  loadTrack(playQueue[queuePosition], true);

}

/* PREVIOUS TRACK */

function previousTrack() {

  if (!playQueue.length) return;

  if (audio.currentTime > 3) {

    audio.currentTime = 0;
    return;

  }

  queuePosition--;

  if (queuePosition < 0) {
    queuePosition = playQueue.length - 1;
  }

  loadTrack(playQueue[queuePosition], true);

}

/* PLAY / PAUSE */

playButton.addEventListener("click", () => {

  if (audio.paused) {

    audio.play().catch(() => {

      playerMessage.textContent =
        "Couldn't play this file. Check the MP3 name ♡";

    });

  } else {

    audio.pause();

  }

});

/* PREVIOUS / NEXT BUTTONS */

document.getElementById("previous-track")
  .addEventListener("click", previousTrack);

document.getElementById("next-track")
  .addEventListener("click", nextTrack);

/* CATEGORY BUTTONS */

categoryButtons.forEach(button => {

  button.addEventListener("click", () => {

    const category = button.dataset.category;

    if (category !== currentCategory) {
      selectCategory(category);
    }

  });

});

/* SHUFFLE */

shuffleButton.addEventListener("click", () => {

  if (currentCategory === "all") {

    const current = currentTrack;

    playQueue = shuffleArray(getCategoryTracks("all"));

    queuePosition = playQueue.indexOf(current);

    playerMessage.textContent = "All songs · Shuffle ♡";

    updateShuffleButton();

    return;

  }

  shuffleEnabled = !shuffleEnabled;

  const categoryTracks = getCategoryTracks(currentCategory);

  if (shuffleEnabled) {

    const remainingTracks = categoryTracks.filter(
      index => index !== currentTrack
    );

    playQueue = [
      currentTrack,
      ...shuffleArray(remainingTracks)
    ];

    queuePosition = 0;

    playerMessage.textContent = "Shuffle is on ♡";

  } else {

    playQueue = categoryTracks;

    queuePosition = playQueue.indexOf(currentTrack);

    playerMessage.textContent = "Shuffle is off ♡";

  }

  updateShuffleButton();

});

/* AUDIO METADATA */

audio.addEventListener("loadedmetadata", () => {

  duration.textContent = formatTime(audio.duration);

});

/* UPDATE PROGRESS */

audio.addEventListener("timeupdate", () => {

  currentTime.textContent = formatTime(audio.currentTime);

  if (
    !isSeeking &&
    Number.isFinite(audio.duration) &&
    audio.duration > 0
  ) {

    seekBar.value =
      (audio.currentTime / audio.duration) * 100;

  }

});

/* SEEK BAR */

seekBar.addEventListener("pointerdown", () => {
  isSeeking = true;
});

seekBar.addEventListener("pointerup", () => {
  isSeeking = false;
});

seekBar.addEventListener("change", () => {

  if (Number.isFinite(audio.duration)) {

    audio.currentTime =
      (seekBar.value / 100) * audio.duration;

  }

  isSeeking = false;

});

/* SONG ENDS */

audio.addEventListener("ended", nextTrack);

/* PLAY EVENT */

audio.addEventListener("play", () => {

  playButton.textContent = "Ⅱ";
  playButton.setAttribute("aria-label", "Pausar");

  playerMessage.textContent =
    tracks[currentTrack].title + " · Now playing ♡";

});

/* PAUSE EVENT */

audio.addEventListener("pause", () => {

  playButton.textContent = "▶";
  playButton.setAttribute("aria-label", "Reproducir");

});

/* AUDIO ERROR */

audio.addEventListener("error", () => {

  if (audio.error) {

    playerMessage.textContent =
      "Audio file not found. Check the MP3 name and music folder ♡";

  }

});

/* INITIAL SETUP */

playQueue = getCategoryTracks("lisa");

queuePosition = playQueue.indexOf(3);

updateCategoryButtons();
updateShuffleButton();
renderSongList();
loadTrack(3, false);

</script>

</body>
</html>
