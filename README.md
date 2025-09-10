<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Horror Police Car Game - Guitar Beat</title>
<style>
  body { margin: 0; overflow: hidden; background: #000; }
  canvas { display: block; margin: auto; touch-action: none; }
  #restartBtn {
    position: absolute;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    padding: 12px 24px; font-size: 18px;
    border: none; border-radius: 8px;
    background: red; color: white;
    display: none; cursor: pointer;
  }
</style>
</head>
<body>
<canvas id="gameCanvas" width="400" height="600"></canvas>
<button id="restartBtn">Restart Game</button>

<!-- Guitar + Beat Background Music & Crash Sound -->
<audio id="bgMusic" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3" loop autoplay></audio>
<audio id="crashSound" src="https://www.soundjay.com/button/beep-07.wav"></audio>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const restartBtn = document.getElementById("restartBtn");
const bgMusic = document.getElementById("bgMusic");
const crashSound = document.getElementById("crashSound");

let crashSoundPlayed = false;

// ✅ Player Car
const policeCarImg = new Image();
policeCarImg.src = "https://i.postimg.cc/V69xywZv/1000008591-removebg-preview-2-1.png";

// ✅ Traffic/Obstacle Car
const vehicleImg = new Image();
vehicleImg.src = "https://i.postimg.cc/QNR9rxRp/pngtree-car-top-view-silver-gradient-png-image-6679319.png";

// ✅ Road Image
const roadImg = new Image();
roadImg.src = "https://i.postimg.cc/tgH50M3k/empty-highway-asphalt-road-texture-260nw-2353728737.jpg";

let car, obstacles, roadLines, gameOver, score, level, speed;
let keys = {};
let carReady = false;
let roadY = 0;

// ✅ Initialize Car
policeCarImg.onload = () => {
  const aspect = policeCarImg.height / policeCarImg.width;
  const width = 60;
  const height = width * aspect;
  car = { x: 170, y: 480, width, height, speed: 5 };
  carReady = true;
  initGame();
};

function initGame() {
  obstacles = [];
  roadLines = [];
  gameOver = false;
  score = 0;
  level = 1;
  speed = 5;
  roadY = 0;
  crashSoundPlayed = false;
  restartBtn.style.display = "none";
  keys = {};
  bgMusic.currentTime = 0;
  bgMusic.play();
  bgMusic.playbackRate = 1; // normal speed
  if (carReady) gameLoop();
}

// ✅ Draw Scrolling Road
function drawRoad() {
  roadY += speed;
  if (roadY >= canvas.height) roadY = 0;
  ctx.drawImage(roadImg, 0, roadY - canvas.height, canvas.width, canvas.height);
  ctx.drawImage(roadImg, 0, roadY, canvas.width, canvas.height);
}

// ✅ Draw Player Car
function drawCar() {
  const carX = Math.min(Math.max(car.x, 0), canvas.width - car.width);
  ctx.drawImage(policeCarImg, carX, car.y, car.width, car.height);
}

// ✅ Draw Obstacles
function drawObstacles() {
  obstacles.forEach(ob => ctx.drawImage(ob.img, ob.x, ob.y, ob.width, ob.height));
}

function updateObstacles() {
  obstacles.forEach(ob => ob.y += speed);
  if (obstacles.length === 0 || obstacles[obstacles.length - 1].y > 150) {
    const xPos = Math.floor(Math.random() * (canvas.width - 60));
    const width = 55, height = 95;
    obstacles.push({ x: xPos, y: -height, width, height, img: vehicleImg });
  }
  obstacles = obstacles.filter(ob => ob.y < canvas.height);
}

// ✅ Road Lines
function drawRoadLines() {
  ctx.strokeStyle = "white";
  ctx.lineWidth = 4;
  roadLines.forEach(line => {
    ctx.beginPath();
    ctx.moveTo(line.x, line.y);
    ctx.lineTo(line.x, line.y + line.length);
    ctx.stroke();
  });
}

function updateRoadLines() {
  roadLines.forEach(line => line.y += speed);
  if (roadLines.length === 0 || roadLines[roadLines.length - 1].y > 40) {
    roadLines.push({ x: canvas.width / 2, y: -40, length: 40 });
  }
  roadLines = roadLines.filter(line => line.y < canvas.height);
}

// ✅ Collision Detection
function checkCollision() {
  obstacles.forEach(ob => {
    if (car.x < ob.x + ob.width &&
        car.x + car.width > ob.x &&
        car.y < ob.y + ob.height &&
        car.y + car.height > ob.y) gameOver = true;
  });
}

// ✅ Score
function drawScore() {
  ctx.fillStyle = "white";
  ctx.font = "20px Arial";
  ctx.fillText("Score: " + score, 10, 20);
  ctx.fillText("Level: " + level, 300, 20);
}

// ✅ Controls
function handleControls() {
  if (keys["ArrowLeft"] && car.x > 0) car.x -= car.speed;
  if (keys["ArrowRight"] && car.x + car.width < canvas.width) car.x += car.speed;
}

// ✅ Game Loop
function gameLoop() {
  ctx.fillStyle = "#000";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  drawRoad();
  updateRoadLines();
  updateObstacles();

  drawRoadLines();
  handleControls();
  drawCar();
  drawObstacles();
  checkCollision();
  drawScore();

  score++;
  if (score % 500 === 0) {
    level++;
    speed++;
    // ✅ Slight suspense effect
    bgMusic.playbackRate = 0.9;
    setTimeout(() => { bgMusic.playbackRate = 1; }, 3000);
  }

  if (!gameOver) {
    requestAnimationFrame(gameLoop);
  } else {
    if (!crashSoundPlayed) {
      bgMusic.pause();
      crashSound.play();
      crashSoundPlayed = true;
    }
    ctx.fillStyle = "red";
    ctx.font = "40px Arial";
    ctx.fillText("Game Over", 100, 250);
    ctx.fillStyle = "white";
    ctx.font = "20px Arial";
    ctx.fillText("Final Score: " + score, 130, 300);
    restartBtn.style.display = "block";
  }
}

// ✅ Event Listeners
document.addEventListener("keydown", e => keys[e.key] = true);
document.addEventListener("keyup", e => keys[e.key] = false);
canvas.addEventListener("touchmove", e => {
  const touchX = e.touches[0].clientX - canvas.getBoundingClientRect().left;
  car.x = touchX - car.width / 2;
  if (car.x < 0) car.x = 0;
  if (car.x + car.width > canvas.width) car.x = canvas.width - car.width;
});
restartBtn.addEventListener("click", initGame);
</script>
</body>
</html>
