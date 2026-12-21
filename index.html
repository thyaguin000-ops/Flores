<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#040203">
<title>Glowing Lilies</title>
<style>
  *{box-sizing:border-box}
  html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#040203}
  canvas{display:block;width:100vw;height:100dvh;background:#040203}
  #hint{position:fixed;right:12px;top:10px;color:#9b8791;font:11px system-ui;opacity:.55;pointer-events:none}
</style>
</head>
<body>
<canvas id="scene"></canvas>
<div id="hint">Glowing Lilies</div>
<script>
(() => {
"use strict";
const canvas=document.getElementById("scene"),ctx=canvas.getContext("2d",{alpha:false});
let w=0,h=0,dpr=1,start=performance.now();
const TAU=Math.PI*2,rand=(a,b)=>a+Math.random()*(b-a);
function resize(){
  dpr=Math.min(devicePixelRatio||1,2);
  w=innerWidth;h=innerHeight;
  canvas.width=Math.round(w*dpr);canvas.height=Math.round(h*dpr);
  ctx.setTransform(dpr,0,0,dpr,0,0);
}
addEventListener("resize",resize);resize();

const dust=Array.from({length:230},()=>({
  x:Math.random(),y:Math.random(),r:rand(.5,2.2),speed:rand(.012,.05),
  phase:rand(0,TAU),pink:Math.random()<.72
}));
const wisps=Array.from({length:26},()=>({
  x:rand(.12,.88),y:rand(.35,.9),size:rand(20,75),phase:rand(0,TAU),
  speed:rand(.12,.32),alpha:rand(.018,.055)
}));
function glow(x,y,r,color,alpha=1){
  const g=ctx.createRadialGradient(x,y,0,x,y,r);
  g.addColorStop(0,color.replace("ALPHA",String(.32*alpha)));
  g.addColorStop(.35,color.replace("ALPHA",String(.12*alpha)));
  g.addColorStop(1,color.replace("ALPHA","0"));
  ctx.fillStyle=g;ctx.beginPath();ctx.arc(x,y,r,0,TAU);ctx.fill();
}
function stem(points,width,color){
  ctx.beginPath();ctx.moveTo(points[0][0],points[0][1]);
  ctx.bezierCurveTo(points[1][0],points[1][1],points[2][0],points[2][1],points[3][0],points[3][1]);
  ctx.lineWidth=width;ctx.lineCap="round";ctx.strokeStyle=color;ctx.stroke();
}
function leaf(x,y,angle,len,width,t){
  ctx.save();ctx.translate(x,y);ctx.rotate(angle);
  const open=Math.max(.02,t);
  const grad=ctx.createLinearGradient(0,0,len,0);
  grad.addColorStop(0,"#315b3d");grad.addColorStop(.5,"#a6d68f");grad.addColorStop(1,"#294c35");
  ctx.fillStyle=grad;ctx.beginPath();ctx.moveTo(0,0);
  ctx.quadraticCurveTo(len*.38,-width*open,len,0);
  ctx.quadraticCurveTo(len*.48,width*open,0,0);ctx.fill();
  ctx.strokeStyle="rgba(235,255,218,.55)";ctx.lineWidth=1;
  ctx.beginPath();ctx.moveTo(0,0);ctx.quadraticCurveTo(len*.5,0,len,0);ctx.stroke();
  ctx.restore();
}
function petal(cx,cy,angle,len,wide,open,variant,phase){
  ctx.save();ctx.translate(cx,cy);ctx.rotate(angle);
  const spread=(.22+.78*open),L=len*(.48+.52*open);
  const wave=Math.sin(phase*1.4+variant)*wide*.05;
  const grad=ctx.createLinearGradient(0,-wide,0,wide);
  grad.addColorStop(0,"#d83d82");grad.addColorStop(.28,"#f46ba8");
  grad.addColorStop(.72,"#ed5798");grad.addColorStop(1,"#b92d6b");
  ctx.beginPath();ctx.moveTo(0,0);
  ctx.bezierCurveTo(L*.18,-wide*spread*.72,L*.58,-wide*spread+wave,L*.83,-wide*.24);
  ctx.quadraticCurveTo(L*1.04,0,L*.83,wide*.24);
  ctx.bezierCurveTo(L*.58,wide*spread-wave,L*.18,wide*spread,0,0);
  ctx.closePath();ctx.fillStyle=grad;ctx.shadowColor="#ff4f9e";ctx.shadowBlur=18;ctx.fill();
  ctx.shadowBlur=0;
  ctx.strokeStyle="rgba(255,224,240,.85)";ctx.lineWidth=1.15;
  ctx.beginPath();ctx.moveTo(3,0);ctx.quadraticCurveTo(L*.42,0,L*.86,0);ctx.stroke();
  for(let j=-2;j<=2;j++){
    ctx.strokeStyle="rgba(255,205,228,.23)";ctx.lineWidth=.65;
    ctx.beginPath();ctx.moveTo(L*.18,j*2);ctx.quadraticCurveTo(L*.5,j*wide*.18,L*.78,j*wide*.16);ctx.stroke();
  }
  ctx.restore();
}
function flower(x,y,scale,open,phase,tilt){
  const cx=x,cy=y;
  ctx.save();ctx.translate(cx,cy);ctx.rotate(tilt);ctx.scale(scale,scale);
  glow(0,0,105,"rgba(255,75,151,ALPHA)",.9);
  // Seis pétalas alternadas, abertas em leque.
  for(let i=0;i<6;i++){
    const a=i*TAU/6+Math.PI/6;
    petal(0,0,a,104,43,open,i,phase);
  }
  // Centro e estames.
  const core=ctx.createRadialGradient(0,0,2,0,0,27);
  core.addColorStop(0,"#fff0dc");core.addColorStop(.4,"#ffb7cf");core.addColorStop(1,"#a92c62");
  ctx.fillStyle=core;ctx.beginPath();ctx.arc(0,0,25,0,TAU);ctx.fill();
  for(let i=0;i<7;i++){
    const a=i*TAU/7+phase*.025,reach=i===6?76:61;
    const ex=Math.cos(a)*reach,ey=Math.sin(a)*reach;
    ctx.strokeStyle="#ffe8dc";ctx.lineWidth=i===6?3:2;
    ctx.beginPath();ctx.moveTo(0,0);ctx.quadraticCurveTo(ex*.52-8,ey*.55,ex,ey);ctx.stroke();
    ctx.fillStyle=i===6?"#f5d6ce":(i%2?"#eaa04d":"#b43d69");
    ctx.shadowColor="#ffb1ce";ctx.shadowBlur=8;
    ctx.beginPath();ctx.ellipse(ex,ey, i===6?7:10, i===6?5:4,a,0,TAU);ctx.fill();
    ctx.shadowBlur=0;
  }
  ctx.restore();
}
function bud(x,y,scale,phase){
  ctx.save();ctx.translate(x,y);ctx.rotate(-.28+Math.sin(phase)*.025);ctx.scale(scale,scale);
  const g=ctx.createLinearGradient(-25,0,28,0);
  g.addColorStop(0,"#9f315d");g.addColorStop(.48,"#f08aaa");g.addColorStop(1,"#b33b6a");
  ctx.fillStyle=g;ctx.shadowColor="#ff7cae";ctx.shadowBlur=15;
  ctx.beginPath();ctx.moveTo(0,0);ctx.bezierCurveTo(-42,-24,-34,-105,-3,-142);
  ctx.quadraticCurveTo(34,-105,35,-48);ctx.quadraticCurveTo(31,-10,0,0);ctx.fill();
  ctx.shadowBlur=0;ctx.strokeStyle="rgba(255,225,236,.6)";ctx.lineWidth=1.5;
  ctx.beginPath();ctx.moveTo(0,-3);ctx.quadraticCurveTo(8,-70,0,-137);ctx.stroke();
  ctx.restore();
}
function sparkle(x,y,r,a){
  ctx.save();ctx.translate(x,y);ctx.globalAlpha=a;ctx.strokeStyle="#fff8ff";
  ctx.shadowColor="#ff9dc7";ctx.shadowBlur=12;ctx.lineWidth=1.2;
  ctx.beginPath();ctx.moveTo(-r,0);ctx.lineTo(r,0);ctx.moveTo(0,-r);ctx.lineTo(0,r);ctx.stroke();
  ctx.beginPath();ctx.arc(0,0,1.4,0,TAU);ctx.fillStyle="#fff";ctx.fill();ctx.restore();
}
function draw(ms){
  const elapsed=(ms-start)/1000,phase=(elapsed-4)/11*TAU;
  const sway=Math.sin(phase)*.018,breath=1+.025*Math.sin(phase*1.2);
  ctx.fillStyle="#040203";ctx.fillRect(0,0,w,h);
  const unit=Math.min(w/390,h/690),ox=(w-390*unit)/2,oy=(h-690*unit)/2;
  ctx.save();ctx.translate(ox,oy);ctx.scale(unit,unit);
  // Névoa rosada no fundo.
  for(const p of wisps){
    const yy=p.y*690+Math.sin(elapsed*p.speed+p.phase)*24;
    glow(p.x*390,yy,p.size, "rgba(207,76,126,ALPHA)",p.alpha*3);
  }
  // Caules e folhas.
  stem([[208,410],[210,490],[226,565],[230,660]],7,"#739d62");
  stem([[113,420],[145,495],[205,570],[230,660]],6,"#668f59");
  stem([[270,485],[267,545],[250,605],[230,660]],5,"#628b58");
  leaf(210,470,-.35,128,28,breath);
  leaf(215,535,-.45,132,25,breath);
  leaf(205,565,3.65,135,27,breath);
  leaf(235,585,-.55,100,23,breath);
  // Fibras finas na base.
  for(let i=0;i<34;i++){
    const a=i*2.4,xx=230+Math.cos(a)*i*2.2,yy=660-Math.sin(a)*i*2.8;
    ctx.strokeStyle="rgba(190,226,155,.23)";ctx.lineWidth=.7;
    ctx.beginPath();ctx.moveTo(230,660);ctx.quadraticCurveTo(xx-15,yy+15,xx,yy);ctx.stroke();
  }
  // Flores com abertura gradual.
  const bloom1=Math.max(0,Math.min(1,(elapsed-1.6)/2.4));
  const bloom2=Math.max(0,Math.min(1,(elapsed-2.0)/2.5));
  flower(207,245,1.02*breath,bloom1,phase,.10+sway);
  flower(112,395,.78*breath,bloom2,phase+1.2,-.58+sway);
  bud(270,478,.78,phase);
  // Partículas flutuantes.
  for(const p of dust){
    const xx=(p.x*390+Math.sin(elapsed*.35+p.phase)*12+390)%390;
    const yy=(p.y*690-elapsed*p.speed*42+690)%690;
    const tw=.25+.75*(.5+.5*Math.sin(elapsed*2+p.phase));
    ctx.fillStyle=p.pink?`rgba(255,164,207,${tw*.72})`:`rgba(255,244,225,${tw*.58})`;
    ctx.shadowColor=p.pink?"#ff75b5":"#fff1d2";ctx.shadowBlur=7;
    ctx.beginPath();ctx.arc(xx,yy,p.r*tw,0,TAU);ctx.fill();
  }
  ctx.shadowBlur=0;
  for(let i=0;i<34;i++){
    const a=elapsed*.35+i*2.399;
    const xx=195+Math.sin(a*1.7)*randFixed(i,42);
    const yy=275+Math.cos(a)*randFixed(i+9,80);
    const tw=.5+.5*Math.sin(elapsed*2.5+i);
    if(tw>.82)sparkle(xx,yy,3+tw*4,tw);
  }
  ctx.restore();
  requestAnimationFrame(draw);
}
function randFixed(n,m){return ((Math.sin(n*127.1+311.7)*43758.5453)%1+1)%1*m;}
requestAnimationFrame(draw);
})();
</script>
</body>
</html>
