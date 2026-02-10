# valentine-card
for my crush
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>Valentine’s Day Card</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display&display=swap" rel="stylesheet">

<style>
body {
  margin: 0;
  font-family: 'Playfair Display', serif;
  background: linear-gradient(120deg, #ff9a9e, #fad0c4);
  overflow-x: hidden;
  color: #4b1c2d;
}

/* Falling hearts */
.heart {
  position: fixed;
  top: -10px;
  font-size: 20px;
  animation: fall linear infinite;
}
@keyframes fall {
  to {
    transform: translateY(110vh);
    opacity: 0;
  }
}

/* Container */
.container {
  max-width: 900px;
  margin: auto;
  padding: 20px;
}

/* Envelope */
.envelope {
  position: relative;
  background: #fff;
  border-radius: 12px;
  padding: 30px;
  margin-bottom: 30px;
  box-shadow: 0 10px 25px rgba(0,0,0,.2);
}
.envelope.closed::after {
  content: "✉️";
  font-size: 60px;
  display: block;
  text-align: center;
}
.envelope.open .message {
  display: block;
}
.message {
  display: none;
  font-family: 'Great Vibes', cursive;
  font-size: 32px;
  margin-top: 20px;
}

/* Wax seals */
.seals span {
  font-size: 30px;
  cursor: pointer;
  margin-right: 10px;
}
.seal-selected {
  font-size: 40px;
  text-align: center;
}

/* Controls */
button {
  background: #b03060;
  color: white;
  border: none;
  padding: 10px 16px;
  border-radius: 20px;
  cursor: pointer;
  margin: 5px;
}
button:hover {
  opacity: 0.85;
}

/* Gallery */
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  gap: 10px;
  margin-top: 15px;
}
.gallery img {
  width: 100%;
  border-radius: 12px;
  object-fit: cover;
}

/* Floral borders */
.border-rose img { border: 6px solid #e75480; }
.border-lily img { border: 6px solid #f5c6ec; }
.border-daisy img { border: 6px solid #ffd966; }

/* Map */
.map {
  background: #fdf2f6;
  border-radius: 12px;
  height: 300px;
  position: relative;
  cursor: crosshair;
  margin-top: 15px;
}
.pin {
  position: absolute;
  font-size: 24px;
}

/* Countdown */
.countdown {
  font-size: 20px;
  margin: 15px 0;
  font-weight: bold;
}
</style>
</head>

<body>

<div class="container">

  <h1>💖 Valentine’s Day Greeting Card 💖</h1>

  <!-- Countdown -->
  <div class="countdown" id="countdown"></div>

  <!-- Envelope -->
  <div class="envelope closed" id="envelope">
    <textarea id="userMessage" placeholder="Write your message..." rows="3" style="width:100%"></textarea>
    <br>
    <button onclick="openEnvelope()">Open Envelope</button>
    <div class="message" id="message"></div>
    <div class="seal-selected" id="sealDisplay"></div>
  </div>

  <!-- Wax seals -->
  <h3>Wax Seal</h3>
  <div class="seals">
    <span onclick="setSeal('❤️')">❤️</span>
    <span onclick="setSeal('🌹')">🌹</span>
    <span onclick="setSeal('💌')">💌</span>
    <span onclick="setSeal('✨')">✨</span>
  </div>

  <!-- Music -->
  <h3>Music</h3>
  <button onclick="toggleMusic()">🎹 Toggle Piano</button>

  <!-- Poem -->
  <h3>Secret Romantic Poem</h3>
  <button onclick="generatePoem()">Generate Poem</button>
  <p id="poem"></p>

  <!-- Gallery -->
  <h3>Photo Gallery</h3>
  <input type="file" multiple accept="image/*" onchange="loadImages(event)">
  <br>
  <button onclick="setBorder('rose')">Rose Border</button>
  <button onclick="setBorder('lily')">Lily Border</button>
  <button onclick="setBorder('daisy')">Daisy Border</button>
  <div class="gallery border-rose" id="gallery"></div>

  <!-- Map -->
  <h3>Memory Map</h3>
  <p>Click to pin your favorite memories 📍</p>
  <div class="map" id="map"></div>

</div>

<script>
/* Hearts */
setInterval(() => {
  const h = document.createElement("div");
  h.className = "heart";
  h.innerText = "❤️";
  h.style.left = Math.random() * 100 + "vw";
  h.style.animationDuration = (3 + Math.random() * 4) + "s";
  document.body.appendChild(h);
  setTimeout(() => h.remove(), 7000);
}, 300);

/* Envelope */
function openEnvelope() {
  const env = document.getElementById("envelope");
  env.classList.remove("closed");
  env.classList.add("open");
  document.getElementById("message").innerText =
    document.getElementById("userMessage").value;
}

/* Wax seal */
function setSeal(seal) {
  document.getElementById("sealDisplay").innerText = seal;
}

/* Countdown */
const target = new Date("February 14, 2026 00:00:00").getTime();
setInterval(() => {
  const now = Date.now();
  const d = target - now;
  if (d <= 0) {
    document.getElementById("countdown").innerText = "💘 Happy Valentine’s Day!";
    return;
  }
  const days = Math.floor(d / (1000*60*60*24));
  document.getElementById("countdown").innerText =
    `${days} days until Valentine’s Day`;
}, 1000);

/* Piano music (simple) */
let audioCtx, playing=false;
function toggleMusic() {
  if (!playing) {
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    const osc = audioCtx.createOscillator();
    const gain = audioCtx.createGain();
    osc.type = "sine";
    osc.frequency.value = 440;
    gain.gain.value = 0.05;
    osc.connect(gain).connect(audioCtx.destination);
    osc.start();
    playing = osc;
  } else {
    playing.stop();
    playing = false;
  }
}

/* Poem */
const poems = [
  "Two hearts, one quiet dream,\nHeld gently between every moment.",
  "Love is not loud,\nIt’s the warmth that never leaves.",
  "In every place we’ve been,\nYou are my favorite memory."
];
function generatePoem() {
  document.getElementById("poem").innerText =
    poems[Math.floor(Math.random()*poems.length)];
}

/* Gallery */
function loadImages(e) {
  const g = document.getElementById("gallery");
  for (const file of e.target.files) {
    const img = document.createElement("img");
    img.src = URL.createObjectURL(file);
    g.appendChild(img);
  }
}
function setBorder(type) {
  const g = document.getElementById("gallery");
  g.className = "gallery border-" + type;
}

/* Map pins */
const map = document.getElementById("map");
map.addEventListener("click", e => {
  const pin = document.createElement("div");
  pin.className = "pin";
  pin.innerText = "📍";
  pin.style.left = e.offsetX + "px";
  pin.style.top = e.offsetY + "px";
  map.appendChild(pin);
});
</script>

</body>
</html>
