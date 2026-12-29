
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<title>THE LOST WORLD 1.5</title>
<style>
*{box-sizing:border-box}
html,body{
 margin:0;width:100%;height:100%;overflow:hidden;
 background:#579b4c;font-family:monospace;
 touch-action:none;user-select:none;-webkit-user-select:none;
}
#game{position:fixed;inset:0;overflow:hidden;background:#579b4c}
#screen{position:absolute;inset:0;width:100%;height:100%;display:block;image-rendering:pixelated}
button{
 font-family:monospace;color:white;font-weight:bold;
 background:#263b35;border:3px solid #c5a36a;
 border-radius:9px;padding:10px;touch-action:none;
}
#hud{position:absolute;inset:0;pointer-events:none}
#bagBtn{position:absolute;top:12px;left:12px;pointer-events:auto}
#quest{position:absolute;top:62px;left:12px;color:white;font-size:11px;text-shadow:2px 2px #000;max-width:190px}
#map{position:absolute;top:12px;right:12px;width:110px;height:110px;border:3px solid #d4b77b;background:#17251e}
#hpWrap{
 position:absolute;bottom:12px;left:50%;transform:translateX(-50%);
 width:min(230px,45vw);height:23px;border:3px solid #e7d6a4;
 background:#30251d;border-radius:6px;overflow:hidden
}
#hp{height:100%;width:100%;background:#b73c38}
#hpText{position:absolute;inset:0;text-align:center;font-size:12px;line-height:17px;color:white;text-shadow:1px 1px #000}
#joy{
 position:absolute;left:20px;bottom:28px;width:112px;height:112px;
 border-radius:50%;border:3px solid #c9b27b;
 background:#ffffff33;pointer-events:auto;touch-action:none;
}
#stick{
 position:absolute;width:43px;height:43px;left:31px;top:31px;
 border-radius:50%;background:#d9c18a;border:3px solid #745c39;
 pointer-events:none;
}
#rightControls{
 position:absolute;right:18px;bottom:24px;display:flex;
 gap:9px;align-items:end;pointer-events:auto
}
#action{width:86px;height:70px;background:#7b392e}
#run{width:65px;height:52px;background:#3d6548}
#inventory{
 display:none;position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);
 width:min(440px,90vw);max-height:80vh;overflow:auto;
 background:#493526;border:5px solid #c6a46c;padding:12px;color:white;
 pointer-events:auto;box-shadow:0 0 0 100vmax #0009
}
#inventory h3{text-align:center;color:#f4d99d}
#slots{display:grid;grid-template-columns:repeat(6,1fr);gap:6px}
.slot{
 aspect-ratio:1;background:#76583b;border:3px solid #b99561;
 display:flex;align-items:center;justify-content:center;
 flex-direction:column;font-size:9px;min-width:0
}
.slot canvas{width:32px;height:32px}
.slot.selected{border-color:#fff2a0;background:#9b7548}
#itemInfo{margin-top:10px;min-height:38px;font-size:12px}
#invActions{display:flex;gap:8px;margin-top:8px}
#invActions button{flex:1}
#toast{
 position:absolute;top:45%;left:50%;transform:translate(-50%,-50%);
 padding:10px 15px;background:#17251edb;border:2px solid #c5a36a;
 color:white;display:none;text-align:center;font-size:13px
}
#portrait{
 display:none;position:absolute;inset:0;background:#101820;color:white;
 z-index:100;align-items:center;justify-content:center;text-align:center
}
</style>
</head>
<body>
<div id="game">
<canvas id="screen"></canvas>
<div id="portrait">THE LOST WORLD<br><br>Hãy xoay điện thoại sang ngang để chơi.</div>

<div id="hud">
<button id="bagBtn">TÚI ĐỒ</button>
<div id="quest">NHIỆM VỤ: Tìm trưởng làng</div>
<canvas id="map" width="110" height="110"></canvas>
<div id="hpWrap"><div id="hp"></div><div id="hpText">100 / 100 HP</div></div>
<div id="joy"><div id="stick"></div></div>
<div id="rightControls">
<button id="run">CHẠY</button>
<button id="action">HÀNH<br>ĐỘNG</button>
</div>
</div>

