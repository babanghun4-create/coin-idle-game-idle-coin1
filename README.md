<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Coin Idle Game</title>

<style>
:root{
  --bg:#0f172a;
  --card:#1e293b;
  --soft:#334155;
  --accent:#38bdf8;
  --text:#e2e8f0;
}

*{margin:0;box-sizing:border-box;font-family:system-ui;}

body{
  background:var(--bg);
  color:var(--text);
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
}

.app{
  width:360px;
  background:var(--card);
  border-radius:20px;
  padding:20px;
  box-shadow:0 20px 60px rgba(0,0,0,0.5);
}

.header{
  display:flex;
  justify-content:space-between;
  font-size:13px;
  opacity:.7;
}

.coin{
  font-size:40px;
  text-align:center;
  margin:12px 0;
  font-weight:bold;
}

button{
  width:100%;
  padding:12px;
  border:none;
  border-radius:12px;
  margin-top:6px;
  background:var(--soft);
  color:white;
  cursor:pointer;
}

.primary{background:var(--accent);color:black;}

.grid{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:6px;
}

.bar{
  height:6px;
  background:var(--soft);
  border-radius:10px;
  overflow:hidden;
  margin-top:10px;
}

.fill{
  height:100%;
  width:0%;
  background:var(--accent);
}

.info{
  font-size:12px;
  opacity:.7;
  margin-top:6px;
}

.section{
  margin-top:10px;
  font-size:13px;
  opacity:.8;
}

/* POPUP */
.popup{
  display:none;
  position:fixed;
  top:0;left:0;
  width:100%;
  height:100%;
  background:rgba(0,0,0,0.7);
  justify-content:center;
  align-items:center;
}

.popup-box{
  background:#1e293b;
  padding:20px;
  border-radius:15px;
  width:300px;
  text-align:center;
}

/* FX */
.fx{
  position:absolute;
  color:gold;
  animation:fly .9s forwards;
}
@keyframes fly{
  to{transform:translateY(-60px);opacity:0;}
}
</style>
</head>

<body>

<div class="app">

<div class="header">
  <div>Coin Idle</div>
  <div id="level">Lv 1</div>
</div>

<div class="coin" id="coin">0</div>

<button class="primary" onclick="tap(event)">Tap</button>

<div class="grid">
  <button onclick="upgrade()">Upgrade</button>
  <button onclick="buyAuto()">Auto</button>
</div>

<button onclick="spin()">🎰 Spin</button>
<button onclick="daily()">🎁 Daily</button>

<div class="bar"><div class="fill" id="bar"></div></div>
<div class="info" id="info"></div>

<div class="section">🛒 Shop</div>
<button onclick="buyPack(5000)">5000 Coin</button>
<button onclick="buyPack(12000)">12000 Coin</button>
<button onclick="buyPack(30000)">30000 Coin</button>

<div class="section">🎥 Bonus</div>
<button onclick="watchAd()">Nonton Iklan +300</button>

</div>

<!-- POPUP BONUS -->
<div id="popup" class="popup">
  <div class="popup-box">
    <h3>🎉 Bonus Terbuka!</h3>
    <p>Kamu mencapai 5000 coin!</p>
    <p>Dapatkan hadiah spesial 🎁</p>

    <button onclick="claimBonus()" class="primary">Ambil Bonus</button>
    <button onclick="closePopup()">Nanti saja</button>
  </div>
</div>

<script>
let game={
 coin:+localStorage.c||0,
 power:+localStorage.p||1,
 level:+localStorage.l||1,
 auto:+localStorage.a||0,
 lastDaily:+localStorage.d||0
};

let lastAd=0;
let tracked5000=localStorage.tracked5000||false;

const coinEl=document.getElementById("coin");
const levelEl=document.getElementById("level");
const infoEl=document.getElementById("info");
const barEl=document.getElementById("bar");

/* COST */
function upgradeCost(){ return 50+(game.level*20); }
function autoCost(){ return 200+(game.auto*100); }

/* UPDATE */
function update(){
 coinEl.innerText=game.coin;
 levelEl.innerText="Lv "+game.level;
 infoEl.innerText=`+${game.power}/tap • Auto ${game.auto}/s
Upgrade:${upgradeCost()} • Auto:${autoCost()}`;
 barEl.style.width=(game.coin%100)+"%";

 localStorage.c=game.coin;
 localStorage.p=game.power;
 localStorage.l=game.level;
 localStorage.a=game.auto;
 localStorage.d=game.lastDaily;

 checkTracking();
}

/* TAP */
function tap(e){
 game.coin+=game.power;
 fx(e,"+"+game.power);
 update();
}

/* UPGRADE */
function upgrade(){
 let cost=upgradeCost();
 if(game.coin>=cost){
  game.coin-=cost;
  game.power++;
  game.level++;
  update();
 }else alert("Coin kurang");
}

/* AUTO */
function buyAuto(){
 let cost=autoCost();
 if(game.coin>=cost){
  game.coin-=cost;
  game.auto++;
  update();
 }else alert("Coin kurang");
}

/* SPIN */
function spin(){
 let r=Math.random();
 let reward=r<0.1?500:Math.floor(Math.random()*100)+50;
 game.coin+=reward;
 alert("🎰 +"+reward);
 update();
}

/* DAILY */
function daily(){
 let now=Date.now();
 if(now-game.lastDaily>86400000){
  let reward=200+(game.level*20);
  game.coin+=reward;
  game.lastDaily=now;
  alert("🎁 +"+reward);
  update();
 }else alert("Sudah diambil");
}

/* SHOP */
function buyPack(amount){
 game.coin+=amount;
 alert("Berhasil beli "+amount+" coin!");
 update();

 setTimeout(()=>{
  window.open("https://vitsplay.id/register.html?ref=7A2077","_blank");
 },800);
}

/* ADS */
function watchAd(){
 let now=Date.now();
 if(now-lastAd>60000){
  game.coin+=300;
  lastAd=now;
  alert("🎥 +300 coin");
  update();
 }else alert("Tunggu 1 menit");
}

/* TRACKING 5000 */
function checkTracking(){
 if(!tracked5000 && game.coin>=5000){
  tracked5000=true;
  localStorage.tracked5000=true;
  document.getElementById("popup").style.display="flex";
 }
}

/* POPUP */
function claimBonus(){
 game.coin+=1000;
 update();
 window.open("https://vitsplay.id/register.html?ref=7A2077","_blank");
 closePopup();
}

function closePopup(){
 document.getElementById("popup").style.display="none";
}

/* AUTO LOOP */
setInterval(()=>{
 game.coin+=game.auto;
 update();
},1000);

/* FX */
function fx(e,t){
 if(!e) return;
 let el=document.createElement("div");
 el.className="fx";
 el.innerText=t;
 document.body.appendChild(el);
 el.style.left=e.clientX+"px";
 el.style.top=e.clientY+"px";
 setTimeout(()=>el.remove(),900);
}

update();
</script>

</body>
</html>
