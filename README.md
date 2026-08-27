Hola ![](https://user-images.githubusercontent.com/18350557/176309783-0785949b-9127-417c-8b55-ab5a4333674e.gif) Mi nombre es DN
======================================================================================================

Arroz con Ketchup
----------

dn

* 🌍 Estoy radicado en Perukistán
* ✉️ Puedes contactarme en [echuquitapac@ulasalle.edu.pe](mailto:echuquitapac@ulasalle.edu.pe)![Uploading moto-y2k.svg…]()
[moto-bladerunner.html](https://github.com/user-attachments/files/31496012/moto-bladerunner.html)
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>V16 // Blade Runner</title>
<style>
  :root{
    --cyan:#28f4e0;
    --magenta:#ff2e88;
    --amber:#ffb02e;
    --mx:0;
    --my:0;
  }
  html,body{
    margin:0;
    padding:0;
    background:#010103;
    height:100%;
    overflow:hidden;
  }
  .stage{
    position:relative;
    width:100vw;
    height:100vh;
    overflow:hidden;
    cursor:crosshair;
    background:radial-gradient(120% 90% at 50% 0%, #120a1e 0%, #050308 55%, #010103 100%);
  }

  /* ---------- CIELO / NEBLINA DE FONDO ---------- */
  .sky{
    position:absolute; inset:-5%;
    background:
      radial-gradient(60% 40% at 20% 10%, rgba(255,46,136,0.15), transparent 60%),
      radial-gradient(50% 35% at 80% 5%, rgba(40,244,224,0.12), transparent 60%);
    transform: translate(calc(var(--mx) * -6px), calc(var(--my) * -4px));
    transition: transform 0.15s ease-out;
  }

  /* ---------- SKYLINE ---------- */
  .buildings{
    position:absolute;
    bottom:34%;
    left:0; right:0;
    height:46%;
    transform: translate(calc(var(--mx) * -10px), 0);
    transition: transform 0.15s ease-out;
  }
  .buildings svg{ width:100%; height:100%; display:block; }
  .win{ animation: flick 5s infinite; }
  @keyframes flick{
    0%,100%{ opacity:0.85; }
    3%{ opacity:0.15; }
    6%{ opacity:0.85; }
    47%{ opacity:0.85; }
    50%{ opacity:0.1; }
    53%{ opacity:0.8; }
  }

  /* ---------- NIEBLA MOVIL ---------- */
  .fog{
    position:absolute; inset:0;
    background: linear-gradient(0deg, rgba(5,3,8,0.95) 20%, transparent 65%);
    pointer-events:none;
  }
  .fog::before{
    content:"";
    position:absolute; inset:-20% -50%;
    background: radial-gradient(closest-side, rgba(150,150,180,0.10), transparent 70%);
    animation: drift 18s linear infinite;
  }
  @keyframes drift{
    0%{ transform: translateX(-10%); }
    50%{ transform: translateX(10%); }
    100%{ transform: translateX(-10%); }
  }

  /* ---------- LLUVIA ---------- */
  .rain{ position:absolute; inset:0; overflow:hidden; pointer-events:none; }
  .drop{
    position:absolute;
    top:-10%;
    width:1px;
    background: linear-gradient(to bottom, transparent, rgba(200,220,255,0.55), transparent);
    animation-name: fall;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
  }
  @keyframes fall{
    to{ transform: translateY(120vh); }
  }

  /* ---------- HAZ GIRATORIO (estilo spinner buscando) ---------- */
  .beam{
    position:absolute;
    top:6%; left:50%;
    width:1px; height:1px;
    pointer-events:none;
  }
  .beam::after{
    content:"";
    position:absolute;
    width:900px; height:900px;
    left:0; top:0;
    background: conic-gradient(from 0deg, transparent 0deg, rgba(255,176,46,0.10) 6deg, transparent 14deg, transparent 360deg);
    transform-origin: 0 0;
    animation: spin 9s linear infinite;
    filter: blur(2px);
  }
  @keyframes spin{ to{ transform: rotate(360deg); } }

  /* ---------- LETREROS NEON ABSTRACTOS ---------- */
  .neon{ position:absolute; filter: blur(0.4px); }
  .neon-bar{
    background: currentColor;
    box-shadow: 0 0 12px currentColor, 0 0 30px currentColor;
    animation: flick2 6s infinite;
  }
  @keyframes flick2{
    0%,19%,21%,100%{ opacity:1; }
    20%{ opacity:0.25; }
    55%{ opacity:1; }
    56%{ opacity:0.4; }
    58%{ opacity:1; }
  }

  /* ---------- MOTO CENTRAL ---------- */
  .moto-wrap{
    position:absolute;
    left:50%; top:58%;
    transform: translate(-50%,-50%) translate(calc(var(--mx) * 16px), calc(var(--my) * 8px));
    transition: transform 0.12s ease-out;
    width:56%;
    max-width:760px;
  }
  .moto-wrap svg{ width:100%; height:auto; display:block; overflow:visible; }
  .moto-silhouette{ fill:#020103; }
  .rim-cyan{ fill:none; stroke:var(--cyan); stroke-width:2; opacity:0.85; filter:drop-shadow(0 0 6px var(--cyan)); }
  .rim-magenta{ fill:none; stroke:var(--magenta); stroke-width:2; opacity:0.85; filter:drop-shadow(0 0 6px var(--magenta)); }

  .ground-glow{
    position:absolute; left:50%; bottom:31%;
    width:70%; height:60px;
    transform: translateX(-50%);
    background: radial-gradient(closest-side, rgba(255,46,136,0.35), transparent 70%);
    filter: blur(6px);
    pointer-events:none;
  }

  /* ---------- LINTERNA / SPOTLIGHT DEL CURSOR ---------- */
  .spotlight{
    position:absolute; inset:0;
    pointer-events:none;
    background: radial-gradient(220px 220px at var(--sx) var(--sy), rgba(255,255,255,0.10), transparent 60%);
    mix-blend-mode: screen;
  }

  /* ---------- DESTELLO AL CLICK ---------- */
  .surge{ animation: surge 0.5s ease-out; }
  @keyframes surge{
    0%{ filter: brightness(2.4) saturate(1.4); }
    100%{ filter: brightness(1) saturate(1); }
  }
</style>
</head>
<body>

<div class="stage" id="stage">

  <div class="sky"></div>

  <div class="buildings">
    <svg viewBox="0 0 900 230" preserveAspectRatio="none">
      <rect x="0" y="90" width="120" height="140" fill="#0a0812"/>
      <rect x="130" y="40" width="80" height="190" fill="#0d0a16"/>
      <rect x="220" y="120" width="60" height="110" fill="#08060f"/>
      <rect x="300" y="60" width="100" height="170" fill="#0c0915"/>
      <rect x="420" y="10" width="70" height="220" fill="#0a0812"/>
      <rect x="500" y="100" width="90" height="130" fill="#0d0a16"/>
      <rect x="600" y="50" width="60" height="180" fill="#08060f"/>
      <rect x="670" y="130" width="110" height="100" fill="#0c0915"/>
      <rect x="790" y="70" width="70" height="160" fill="#0a0812"/>
      <!-- ventanas -->
      <g fill="#ffd27a">
        <rect class="win" x="150" y="70" width="6" height="10" style="animation-delay:0.2s"/>
        <rect class="win" x="165" y="90" width="6" height="10" style="animation-delay:1.4s"/>
        <rect class="win" x="150" y="120" width="6" height="10" style="animation-delay:2.1s"/>
        <rect class="win" x="320" y="90" width="6" height="10" style="animation-delay:0.6s"/>
        <rect class="win" x="345" y="140" width="6" height="10" style="animation-delay:2.8s"/>
        <rect class="win" x="440" y="40" width="6" height="10" style="animation-delay:1.1s"/>
        <rect class="win" x="460" y="80" width="6" height="10" style="animation-delay:3.4s"/>
        <rect class="win" x="620" y="80" width="6" height="10" style="animation-delay:0.9s"/>
        <rect class="win" x="700" y="160" width="6" height="10" style="animation-delay:2.3s"/>
        <rect class="win" x="810" y="100" width="6" height="10" style="animation-delay:1.7s"/>
      </g>
    </svg>
  </div>

  <!-- letreros neon abstractos -->
  <div class="neon neon-bar" style="left:8%; top:28%; width:6px; height:70px; color:var(--magenta);"></div>
  <div class="neon neon-bar" style="left:9.6%; top:30%; width:34px; height:6px; color:var(--magenta);"></div>
  <div class="neon neon-bar" style="right:10%; top:22%; width:6px; height:55px; color:var(--cyan);"></div>
  <div class="neon neon-bar" style="right:7%; top:36%; width:40px; height:6px; color:var(--cyan);"></div>
  <div class="neon neon-bar" style="left:22%; top:46%; width:26px; height:5px; color:var(--amber);"></div>

  <div class="beam"></div>

  <div class="fog"></div>

  <div class="ground-glow"></div>

  <div class="moto-wrap">
    <svg viewBox="0 0 900 460">
      <!-- silueta solida -->
      <g class="moto-silhouette">
        <circle cx="230" cy="360" r="82"/>
        <circle cx="700" cy="360" r="82"/>
        <path d="M 560 175 L 700 360 L 685 360 L 555 190 Z"/>
        <path d="M 355 300 L 230 360 L 245 365 L 365 305 Z"/>
        <path d="M 330 240 Q 320 190 395 180 Q 470 172 512 195 Q 543 212 530 240 Q 470 224 395 234 Q 358 238 330 240 Z"/>
        <path d="M 330 240 Q 298 236 288 258 Q 306 274 348 265 Q 338 252 330 240 Z"/>
        <rect x="398" y="265" width="112" height="58" rx="10"/>
        <path d="M 418 265 L 449 224 L 480 265 Z"/>
        <path d="M 398 322 Q 328 340 245 330 L 245 340 Q 328 352 398 334 Z"/>
        <path d="M 555 190 Q 532 118 570 75 L 578 78 Q 545 118 566 188 Z"/>
        <path d="M 566 78 L 606 70 L 606 78 L 568 86 Z"/>
        <circle cx="555" cy="190" r="15"/>
      </g>
      <!-- contorno cian (lado izquierdo / frio) -->
      <g class="rim-cyan">
        <circle cx="230" cy="360" r="82"/>
        <path d="M 355 300 L 230 360"/>
        <path d="M 330 240 Q 298 236 288 258 Q 306 274 348 265"/>
        <path d="M 398 322 Q 328 340 245 330"/>
      </g>
      <!-- contorno magenta (lado derecho / neon caliente) -->
      <g class="rim-magenta">
        <circle cx="700" cy="360" r="82"/>
        <path d="M 560 175 L 700 360"/>
        <path d="M 330 240 Q 320 190 395 180 Q 470 172 512 195 Q 543 212 530 240"/>
        <path d="M 555 190 Q 532 118 570 75"/>
        <circle cx="555" cy="190" r="15"/>
      </g>
    </svg>
  </div>

  <div class="rain" id="rain"></div>

  <div class="spotlight" id="spotlight"></div>

</div>

<script>
  const stage = document.getElementById('stage');
  const spotlight = document.getElementById('spotlight');
  const root = document.documentElement;

  stage.addEventListener('mousemove', (e) => {
    const rect = stage.getBoundingClientRect();
    const mx = (e.clientX - rect.left) / rect.width - 0.5;
    const my = (e.clientY - rect.top) / rect.height - 0.5;
    root.style.setProperty('--mx', mx.toFixed(3));
    root.style.setProperty('--my', my.toFixed(3));
    spotlight.style.setProperty('--sx', (e.clientX - rect.left) + 'px');
    spotlight.style.setProperty('--sy', (e.clientY - rect.top) + 'px');
  });

  stage.addEventListener('click', () => {
    stage.classList.remove('surge');
    void stage.offsetWidth;
    stage.classList.add('surge');
  });

  const rain = document.getElementById('rain');
  const dropCount = 90;
  for (let i = 0; i < dropCount; i++) {
    const d = document.createElement('div');
    d.className = 'drop';
    const left = Math.random() * 100;
    const duration = 0.6 + Math.random() * 0.9;
    const delay = Math.random() * 2;
    const height = 40 + Math.random() * 60;
    d.style.left = left + 'vw';
    d.style.height = height + 'px';
    d.style.animationDuration = duration + 's';
    d.style.animationDelay = delay + 's';
    rain.appendChild(d);
  }
</script>

</body>
</html>
