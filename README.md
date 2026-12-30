
<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>WILDSHROUD</title>
<style>
body {
  margin: 0;
  background: #14251b;
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
}
main {
  max-width: 420px;
  margin: 50px auto;
  padding: 20px;
}
h1 { letter-spacing: 5px; }
input, select, button {
  width: 100%;
  padding: 13px;
  margin: 7px 0;
  border-radius: 9px;
  border: 1px solid #8da78b;
  font-size: 16px;
  box-sizing: border-box;
}
button {
  background: #b9d6a4;
  color: #14251b;
  font-weight: bold;
}
#forest {
  display: none;
  min-height: 65vh;
  background:
    linear-gradient(180deg, #789078, #294c32 55%, #14251b);
  padding: 20px;
}
.tree { font-size: 65px; }
</style>
</head>
<body>

<main id="menu">
  <h1>WILDSHROUD</h1>
  <p>SURVIVE THE UNKNOWN</p>

  <select id="language" onchange="changeLanguage()">
    <option value="sv">Svenska</option>
    <option value="en">English</option>
  </select>

  <input id="name" maxlength="16"
    placeholder="Välj spelarnamn">

  <button id="start" onclick="startGame()">
    Börja spela
  </button>

  <button id="multi" onclick="showMultiplayer()">
    Multiplayer
  </button>

  <div id="multiplayer" hidden>
    <input id="room" placeholder="Rumskod">
    <button onclick="createRoom()">Skapa rum</button>
    <button onclick="joinRoom()">Gå med i rum</button>
  </div>

  <p id="message"></p>
</main>

<div id="forest">
  <h2 id="welcome"></h2>
  <div class="tree">🌲 🌲 🌲</div>
  <p>🌳 Du befinner dig i skogen.</p>
  <p>Utforska vildmarken!</p>
  <button onclick="backToMenu()">Meny</button>
</div>

<script>
let language = "sv";
let playerName = "";

const text = {
 sv: {
  start: "Börja spela",
  multi: "Multiplayer",
  placeholder: "Välj spelarnamn",
  welcome: "Välkommen till skogen, ",
  need: "Skriv ett namn först!",
  taken: "Namnet används redan på denna enhet!",
  room: "Rumskod skapad: ",
  join: "Rumskod sparad. Online-server saknas ännu.",
  invalid: "Använd 3–16 bokstäver, siffror eller _."
 },
 en: {
  start: "Start playing",
  multi: "Multiplayer",
  placeholder: "Choose player name",
  welcome: "Welcome to the forest, ",
  need: "Enter a name first!",
  taken: "That name is already used on this device!",
  room: "Room code created: ",
  join: "Room code saved. An online server is not connected yet.",
  invalid: "Use 3–16 letters, numbers or _."
 }
};

function changeLanguage() {
 language = document.getElementById("language").value;
 document.getElementById("start").textContent = text[language].start;
 document.getElementById("multi").textContent = text[language].multi;
 document.getElementById("name").placeholder = text[language].placeholder;
}

function checkName() {
 let name = document.getElementById("name").value.trim();
 let names = JSON.parse(localStorage.getItem("wildshroudNames") || "[]");

 if (!name) {
  message(text[language].need);
  return false;
 }

 if (!/^[A-Za-z0-9_]{3,16}$/.test(name)) {
  message(text[language].invalid);
  return false;
 }

 if (names.some(n => n.toLowerCase() === name.toLowerCase())) {
  message(text[language].taken);
  return false;
 }

 names.push(name);
 localStorage.setItem("wildshroudNames", JSON.stringify(names));
 playerName = name;
 return true;
}

function message(value) {
 document.getElementById("message").textContent = value;
}

function startGame() {
 if (!checkName()) return;

 document.getElementById("menu").style.display = "none";
 document.getElementById("forest").style.display = "block";
 document.getElementById("welcome").textContent =
  text[language].welcome + playerName;
}

function showMultiplayer() {
 document.getElementById("multiplayer").hidden =
  !document.getElementById("multiplayer").hidden;
}

function createRoom() {
 if (!checkName()) return;
 let code = Math.random().toString(36).substring(2, 8).toUpperCase();
 document.getElementById("room").value = code;
 message(text[language].room + code);
}

function joinRoom() {
 if (!checkName()) return;
 if (!document.getElementById("room").value.trim()) {
  message(text[language].need);
  return;
 }
 message(text[language].join);
}

function backToMenu() {
 document.getElementById("forest").style.display = "none";
 document.getElementById("menu").style.display = "block";
}
</script>
</body>
</html>
