# Nasa-waste-reuse-recycle-prototype
Mars waste recycle 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mars Waste Recycler</title>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #0b0b12 0%, #1a1a2e 50%, #16213e 100%);
  color: white;
  text-align: center;
  overflow-x: hidden;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
}

h1 {
  font-size: 2.8rem;
  margin: 15px 0;
  text-shadow: 0 0 10px #00ff88, 0 0 20px #00ff88;
  letter-spacing: 1px;
  background: linear-gradient(to right, #00ff88, #00ccff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  position: relative;
}

h1::after {
  content: "♻";
  position: absolute;
  right: -40px;
  top: 0;
  font-size: 2.5rem;
  text-shadow: 0 0 10px #00ff88;
}

.game-container {
  position: relative;
  width: 900px;
  max-width: 95vw;
  margin: 0 auto;
}

#gameCanvas {
  display: block;
  margin: 20px auto;
  background: radial-gradient(circle at center, #1e0a15 0%, #15060a 70%);
  border: 3px solid #00ff88;
  border-radius: 12px;
  box-shadow: 0 0 20px rgba(0, 255, 136, 0.3);
}

.hud-container {
  display: flex;
  justify-content: space-between;
  width: 900px;
  max-width: 95vw;
  margin: 0 auto 15px;
  background: rgba(0, 20, 30, 0.7);
  padding: 15px;
  border-radius: 10px;
  border: 1px solid rgba(0, 255, 136, 0.3);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
}

.hud-section {
  flex: 1;
  padding: 0 10px;
}

.hud-title {
  font-size: 1rem;
  margin-bottom: 8px;
  color: #00ccff;
  font-weight: bold;
}

#score {
  font-size: 1.8rem;
  font-weight: bold;
  color: #00ff88;
  text-shadow: 0 0 5px rgba(0, 255, 136, 0.7);
}

.inventory {
  display: flex;
  justify-content: space-around;
  margin-top: 5px;
}

.inventory-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.inventory-icon {
  width: 30px;
  height: 30px;
  margin-bottom: 5px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.2rem;
}

.plastic-icon {
  background: rgba(0, 200, 255, 0.3);
  border: 1px solid #00c8ff;
}

.metal-icon {
  background: rgba(200, 200, 200, 0.3);
  border: 1px solid #c8c8c8;
}

.cloth-icon {
  background: rgba(255, 100, 200, 0.3);
  border: 1px solid #ff64c8;
}

.inventory-count {
  font-size: 1.2rem;
  font-weight: bold;
}

.energy-container {
  width: 100%;
  margin: 10px 0;
}

.energy-bar {
  width: 100%;
  height: 20px;
  background: rgba(50, 50, 50, 0.7);
  border-radius: 10px;
  margin: 8px auto;
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, 0.2);
  position: relative;
}

.energy-fill {
  height: 100%;
  width: 100%;
  background: linear-gradient(90deg, #ff3300 0%, #ff9900 50%, #00ff88 100%);
  transition: width 0.3s ease;
  border-radius: 10px;
}

.energy-text {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
  font-weight: bold;
  text-shadow: 0 0 3px black;
}

.controls {
  margin-top: 20px;
  background: rgba(0, 20, 30, 0.7);
  padding: 15px;
  border-radius: 10px;
  border: 1px solid rgba(0, 255, 136, 0.3);
  width: 900px;
  max-width: 95vw;
}

.controls h2 {
  color: #00ccff;
  margin-bottom: 10px;
  font-size: 1.3rem;
}

.control-group {
  display: flex;
  justify-content: space-around;
  flex-wrap: wrap;
  margin-top: 10px;
}

.control-item {
  margin: 5px 15px;
}

.control-key {
  display: inline-block;
  background: rgba(0, 50, 80, 0.8);
  padding: 5px 10px;
  border-radius: 5px;
  border: 1px solid #00ccff;
  min-width: 30px;
  text-align: center;
  margin-right: 5px;
}

.game-message {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background: rgba(0, 0, 0, 0.8);
  padding: 20px 40px;
  border-radius: 10px;
  border: 2px solid #00ff88;
  font-size: 1.5rem;
  color: #00ff88;
  text-align: center;
  z-index: 10;
  display: none;
  box-shadow: 0 0 20px rgba(0, 255, 136, 0.5);
}

#startScreen {
  display: flex;
  flex-direction: column;
  align-items: center;
}

