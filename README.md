# Game-1
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ROBLOX CTA SHORT MODE</title>

<style>
body {
  margin: 0;
  background: #0b0b0b;
  font-family: Arial, sans-serif;
  color: white;
  text-align: center;
}

#container {
  height: 100vh;
  display: flex;
  flex-direction: column;
}

h1 {
  margin: 10px 0;
  font-size: 22px;
}

#hud {
  display: flex;
  justify-content: space-around;
  margin: 10px 0;
}

.box {
  background: #1f1f1f;
  padding: 8px 15px;
  border-radius: 10px;
}

#zone {
  margin: auto;
  width: 180px;
  height: 180px;
  border-radius: 50%;
  border: 4px solid lime;
  background: rgba(0,255,0,0.15);
  display: flex;
  align-items: center;
  justify-content: center;
}

#bar {
  width: 80%;
  height: 18px;
  background: #333;
  border-radius: 20px;
  margin: 15px auto;
  overflow: hidden;
}

#progress {
  width: 0%;
  height: 100%;
  background: linear-gradient(90deg, red, orange, yellow, lime);
}

button {
  margin: 10px auto;
  padding: 10px 30px;
  font-size: 16px;
  border: none;
  border-radius: 20px;
  background: lime;
  color: black;
  cursor: pointer;
}
</style>
</head>

<body>
<div id="container">

<h1>CAPTURE THE AREA</h1>

<div id="hud">
  <div class="box">🔴 RED: <span id="red">0%</span></div>
  <div class="box">🔵 BLUE: 0%</div>
  <div class="box">⏱️ <span id="time">30</span>s</div>
</div>

<div id="zone">CAPTURE</div>

<div id="bar">
  <div id="progress"></div>
</div>

<button onclick="startGame()">START</button>

<p style="font-size:12px;opacity:0.6">
Safe Visual – No Copyright
</p>

</div>

<script>
let progress = 0;
let time = 30;
let game;

function startGame() {
  if (game) return;

  game = setInterval(() => {
    if (time > 0 && progress < 100) {
      progress += 3;
      time--;

      document.getElementById("progress").style.width = progress + "%";
      document.getElementById("red").innerText = progress + "%";
      document.getElementById("time").innerText = time;
    } else {
      clearInterval(game);
      document.getElementById("zone").innerText = "RED WIN!";
    }
  }, 300);
}
</script>

</body>
</html>
