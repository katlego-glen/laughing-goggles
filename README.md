<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Glen's Car Racing Game</title>
<style>
body { margin:0; overflow:hidden; background:#000; }

#menu, #levels, #win {
  position:absolute;
  width:100%;
  height:100%;
  background:rgba(0,0,0,0.95);
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  color:white;
  z-index:10;
}

button {
  margin:10px;
  padding:12px 20px;
  font-size:18px;
}

#ui {
  position:absolute;
  top:10px;
  left:10px;
  color:white;
  font-size:16px;
  z-index:5;
}
</style>
</head>
<body>

<!-- MENU -->
<div id="menu">
  <h1>🏁 GLEN'S CAR RACING GAME</h1>
  <button onclick="setControl('swipe')">👆 Swipe</button>
  <button onclick="setControl('tilt')">📲 Tilt</button>
</div>

<!-- LEVELS -->
<div id="levels" style="display:none">
  <h3>Choose Level</h3>
  <button onclick="start(0)">Easy</button>
  <button onclick="start(1)">Hard</button>
  <button onclick="start(2)">Impossible</button>
  <button onclick="start(3)">🧨 Troll</button>
</div>

<!-- WIN -->
<div id="win" style="display:none">
  <h1>🏁 YOU WON!</h1>
  <button onclick="nextLevel()">Next Level</button>
  <button onclick="restart()">Restart</button>
</div>

<div id="ui"></div>

<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>

<script>

let scene,camera,renderer;
let car;
let enemies=[];
let control="swipe";

let lanes=[-3,0,3];
let laneIndex=1;
let targetX=0;

let survival=100;
let timeLeft=60;
let gameActive=false;

let level=0;

const data=[
  {speed:0.25, ai:2, dmg:8, spawn:80},
  {speed:0.4, ai:3, dmg:12, spawn:65},
  {speed:0.6, ai:5, dmg:18, spawn:50},

  // 🧨 TROLL = ACTUALLY HARD NOW
  {speed:0.95, ai:10, dmg:35, spawn:30}
];

// 🏁 FINISH LINE
let finishZ=-1000;

// ================= MENU =================
function setControl(c){
  control=c;
  document.getElementById("menu").style.display="none";
  document.getElementById("levels").style.display="flex";
}

function start(l){
  level=l;
  document.getElementById("levels").style.display="none";
  init();
  gameActive=true;
  timeLeft=60;
  survival=100;
}

function restart(){ location.reload(); }

function nextLevel(){
  document.getElementById("win").style.display="none";
  level=(level+1)%4;
  init();
  gameActive=true;
  timeLeft=60;
  survival=100;
}

// ================= INPUT =================
let touchX=0;

document.addEventListener("touchstart",e=>{
  touchX=e.touches[0].clientX;
});

document.addEventListener("touchend",e=>{
  if(control!=="swipe")return;

  let dx=e.changedTouches[0].clientX-touchX;

  if(dx>40) laneIndex++;
  if(dx<-40) laneIndex--;

  laneIndex=Math.max(0,Math.min(2,laneIndex));
  targetX=lanes[laneIndex];
});

// ⚠️ Tilt FIX (safe fallback)
window.addEventListener("deviceorientation",e=>{
  if(control!=="tilt")return;

  let g=e.gamma||0;

  if(g>15) laneIndex=2;
  else if(g<-15) laneIndex=0;
  else laneIndex=1;

  targetX=lanes[laneIndex];
});

// ================= OBJECTS =================
function makeCar(color){
  let g=new THREE.Group();

  let body=new THREE.Mesh(
    new THREE.BoxGeometry(2,0.5,3),
    new THREE.MeshStandardMaterial({color})
  );

  let roof=new THREE.Mesh(
    new THREE.BoxGeometry(1.2,0.6,1.5),
    new THREE.MeshStandardMaterial({color:0x111111})
  );
  roof.position.y=0.6;

  g.add(body);
  g.add(roof);

  return g;
}