<div id="inventory">
<h3>TÚI ĐỒ</h3>
<div id="slots"></div>
<div id="itemInfo">Chọn một vật phẩm.</div>
<div id="invActions">
<button id="use">SỬ DỤNG</button>
<button id="drop">BỎ</button>
<button id="close">ĐÓNG</button>
</div>
</div>
<div id="toast"></div>
</div>

<script>
(()=>{
"use strict";

const canvas=document.getElementById("screen");
const ctx=canvas.getContext("2d");
const mapCanvas=document.getElementById("map");
const mctx=mapCanvas.getContext("2d");
const $=id=>document.getElementById(id);

let vw=innerWidth,vh=innerHeight,dpr=1;

function resize(){
 vw=innerWidth;vh=innerHeight;
 dpr=Math.min(window.devicePixelRatio||1,2);
 canvas.width=Math.floor(vw*dpr);
 canvas.height=Math.floor(vh*dpr);
 ctx.setTransform(dpr,0,0,dpr,0,0);
 ctx.imageSmoothingEnabled=false;
 $("portrait").style.display=vw<vh?"flex":"none";
}
addEventListener("resize",resize);
resize();

const TILE=32,W=90,H=90;
const rand=(x,y)=>{
 let n=Math.sin(x*127.1+y*311.7)*43758.5453;
 return n-Math.floor(n);
};

const world=Array.from({length:H},(_,y)=>
 Array.from({length:W},(_,x)=>{
  if(x<2||y<2||x>=W-2||y>=H-2)return 2;
  if((x-67)**2/100+(y-20)**2/55<1)return 3;
  if(rand(x,y)>.78)return 1;
  return 0;
 })
);

function tileAt(x,y){
 x=Math.max(0,Math.min(W-1,x));
 y=Math.max(0,Math.min(H-1,y));
 return world[y][x];
}

/* BẢN ĐỒ LÀNG MỚI */
function plaza(x,y){
 return x>=42&&x<=54&&y>=30&&y<=42;
}
function path(x,y){
 return (
  (y>=46&&y<=49) ||
  (x>=47&&x<=50&&y>=17&&y<=72) ||
  (y>=27&&y<=29&&x>=23&&x<=75) ||
  (y>=37&&y<=39&&x>=23&&x<=75) ||
  (y>=57&&y<=59&&x>=23&&x<=75) ||
  (y>=67&&y<=69&&x>=23&&x<=75) ||
  (x>=23&&x<=25&&y>=20&&y<=70) ||
  (x>=73&&x<=75&&y>=20&&y<=70)
 );
}
function village(x,y){return x>=23&&x<=75&&y>=18&&y<=72}

/* 24 CĂN NHÀ */
const houses=[];
const houseColumns=[26,33,56,63,70];
const houseRows=[21,31,51,61];

houseRows.forEach((y,ri)=>{
 houseColumns.forEach((x,ci)=>{
  if((ri===1||ri===2)&&(ci===2))return;
  houses.push({
   x,y,
   w:2.2,
   h:1.75,
   color:(ri+ci)%4
  });
 });
});

/* THÊM NHÀ Ở KHU NGOÀI */
houses.push(
 {x:26,y:41,w:2.2,h:1.75,color:1},
 {x:33,y:41,w:2.2,h:1.75,color:2},
 {x:63,y:41,w:2.2,h:1.75,color:3},
 {x:70,y:41,w:2.2,h:1.75,color:0}
);

const player={
 x:48*TILE,y:48*TILE,dir:"down",
 frame:0,hp:100,maxHp:100,attack:0
};
const npc={x:53*TILE,y:35*TILE};

let trees=[],rocks=[],items=[];

for(let y=0;y<H;y++){
 for(let x=0;x<W;x++){
  if(world[y][x]===1&&rand(x+8,y+4)>.2){
   trees.push({x:x*TILE+16,y:y*TILE+18});
  }
  if(rand(x+80,y+13)>.985&&!village(x,y)&&world[y][x]===0){
   items.push({
    x:x*TILE+16,y:y*TILE+18,
    type:["herb","wood","stone","gold"][Math.floor(rand(x,y+5)*4)]
   });
  }
  if(rand(x+21,y+91)>.995&&world[y][x]===0){
   rocks.push({x:x*TILE+16,y:y*TILE+18});
  }
 }
}

/* DỌN VẬT CẢN KHỎI LÀNG VÀ KHU SPAWN */
trees=trees.filter(t=>{
 const tx=Math.floor(t.x/TILE),ty=Math.floor(t.y/TILE);
 return !village(tx,ty)&&Math.hypot(t.x-player.x,t.y-player.y)>105;
});
rocks=rocks.filter(r=>{
 const tx=Math.floor(r.x/TILE),ty=Math.floor(r.y/TILE);
 return !village(tx,ty);
});

for(let i=0;i<18;i++){
 let x=(10+Math.floor(rand(i,4)*65))*TILE;
 let y=(8+Math.floor(rand(i,9)*70))*TILE;
 if(!village(Math.floor(x/TILE),Math.floor(y/TILE))){
  items.push({x,y,type:"herb"});
 }
}
items.push({x:42*TILE,y:48*TILE,type:"potion"});

const palette={
 ".":null,
 "g":"#4d9849","G":"#357a3d",
 "b":"#85552f","B":"#583820",
 "y":"#d4ad57","Y":"#f0d17b",
 "s":"#777b78","S":"#a8aaa0",
 "r":"#a94335","R":"#e06b4b",
 "p":"#e6c2a1","P":"#f4d8b7",
 "h":"#56372b","H":"#2d2422",
 "w":"#d5a16b","W":"#a56b43",
 "c":"#e3bd58","C":"#fff0a1"
};

function sprite(rows,scale=2){
 const w=Math.max(...rows.map(r=>r.length));
 const c=document.createElement("canvas");
 c.width=w*scale;c.height=rows.length*scale;
 const g=c.getContext("2d");
 g.imageSmoothingEnabled=false;
 rows.forEach((row,y)=>{
  [...row].forEach((ch,x)=>{
   if(palette[ch]){
    g.fillStyle=palette[ch];
    g.fillRect(x*scale,y*scale,scale,scale);
   }
  });
 });
 return c;
}

const art={
 tree:sprite([
 "....gggg....","..ggGGGGgg..",".gGGGGGGGGg.",
 "gGGGGGGGGGGg","gGGGGGGGGGGg",
 ".gGGGGGGGGg..","..ggGGGGgg..",
 "....bbbb....","....bBBb....",
 "....bBBb....","....bBBb....",
 "...bbbbbb..."
 ]),
 rock:sprite([
 "....ssss....","..ssSSSSss..",
 ".sSSSSSSSSs.","sSSSSSSSSSSs",
 "sSSSSSSSSSSs",".sSSSSSSSSs.",
 "..ssssssss..","....ssss...."
 ]),
 herb:sprite([
 ".....gg.....","....gGg.....",
 "..ggGg.......","....gGg..gg..",
 ".....gg.gGg..","......gggg...",
 ".......bb....",".......bb...."
 ]),
 wood:sprite([
 ".............","..WWWWWWWW...",
 ".WBBBBBBBBW..","..WWWWWWWW..."
 ]),
 stone:sprite([
 "....ssss.....","..ssSSSSs....",
 ".sSSSSSSSSs..","sSSSSSSSSSSs.",
 "sSSSSSSSSSSs.","..ssssssss..."
 ]),
 gold:sprite([
 "....YYYY....","..YYCCCCYY..",
 ".YYCCCCCCYY.",".YYCCCCCCYY.",
 "..YYCCCCYY..","....YYYY...."
 ]),
 potion:sprite([
 "....cc....","....cc....",
 "...rrrr...","..rRRRRr..",
 "..rRRRRr..","..rRRRRr..",
 "...rrrr...","....rr...."
 ])
};

const person={
 down:[
 ["....pp....",".ppppppp..",".hphppph..","..hhhhh...",
 "...ww.....","..wwww....",".wwwwww...",".ww..ww..."],
 ["....pp....",".ppppppp..",".hphppph..","..hhhhh...",
 "...ww.....","..wwww....",".wwwwww...",".w....w..."]
 ],
 up:[
 ["....hh....",".hhhhhhh..",".hhhhhhh..","..hhhh....",
 "...ww.....","..wwww....",".wwwwww...",".ww..ww..."],
 ["....hh....",".hhhhhhh..",".hhhhhhh..","..hhhh....",
 "...ww.....","..wwww....",".wwwwww...",".w....w..."]
 ],
 left:[
 ["...pp.....","..ppppp....","..hphhh....","...hhhh....",
 "...ww......","..wwww.....",".wwwww.....",".ww..w....."],
 ["...pp.....","..ppppp....","..hphhh....","...hhhh....",
 "...ww......","..wwww.....",".wwwww.....",".w..ww....."]
 ],
 right:[
 [".....pp...","....ppppp..","....hhhph..","....hhhh...",
 ".....ww....","....wwww...","....wwwww..","....w..ww.."],
 [".....pp...","....ppppp..","....hhhph..","....hhhh...",
 ".....ww....","....wwww...","....wwwww..","....ww..w.."]
 ]
};

function drawSprite(img,x,y,w,h){
 ctx.drawImage(img,Math.round(x-w/2),Math.round(y-h/2),w,h);
}

let camX=0,camY=0;

function drawGround(x,y){
 const t=tileAt(x,y);
 const px=x*TILE-camX;
 const py=y*TILE-camY;

 if(plaza(x,y)){
  ctx.fillStyle="#b99460";
  ctx.fillRect(px,py,TILE,TILE);
  ctx.fillStyle="#d0ae78";
  if((x+y)%3===0)ctx.fillRect(px+5,py+5,4,4);
  if((x-y)%4===0)ctx.fillRect(px+22,py+20,3,3);
  return;
 }

 if(t===3){
  ctx.fillStyle="#28669a";
  ctx.fillRect(px,py,TILE,TILE);
  ctx.fillStyle="#438bb4";
  if(rand(x,y)>.5)ctx.fillRect(px+5,py+8,8,2);
  if(tileAt(x+1,y)!==3||tileAt(x-1,y)!==3||
     tileAt(x,y+1)!==3||tileAt(x,y-1)!==3){
   ctx.fillStyle="#b7a36b";
   ctx.fillRect(px,py,TILE,3);
  }
 }else{
  ctx.fillStyle=t===1?"#397d3e":"#579b4c";
  ctx.fillRect(px,py,TILE,TILE);

  if(path(x,y)){
   ctx.fillStyle="#ad8751";
   ctx.fillRect(px,py,TILE,TILE);
   ctx.fillStyle="#c19a5d";
   ctx.fillRect(px+5,py+7,3,2);
   ctx.fillRect(px+21,py+23,4,2);
  }else{
   ctx.fillStyle=t===1?"#4b9147":"#68a957";
   if(rand(x,y)>.65){
    ctx.fillRect(px+rand(x,y)*25,py+rand(y,x)*25,3,3);
   }
  }
 }
}

/* NHÀ CỬA NHIỀU KIỂU */
function drawHouse(h){
 const px=h.x*TILE-camX;
 const py=h.y*TILE-camY;
 const w=h.w*TILE;
 const colors=[
  ["#85502f","#b9783f","#573629"],
  ["#76513b","#c18a4c","#4b3028"],
  ["#8a4938","#d08a4e","#56352c"],
  ["#66513b","#b7a16a","#3e3028"]
 ];
 const c=colors[h.color];

 ctx.fillStyle="#30251d66";
 ctx.fillRect(px+5,py+12,w,48);

 ctx.fillStyle=c[0];
 ctx.fillRect(px+5,py+17,w-10,39);

 ctx.fillStyle=c[1];
 ctx.fillRect(px,py+8,w,17);
 ctx.fillRect(px+7,py+2,w-14,12);

 ctx.fillStyle=c[2];
 for(let i=0;i<5;i++){
  ctx.fillRect(px+i*(w/5),py+5,8,17);
 }

 ctx.fillStyle="#d7b87c";
 ctx.fillRect(px+w*.42,py+29,14,27);
 ctx.fillStyle="#35251d";
 ctx.fillRect(px+w*.46,py+34,7,22);

 ctx.fillStyle="#9bc4d1";
 ctx.fillRect(px+12,py+28,11,10);
 ctx.fillRect(px+w-24,py+28,11,10);
 ctx.fillStyle="#e7d4a0";
 ctx.fillRect(px+16,py+28,2,10);
 ctx.fillRect(px+12,py+32,11,2);
 ctx.fillRect(px+w-20,py+28,2,10);
 ctx.fillRect(px+w-24,py+32,11,2);
}

/* GIẾNG NƯỚC Ở QUẢNG TRƯỜNG */
function drawWell(){
 const x=48.5*TILE-camX;
 const y=35.5*TILE-camY;

 ctx.fillStyle="#6e5135";
 ctx.fillRect(x-23,y-13,46,27);
 ctx.fillStyle="#b8a078";
 ctx.fillRect(x-20,y-16,40,25);
 ctx.fillStyle="#367da0";
 ctx.fillRect(x-14,y-10,28,14);
 ctx.fillStyle="#8b6946";
 ctx.fillRect(x-24,y-19,48,6);
 ctx.fillRect(x-21,y+10,42,5);
 ctx.fillStyle="#5b3b29";
 ctx.fillRect(x-19,y-28,4,13);
 ctx.fillRect(x+15,y-28,4,13);
 ctx.fillRect(x-20,y-29,40,4);
 ctx.fillStyle="#e0c28b";
 ctx.fillRect(x-3,y-26,6,10);
}

/* HÀNG RÀO QUANH LÀNG */
function drawFence(){
 ctx.fillStyle="#70472d";
 // Hàng rào phía trên
 for(let x=23;x<=75;x++){
  if(x>=47&&x<=50)continue;
  const px=x*TILE-camX;
  const py=19*TILE-camY;
  ctx.fillRect(px,py,32,5);
  if(x%2===0)ctx.fillRect(px+4,py-5,5,15);
 }
 // Hàng rào phía dưới
 for(let x=23;x<=75;x++){
  if(x>=47&&x<=50)continue;
  const px=x*TILE-camX;
  const py=71*TILE-camY;
  ctx.fillRect(px,py,32,5);
  if(x%2===0)ctx.fillRect(px+4,py-5,5,15);
 }
 // Hai cạnh dọc
 for(let y=20;y<=70;y++){
  if(y>=46&&y<=49)continue;
  const py=y*TILE-camY;
  ctx.fillRect(23*TILE-camX,py,5,32);
  ctx.fillRect(75*TILE-camX,py,5,32);
  if(y%2===0){
   ctx.fillRect(23*TILE-camX-4,py+4,13,5);
   ctx.fillRect(75*TILE-camX-4,py+4,13,5);
  }
 }
}

/* ĐÈN ĐƯỜNG */
function drawLamp(x,y){
 const px=x*TILE-camX;
 const py=y*TILE-camY;
 ctx.fillStyle="#49382b";
 ctx.fillRect(px+14,py+5,5,27);
 ctx.fillStyle="#e2c77c";
 ctx.fillRect(px+8,py+1,17,12);
 ctx.fillStyle="#fff0a7";
 ctx.fillRect(px+12,py+4,9,6);
 ctx.fillStyle="#704c30";
 ctx.fillRect(px+10,py+29,14,4);
}

const lamps=[
 [45,27],[52,27],[45,41],[52,41],
 [31,28],[39,28],[59,28],[68,28],
 [31,38],[39,38],[59,38],[68,38],
 [31,58],[39,58],[59,58],[68,58]
];

function drawPlayer(){
 const f=Math.floor(player.frame)%2;
 const img=sprite(person[player.dir][f],3);
 const x=player.x-camX;
 const y=player.y-camY;
 drawSprite(img,x,y,30,36);

 if(player.attack>0){
  ctx.strokeStyle="#fff0a0";
  ctx.lineWidth=3;
  ctx.beginPath();
  ctx.arc(x+12,y-4,22,-1.3,1.2);
  ctx.stroke();
 }
}

function drawNPC(){
 const x=npc.x-camX;
 const y=npc.y-camY;
 drawSprite(sprite(person.down[0],3),x,y,29,34);
 ctx.fillStyle="#fff3b2";
 ctx.font="11px monospace";
 ctx.textAlign="center";
 ctx.fillText("TRƯỞNG LÀNG",x,y-26);
}

function drawWorld(){
 camX=player.x-vw/2;
 camY=player.y-vh/2;

 const x0=Math.max(0,Math.floor(camX/TILE)-2);
 const y0=Math.max(0,Math.floor(camY/TILE)-2);
 const x1=Math.min(W,Math.ceil((camX+vw)/TILE)+2);
 const y1=Math.min(H,Math.ceil((camY+vh)/TILE)+2);

 for(let y=y0;y<y1;y++){
  for(let x=x0;x<x1;x++)drawGround(x,y);
 }

 // Nhà được vẽ theo vị trí trong vùng camera
 houses.forEach(h=>{
  const hx=h.x*TILE-camX;
  const hy=h.y*TILE-camY;
  if(hx>-100&&hx<vw+100&&hy>-100&&hy<vh+100){
   drawHouse(h);
  }
 });

 drawFence();
 drawWell();
 lamps.forEach(p=>drawLamp(p[0],p[1]));

 trees.forEach(o=>{
  if(o.x>camX-40&&o.x<camX+vw+40&&
     o.y>camY-50&&o.y<camY+vh+50){
   drawSprite(art.tree,o.x-camX,o.y-camY,45,52);
  }
 });

 rocks.forEach(o=>{
  drawSprite(art.rock,o.x-camX,o.y-camY,30,23);
 });

 items.forEach(o=>{
  const img=art[o.type];
  if(img)drawSprite(img,o.x-camX,o.y-camY,22,24);
 });

 drawNPC();
 drawPlayer();
}

/* KIỂM TRA VA CHẠM */
function blocked(x,y){
 const tx=Math.floor(x/TILE);
 const ty=Math.floor(y/TILE);

 if(tx<1||ty<1||tx>=W-1||ty>=H-1)return true;
 if(tileAt(tx,ty)===3)return true;

 if(trees.some(t=>Math.abs(t.x-x)<23&&Math.abs(t.y-y)<25)){
  return true;
 }

 if(rocks.some(r=>Math.abs(r.x-x)<19&&Math.abs(r.y-y)<18)){
  return true;
 }

 // Va chạm với từng căn nhà
 for(const h of houses){
  const left=h.x*TILE-7;
  const right=(h.x+h.w)*TILE+7;
  const top=h.y*TILE+10;
  const bottom=(h.y+1.75)*TILE+8;
  if(x>left&&x<right&&y>top&&y<bottom)return true;
 }

 // Không đi xuyên hàng rào
 const nearFence=
  (Math.abs(y-19*TILE)<15&&x>23*TILE&&x<75*TILE&&
   !(x>47*TILE&&x<51*TILE))||
  (Math.abs(y-71*TILE)<15&&x>23*TILE&&x<75*TILE&&
   !(x>47*TILE&&x<51*TILE))||
  (Math.abs(x-23*TILE)<15&&y>19*TILE&&y<72*TILE&&
   !(y>46*TILE&&y<50*TILE))||
  (Math.abs(x-75*TILE)<15&&y>19*TILE&&y<72*TILE&&
   !(y>46*TILE&&y<50*TILE));

 if(nearFence)return true;
 return false;
}

/* ĐIỀU KHIỂN */
let keys={};
let joy={x:0,y:0};
let running=false;
let joyActive=false;

const joyEl=$("joy");
const stick=$("stick");

function joyMove(e){
 const r=joyEl.getBoundingClientRect();
 let dx=e.clientX-(r.left+r.width/2);
 let dy=e.clientY-(r.top+r.height/2);
 const max=35;
 const len=Math.hypot(dx,dy);

 if(len>max){
  dx=dx/len*max;
  dy=dy/len*max;
 }

 joy.x=dx/max;
 joy.y=dy/max;
 stick.style.left=(31+dx)+"px";
 stick.style.top=(31+dy)+"px";
}

function joyEnd(){
 joyActive=false;
 joy.x=0;joy.y=0;
 stick.style.left="31px";
 stick.style.top="31px";
}

joyEl.addEventListener("pointerdown",e=>{
 e.preventDefault();
 joyActive=true;
 joyEl.setPointerCapture(e.pointerId);
 joyMove(e);
});
joyEl.addEventListener("pointermove",e=>{
 if(joyActive)joyMove(e);
});
joyEl.addEventListener("pointerup",joyEnd);
joyEl.addEventListener("pointercancel",joyEnd);
joyEl.addEventListener("lostpointercapture",joyEnd);

addEventListener("keydown",e=>{
 keys[e.key.toLowerCase()]=true;
});
addEventListener("keyup",e=>{
 keys[e.key.toLowerCase()]=false;
});
addEventListener("blur",()=>{
 keys={};joyEnd();running=false;
});

$("run").addEventListener("pointerdown",e=>{
 e.preventDefault();running=true;
});
["pointerup","pointercancel","pointerleave"].forEach(ev=>{
 $("run").addEventListener(ev,()=>running=false);
});

/* TÚI ĐỒ */
let inventory=[];
let selected=-1;

const itemNames={
 herb:"Thảo dược",wood:"Gỗ",stone:"Đá",
 gold:"Vàng",potion:"Bình máu"
};
const itemDesc={
 herb:"Thảo dược dùng cho nhiệm vụ.",
 wood:"Một khúc gỗ.",
 stone:"Một viên đá.",
 gold:"Tiền vàng.",
 potion:"Hồi 30 HP."
};

function addItem(type){
 const old=inventory.find(i=>i.type===type);
 if(old)old.count++;
 else if(inventory.length<24)inventory.push({type,count:1});
 else{toast("Túi đồ đã đầy!");return;}
 renderInventory();
}

function renderInventory(){
 const el=$("slots");
 el.innerHTML="";
 for(let i=0;i<24;i++){
  const s=document.createElement("div");
  s.className="slot"+(i===selected?" selected":"");
  if(inventory[i]){
   const im=art[inventory[i].type];
   const c=document.createElement("canvas");
   c.width=32;c.height=32;
   const g=c.getContext("2d");
   g.imageSmoothingEnabled=false;
   g.drawImage(im,0,0,32,32);
   s.appendChild(c);
   const t=document.createElement("span");
   t.textContent=itemNames[inventory[i].type]+" x"+inventory[i].count;
   s.appendChild(t);
  }
  s.onclick=()=>{
   selected=i;showItem();renderInventory();
  };
  el.appendChild(s);
 }
}

function showItem(){
 const it=inventory[selected];
 $("itemInfo").textContent=it?
  itemNames[it.type]+": "+itemDesc[it.type]+" Số lượng: "+it.count:
  "Chọn một vật phẩm.";
}

function useItem(){
 const it=inventory[selected];
 if(!it)return;
 if(it.type==="potion"){
  if(player.hp===player.maxHp){toast("HP đang đầy!");return;}
  player.hp=Math.min(player.maxHp,player.hp+30);
  it.count--;
  if(!it.count)inventory.splice(selected,1);
  selected=-1;
  renderInventory();showItem();updateHP();
  toast("Đã hồi 30 HP!");
 }else toast("Không thể sử dụng vật phẩm này.");
}

function dropItem(){
 const it=inventory[selected];
 if(!it)return;
 items.push({x:player.x+24,y:player.y,type:it.type});
 it.count--;
 if(!it.count)inventory.splice(selected,1);
 selected=-1;
 renderInventory();showItem();
}

$("use").onclick=useItem;
$("drop").onclick=dropItem;
$("bagBtn").onclick=()=>{
 const el=$("inventory");
 el.style.display=el.style.display==="block"?"none":"block";
 renderInventory();showItem();
};
$("close").onclick=()=>$("inventory").style.display="none";

/* NHIỆM VỤ */
let quest=0,herbs=0;

function toast(s){
 const el=$("toast");
 el.textContent=s;
 el.style.display="block";
 clearTimeout(toast.timer);
 toast.timer=setTimeout(()=>el.style.display="none",1800);
}

function updateQuest(){
 $("quest").textContent=
 quest===0?"NHIỆM VỤ: Tìm trưởng làng":
 quest===1?"NHIỆM VỤ: Thu thập thảo dược "+herbs+"/3":
 "NHIỆM VỤ: Đã hoàn thành!";
}

function action(){
 const dist=Math.hypot(player.x-npc.x,player.y-npc.y);
 if(dist<65){
  if(quest===0){
   quest=1;
   toast("Trưởng làng: Hãy tìm 3 thảo dược!");
  }else if(quest===1&&herbs>=3){
   quest=2;
   addItem("gold");addItem("gold");addItem("potion");
   toast("Bạn đã hoàn thành nhiệm vụ!");
  }else if(quest===1){
   toast("Trưởng làng: Hãy tìm đủ 3 thảo dược.");
  }else toast("Trưởng làng: Cảm ơn bạn!");
  updateQuest();
  return;
 }

 let near=-1,best=55;
 items.forEach((o,i)=>{
  const d=Math.hypot(o.x-player.x,o.y-player.y);
  if(d<best){best=d;near=i;}
 });

 if(near>=0){
  const it=items.splice(near,1)[0];
  addItem(it.type);
  if(it.type==="herb"&&quest===1){
   herbs++;updateQuest();
   toast("Đã nhặt thảo dược "+herbs+"/3");
  }else toast("Đã nhặt: "+itemNames[it.type]);
  return;
 }

 player.attack=.25;
 toast("Bạn vung kiếm!");
}
$("action").onclick=action;

/* MINIMAP */
function drawMinimap(){
 mctx.clearRect(0,0,110,110);
 const scale=110/90;

 for(let y=0;y<H;y++){
  for(let x=0;x<W;x++){
   mctx.fillStyle=
    tileAt(x,y)===3?"#397eb0":
    tileAt(x,y)===1?"#285d32":"#5b9c4a";
   if(path(x,y)||plaza(x,y))mctx.fillStyle="#b28b52";
   mctx.fillRect(x*scale,y*scale,scale+1,scale+1);
  }
 }

 // Vị trí giếng
 mctx.fillStyle="#55b6d0";
 mctx.fillRect(48*scale,35*scale,4,4);

 mctx.fillStyle="#f0d16d";
 mctx.fillRect(53*scale,35*scale,4,4);

 mctx.fillStyle="white";
 mctx.fillRect(player.x/TILE*scale-2,player.y/TILE*scale-2,5,5);
}

function updateHP(){
 $("hp").style.width=(player.hp/player.maxHp*100)+"%";
 $("hpText").textContent=player.hp+" / "+player.maxHp+" HP";
}

/* VÒNG LẶP GAME */
let last=0;
let worldTime=0;

function loop(now){
 const dt=Math.min((now-last)/1000||0,.04);
 last=now;

 if($("inventory").style.display!=="block"){
  let dx=joy.x+
   (keys.d||keys.arrowright?1:0)-
   (keys.a||keys.arrowleft?1:0);
  let dy=joy.y+
   (keys.s||keys.arrowdown?1:0)-
   (keys.w||keys.arrowup?1:0);

  let len=Math.hypot(dx,dy);
  if(len>1){dx/=len;dy/=len;}

  if(len>.08){
   const speed=running?170:105;
   const nx=player.x+dx*speed*dt;
   const ny=player.y+dy*speed*dt;
   if(!blocked(nx,player.y))player.x=nx;
   if(!blocked(player.x,ny))player.y=ny;
   player.frame+=dt*10;

   if(Math.abs(dx)>Math.abs(dy)){
    player.dir=dx>0?"right":"left";
   }else player.dir=dy>0?"down":"up";
  }else player.frame=0;
 }

 if(player.attack>0)player.attack=Math.max(0,player.attack-dt);
 worldTime+=dt;

 ctx.clearRect(0,0,vw,vh);
 drawWorld();

 const shade=(Math.sin(worldTime*.07)+1)/2;
 ctx.fillStyle="rgba(13,23,48,"+(shade*.20)+")";
 ctx.fillRect(0,0,vw,vh);

 drawMinimap();
 updateHP();
 requestAnimationFrame(loop);
}

updateQuest();
updateHP();
renderInventory();
requestAnimationFrame(loop);

})();
</script>
</body>
</html>
