<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Dear Papa 🎂</title>
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Great+Vibes&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body {
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #fff8f0 0%, #ffeede 50%, #fff5f0 100%);
    color: #4a2e1f;
    overflow-x: hidden;
    position: relative;
  }
  button { font-family: inherit; cursor: pointer; }

  /* FLOATING PETALS */
  .petals { position: fixed; inset: 0; pointer-events: none; z-index: 0; overflow: hidden; }
  .petals span { position: absolute; top: -40px; animation: petalFall linear infinite; opacity: .7; }
  @keyframes petalFall {
    0% { transform: translateY(0) rotate(0deg); }
    100% { transform: translateY(110vh) rotate(360deg); }
  }

  /* WELCOME */
  #welcome {
    position: fixed; inset: 0; z-index: 1000;
    background: linear-gradient(135deg, #fff1e6, #ffd9c6, #ffe9f0);
    display: flex; align-items: center; justify-content: center;
    padding: 22px; text-align: center;
    transition: opacity 1s, visibility 1s;
  }
  #welcome.hide { opacity: 0; visibility: hidden; }
  .welcome-card {
    background: rgba(255,255,255,.88);
    backdrop-filter: blur(16px);
    border: 2px solid #ffd3c2;
    border-radius: 30px;
    padding: 50px 34px;
    max-width: 760px;
    box-shadow: 0 28px 70px rgba(180, 100, 60, .25);
    animation: popIn 1.2s ease;
    position: relative;
  }
  .welcome-card::before {
    content: ""; position: absolute; inset: 14px;
    border: 1.5px dashed #f4879e77;
    border-radius: 22px; pointer-events: none;
  }
  @keyframes popIn {
    from { opacity: 0; transform: translateY(30px) scale(.94); }
    to { opacity: 1; transform: translateY(0) scale(1); }
  }
  .crown {
    font-size: 70px;
    filter: drop-shadow(0 8px 14px rgba(224, 164, 88, .55));
    animation: float 3s ease-in-out infinite;
    display: inline-block;
  }
  @keyframes float { 50% { transform: translateY(-12px); } }
  .welcome-card h1 {
    font-family: 'Cinzel', serif;
    font-size: clamp(28px, 6vw, 54px);
    margin: 14px 0;
    color: #4a2e1f;
    line-height: 1.2;
  }
  .script-name {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(48px, 9vw, 80px);
    color: #d96b84;
    text-shadow: 0 4px 14px rgba(244, 135, 158, .45);
    line-height: 1;
  }
  .welcome-card p { color: #6b4c3a; line-height: 1.9; margin: 12px 0; font-size: 15px; }
  .divider-orn { color: #e0a458; letter-spacing: 10px; font-size: 20px; margin: 12px 0; }

  /* DATE BADGE */
  .date-badge {
    display: inline-block;
    margin: 10px auto 4px;
    padding: 10px 28px;
    background: linear-gradient(135deg, #fff, #ffe8dd, #ffd6e0);
    border: 2px solid #f4879e;
    border-radius: 40px;
    font-family: 'Cinzel', serif;
    font-weight: 700;
    font-size: clamp(14px, 2.2vw, 19px);
    letter-spacing: 2px;
    color: #d63384;
    box-shadow: 0 8px 22px rgba(232, 103, 131, .25), inset 0 0 12px rgba(255, 255, 255, .8);
    position: relative;
  }
  .date-badge::before,
  .date-badge::after {
    content: "✦";
    color: #e0a458;
    margin: 0 10px;
    font-size: 0.8em;
  }

  .btn-pink {
    display: inline-block;
    padding: 15px 32px;
    border: none;
    border-radius: 40px;
    background: linear-gradient(135deg, #ffb3a7, #f4879e, #e86783);
    color: #fff;
    font-weight: 700;
    font-size: 14px;
    letter-spacing: 1px;
    margin: 6px;
    box-shadow: 0 12px 26px rgba(232, 103, 131, .45);
    transition: 0.3s;
  }
  .btn-pink:hover {
    transform: translateY(-4px) scale(1.04);
    box-shadow: 0 18px 38px rgba(232, 103, 131, .6);
  }

  /* MAIN */
  #main { display: none; position: relative; z-index: 2; }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    background: rgba(255, 250, 245, .94);
    backdrop-filter: blur(14px);
    display: flex; justify-content: space-between; align-items: center;
    padding: 14px 6%; z-index: 400;
    box-shadow: 0 4px 22px rgba(180, 100, 60, .12);
    border-bottom: 1px solid #ffd9c8;
  }
  .nav-logo {
    font-family: 'Cinzel', serif;
    font-weight: 800; color: #d96b84; font-size: 20px;
    display: flex; align-items: center; gap: 8px;
  }
  .nav-links { display: flex; gap: 22px; }
  .nav-links a {
    font-size: 14px; font-weight: 600; color: #7a5543;
    text-decoration: none; transition: 0.3s;
  }
  .nav-links a:hover { color: #e86783; }

  /* HERO */
  .hero {
    min-height: 100vh;
    padding: 130px 8% 70px;
    background:
      radial-gradient(circle at 15% 25%, rgba(255, 195, 170, .55), transparent 45%),
      radial-gradient(circle at 85% 75%, rgba(255, 170, 190, .5), transparent 45%),
      radial-gradient(circle at 50% 50%, rgba(255, 230, 210, .4), transparent 60%),
      linear-gradient(135deg, #fff4eb, #ffe6d9, #ffedf2);
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    text-align: center;
    position: relative; overflow: hidden;
  }
  .hero-badge {
    background: #fff; color: #e86783;
    font-weight: 700; font-size: 13px; letter-spacing: 3px;
    padding: 8px 22px; border-radius: 30px;
    box-shadow: 0 6px 18px rgba(232,103,131,.2);
    margin-bottom: 14px;
    animation: badgePulse 2s infinite;
  }
  @keyframes badgePulse { 50% { transform: scale(1.05); } }
  .hero h1 {
    font-family: 'Cinzel', serif;
    font-size: clamp(42px, 8vw, 96px);
    line-height: 1.05;
    background: linear-gradient(135deg, #4a2e1f 0%, #d96b84 60%, #e0a458 100%);
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .hero h1 span {
    display: block;
    font-family: 'Great Vibes', cursive;
    font-size: clamp(58px, 12vw, 118px);
    background: linear-gradient(90deg, #e86783, #e0a458, #f4879e, #e86783);
    background-size: 300% 100%;
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: shimmer 4s linear infinite;
    margin-top: 6px;
  }
  @keyframes shimmer { 0% { background-position: 0% 50%; } 100% { background-position: 300% 50%; } }
  .hero p {
    max-width: 640px; color: #6b4c3a;
    line-height: 1.9; margin: 20px auto; font-size: 16px;
  }
  .hero-btns { display: flex; gap: 10px; flex-wrap: wrap; justify-content: center; }
  .hero-stats {
    display: flex; gap: 44px; margin-top: 44px;
    flex-wrap: wrap; justify-content: center;
  }
  .hstat h3 { font-family: 'Cinzel', serif; font-size: 34px; color: #e86783; }
  .hstat p { font-size: 13px; color: #8a6652; margin: 0; }

  /* SECTION */
  .section { padding: 90px 8%; position: relative; text-align: center; }
  .section.alt { background: #fffaf5; }
  .sec-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(28px, 5vw, 46px);
    color: #4a2e1f; margin-bottom: 8px;
  }
  .sec-sub {
    color: #c48b7b; font-size: 13px;
    letter-spacing: 2.5px; margin-bottom: 16px;
  }
  .sec-line {
    width: 110px; height: 3px;
    margin: 0 auto 34px;
    background: linear-gradient(90deg, transparent, #f4879e, transparent);
    border-radius: 3px;
  }
  .panel {
    background: linear-gradient(145deg, #fff, #fff3ec);
    border: 1px solid #ffe0d2;
    border-radius: 26px;
    padding: 44px 30px;
    max-width: 860px; margin: 0 auto;
    box-shadow: 0 20px 48px rgba(180, 100, 60, .14);
  }
  .panel p { line-height: 2.15; color: #5e4030; font-size: 15px; }

  /* THREE PHOTO GALLERY */
  .photo-gallery {
    display: flex;
    gap: 22px;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 28px;
  }
  .gallery-photo {
    width: 220px;
    height: 270px;
    border-radius: 22px;
    padding: 7px;
    background: linear-gradient(135deg, #ffd3c2, #f4879e, #e0a458);
    box-shadow: 0 16px 38px rgba(232,103,131,.35);
    transition: transform 0.4s ease, box-shadow 0.4s ease;
    cursor: pointer;
  }
  .gallery-photo:hover {
    transform: translateY(-8px) scale(1.04) rotate(-2deg);
    box-shadow: 0 24px 52px rgba(232,103,131,.55);
  }
  .gallery-photo img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 16px;
    display: block;
  }

  .papa-thought {
    background: linear-gradient(135deg, #fff5ed, #ffe8dd);
    border: 2px dashed #f4879e88;
    border-radius: 22px;
    padding: 26px 24px;
    max-width: 720px;
    margin: 0 auto;
    box-shadow: 0 10px 30px rgba(180,100,60,.12);
    position: relative;
  }
  .papa-thought::before {
    content: "❝";
    position: absolute;
    top: -8px; left: 18px;
    font-family: 'Great Vibes', cursive;
    font-size: 60px;
    color: #f4879e;
    line-height: 1;
  }
  .papa-thought::after {
    content: "❞";
    position: absolute;
    bottom: -22px; right: 18px;
    font-family: 'Great Vibes', cursive;
    font-size: 60px;
    color: #f4879e;
    line-height: 1;
  }
  .papa-thought .thought-title {
    font-family: 'Cinzel', serif;
    font-size: clamp(20px, 3vw, 28px);
    color: #d96b84;
    margin-bottom: 10px;
    letter-spacing: 1px;
  }
  .papa-thought p {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(22px, 3.5vw, 34px);
    color: #5e4030;
    line-height: 1.5;
    margin: 0;
  }
  .papa-thought .thought-author {
    margin-top: 14px;
    font-size: 12px;
    letter-spacing: 2px;
    color: #c48b7b;
    font-family: 'Poppins', sans-serif;
    font-weight: 600;
  }

  /* CAKE — ORIGINAL (unchanged) */
  .cake-panel {
    max-width: 740px; margin: 0 auto;
    background: linear-gradient(145deg, #fff, #ffeede);
    border-radius: 28px;
    padding: 34px 24px;
    border: 1px solid #ffe0d2;
    box-shadow: 0 22px 54px rgba(180, 100, 60, .18);
  }
  .cake-stage {
    position: relative;
    width: min(100%, 420px);
    height: 340px;
    margin: 16px auto;
    user-select: none;
    touch-action: none;
    overflow: hidden;
    border-radius: 22px;
  }
  .cake-half {
    position: absolute; inset: 0;
    transition: transform 1.2s cubic-bezier(.2, .8, .2, 1);
    background: url('https://images.unsplash.com/photo-1578985545062-69928b1d9587?w=600&q=80') center/cover no-repeat;
  }
  .cake-half.left { clip-path: inset(0 50% 0 0); border-radius: 22px 0 0 22px; }
  .cake-half.right { clip-path: inset(0 0 0 50%); border-radius: 0 22px 22px 0; }
  .cake-stage.cut .cake-half.left { transform: translateX(-50px) rotate(-7deg); }
  .cake-stage.cut .cake-half.right { transform: translateX(50px) rotate(7deg); }
  .cut-line {
    position: absolute;
    top: 0; left: 50%;
    transform: translateX(-50%);
    width: 4px; height: 100%;
    background: linear-gradient(180deg, transparent, #fff, #f4879e, #fff, transparent);
    box-shadow: 0 0 14px #fff;
    pointer-events: none;
    opacity: .9;
    transition: opacity .4s;
  }
  .cake-stage.cut .cut-line { opacity: 0; }
  .knife {
    position: absolute;
    top: -12px; left: 50%;
    transform: translateX(-50%) rotate(20deg);
    font-size: 38px;
    pointer-events: none;
    filter: drop-shadow(0 4px 8px rgba(0,0,0,.25));
    transition: transform .8s ease;
    z-index: 5;
  }
  .cake-stage.cut .knife { transform: translateX(-50%) translateY(320px) rotate(160deg); opacity: 0; }
  #cutCanvas {
    position: absolute; inset: 0;
    width: 100%; height: 100%;
    z-index: 10; touch-action: none; cursor: crosshair;
  }
  .cake-stage.cut #cutCanvas { display: none; }
  .cut-hint { color: #8a6652; font-size: 14px; line-height: 1.7; margin-top: 6px; }
  .progress-outer {
    width: min(90%, 280px); height: 10px;
    background: #ffe0d2; border-radius: 20px;
    margin: 16px auto; overflow: hidden;
  }
  #progress {
    height: 100%; width: 0%;
    background: linear-gradient(90deg, #f4879e, #ffb3a7);
    border-radius: 20px;
    transition: width .1s;
  }
  #cutMessage {
    color: #d96b84; font-weight: 700;
    min-height: 26px; margin: 12px 0;
  }

  /* CARDS */
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 24px; max-width: 1020px; margin: 0 auto;
  }
  .card {
    background: #fff;
    border-radius: 24px;
    padding: 34px 22px;
    border: 1px solid #ffe0d2;
    box-shadow: 0 12px 30px rgba(180, 100, 60, .12);
    transition: 0.35s;
  }
  .card:hover {
    transform: translateY(-10px);
    box-shadow: 0 24px 46px rgba(232,103,131,.28);
    border-color: #f4879e;
  }
  .card .emoji { font-size: 46px; display: block; margin-bottom: 12px; }
  .card h3 {
    font-family: 'Cinzel', serif;
    color: #d96b84; margin-bottom: 8px; font-size: 21px;
  }
  .card p { font-size: 14px; color: #7a5543; line-height: 1.7; }

  /* LETTER — BEAUTIFUL HANDWRITING STYLE */
  .letter-box {
    max-width: 800px; margin: 0 auto;
    background: linear-gradient(145deg, #fff, #fff3ec);
    border: 2px dashed #f4879e88;
    border-radius: 26px;
    padding: 44px 28px;
    box-shadow: 0 20px 48px rgba(180,100,60,.14);
  }
  .letter-content { display: none; margin-top: 26px; animation: popIn 0.8s ease; }
  .letter-content h2 {
    font-family: 'Great Vibes', cursive;
    font-size: 54px; color: #d96b84; margin: 14px 0;
  }
  .letter-content p {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(24px, 3.5vw, 34px);
    line-height: 1.9;
    color: #5e4030;
    text-align: left;
    padding: 0 10px;
  }
  .type-cursor {
    display: inline-block;
    width: 3px;
    height: 1em;
    background: #d96b84;
    margin-left: 3px;
    vertical-align: middle;
    border-radius: 2px;
    animation: blink 0.8s infinite;
  }
  @keyframes blink {
    0%, 50% { opacity: 1; }
    51%, 100% { opacity: 0; }
  }

  /* FINAL */
  .final-box {
    max-width: 840px; margin: 0 auto;
    padding: 56px 28px;
    border-radius: 30px;
    background: linear-gradient(135deg, #fff1e6, #ffd9c6, #ffe9f0);
    border: 2px solid #ffd3c2;
    box-shadow: 0 26px 66px rgba(180,100,60,.24);
    text-align: center;
  }
  .final-box h2 {
    font-family: 'Cinzel', serif;
    font-size: clamp(26px, 5vw, 48px);
    color: #4a2e1f; margin: 10px 0;
  }

  /* PINK CELEBRATION BANNER */
  .pink-celebration-banner {
    background: linear-gradient(135deg, #ff9ab5, #ff6b9d, #d63384, #f4879e);
    background-size: 300% 300%;
    animation: pinkShine 8s ease infinite;
    color: #fff;
    text-align: center;
    padding: 52px 24px;
    position: relative;
    overflow: hidden;
    box-shadow: 0 -10px 40px rgba(232, 103, 131, 0.3);
  }
  @keyframes pinkShine {
    0%, 100% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
  }
  .pink-celebration-banner::before {
    content: "";
    position: absolute;
    inset: 0;
    background-image: radial-gradient(circle, rgba(255,255,255,.25) 2px, transparent 2px);
    background-size: 40px 40px;
    pointer-events: none;
    opacity: .5;
  }
  .pink-celebration-banner .big-emoji {
    font-size: 56px;
    animation: bounce 2s infinite;
    display: inline-block;
    filter: drop-shadow(0 6px 12px rgba(0,0,0,.2));
  }
  @keyframes bounce { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-12px); } }
  .pink-celebration-banner h2 {
    font-family: 'Cinzel', serif;
    font-size: clamp(24px, 4vw, 38px);
    margin: 12px 0 8px;
    text-shadow: 0 3px 10px rgba(0,0,0,.25);
  }
  .pink-celebration-banner .love-line {
    font-family: 'Great Vibes', cursive;
    font-size: clamp(32px, 5vw, 46px);
    margin: 6px 0;
    text-shadow: 0 3px 12px rgba(0,0,0,.2);
  }
  .pink-celebration-banner p {
    color: #fff;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: 1.5px;
    margin-top: 8px;
    text-shadow: 0 2px 6px rgba(0,0,0,.2);
  }
  .pink-celebration-banner .celebration-hearts {
    font-size: 30px;
    letter-spacing: 12px;
    margin-top: 14px;
    display: block;
  }

  #confetti {
    position: fixed; inset: 0;
    pointer-events: none; z-index: 900;
  }

  @media (max-width: 700px) {
    .nav-links { display: none; }
    .hero { padding: 110px 6% 50px; }
    .section { padding: 64px 6%; }
    .hero-stats { gap: 22px; }
    .cake-stage { height: 280px; }
    .gallery-photo { width: 150px; height: 190px; }
  }
</style>
</head>
<body>

<canvas id="confetti"></canvas>
<div class="petals" id="petals"></div>

<!-- WELCOME -->
<div id="welcome">
  <div class="welcome-card">
    <div class="crown">🎂</div>
    <div class="script-name">Dear Papa</div>
    <h1>HAPPY BIRTHDAY</h1>
    <div class="date-badge">29th December 1986</div>
    <div class="divider-orn">✿ ❀ ✿ ❀ ✿</div>
    <p>
      A beautiful celebration for the most special man in our lives.
      <br>
      Today is all about YOU, Papa! 💖
    </p>
    <button class="btn-pink" onclick="enterSite()">✨ Open Your Surprise ✨</button>
    <p style="font-size:11px; letter-spacing:2px; margin-top:12px;">MADE WITH LOVE BY YOUR FAMILY</p>
  </div>
</div>

<div id="main">

<!-- NAV -->
<nav>
  <div class="nav-logo">🎂 Dear Papa</div>
  <div class="nav-links">
    <a href="#hero">Home</a>
    <a href="#message">Message</a>
    <a href="#memory">Memory</a>
    <a href="#cake">Cake</a>
    <a href="#blessings">Blessings</a>
    <a href="#letter">Letter</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero" id="hero">
  <div class="hero-badge">✦ SPECIAL DAY FOR SPECIAL PAPA ✦</div>
  <h1>HAPPY BIRTHDAY <span>Dear Papa</span></h1>
  <div class="date-badge">29th December 1986</div>
  <p>
    To our hero, our guide, our forever support. Thank you for everything you do.
    This celebration is dedicated to the best father in the world.
  </p>
  <div class="hero-btns">
    <button class="btn-pink" onclick="celebrate()">🎉 Celebrate</button>
    <button class="btn-pink" onclick="goTo('cake')">🎂 Cut the Cake</button>
  </div>
  <div class="hero-stats">
    <div class="hstat"><h3>∞</h3><p>Love & Care</p></div>
    <div class="hstat"><h3>100%</h3><p>Support</p></div>
    <div class="hstat"><h3>#1</h3><p>Best Papa</p></div>
  </div>
</section>

<!-- MESSAGE -->
<section class="section alt" id="message">
  <h2 class="sec-title">Our Real Life Hero</h2>
  <p class="sec-sub">A MESSAGE FROM OUR HEART</p>
  <div class="sec-line"></div>
  <div class="panel">
    <div style="font-size:56px;">💝</div>
    <p>
      Dear Papa,<br><br>
      You are the strongest pillar of our family. Your smile brings peace,
      your words bring courage, and your presence makes everything feel safe.
      <br><br>
      Thank you for every sacrifice, every silent effort, and every moment
      you stood beside us. We are proud to be your children.
      <br><br>
      May this year bring you good health, endless happiness, and all the
      love you deserve. 💖
    </p>
    <div class="script-name" style="margin-top:16px; font-size:50px;">We Love You Papa!</div>
  </div>
</section>

<!-- MEMORY (3 PHOTOS + THOUGHT) -->
<section class="section" id="memory">
  <h2 class="sec-title">Beautiful Memories</h2>
  <p class="sec-sub">SOME PRECIOUS MOMENTS WITH PAPA</p>
  <div class="sec-line"></div>

  <div class="panel">
    <div class="photo-gallery">
      <div class="gallery-photo">
        <img src="https://images.unsplash.com/photo-1609220136736-443140cffec6?w=500&q=80" alt="Papa Memory 1">
      </div>
      <div class="gallery-photo">
        <img src="https://images.unsplash.com/photo-1511895426328-dc8714191300?w=500&q=80" alt="Papa Memory 2">
      </div>
      <div class="gallery-photo">
        <img src="https://images.unsplash.com/photo-1476703993599-0035a21b17a9?w=500&q=80" alt="Papa Memory 3">
      </div>
    </div>

    <div class="papa-thought">
      <div class="thought-title">💖 About My Papa 💖</div>
      <p>Papa — My First Hero, My Forever Guide</p>
      <div class="thought-author">— With Endless Love, Your Child</div>
    </div>
  </div>
</section>

<!-- CAKE — ORIGINAL (UNCHANGED) -->
<section class="section alt" id="cake">
  <h2 class="sec-title">Cake Cutting Time</h2>
  <p class="sec-sub">SWIPE DOWN TO CUT THE CAKE</p>
  <div class="sec-line"></div>

  <div class="cake-panel">
    <h3 style="font-family:'Cinzel',serif; color:#d96b84; margin-bottom:10px;">🎂 Delicious Birthday Cake</h3>
    <div class="cake-stage" id="cakeStage">
      <div class="cake-half left"></div>
      <div class="cake-half right"></div>
      <div class="cut-line"></div>
      <div class="knife">🔪</div>
      <canvas id="cutCanvas"></canvas>
    </div>

    <p class="cut-hint" id="cutHelp">
      Start from the top of the glowing line.<br>
      Swipe your finger or mouse straight down to cut the cake!
    </p>
    <div class="progress-outer"><div id="progress"></div></div>
    <div id="cutMessage">Waiting for the cake cutting... 💫</div>
    <button class="btn-pink" id="resetButton" onclick="resetCake()" style="display:none;">🔄 Cut Again</button>
  </div>
</section>

<!-- BLESSINGS -->
<section class="section" id="blessings">
  <h2 class="sec-title">Blessings For You</h2>
  <p class="sec-sub">MAY YOUR LIFE SHINE BRIGHT</p>
  <div class="sec-line"></div>
  <div class="cards">
    <div class="card">
      <span class="emoji">🌷</span>
      <h3>Happiness</h3>
      <p>May every day bring you endless smiles and peace.</p>
    </div>
    <div class="card">
      <span class="emoji">💖</span>
      <h3>Love</h3>
      <p>May you always be surrounded by family love and warmth.</p>
    </div>
    <div class="card">
      <span class="emoji">🌟</span>
      <h3>Success</h3>
      <p>May all your dreams come true and shine brightly.</p>
    </div>
    <div class="card">
      <span class="emoji">🙏</span>
      <h3>Blessings</h3>
      <p>May you enjoy good health, peace, and countless blessings.</p>
    </div>
  </div>
</section>

<!-- LETTER — BEAUTIFUL HANDWRITING -->
<section class="section alt" id="letter">
  <h2 class="sec-title">A Letter For Papa</h2>
  <p class="sec-sub">A LITTLE SURPRISE WITH LOVE</p>
  <div class="sec-line"></div>

  <div class="letter-box">
    <div style="font-size:64px;">💌</div>
    <button class="btn-pink" onclick="openLetter()">Open Your Special Letter</button>
    <div class="letter-content" id="letterContent">
      <h2>Dear Papa...</h2>
      <p id="letterText"></p>
      <h2 id="letterSign" style="display:none;">Forever Your Family</h2>
    </div>
  </div>
</section>

<!-- FINAL -->
<section class="section" id="final">
  <div class="final-box">
    <div style="font-size:64px;">🎂</div>
    <div class="script-name" style="font-size:54px;">Happy Birthday</div>
    <h2>DEAR PAPA — OUR KING</h2>
    <div class="date-badge">29th December 1986</div>
    <div class="divider-orn">✿ ❀ ✿ ❀ ✿</div>
    <p style="color:#6b4c3a; line-height:2; margin-bottom:20px;">
      You are our pride, our happiness, and our forever hero.<br>
      May your life be filled with beautiful moments and endless joy.
    </p>
    <button class="btn-pink" onclick="celebrate()">🎉 Final Celebration 🎉</button>
  </div>
</section>

<!-- PINK CELEBRATION BANNER -->
<div class="pink-celebration-banner">
  <span class="big-emoji">🎂</span>
  <h2>HAPPY BIRTHDAY DEAR PAPA</h2>
  <div class="love-line">Made With Infinite Love</div>
  <p>🎉 ONE FAMILY • ONE LOVE • ONE HERO 🎉</p>
  <span class="celebration-hearts">🎈 💖 🎉 💖 🎈</span>
</div>

</div>

<script>
/* PETALS */
(function(){
  const box = document.getElementById("petals");
  const arr = ["🌸","🌷","✨","💗","🌼","❀"];
  for(let i=0;i<20;i++){
    const s = document.createElement("span");
    s.textContent = arr[Math.floor(Math.random()*arr.length)];
    s.style.left = (Math.random()*100)+"vw";
    s.style.fontSize = (Math.random()*14+14)+"px";
    s.style.animationDuration = (Math.random()*12+10)+"s";
    s.style.animationDelay = (Math.random()*10)+"s";
    box.appendChild(s);
  }
})();

/* ENTER */
function enterSite() {
  document.getElementById("welcome").classList.add("hide");
  document.getElementById("main").style.display = "block";
  setTimeout(celebrate, 400);
  setTimeout(setupCake, 150);
}

/* CAKE CUTTING — ORIGINAL (unchanged) */
const cakeStage = document.getElementById("cakeStage");
const cutCanvas = document.getElementById("cutCanvas");
const ctx = cutCanvas.getContext("2d");
let drawing = false, cakeCut = false, lastPoint = null, progress = 0;

function setupCake() {
  const rect = cakeStage.getBoundingClientRect();
  if (!rect.width || !rect.height) return;
  const dpr = window.devicePixelRatio || 1;
  cutCanvas.width = rect.width * dpr;
  cutCanvas.height = rect.height * dpr;
  cutCanvas.style.width = rect.width + "px";
  cutCanvas.style.height = rect.height + "px";
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  drawGuide();
}

function drawGuide() {
  const w = cakeStage.clientWidth, h = cakeStage.clientHeight;
  ctx.clearRect(0, 0, w, h);
  ctx.beginPath();
  ctx.setLineDash([6, 8]);
  ctx.strokeStyle = "rgba(255,255,255,.9)";
  ctx.lineWidth = 2;
  ctx.moveTo(w/2, 10);
  ctx.lineTo(w/2, h - 10);
  ctx.stroke();
  ctx.setLineDash([]);
  ctx.beginPath();
  ctx.arc(w/2, 12, 6, 0, Math.PI * 2);
  ctx.fillStyle = "#fff";
  ctx.fill();
}

function getPoint(e) {
  const rect = cutCanvas.getBoundingClientRect();
  return { x: e.clientX - rect.left, y: e.clientY - rect.top };
}

cutCanvas.addEventListener("pointerdown", e => {
  if (cakeCut) return;
  const p = getPoint(e);
  const w = cakeStage.clientWidth, h = cakeStage.clientHeight;
  if (Math.abs(p.x - w/2) > 40) return;
  if (p.y < 10 || p.y > h * 0.3) return;
  drawing = true; progress = 0; lastPoint = p;
  cutCanvas.setPointerCapture(e.pointerId);
});

cutCanvas.addEventListener("pointermove", e => {
  if (!drawing || cakeCut) return;
  const p = getPoint(e);
  const w = cakeStage.clientWidth, h = cakeStage.clientHeight;
  if (Math.abs(p.x - w/2) > 55) return;
  if (p.y < lastPoint.y - 3) return;

  ctx.beginPath();
  ctx.moveTo(lastPoint.x, lastPoint.y);
  ctx.lineTo(p.x, p.y);
  ctx.lineWidth = 6;
  ctx.lineCap = "round";
  ctx.strokeStyle = "rgba(255,255,255,.95)";
  ctx.shadowColor = "#f4879e";
  ctx.shadowBlur = 14;
  ctx.stroke();
  ctx.shadowBlur = 0;

  progress = Math.max(0, Math.min(1, (p.y - 12) / (h - 24)));
  document.getElementById("progress").style.width = (progress * 100) + "%";
  lastPoint = p;
  if (progress >= 0.96) cutCake();
});

function endCut() {
  if (!drawing) return;
  drawing = false;
  if (!cakeCut) {
    document.getElementById("cutMessage").textContent = "✨ Keep swiping down!";
  }
}
cutCanvas.addEventListener("pointerup", endCut);
cutCanvas.addEventListener("pointercancel", endCut);

function cutCake() {
  if (cakeCut) return;
  cakeCut = true; drawing = false;
  cakeStage.classList.add("cut");
  document.getElementById("progress").style.width = "100%";
  document.getElementById("cutHelp").textContent = "🎉 Wonderful! Cake is cut!";
  document.getElementById("cutMessage").textContent = "🎂 HAPPY BIRTHDAY PAPA! 💖";
  document.getElementById("resetButton").style.display = "inline-block";
  celebrate();
}

function resetCake() {
  cakeCut = false; drawing = false; progress = 0;
  cakeStage.classList.remove("cut");
  document.getElementById("progress").style.width = "0%";
  document.getElementById("cutHelp").innerHTML =
    "Start from the top of the glowing line.<br>Swipe your finger or mouse straight down to cut the cake!";
  document.getElementById("cutMessage").textContent = "Waiting for the cake cutting... 💫";
  document.getElementById("resetButton").style.display = "none";
  setupCake();
}

/* CONFETTI — one-time burst */
let animationId = null;
function celebrate() {
  const canvas = document.getElementById("confetti");
  const x = canvas.getContext("2d");
  canvas.width = innerWidth; canvas.height = innerHeight;
  if (animationId) cancelAnimationFrame(animationId);

  const colors = ["#ffd3c2", "#f4879e", "#e86783", "#e0a458", "#fff", "#ffb3a7", "#ff6b9d", "#ffd89a"];
  const pieces = [];
  for (let i = 0; i < 180; i++) {
    pieces.push({
      x: Math.random() * canvas.width,
      y: -Math.random() * canvas.height,
      size: Math.random() * 8 + 3,
      speed: Math.random() * 5 + 2,
      color: colors[Math.floor(Math.random() * colors.length)],
      rotation: Math.random() * 6
    });
  }
  let frames = 0;
  function animate() {
    x.clearRect(0, 0, canvas.width, canvas.height);
    pieces.forEach(p => {
      x.save();
      x.translate(p.x, p.y);
      x.rotate(p.rotation);
      x.fillStyle = p.color;
      x.fillRect(-p.size/2, -p.size/2, p.size, p.size);
      x.restore();
      p.y += p.speed;
      p.x += Math.sin(p.y / 30) * 1.4;
      p.rotation += 0.07;
    });
    frames++;
    if (frames < 170) animationId = requestAnimationFrame(animate);
    else { x.clearRect(0, 0, canvas.width, canvas.height); animationId = null; }
  }
  animate();
}

/* LETTER — beautiful handwriting typewriter */
const letterMessage =
  "You are the most precious gift in our lives. We are so proud to be your child. " +
  "Every day you work hard, every day you care, and every day you show us what real love is. " +
  "We may not say it every time, but we love you more than words can express. " +
  "Keep smiling, keep shining, and stay happy always. Happy Birthday to the best papa ever! 💖";

let letterTyped = false;
function openLetter() {
  if (letterTyped) return;
  letterTyped = true;

  const content = document.getElementById("letterContent");
  const textEl = document.getElementById("letterText");
  const signEl = document.getElementById("letterSign");
  content.style.display = "block";
  content.scrollIntoView({ behavior: "smooth", block: "center" });

  textEl.textContent = "";
  let i = 0;
  const cursor = document.createElement("span");
  cursor.className = "type-cursor";
  textEl.appendChild(cursor);

  function type() {
    if (i < letterMessage.length) {
      cursor.remove();
      textEl.textContent += letterMessage.charAt(i);
      textEl.appendChild(cursor);
      i++;
      setTimeout(type, 40);
    } else {
      cursor.remove();
      signEl.style.display = "block";
      celebrate();
    }
  }
  setTimeout(type, 350);
}

/* NAV */
function goTo(id) {
  document.getElementById(id).scrollIntoView({ behavior: "smooth" });
}

window.addEventListener("load", setupCake);
window.addEventListener("resize", () => {
  if (!cakeCut) setupCake();
  const c = document.getElementById("confetti");
  c.width = innerWidth; c.height = innerHeight;
});
</script>
</body>
</html>
