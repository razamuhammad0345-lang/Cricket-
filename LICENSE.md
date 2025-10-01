cricket-scoreboard/        <- GitHub repo root
  ├─ index.html
  ├─ style.css
  ├─ script.js
  ├─ data.json
  └─ README.md 

  <!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Cricket Scoreboard Overlay</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div id="overlay">
    <div class="team left">
      <div class="team-name" id="teamA-name">Team A</div>
      <div class="score" id="teamA-score">0/0</div>
      <div class="overs" id="teamA-overs">0.0</div>
    </div>

    <div class="center">
      <div class="status" id="match-status">Match not started</div>
      <div class="inning" id="inning">Innings: -</div>
    </div>

    <div class="team right">
      <div class="team-name" id="teamB-name">Team B</div>
      <div class="score" id="teamB-score">0/0</div>
      <div class="overs" id="teamB-overs">0.0</div>
    </div>
  </div>

  <script src="script.js"></script>
</body>
</html>
