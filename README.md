<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Mini Subway Runner</title>
  <style>
    body {
      margin: 0;
      text-align: center;
      background: #111;
      color: white;
      font-family: Arial, sans-serif;
    }
    canvas {
      background: #333;
      display: block;
      margin: 20px auto;
      border: 2px solid white;
    }
  </style>
</head>
<body>

<h2>Mini Subway Runner</h2>
<p>⬅️ ➡️ Move | ⬆️ Jump</p>
<canvas id="game" width="400" height="600"></canvas>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let player = {
  x: 180,
  y: 500,
  w: 40,
  h: 40,
  dy: 0,
  jumping: false
};

let obstacles = [];
let score = 0;
let speed = 4;
let gameOver = false;

// Controls
document.addEventListener("keydown", e => {
  if (e.key === "ArrowLeft" && player.x > 20) player.x -= 120;
  if (e.key === "ArrowRight" && player.x < 260) player.x += 120;
  if (e.key === "ArrowUp" && !player.jumping) {
    player.dy = -12;
    player.jumping = true;
  }
});

// Player physics
function updatePlayer() {
  player.y += player.dy;
  player.dy += 0.6;
  if (player.y >= 500) {
    player.y = 500;
    player.dy = 0;
    player.jumping = false;
  }
}

// Obstacles
function spawnObstacle() {
  const lane = Math.floor(Math.random() * 3) * 120 + 20;
  obstacles.push({ x: lane, y: -40, w: 60, h: 40 });
}

function updateObstacles() {
  obstacles.forEach(o => o.y += speed);
  obstacles = obstacles.filter(o => o.y < 600);

  obstacles.forEach(o => {
    if (
      player.x < o.x + o.w &&
      player.x + player.w > o.x &&
      player.y < o.y + o.h &&
      player.y + player.h > o.y
    ) {
      gameOver = true;
    }
  });
}

// Draw
function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  ctx.fillStyle = "cyan";
  ctx.fillRect(player.x, player.y, player.w, player.h);

  ctx.fillStyle = "red";
  obstacles.forEach(o => ctx.fillRect(o.x, o.y, o.w, o.h));

  ctx.fillStyle = "white";
  ctx.fillText("Score: " + score, 10, 20);
}

// Game loop
function loop() {
  if (gameOver) {
    ctx.font = "30px Arial";
    ctx.fillText("GAME OVER", 90, 300);
    ctx.fillText("Score: " + score, 110, 340);
    return;
  }

  updatePlayer();
  updateObstacles();
  draw();
  score++;
  requestAnimationFrame(loop);
}

setInterval(spawnObstacle, 1200);
loop();
</script>

</body>
</html>
