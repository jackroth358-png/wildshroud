
<!DOCTYPE html>
<html lang="sv">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>WILDSHROUD</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#14251a;color:white;font-family:Arial;text-align:center}
h1{letter-spacing:5px;margin:18px 0 4px}
p{margin:5px}
#stats{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;padding:12px}
.stat{background:#263e2b;padding:9px 14px;border-radius:10px}
canvas{display:block;width:95%;max-width:700px;margin:10px auto;border:3px solid #718b54;border-radius:12px;background:#315b32;touch-action:none}
button{background:#527b3d;color:white;border:0;border-radius:9px;padding:13px;margin:5px;font-size:16px}
#controls{max-width:330px;margin:10px auto}
#message{min-height:25px;color:#d9e9a5}
</style>
</head>
<body>
<h1>WILDSHROUD</h1>
<p>SURVIVE THE UNKNOWN</p>
<div id="stats">
<div class="stat">❤️ Hälsa: <span id="health">100</span></div>
<div class="stat">🍗 Hunger: <span id="hunger">100</span></div>
<div class="stat">💧 Törst: <span id="thirst">100</span></div>
<div class="stat">🪵 Trä: <span id="wood">0</span></div>
<div class="stat">🫐 Bär: <span id="berries">0</span></div>
</div>
<canvas id="game" width="700" height="450"></canvas>
<div id="message">Utforska skogen och överlev!</div>
<div id="controls">
<div><button data-move="up">⬆️</button></div>
<div>
<button data-move="left">⬅️</button>
<button data-move="down">⬇️</button>
<button data-move="right">➡️</button>
</div>
<button onclick="collect()">Samla nära</button>
<button onclick="eat()">Ät bär</button>
<button onclick="build()">Bygg skydd (5 trä)</button>
<button onclick="drink()">Drick vatten</button>
</div>
<script>
const c=document.getElementById("game");
const ctx=c.getContext("2d");
const player={x:350,y:220};
let wood=0,berries=0,health=100,hunger=100,thirst=100;
let shelter=false;
let trees=[
{x:90,y:90},{x:200,y:120},{x:550,y:90},
{x:620,y:300},{x:120,y:350},{x:480,y:360}
];
let bushes=[{x:270,y:80},{x:580,y:190},{x:250,y:350}];
let rocks=[{x:420,y:120},{x:80,y:250},{x:550,y:390}];
let keys={};
function draw(){
ctx.fillStyle="#315b32";ctx.fillRect(0,0,700,450);
for(let x=0;x<700;x+=50){
for(let y=0;y<450;y+=50){
ctx.fillStyle="#37643a";ctx.fillRect(x+4,y+4,3,3);
}}
ctx.fillStyle="#3485a0";ctx.beginPath();
ctx.ellipse(350,410,100,35,0,0,Math.PI*2);ctx.fill();
trees.forEach(t=>{
ctx.fillStyle="#684329";ctx.fillRect(t.x-7,t.y,14,25);
ctx.fillStyle="#164b27";ctx.beginPath();ctx.arc(t.x,t.y,23,0,7);ctx.fill();
});
bushes.forEach(b=>{
ctx.fillStyle="#276d36";ctx.beginPath();ctx.arc(b.x,b.y,17,0,7);ctx.fill();
ctx.fillStyle="#bd4053";ctx.beginPath();ctx.arc(b.x-5,b.y-4,4,0,7);ctx.arc(b.x+7,b.y+5,4,0,7);ctx.fill();
});
rocks.forEach(r=>{
ctx.fillStyle="#888d87";ctx.beginPath();ctx.arc(r.x,r.y,13,0,7);ctx.fill();
});
if(shelter){
ctx.fillStyle="#91663a";ctx.fillRect(480,250,65,45);
ctx.fillStyle="#573b25";ctx.beginPath();ctx.moveTo(470,250);ctx.lineTo(512,210);ctx.lineTo(555,250);ctx.fill();
}
ctx.fillStyle="#f1c18b";ctx.beginPath();ctx.arc(player.x,player.y,11,0,7);ctx.fill();
ctx.fillStyle="#253d91";ctx.fillRect(player.x-9,player.y+7,18,12);
}
function update(){
let speed=3;
if(keys.up||keys.ArrowUp)player.y-=speed;
if(keys.down||keys.ArrowDown)player.y+=speed;
if(keys.left||keys.ArrowLeft)player.x-=speed;
if(keys.right||keys.ArrowRight)player.x+=speed;
player.x=Math.max(12,Math.min(688,player.x));
player.y=Math.max(12,Math.min(438,player.y));
draw();
requestAnimationFrame(update);
}
document.addEventListener("keydown",e=>keys[e.key]=true);
document.addEventListener("keyup",e=>keys[e.key]=false);
document.querySelectorAll("[data-move]").forEach(btn=>{
let k=btn.dataset.move;
btn.addEventListener("pointerdown",e=>{e.preventDefault();keys[k]=true});
["pointerup","pointerleave","pointercancel"].forEach(ev=>
btn.addEventListener(ev,()=>keys[k]=false));
});
function nearest(list){
return list.find(o=>Math.hypot(o.x-player.x,o.y-player.y)<45);
}
function collect(){
let t=nearest(trees);
let b=nearest(bushes);
let r=nearest(rocks);
if(t){trees.splice(trees.indexOf(t),1);wood+=2;msg("Du samlade 2 trä! 🪵");}
else if(b){bushes.splice(bushes.indexOf(b),1);berries+=2;msg("Du hittade 2 bär! 🫐");}
else if(r){rocks.splice(rocks.indexOf(r),1);msg("Du hittade en sten!");}
else msg("Gå närmare ett träd, en buske eller en sten.");
stats();
}
function eat(){
if(berries>0){berries--;hunger=Math.min(100,hunger+25);msg("Du åt bär!");}
else msg("Du har inga bär.");
stats();
}
function build(){
if(wood>=5&&!shelter){wood-=5;shelter=true;msg("Du byggde ett skydd! 🏕️");}
else if(shelter)msg("Du har redan byggt ett skydd.");
else msg("Du behöver 5 trä.");
stats();draw();
}
function drink(){
if(Math.hypot(player.x-350,player.y-410)<65){
thirst=100;msg("Du drack vatten!");
}else msg("Gå till sjön för att dricka.");
stats();
}
function stats(){
document.getElementById("health").textContent=health;
document.getElementById("hunger").textContent=hunger;
document.getElementById("thirst").textContent=thirst;
document.getElementById("wood").textContent=wood;
document.getElementById("berries").textContent=berries;
}
function msg(s){document.getElementById("message").textContent=s;}
setInterval(()=>{
hunger=Math.max(0,hunger-1);
thirst=Math.max(0,thirst-2);
if(hunger===0||thirst===0)health=Math.max(0,health-1);
if(health===0)msg("Spelet är slut! Ladda om sidan för att börja om.");
stats();
},3000);
draw();update();
</script>
</body>
</html>