// 🏙️ BUILDINGS
function makeBuilding(x,z){
  let h=10+Math.random()*25;

  let b=new THREE.Mesh(
    new THREE.BoxGeometry(6,h,6),
    new THREE.MeshStandardMaterial({
      color:new THREE.Color(0.2+Math.random()*0.3,0.2,0.2)
    })
  );

  b.position.set(x,h/2,z);
  return b;
}

// 🏁 FINISH LINE
function makeFinish(){
  let g=new THREE.Mesh(
    new THREE.BoxGeometry(12,2,2),
    new THREE.MeshStandardMaterial({color:0xffffff})
  );

  g.position.set(0,1,finishZ);
  return g;
}

// ================= INIT WORLD =================
function init(){

  scene=new THREE.Scene();
  scene.background=new THREE.Color(0x87ceeb);

  camera=new THREE.PerspectiveCamera(75,innerWidth/innerHeight,0.1,2000);

  renderer=new THREE.WebGLRenderer({antialias:true});
  renderer.setSize(innerWidth,innerHeight);
  document.body.appendChild(renderer.domElement);

  scene.add(new THREE.AmbientLight(0xffffff,0.7));

  let light=new THREE.DirectionalLight(0xffffff,1);
  light.position.set(5,10,5);
  scene.add(light);

  // ROAD
  let road=new THREE.Mesh(
    new THREE.BoxGeometry(10,0.1,2000),
    new THREE.MeshStandardMaterial({color:0x222222})
  );
  road.position.z=-800;
  scene.add(road);

  // 🏙️ CITY (LEFT + RIGHT)
  for(let i=0;i<100;i++){
    let z=-i*20;
    scene.add(makeBuilding(-15,z));
    scene.add(makeBuilding(15,z));
  }

  // 🏁 FINISH
  scene.add(makeFinish());

  // PLAYER
  car=makeCar(0xff0000);
  car.position.set(0,0.5,0);
  scene.add(car);

  // AI
  enemies=[];
  for(let i=0;i<data[level].ai;i++){
    let e=makeCar(0x0044ff);
    e.position.set(lanes[Math.floor(Math.random()*3)],0.5,-i*60);
    scene.add(e);
    enemies.push(e);
  }

  camera.position.set(0,5,10);

  animate();

  // ⏱️ TIMER
  setInterval(()=>{
    if(!gameActive)return;

    timeLeft--;

    if(timeLeft<=0){
      alert("⏱️ TIME UP! YOU LOST!");
      location.reload();
    }
  },1000);
}

// ================= GAME LOOP =================
function update(){
  if(!gameActive)return;

  let d=data[level];

  car.position.z-=d.speed;
  car.position.x+=(targetX-car.position.x)*0.25;

  camera.position.x=car.position.x;
  camera.position.z=car.position.z+10;
  camera.position.y=5;
  camera.lookAt(car.position);

  enemies.forEach(e=>{
    e.position.z+=d.speed*d.spawn/30;

    if(e.position.z>car.position.z+20){
      e.position.z=car.position.z-600;
      e.position.x=lanes[Math.floor(Math.random()*3)];
    }

    if(Math.abs(e.position.x-car.position.x)<1.2 &&
       Math.abs(e.position.z-car.position.z)<2){

      survival-=d.dmg;
      e.position.z-=80;

      if(survival<=0){
        alert("💀 GAME OVER");
        location.reload();
      }
    }
  });

  // 🏁 WIN
  if(car.position.z < finishZ){
    gameActive=false;
    document.getElementById("win").style.display="flex";
  }

  document.getElementById("ui").innerHTML=
  "🛡️ Survival: "+survival+"%<br>"+
  "⏱️ Time: "+timeLeft+"s<br>"+
  "🏁 Level: "+["Easy","Hard","Impossible","Troll"][level];
}

function animate(){
  requestAnimationFrame(animate);
  update();
  renderer.render(scene,camera);
}

</script>

</body>
</html>