#startScreen h2 {
  margin-bottom: 20px;
  font-size: 2rem;
  color: #00ff88;
}

.start-button {
  background: linear-gradient(to bottom, #00cc66, #00994c);
  border: none;
  color: white;
  padding: 12px 30px;
  font-size: 1.2rem;
  border-radius: 30px;
  cursor: pointer;
  margin-top: 20px;
  transition: all 0.3s;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
}

.start-button:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
  background: linear-gradient(to bottom, #00dd77, #00aa55);
}

.mars-surface {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 80px;
  background: linear-gradient(to top, #8b4513 0%, #a0522d 100%);
  border-radius: 0 0 10px 10px;
  z-index: 1;
}

.star {
  position: absolute;
  background: white;
  border-radius: 50%;
  animation: twinkle 3s infinite alternate;
}

@keyframes twinkle {
  0% { opacity: 0.3; }
  100% { opacity: 1; }
}

@keyframes pulse {
  0% { transform: scale(1); }
  50% { transform: scale(1.05); }
  100% { transform: scale(1); }
}

.pulse {
  animation: pulse 1.5s infinite;
}

@media (max-width: 768px) {
  h1 {
    font-size: 2rem;
  }
  
  .hud-container {
    flex-direction: column;
  }
  
  .hud-section {
    margin-bottom: 15px;
  }
  
  .controls {
    font-size: 0.9rem;
  }
  
  .control-group {
    flex-direction: column;
    align-items: center;
  }
  
  .control-item {
    margin: 8px 0;
  }
}
</style>
</head>
<body>
  <h1>Mars Waste Recycler</h1>
  
  <div class="game-container">
    <div class="mars-surface"></div>
    <canvas id="gameCanvas" width="900" height="500"></canvas>
    
    <div id="startScreen" class="game-message">
      <h2>Mars Waste Recycler</h2>
      <p>Collect waste materials and recycle them for points!</p>
      <p>Keep your energy level above zero.</p>
      <button class="start-button" id="startButton">Start Mission</button>
    </div>
    
    <div id="gameOver" class="game-message">
      <h2>Mission Failed</h2>
      <p>Your rover ran out of energy!</p>
      <p id="finalScore">Final Score: 0</p>
      <button class="start-button" id="restartButton">Try Again</button>
    </div>
  </div>
  
  <div class="hud-container">
    <div class="hud-section">
      <div class="hud-title">MISSION SCORE</div>
      <div id="score">0</div>
    </div>
    
    <div class="hud-section">
      <div class="hud-title">ROVER ENERGY</div>
      <div class="energy-container">
        <div class="energy-bar">
          <div id="energy" class="energy-fill"></div>
          <div class="energy-text" id="energyText">100%</div>
        </div>
      </div>
    </div>
    
    <div class="hud-section">
      <div class="hud-title">INVENTORY</div>
      <div class="inventory">
        <div class="inventory-item">
          <div class="inventory-icon plastic-icon">♻</div>
          <div id="plasticCount" class="inventory-count">0</div>
        </div>
        <div class="inventory-item">
          <div class="inventory-icon metal-icon">⚙️</div>
          <div id="metalCount" class="inventory-count">0</div>
        </div>
        <div class="inventory-item">
          <div class="inventory-icon cloth-icon">👕</div>
          <div id="clothCount" class="inventory-count">0</div>
        </div>
      </div>
    </div>
  </div>
  
  <div class="controls">
    <h2>CONTROLS</h2>
    <div class="control-group">
      <div class="control-item">
        <span class="control-key">W</span> / <span class="control-key">↑</span> Move Up
      </div>
      <div class="control-item">
        <span class="control-key">S</span> / <span class="control-key">↓</span> Move Down
      </div>
      <div class="control-item">
        <span class="control-key">A</span> / <span class="control-key">←</span> Move Left
      </div>
      <div class="control-item">
        <span class="control-key">D</span> / <span class="control-key">→</span> Move Right
      </div>
      <div class="control-item">
        <span class="control-key">E</span> Recycle at Station
      </div>
    </div>
  </div>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const W = canvas.width, H = canvas.height;

// Game state
let gameActive = false;
let score = 0;
let energy = 100;
let inventory = {plastic:0, metal:0, cloth:0};
let pickupFlash = [];
let stars = [];

// Rover
const rover = {
  x:450, y:400, size:30, angle:0, speed:3,
  color: "#FFD700", // Gold color
  shadowColor: "rgba(0,0,0,0.3)"
};

// Recycler
const recycler = {
  x:750, y:50, w:100, h:100,
  color: "rgba(0,255,255,0.2)",
  borderColor: "#00FFFF"
};

// Waste Items
let wasteItems = [];
const wasteTypes = [
  {type: "plastic", color: "#00C8FF", value: 10, symbol: "♻"},
  {type: "metal", color: "#C8C8C8", value: 15, symbol: "⚙️"},
  {type: "cloth", color: "#FF64C8", value: 8, symbol: "👕"}
];

// Create stars for background
function createStars() {
  stars = [];
  for (let i = 0; i < 100; i++) {
    stars.push({
      x: Math.random() * W,
      y: Math.random() * H,
      size: Math.random() * 2 + 0.5,
      opacity: Math.random() * 0.7 + 0.3
    });
  }
}

// Draw stars
function drawStars() {
  stars.forEach(star => {
    ctx.save();
    ctx.globalAlpha = star.opacity;
    ctx.fillStyle = "white";
    ctx.beginPath();
    ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  });
}

// Initialize game
function initGame() {
  gameActive = true;
  score = 0;
  energy = 100;
  inventory = {plastic:0, metal:0, cloth:0};
  wasteItems = [];
  pickupFlash = [];
  
  // Create background stars
  createStars();
  
  // Start waste spawning
  setInterval(spawnWaste, 2000);
  
  // Start game loop
  loop();
}

// Spawn waste items
function spawnWaste() {
  if (!gameActive) return;
  
  if (wasteItems.length < 15) {
    const wasteType = wasteTypes[Math.floor(Math.random() * wasteTypes.length)];
    wasteItems.push({
      x: Math.random() * 800 + 50,
      y: Math.random() * 350 + 100,
      size: 25,
      type: wasteType.type,
      color: wasteType.color,
      symbol: wasteType.symbol,
      value: wasteType.value,
      rotation: Math.random() * Math.PI * 2,
      rotationSpeed: (Math.random() - 0.5) * 0.05
    });
  }
}

// Draw rover
function drawRover() {
  ctx.save();
  ctx.translate(rover.x, rover.y);
  ctx.rotate(rover.angle);
  
  // Rover body
  ctx.fillStyle = rover.color;
  ctx.beginPath();
  ctx.roundRect(-15, -15, 30, 30, 5);
  ctx.fill();
  
  // Rover details
  ctx.fillStyle = "#333";
  ctx.fillRect(-10, -5, 20, 10);
  
  // Rover lights
  ctx.fillStyle = energy > 20 ? "#00FF00" : "#FF0000";
  ctx.beginPath();
  ctx.arc(0, -10, 3, 0, Math.PI * 2);
  ctx.fill();
  
  ctx.restore();
  
  // Rover shadow
  ctx.save();
  ctx.fillStyle = rover.shadowColor;
  ctx.beginPath();
  ctx.ellipse(rover.x, rover.y + 20, 15, 6, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

// Draw waste items
function drawWaste() {
  wasteItems.forEach(item => {
    ctx.save();
    ctx.translate(item.x, item.y);
    ctx.rotate(item.rotation);
    
    // Waste item background
    ctx.fillStyle = item.color;
    ctx.globalAlpha = 0.7;
    ctx.beginPath();
    ctx.arc(0, 0, item.size, 0, Math.PI * 2);
    ctx.fill();
    
    // Waste symbol
    ctx.globalAlpha = 1;
    ctx.fillStyle = "white";
    ctx.font = "16px Arial";
    ctx.textAlign = "center";
    ctx.textBaseline = "middle";
    ctx.fillText(item.symbol, 0, 0);
    
    ctx.restore();
    
    // Update rotation
    item.rotation += item.rotationSpeed;
  });
  
  // Draw pickup effects
  pickupFlash.forEach((f, index) => {
    ctx.save();
    ctx.globalAlpha = 1 - f.t;
    ctx.fillStyle = f.color || 'white';
    ctx.font = `bold ${20 + f.t * 10}px sans-serif`;
    ctx.textAlign = "center";
    ctx.fillText('+' + f.text, f.x, f.y - f.offset);
    ctx.restore();
    
    f.t += 0.02;
    f.offset += 0.8;
    
    if (f.t >= 1) {
      pickupFlash.splice(index, 1);
    }
  });
}

// Draw recycler station
function drawRecycler() {
  // Recycler background
  ctx.fillStyle = recycler.color;
  ctx.beginPath();
  ctx.roundRect(recycler.x, recycler.y, recycler.w, recycler.h, 10);
  ctx.fill();
  
  // Recycler border
  ctx.strokeStyle = recycler.borderColor;
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.roundRect(recycler.x, recycler.y, recycler.w, recycler.h, 10);
  ctx.stroke();
  
  // Recycler symbol
  ctx.fillStyle = "white";
  ctx.font = "bold 20px sans-serif";
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";
  ctx.fillText("♻", recycler.x + recycler.w/2, recycler.y + recycler.h/2 - 10);
  
  // Recycler label
  ctx.font = "14px sans-serif";
  ctx.fillText("Recycler", recycler.x + recycler.w/2, recycler.y + recycler.h/2 + 15);
  
  // Draw recycling animation if player is nearby
  const dx = rover.x - (recycler.x + recycler.w/2);
  const dy = rover.y - (recycler.y + recycler.h/2);
  if (Math.hypot(dx, dy) < 80) {
    ctx.save();
    ctx.translate(recycler.x + recycler.w/2, recycler.y + recycler.h/2);
    
    // Pulsing effect
    const pulseSize = 10 + Math.sin(Date.now() / 200) * 5;
    
    ctx.strokeStyle = "#00FF88";
    ctx.lineWidth = 2;
    ctx.setLineDash([5, 5]);
    ctx.beginPath();
    ctx.arc(0, 0, recycler.w/2 + pulseSize, 0, Math.PI * 2);
    ctx.stroke();
    
    ctx.restore();
  }
}

// Update HUD
function updateHUD() {
  document.getElementById("score").textContent = score;
  document.getElementById("plasticCount").textContent = inventory.plastic;
  document.getElementById("metalCount").textContent = inventory.metal;
  document.getElementById("clothCount").textContent = inventory.cloth;
  
  const energyPercent = Math.max(0, energy);
  document.getElementById("energy").style.width = energyPercent + "%";
  document.getElementById("energyText").textContent = Math.round(energyPercent) + "%";
  
  // Change energy bar color based on level
  if (energy > 70) {
    document.getElementById("energy").style.background = "linear-gradient(90deg, #00ff88 0%, #00ccff 100%)";
  } else if (energy > 30) {
    document.getElementById("energy").style.background = "linear-gradient(90deg, #ff9900 0%, #ffcc00 100%)";
  } else {
    document.getElementById("energy").style.background = "linear-gradient(90deg, #ff3300 0%, #ff6600 100%)";
    document.getElementById("energy").classList.add("pulse");
  }
}

// Collect waste
function collectWaste() {
  for (let i = wasteItems.length - 1; i >= 0; i--) {
    const item = wasteItems[i];
    const dx = rover.x - item.x;
    const dy = rover.y - item.y;
    
    if (Math.hypot(dx, dy) < rover.size + item.size) {
      inventory[item.type]++;
      score += 5;
      energy = Math.min(100, energy + 5);
      
      pickupFlash.push({
        x: rover.x,
        y: rover.y,
        t: 0,
        text: item.type.toUpperCase(),
        color: item.color,
        offset: 0
      });
      
      wasteItems.splice(i, 1);
    }
  }
}

// Check recycler interaction
function checkRecycler() {
  const dx = rover.x - (recycler.x + recycler.w/2);
  const dy = rover.y - (recycler.y + recycler.h/2);
  
  if (Math.hypot(dx, dy) < 60 && keys['e']) {
    let recycled = false;
    
    if (inventory.plastic > 0) {
      score += inventory.plastic * 10;
      recycled = true;
    }
    if (inventory.metal > 0) {
      score += inventory.metal * 15;
      recycled = true;
    }
    if (inventory.cloth > 0) {
      score += inventory.cloth * 8;
      recycled = true;
    }
    
    if (recycled) {
      energy = Math.min(100, energy + 20);
      pickupFlash.push({
        x: recycler.x + recycler.w/2,
        y: recycler.y + recycler.h/2,
        t: 0,
        text: 'RECYCLED!',
        color: '#00FF88',
        offset: 0
      });
      
      inventory = {plastic:0, metal:0, cloth:0};
    }
  }
}

// Game over
function gameOver() {
  gameActive = false;
  document.getElementById("finalScore").textContent = `Final Score: ${score}`;
  document.getElementById("gameOver").style.display = "block";
}

// Controls
let keys = {};
window.addEventListener('keydown', e => {
  keys[e.key.toLowerCase()] = true;
});

window.addEventListener('keyup', e => {
  keys[e.key.toLowerCase()] = false;
});

// Game loop
function loop() {
  if (!gameActive) return;
  
  // Clear canvas with a space-like gradient
  const gradient = ctx.createRadialGradient(W/2, H/2, 0, W/2, H/2, Math.max(W, H)/2);
  gradient.addColorStop(0, '#0b0b12');
  gradient.addColorStop(1, '#1a1a2e');
  ctx.fillStyle = gradient;
  ctx.fillRect(0, 0, W, H);
  
  // Draw stars
  drawStars();
  
  // Handle movement
  let dx = 0, dy = 0;
  if (keys['arrowup'] || keys['w']) dy = -1;
  if (keys['arrowdown'] || keys['s']) dy = 1;
  if (keys['arrowleft'] || keys['a']) dx = -1;
  if (keys['arrowright'] || keys['d']) dx = 1;
  
  if (dx || dy) {
    const len = Math.hypot(dx, dy);
    dx /= len;
    dy /= len;
    
    rover.x += dx * rover.speed;
    rover.y += dy * rover.speed;
    rover.angle = Math.atan2(dy, dx);
    
    energy = Math.max(0, energy - 0.05);
    
    if (energy <= 0) {
      gameOver();
    }
  }
  
  // Keep rover in bounds
  rover.x = Math.max(rover.size, Math.min(W - rover.size, rover.x));
  rover.y = Math.max(rover.size, Math.min(H - rover.size, rover.y));
  
  // Game logic
  collectWaste();
  checkRecycler();
  
  // Drawing
  drawWaste();
  drawRecycler();
  drawRover();
  updateHUD();
  
  requestAnimationFrame(loop);
}

// Start game when button is clicked
document.getElementById("startButton").addEventListener("click", function() {
  document.getElementById("startScreen").style.display = "none";
  initGame();
});

// Restart game
document.getElementById("restartButton").addEventListener("click", function() {
  document.getElementById("gameOver").style.display = "none";
  initGame();
});

// Show start screen initially
document.getElementById("startScreen").style.display = "block";
</script>
</body>
</html>
