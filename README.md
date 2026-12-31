# Nexia-game.
3D mobile driving game featuring a white Daewoo Nexia N100, traffic and a 1 km highway.
<!DOCTYPE html>

<html lang="ru">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">

<title>Nexia N100 3D Drive</title>

<style>

*{box-sizing:border-box}

body{margin:0;overflow:hidden;background:#87ceeb;font-family:Arial}

canvas{display:block}

#hud{position:absolute;top:12px;left:12px;color:white;font-weight:bold;

text-shadow:2px 2px 4px black;font-size:17px;pointer-events:none}

#controls{position:absolute;bottom:20px;left:0;width:100%;display:flex;

justify-content:space-between;padding:0 18px;pointer-events:none}

.group{display:flex;gap:12px;pointer-events:auto}

button{width:65px;height:65px;border:2px solid white;border-radius:50%;

background:#222a;color:white;font-size:24px;touch-action:none}

#message{position:absolute;top:40%;width:100%;text-align:center;color:white;

font-size:25px;font-weight:bold;text-shadow:2px 2px 5px black}

</style>

</head>

<body>

<div id="hud">NEXIA N100<br>Скорость: <span id="speed">0</span> км/ч<br>

Расстояние: <span id="distance">0</span> / 1000 м</div>

<div id="message">NEXIA 3D DRIVE<br><small>Нажми газ, чтобы начать</small></div>

<div id="controls">

 <div class="group">

  <button id="left">◀</button><button id="right">▶</button>

 </div>

 <div class="group">

  <button id="brake">▼</button><button id="gas">▲</button>

 </div>

</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>

const scene=new THREE.Scene();

scene.background=new THREE.Color(0x87ceeb);

scene.fog=new THREE.Fog(0x87ceeb,70,230);

const camera=new THREE.PerspectiveCamera(65,innerWidth/innerHeight,.1,500);

camera.position.set(0,5,10);

const renderer=new THREE.WebGLRenderer({antialias:true});

renderer.setSize(innerWidth,innerHeight);

renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));

document.body.appendChild(renderer.domElement);

scene.add(new THREE.HemisphereLight(0xffffff,0x65734c,2));

const sun=new THREE.DirectionalLight(0xffffff,2);

sun.position.set(-5,15,8);scene.add(sun);

const mat=(c)=>new THREE.MeshStandardMaterial({color:c,roughness:.8});

const road= new THREE.Mesh(new THREE.PlaneGeometry(12,400),

mat(0x333333));

road.rotation.x=-Math.PI/2;road.position.z=-150;scene.add(road);

const grass=new THREE.Mesh(new THREE.PlaneGeometry(300,500),mat(0x478a36));

grass.rotation.x=-Math.PI/2;grass.position.set(0,-.08,-150);scene.add(grass);

for(let x of [-4,0,4]){

 for(let z=-340;z<30;z+=12){

  const line=new THREE.Mesh(new THREE.BoxGeometry(.12,.025,5),mat(0xffffff));

  line.position.set(x,.02,z);scene.add(line);

 }

}

function car(color,x,z){

 const g=new THREE.Group();

 const body=new THREE.Mesh(new THREE.BoxGeometry(1.8,.65,3.6),mat(color));

 body.position.y=.75;g.add(body);

 const cabin=new THREE.Mesh(new THREE.BoxGeometry(1.5,.65,1.7),mat(0x9ccbdc));

 cabin.position.set(0,1.35,-.15);g.add(cabin);

 const dark=mat(0x151515);

 for(let wx of [-.95,.95])for(let wz of [-1.15,1.15]){

  const w=new THREE.Mesh(new THREE.CylinderGeometry(.38,.38,.2,16),dark);

  w.rotation.z=Math.PI/2;w.position.set(wx,.43,wz);g.add(w);

 }

 g.position.set(x,0,z);scene.add(g);return g;

}

const player=car(0xffffff,0,3);

const traffic=[];

for(let i=0;i<9;i++){

 const lane=[-2,2][i%2];

 traffic.push({obj:car([0xd52b20,0x224caa,0xdddddd,0x222222][i%4],

 lane,-35-i*34),z:-35-i*34});

}

const trees=[];

for(let i=0;i<45;i++){

 for(let side of [-1,1]){

  const t=new THREE.Group();

  const trunk=new THREE.Mesh(new THREE.CylinderGeometry(.15,.2,1.5,7),mat(0x69452b));

  trunk.position.y=.75;t.add(trunk);

  const top=new THREE.Mesh(new THREE.ConeGeometry(1,2.5,7),mat(0x17652a));

  top.position.y=2.4;t.add(top);

  t.position.set(side*(10+Math.random()*8),0,-i*9);

  scene.add(t);trees.push(t);

 }

}

let speed=0,distance=0,steer=0,started=false,ended=false;

const pressed={};

function hold(id,key){

 const b=document.getElementById(id);

 b.addEventListener('pointerdown',e=>{e.preventDefault();pressed[key]=true;started=true;document.getElementById('message').style.display='none';});

 ['pointerup','pointercancel','pointerleave'].forEach(ev=>b.addEventListener(ev,()=>pressed[key]=false));

}

hold('left','left');hold('right','right');hold('gas','gas');hold('brake','brake');

function reset(){

 speed=0;distance=0;ended=false;started=false;

 player.position.x=0;

 traffic.forEach((t,i)=>{t.z=-35-i*34;t.obj.position.z=t.z;});

 document.getElementById('message').innerHTML='NEXIA 3D DRIVE<br><small>Нажми газ, чтобы начать</small>';

 document.getElementById('message').style.display='block';

}

function animate(){

 requestAnimationFrame(animate);

 if(started&&!ended){

  if(pressed.gas)speed=Math.min(150,speed+0.7);

  else speed=Math.max(0,speed-.12);

  if(pressed.brake)speed=Math.max(0,speed-1.5);

  if(pressed.left)player.position.x=Math.max(-4,player.position.x-.12);

  if(pressed.right)player.position.x=Math.min(4,player.position.x+.12);

  const move=speed/45;

  distance+=move*.55;

  traffic.forEach(t=>{

   t.z+=move;

   if(t.z>12){t.z=-240-Math.random()*100;t.obj.position.x=Math.random()>.5?2:-2;}

   t.obj.position.z=t.z;

   if(Math.abs(t.z-3)<2.5&&Math.abs(t.obj.position.x-player.position.x)<1.65){

    ended=true;speed=0;

    document.getElementById('message').innerHTML='СТОЛКНОВЕНИЕ<br><small>Нажми газ для новой попытки</small>';

    document.getElementById('message').style.display='block';

   }

  });

  trees.forEach(t=>{t.position.z+=move;if(t.position.z>15)t.position.z-=405;});

  if(distance>=1000){ended=true;speed=0;document.getElementById('message').innerHTML='ФИНИШ! 1000 МЕТРОВ';document.getElementById('message').style.display='block';}

 }

 if(ended&&pressed.gas)reset();

 camera.position.x+=(player.position.x*.45-camera.position.x)*.06;

 camera.lookAt(player.position.x*.35,1,-8);

 document.getElementById('speed').textContent=Math.round(speed);

 document.getElementById('distance').textContent=Math.min(1000,Math.round(distance));

 renderer.render(scene,camera);

}

animate();

addEventListener('resize',()=>{

 camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();

 renderer.setSize(innerWidth,innerHeight);

});

</script>

</body>

</html>
