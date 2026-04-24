#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>Windham EVSD Turf & Track Sponsorship</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
body {  
  margin: 0;  
  font-family: Arial, sans-serif;  
  background: #0b0b0b;  
  color: white;  
  text-align: center;  
}  
  
/* HEADER */  
header {  
  padding: 25px;  
  background: #000;  
  border-bottom: 3px solid #d4af37;  
}  
  
header h1 {  
  margin: 0;  
  font-size: 28px;  
  color: #d4af37;  
}  
  
header p {  
  margin: 6px 0 0;  
  font-size: 13px;  
  opacity: 0.8;  
}  
  
/* PROGRESS BAR */  
#progress-container {  
  width: 80%;  
  margin: 20px auto;  
  background: #222;  
  border-radius: 10px;  
  overflow: hidden;  
  border: 1px solid #d4af37;  
}  
  
#progress-bar {  
  width: 32%;  
  height: 20px;  
  background: #d4af37;  
}  
  
/* FIELD */  
#field {  
  display: grid;  
  grid-template-columns: repeat(12, 1fr);  
  gap: 4px;  
  padding: 20px;  
  max-width: 1000px;  
  margin: auto;  
  background: linear-gradient(#1b5e20, #145a1f);  
  border: 3px solid #d4af37;  
  border-radius: 10px;  
}  
  
/* ZONES */  
.zone {  
  min-height: 45px;  
  font-size: 10px;  
  display: flex;  
  align-items: center;  
  justify-content: center;  
  cursor: pointer;  
  word-wrap: break-word;  
  border: 1px solid rgba(212,175,55,0.3);  
  transition: 0.2s;  
}  
  
.zone:hover {  
  transform: scale(1.05);  
}  
  
.available {  
  background: rgba(212,175,55,0.25);  
}  
  
.basic {  
  background: #d4af37;  
  color: black;  
}  
  
.premium {  
  background: #8c6b1a;  
  color: white;  
}  
  
.legacy {  
  background: #000;  
  color: #d4af37;  
  border: 2px solid #d4af37;  
}  
  
/* LEGEND */  
#legend {  
  margin: 20px;  
  font-size: 12px;  
}  
  
.legend-box {  
  display: inline-block;  
  padding: 6px 10px;  
  margin: 4px;  
  border-radius: 5px;  
}  
  
.footer {  
  margin: 30px;  
  font-size: 12px;  
  opacity: 0.7;  
}  
</style>  
</head>  
  
<body>  
  
<header>  
  <h1>🏟️ Windham EVSD Turf & Track Project</h1>  
  <p>Support Windham Athletics by sponsoring a section of our future field</p>  
</header>  
  
<div id="progress-container">  
  <div id="progress-bar"></div>  
</div>  
<p style="font-size:12px;">$480,000 / $1,500,000 Raised</p>  
  
<div id="field"></div>  
  
<div id="legend">  
  <div class="legend-box" style="background:#d4af37; color:black;">Basic Sponsor</div>  
  <div class="legend-box" style="background:#8c6b1a;">Premium Sponsor</div>  
  <div class="legend-box" style="background:#000; color:#d4af37; border:1px solid #d4af37;">Legacy Sponsor</div>  
</div>  
  
<div class="footer">  
Windham Exempted Village Schools • Athletics Turf Project • Every section represents community support  
</div>  
  
<script>  
  
const ROWS = 10;  
const COLS = 12;  
  
const field = document.getElementById("field");  
  
for (let i = 0; i < ROWS * COLS; i++) {  
  
  const zone = document.createElement("div");  
  zone.classList.add("zone", "available");  
  zone.innerText = "AVAILABLE";  
  
  zone.onclick = function () {  
  
    let name = prompt("Enter sponsor/business name:");  
    if (!name) return;  
  
    let level = prompt("Level: basic / premium / legacy");  
  
    zone.innerText = name;  
  
    zone.className = "zone";  
  
    if (level === "premium") zone.classList.add("premium");  
    else if (level === "legacy") zone.classList.add("legacy");  
    else zone.classList.add("basic");  
  };  
  
  field.appendChild(zone);  
}  
  
</script>  
  
</body>  
</html>  
