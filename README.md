# Selczar-pex
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Selczar Pex</title>

<style>
html,body{
margin:0;
overflow:hidden;
background:#111;
touch-action:none;
font-family:Arial;
}

#crosshair{
position:absolute;
left:50%;
top:50%;
width:8px;
height:8px;
margin-left:-4px;
margin-top:-4px;
background:white;
border-radius:50%;
pointer-events:none;
}

#info{
position:absolute;
top:10px;
left:10px;
color:white;
background:#0008;
padding:8px;
border-radius:6px;
}
</style>

<script type="importmap">
{
"imports":{
"three":"https://unpkg.com/three@0.166.1/build/three.module.js"
}
}
</script>

</head>
<body>

<div id="crosshair"></div>
<div id="info">
Selczar Pex Alpha<br>
Kliknij aby rozpocząć
</div>

<script type="module">

import * as THREE from "three";

const scene=new THREE.Scene();
scene.background=new THREE.Color(0x7fbfff);

const camera=new THREE.PerspectiveCamera(
75,
window.innerWidth/window.innerHeight,
0.1,
1000
);

const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(window.innerWidth,window.innerHeight);
renderer.shadowMap.enabled=true;
document.body.appendChild(renderer.domElement);

const light=new THREE.DirectionalLight(0xffffff,2);
light.position.set(15,25,15);
light.castShadow=true;
scene.add(light);

scene.add(new THREE.AmbientLight(0xffffff,0.6));

const floor=new THREE.Mesh(
new THREE.BoxGeometry(200,1,200),
new THREE.MeshStandardMaterial({color:0x4f7f4f})
);
floor.receiveShadow=true;
floor.position.y=-0.5;
scene.add(floor);

function cube(w,h,d,c){
const m=new THREE.Mesh(
new THREE.BoxGeometry(w,h,d),
new THREE.MeshStandardMaterial({color:c})
);
m.castShadow=true;
return m;
}

const player=new THREE.Group();

const head=cube(0.5,0.5,0.5,0xffddbb);
head.position.y=1.75;

const body=cube(0.7,0.9,0.4,0x333333);
body.position.y=1.1;

const armL=cube(0.18,0.8,0.18,0xffddbb);
armL.position.set(-0.45,1.1,0);

const armR=cube(0.18,0.8,0.18,0xffddbb);
armR.position.set(0.45,1.1,0);

const legL=cube(0.22,0.9,0.22,0x222222);
legL.position.set(-0.18,0.2,0);

const legR=cube(0.22,0.9,0.22,0x222222);
legR.position.set(0.18,0.2,0);

player.add(head,body,armL,armR,legL,legR);

scene.add(player);

camera.position.set(0,1.65,5);

const keys={};

addEventListener("keydown",e=>keys[e.key.toLowerCase()]=true);
addEventListener("keyup",e=>keys[e.key.toLowerCase()]=false);

let yaw=0;
let pitch=0;

document.body.onclick=()=>renderer.domElement.requestPointerLock();

document.addEventListener("mousemove",e=>{

if(document.pointerLockElement!==renderer.domElement)return;

yaw-=e.movementX*0.002;
pitch-=e.movementY*0.002;

pitch=Math.max(-1.4,Math.min(1.4,pitch));

});

function animate(){

requestAnimationFrame(animate);

const speed=0.08;

if(keys["w"]){
camera.position.x-=Math.sin(yaw)*speed;
camera.position.z-=Math.cos(yaw)*speed;
}

if(keys["s"]){
camera.position.x+=Math.sin(yaw)*speed;
camera.position.z+=Math.cos(yaw)*speed;
}

if(keys["a"]){
camera.position.x-=Math.cos(yaw)*speed;
camera.position.z+=Math.sin(yaw)*speed;
}

if(keys["d"]){
camera.position.x+=Math.cos(yaw)*speed;
camera.position.z-=Math.sin(yaw)*speed;
}

camera.rotation.order="YXZ";
camera.rotation.y=yaw;
camera.rotation.x=pitch;

player.position.copy(camera.position);
player.position.y=0;

player.rotation.y=yaw;

renderer.render(scene,camera);

}

animate();

window.onresize=()=>{
camera.aspect=innerWidth/innerHeight;
camera.updateProjectionMatrix();
renderer.setSize(innerWidth,innerHeight);
}

</script>

</body>
</html>