<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<title>🌞 Solar Storm Simulation</title>
<style>
html,body{margin:0;overflow:hidden;background:#00030a;font-family:system-ui}
canvas{display:block}
.hud{
  position:absolute;left:16px;top:16px;
  padding:14px 18px;border-radius:14px;
  background:rgba(255,255,255,0.06);
  backdrop-filter:blur(10px);
  color:#d9f3ff;font-size:13px;min-width:260px;
}
.warn{color:#ffb366}
.bad{color:#ff8a8a}
.good{color:#9ff0ff}
</style>
</head>
<body>

<canvas id="c"></canvas>
<div class="hud" id="hud"></div>

<script>
const c=document.getElementById("c");
const ctx=c.getContext("2d");
let w,h;function resize(){w=c.width=innerWidth;h=c.height=innerHeight}
resize();addEventListener("resize",resize);

// Earth & Objects
const earth={x:w/2,y:h/2,r:70,mu:9000};
const gs={angle:Math.PI/4,x:0,y:0};
const sat={x:earth.x,y:earth.y-230,vx:2.2,vy:0};

// Sun & storm
const sun={angle:0};
let storm={
  active:false,
  intensity:0,
  timer:0
};

// Radio constants
const txPower=120;
const maxDist=380;

// Physics
function gravity(){
  const dx=earth.x-sat.x, dy=earth.y-sat.y;
  const d=Math.hypot(dx,dy);
  const f=earth.mu/(d*d);
  sat.vx+=f*dx/d;
  sat.vy+=f*dy/d;
}
function updateGS(){
  gs.angle+=0.0008;
  gs.x=earth.x+Math.cos(gs.angle)*earth.r;
  gs.y=earth.y+Math.sin(gs.angle)*earth.r;
}

// LOS
function hasLOS(){
  const dx=sat.x-gs.x, dy=sat.y-gs.y;
  const d=Math.hypot(dx,dy);
  if(d>maxDist) return false;

  const t=((earth.x-gs.x)*dx+(earth.y-gs.y)*dy)/(d*d);
  const px=gs.x+t*dx, py=gs.y+t*dy;
  return Math.hypot(px-earth.x,py-earth.y)>earth.r;
}

// Shadow
function inShadow(){
  const lx=Math.cos(sun.angle), ly=Math.sin(sun.angle);
  const dx=sat.x-earth.x, dy=sat.y-earth.y;
  const proj=dx*lx+dy*ly;
  if(proj<0) return false;
  const perp=Math.abs(-dx*ly+dy*lx);
  return perp<earth.r;
}

// Solar storm logic
function updateStorm(){
  if(!storm.active && Math.random()<0.001){
    storm.active=true;
    storm.intensity=1+Math.random()*3;
    storm.timer=300+Math.random()*300;
  }
  if(storm.active){
    storm.timer--;
    storm.intensity*=0.995;
    if(storm.timer<=0 || storm.intensity<0.1){
      storm.active=false;
    }
  }
}

// Plasma noise
function plasmaNoise(dist){
  let base=0.04+Math.random()*0.05;
  if(storm.active){
    base+=storm.intensity*0.25;
  }
  return base;
}

// Signal model
function signalModel(){
  if(!hasLOS()) return null;

  const dx=sat.x-gs.x, dy=sat.y-gs.y;
  const dist=Math.hypot(dx,dy);

  let signal=txPower/(dist*dist);
  if(inShadow()) signal*=0.25;

  const noise=plasmaNoise(dist);
  const snr=signal/noise;

  return {signal,noise,snr};
}

function update(){
  gravity();
  sat.x+=sat.vx; sat.y+=sat.vy;
  updateGS();
  updateStorm();
  sun.angle+=0.0003;
}

function draw(){
  ctx.fillStyle="rgba(0,3,10,0.35)";
  ctx.fillRect(0,0,w,h);

  update();

  // Earth
  ctx.beginPath();
  ctx.arc(earth.x,earth.y,earth.r,0,Math.PI*2);
  ctx.fillStyle="#0b3d91"; ctx.fill();

  // GS
  ctx.beginPath();
  ctx.arc(gs.x,gs.y,4,0,Math.PI*2);
  ctx.fillStyle="#00ffcc"; ctx.fill();

  // Satellite
  ctx.beginPath();
  ctx.arc(sat.x,sat.y,4,0,Math.PI*2);
  ctx.fillStyle="#e6f7ff"; ctx.fill();

  const data=signalModel();
  let hud=`🌍 Ground Station<br>🛰️ Satellite<br>`;

  if(storm.active){
    hud+=`🌞 <span class="warn">SOLAR STORM ACTIVE</span><br>`;
  }

  if(data){
    let cls=data.snr>12?"good":data.snr>6?"warn":"bad";
    ctx.strokeStyle=
      data.snr>12?"rgba(120,220,255,0.9)":
      data.snr>6 ?"rgba(255,200,120,0.7)":
                 "rgba(255,120,120,0.6)";
    ctx.lineWidth=1.6;
    ctx.beginPath();
    ctx.moveTo(gs.x,gs.y);
    ctx.lineTo(sat.x,sat.y);
    ctx.stroke();

    hud+=`
📶 Signal: ${data.signal.toFixed(4)}<br>
⚡ Noise: ${data.noise.toFixed(3)}<br>
📊 SNR: <span class="${cls}">${data.snr.toFixed(1)}</span><br>
📡 Link: <span class="${cls}">
${data.snr>4?"CONNECTED":"UNUSABLE"}
</span>`;
  }else{
    hud+=`📡 <span class="bad">NO SIGNAL</span>`;
  }

  document.getElementById("hud").innerHTML=hud;
  requestAnimationFrame(draw);
}

draw();
</script>
</body>
</html>
