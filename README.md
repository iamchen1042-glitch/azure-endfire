[index.html](https://github.com/user-attachments/files/36591351/index.html)
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>蒼藍終焉：星爆火線</title>
<meta name="claude:search" content="A sci-fi shooting game menu with a glowing gun and animated blue circuit lines. Players open settings in an ocean scene, pick a language in a sky scene, and try a small target range. Also called Azure Endfire.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;800&display=swap">
<style>
*{box-sizing:border-box;margin:0;padding:0}
html,body{height:100%;overflow:hidden;background:#020818;color:#dff6ff;font-family:Orbitron,"Noto Sans TC","Microsoft JhengHei",sans-serif}
canvas{position:fixed;inset:0;width:100%;height:100%;touch-action:none}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{transition:none!important}}

@keyframes uin{from{opacity:0;transform:translateY(14px) scale(.985)}to{opacity:1;transform:none}}
@keyframes bpop{0%{transform:scale(1)}50%{transform:scale(1.06)}100%{transform:scale(1)}}
@keyframes bfloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-3px)}}
.ui.on .panel,.ui.eq.on .eqcol,#menu.on button{animation:uin .38s cubic-bezier(.2,.8,.2,1) both}
#menu.on button:nth-child(2){animation-delay:.06s}#menu.on button:nth-child(3){animation-delay:.12s}
button{transition:transform .15s,filter .15s,box-shadow .15s}
button:hover:not(:disabled){transform:translateY(-2px) scale(1.03);filter:brightness(1.12)}
button:active:not(:disabled){transform:scale(.96)}
.eqg:hover canvas,.card:hover canvas,.dcard:hover canvas{animation:bfloat 1.2s ease-in-out infinite}
button[aria-pressed=true]{animation:bpop .3s ease-out}
</style>
</head>
<body>
<canvas id="c"></canvas>
<style>
.ui{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;pointer-events:none;opacity:0;visibility:hidden;transition:opacity .4s,visibility .4s;overflow:auto;padding:16px}
.ui.on{opacity:1;visibility:visible}
.ui.on button,.ui.on .panel{pointer-events:auto}
button{font:800 17px Orbitron,"Noto Sans TC","Microsoft JhengHei",sans-serif;letter-spacing:3px;color:#dff6ff;background:rgba(20,120,255,.22);border:1px solid rgba(120,220,255,.7);padding:12px 34px;min-width:230px;cursor:pointer;backdrop-filter:blur(4px);clip-path:polygon(14px 0,100% 0,100% calc(100% - 14px),calc(100% - 14px) 100%,0 100%,0 14px)}
button:hover,button:focus-visible,button[aria-pressed=true]{background:rgba(60,180,255,.5);outline:none}
h1,h2{letter-spacing:4px;text-align:center;text-shadow:0 0 16px #19a8ff}
h1{position:absolute;top:7vh;font-size:clamp(24px,5vw,50px);width:100%}
#menu{justify-content:flex-end;padding-bottom:5vh}
.panel{margin:auto 0;flex:none;background:rgba(3,25,60,.45);border:1px solid rgba(120,220,255,.5);padding:22px;width:min(440px,100%);display:flex;flex-direction:column;gap:14px;align-items:center;backdrop-filter:blur(5px)}
.row{width:100%}
.row div{display:flex;justify-content:space-between;margin-bottom:6px;font-size:14px}
input[type=range]{width:100%;accent-color:#3cc8ff;cursor:pointer}
</style>
<h1 id="title" class="ui on" style="bottom:auto;left:0;right:0;padding:0"></h1>
<section id="menu" class="ui">
 <button data-go="play" data-t="play"></button>
 <button data-go="equip" data-t="equip"></button>
 <button data-go="set" data-t="set"></button>
</section>
<section id="set" class="ui"><div class="panel">
 <h2 data-t="set"></h2>
 <label class="row"><div><span data-t="music"></span><output id="om"></output></div><input type="range" id="music" min="0" max="100"></label>
 <label class="row"><div><span data-t="sfx"></span><output id="os"></output></div><input type="range" id="sfx" min="0" max="100"></label>
 <label class="row"><div><span data-t="sens"></span><output id="oe"></output></div><input type="range" id="sens" min="0" max="100"></label>
 <button data-go="coat" data-t="coat"></button>
 <button data-go="lang" data-t="lang"></button>
 <button id="autoBtn" style="display:none"></button>
 <button data-go="menu" data-t="back"></button>
</div></section>
<section id="skin" class="ui"><div class="panel">
 <h2 data-t="skin"></h2>
 <canvas id="preview" width="474" height="315" style="position:static;width:220px;height:146px;flex:none"></canvas>
 <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%">
 <button data-skin="basic" data-t="basic"></button><button data-skin="rainbow" data-t="rainbow"></button><button data-skin="hacker" data-t="hacker"></button>
 <button data-skin="black" data-t="black"></button><button data-skin="clear" data-t="clear"></button><button data-skin="glass" data-t="glass"></button></div>
 <button data-go="set" data-t="back"></button>
</div></section>
<section id="coat" class="ui"><div class="panel">
 <h2 data-t="coat"></h2>
 <canvas id="pawview" width="440" height="260" style="position:static;width:220px;height:130px;flex:none"></canvas>
 <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;width:100%">
 <button data-coat="tabby" data-t="tabby"></button><button data-coat="orange" data-t="orange"></button><button data-coat="black" data-t="blackcat"></button>
 <button data-coat="white" data-t="white"></button><button data-coat="tuxedo" data-t="tuxedo"></button><button data-coat="calico" data-t="calico"></button></div>
 <button data-go="set" data-t="back"></button>
</div></section>
<section id="lang" class="ui"><div class="panel">
 <h2 data-t="lang"></h2>
 <button data-lang="zh">國語（台灣）</button>
 <button data-lang="ja">日本語</button>
 <button data-lang="en">English</button>
 <button data-go="set" data-t="back"></button>
</div></section>
<style>
#black{position:fixed;inset:0;background:#000;opacity:0;pointer-events:none;transition:opacity .6s;z-index:5}
#black.on{opacity:1;pointer-events:auto}
input[type=text]{font:500 20px Orbitron,"Noto Sans TC","Microsoft JhengHei",sans-serif;color:#dff6ff;background:rgba(0,20,50,.7);border:1px solid #6fdcff;padding:12px;width:100%;text-align:center;outline-color:#6fdcff}
.bar{width:100%;height:8px;border:1px solid #6fdcff}.bar i{display:block;height:100%;width:0;background:#3cc8ff}
.panel [data-coat],.panel [data-skin]{min-width:0;padding:10px 6px;font-size:14px}
.avrow{display:flex;gap:10px;justify-content:center;width:100%}
.avb{min-width:0;width:104px;padding:8px 4px;display:flex;flex-direction:column;align-items:center;gap:4px;font-size:13px;letter-spacing:1px}
.avb canvas{position:static;width:64px;height:64px}
.avrow{flex-wrap:wrap}.avb{width:76px}.avb canvas{width:56px;height:56px}
.dhunt{width:220px;height:190px;justify-content:center;color:#ff3b4a;border-color:#ff3b4a;text-shadow:0 0 10px #ff3b4a}.dhunt b{font-size:30px;color:#ff3b4a}
.lockb{opacity:.6}.hcardb{width:min(240px,42vw)}.hcardb small{font-size:13px;opacity:.9}
#toast{position:fixed;left:50%;bottom:12%;transform:translateX(-50%);background:rgba(0,10,30,.92);border:1px solid #6fdcff;color:#dff6ff;padding:12px 26px;font-size:20px;letter-spacing:2px;z-index:9;opacity:0;pointer-events:none;transition:opacity .25s}
#toast.on{opacity:1}
.hcard{width:min(300px,70vw);height:auto;border-radius:10px;box-shadow:0 0 30px rgba(255,60,80,.5);position:static}
.drow{display:flex;gap:16px;flex-wrap:wrap;justify-content:center;width:100%}
.dcard{min-width:0;width:min(260px,44vw);padding:10px;display:flex;flex-direction:column;align-items:center;gap:8px;letter-spacing:1px}
.dcard canvas{position:static;width:100%;height:auto;border-radius:6px}
.dcard b{font-size:18px}
.dmode{width:200px;height:130px;justify-content:center}.dmode b{font-size:34px}.dmode small{opacity:.8;font-size:13px}
.dcard:disabled{opacity:.45;cursor:not-allowed}
.dopp{width:min(200px,30vw)}.dopp canvas{background:rgba(150,190,230,.14)}
#rematch{position:fixed;right:18px;bottom:18px;display:none;z-index:3;font-size:20px;padding:14px 34px}
</style>
<section id="name" class="ui"><form class="panel" id="nameForm">
 <h2 data-t="naming"></h2>
 <input type="text" id="nick" maxlength="16" autocomplete="off">
 <div class="avrow" id="avrow"></div>
 <button type="button" id="dice" data-t="dice"></button>
 <button type="submit" data-t="ok"></button>
 <button type="button" data-go="menu" data-t="back"></button>
</form></section>
<section id="mode" class="ui"><div class="panel"><h2 id="who"></h2>
 <button data-mode="tutorial" data-t="tutorial"></button><button data-mode="practice" data-t="practice"></button><button data-mode="match" data-t="versus"></button><button data-go="menu" data-t="back"></button></div></section>
<section id="dsel" class="ui"><div class="panel" style="width:min(940px,100%)"><h2 id="dtitle"></h2><div id="dbody" style="width:100%"></div><button id="dback"></button></div></section>
<section id="bcard" class="ui"><div class="panel" style="width:min(760px,100%)"><h2 id="btitle" style="color:#ff3b4a"></h2><div class="drow" id="brow"></div><button id="bback"></button></div></section>
<div id="dropc" class="modal"><div class="panel"><canvas id="dropCv" class="hcard" width="360" height="500"></canvas><h2 id="dropTxt" style="color:#ffd54a"></h2><button id="dropHome"></button><button id="dropStay"></button></div></div>
<div id="toast"></div>
<button id="rematch"></button>
<div id="black"></div>
<style>
#title i{font-style:normal;display:inline-block;white-space:pre;opacity:0;animation:appear .8s ease-out forwards}
@keyframes appear{from{opacity:0;transform:translateY(14px);filter:blur(8px)}to{opacity:1;transform:none;filter:none}}
@media (prefers-reduced-motion:reduce){#title i{animation:none;opacity:1}}
.modal{position:fixed;inset:0;z-index:4;display:none;align-items:center;justify-content:center;background:rgba(0,5,15,.66);padding:16px;overflow:auto}
.modal.on{display:flex}
#cards{width:100%;display:flex;flex-direction:column;gap:6px}
#cards h3{font-size:13px;letter-spacing:3px;color:#9fdcf5}
#skip{position:fixed;right:18px;bottom:18px;display:none;z-index:3;min-width:0;padding:10px 26px}
#skip.on{display:block}
#dance .panel{width:min(460px,100%);max-height:100%;overflow:auto;padding:16px}
#dlist{display:flex;flex-wrap:wrap;gap:10px;justify-content:center}
#dlist button.card{height:64px;justify-content:center;font-size:15px}
#zmenu .panel{width:min(460px,100%);max-height:100%;overflow:auto;gap:8px;padding:14px}
#zlist{width:100%;display:flex;flex-direction:column;gap:6px}
.zrow{display:flex;align-items:center;gap:10px}
.zrow canvas{position:static;width:56px;height:56px;background:rgba(150,190,230,.18);border-radius:8px}
.zrow span{flex:1;text-align:left}
.zrow b{width:26px;text-align:center;font-size:20px}
.zrow button{min-width:0;width:40px;padding:6px 0;font-size:20px;letter-spacing:0}
.zrow button:disabled{opacity:.3}
.cardrow{display:flex;gap:10px;flex-wrap:wrap}
button.card{min-width:0;width:128px;padding:6px;display:flex;flex-direction:column;align-items:center;gap:2px;background:rgba(10,14,24,.85);font-size:12px;letter-spacing:1px}
button.card[aria-pressed=true]{border:2px solid #ffd54a;background:rgba(80,60,10,.6)}
button.card canvas{position:static;width:110px;height:60px}
#armory .panel{width:min(600px,100%);max-height:100%;overflow:auto;gap:8px;padding:16px}
#maps{background:#fff;color:#10233f}
#maps h2{text-shadow:none}
#maps .mapcards{display:flex;gap:22px;flex-wrap:wrap;justify-content:center}
#maps button{color:#10233f;background:#f2f5fa;border:2px solid #10233f;clip-path:none;border-radius:14px}
#maps button:hover,#maps button:focus-visible{background:#dbe9ff}
#maps .mapcard{width:min(320px,86vw);padding:12px;display:flex;flex-direction:column;align-items:center;gap:8px}
#maps .mapcard canvas{position:static;width:100%;height:auto;border-radius:8px}
#maps .mapcard b{font-size:30px;line-height:1.2}
</style>
<section id="maps" class="ui"><h2 data-t="pickmap"></h2>
 <div class="mapcards">
  <button class="mapcard" data-map="digit"><canvas id="mapDigit" width="320" height="190"></canvas><b>∞</b></button>
  <button class="mapcard" data-map="arena"><canvas id="mapArena" width="320" height="190"></canvas><b data-t="arena" style="font-size:20px"></b></button>
  <button class="mapcard" data-map="station"><canvas id="mapStation" width="320" height="190"></canvas><b id="nStation" style="font-size:20px"></b></button>
  <button class="mapcard" data-map="white"><canvas id="mapWhite" width="320" height="190"></canvas><b id="nWhite" style="font-size:20px"></b></button>
  <button class="mapcard" data-map="desert"><canvas id="mapDesert" width="320" height="190"></canvas><b id="nDesert" style="font-size:20px"></b></button>
 </div>
 <button data-go="mode" data-t="back"></button></section>
<div id="confirm" class="modal"><div class="panel"><h2 data-t="leaveQ"></h2><button id="yes" data-t="yes"></button><button id="no" data-t="no"></button></div></div>
<div id="armory" class="modal"><div class="panel"><h2 data-t="armory"></h2><div id="cards"></div><button id="armoryDone" data-t="sure"></button></div></div>
<button id="skip" data-t="skip"></button>
<div id="dance" class="modal"><div class="panel"><h2 data-t="dmenu"></h2><div id="dlist"></div><button id="dDone" data-t="sure"></button></div></div>
<div id="zmenu" class="modal"><div class="panel"><h2 data-t="zmenu"></h2><div id="zlist"></div><b id="ztotal"></b><button id="zDone" data-t="sure"></button></div></div>
<script>"use strict";
/* "Starburst MK-I": a 3D rifle built from tapered blocks. x right, y up, z towards the muzzle. */
const SKINS=["basic","rainbow","hacker","black","clear","glass"];
const PART={body:[],mag:[],handle:[]};
/* a = [z, halfWidth, yBottom, yTop] at one end, b at the other; long blocks are sliced so depth sorting stays right */
function addBlock(list,m,a,b,xo=0){const n=Math.max(1,Math.ceil(Math.abs(b[0]-a[0])/.16));
 for(let i=0;i<n;i++){const q=[i/n,(i+1)/n].map(k=>a.map((v,j)=>v+(b[j]-v)*k)),p=[];
  for(const[z,w,y0,y1]of q)p.push([xo-w,y0,z],[xo+w,y0,z],[xo+w,y1,z],[xo-w,y1,z]);list.push({m,p,first:i===0,last:i===n-1})}}
(function(){
 /* m: 0 shell, 1 dark, 2 plate, 3 glow.  a/b = [z, halfWidth, yBottom, yTop] */
 const add=(part,...a)=>addBlock(PART[part],...a);
 const B=(...a)=>add("body",...a);
 /* stock */
 B(1,[-.5,.032,-.13,.035],[-.45,.032,-.14,.04]);B(0,[-.45,.028,-.12,.04],[-.28,.03,-.03,.045]);B(2,[-.45,.012,.04,.058],[-.26,.012,.045,.062]);B(1,[-.28,.024,-.05,.02],[-.2,.034,-.05,.04]);
 /* receiver, grip, trigger guard */
 B(0,[-.2,.045,-.05,.055],[.2,.048,-.05,.055]);B(2,[-.19,.03,.055,.072],[.19,.03,.055,.072]);B(1,[-.1,.026,-.2,-.05],[-.04,.026,-.19,-.05]);B(1,[-.02,.008,-.1,-.085],[.1,.008,-.1,-.085]);
 for(const s of[-1,1]){B(2,[-.14,.004,-.03,.035],[.14,.004,-.01,.04],s*.05);B(3,[-.12,.003,.006,.018],[.16,.003,.018,.03],s*.056)}
 /* handguard with vents and fins */
 B(0,[.2,.05,-.045,.06],[.52,.036,-.025,.052]);B(1,[.22,.03,-.075,-.045],[.46,.022,-.05,-.028]);
 for(let i=0;i<4;i++){const z=.24+i*.07;for(const s of[-1,1])B(3,[z,.003,-.012,.028],[z+.03,.003,-.008,.028],s*(.051-i*.0033));B(1,[z,.018,.06-i*.002,.082-i*.002],[z+.04,.018,.06-i*.002,.074-i*.002])}
 /* twin rails around an energy core, then the muzzle */
 B(1,[.52,.011,.026,.05],[.86,.009,.026,.046]);B(1,[.52,.011,-.026,-.004],[.86,.009,-.022,-.004]);B(3,[.52,.007,.004,.018],[.84,.006,.004,.018]);
 for(const z of[.6,.72])B(2,[z,.02,-.032,.056],[z+.022,.02,-.032,.056]);
 B(0,[.84,.026,-.038,.062],[.93,.022,-.03,.054]);B(3,[.93,.012,0,.022],[.945,.012,0,.022]);
 /* holographic sight */
 B(1,[-.08,.022,.072,.092],[.08,.022,.072,.092]);for(const s of[-1,1])B(0,[-.01,.005,.092,.162],[.02,.005,.092,.156],s*.04);B(0,[-.01,.045,.16,.17],[.02,.045,.154,.164]);
 /* magazine, slanted forward, with a charge window */
 add("mag",1,[.035,.028,-.2,-.05],[.135,.028,-.2,-.05]);add("mag",2,[.05,.032,-.225,-.195],[.155,.032,-.225,-.195]);
 for(const s of[-1,1])add("mag",3,[.07,.003,-.17,-.075],[.095,.003,-.17,-.075],s*.03);
 add("handle",2,[-.12,.016,.01,.032],[-.07,.016,.01,.032],.062);
})();
/* the other weapons. colours: 0 shell, 1 dark, 2 plate, 3 glow, 4 and 5 extras */
const MODELS={rifle:{parts:PART,muzzle:[0,.012,.945],alpha:1,pal:["#1b3a5c","#070d17","#7fe8ff","#f2ffff","#1796cf","#9a4dff"]}};
function model(id,muzzle,pal,alpha,build){const parts={body:[],mag:[],handle:[]};
 const tool=name=>(m,a,b,xo)=>addBlock(parts[name],m,a,b,xo);build(tool("body"),tool("mag"),tool("handle"));MODELS[id]={parts,muzzle,pal,alpha}}
model("rpg",[0,.02,.86],["#2c2f33","#17191c","#4b5057","#5fe8ff","#8a4b2a","#5f7236"],1,(B,M)=>{
 B(4,[-.55,.062,-.042,.082],[-.42,.048,-.028,.068]);B(4,[-.42,.048,-.028,.068],[-.1,.048,-.028,.068]);B(3,[-.1,.052,-.032,.072],[-.075,.052,-.032,.072]);
 B(0,[-.075,.042,-.022,.062],[.6,.038,-.018,.058]);for(const z of[.08,.36,.56])B(2,[z,.047,-.027,.067],[z+.03,.047,-.027,.067]);
 B(4,[-.05,.016,-.19,-.022],[.01,.016,-.19,-.022]);B(4,[.22,.016,-.17,-.022],[.27,.016,-.17,-.022]);B(1,[-.02,.02,-.07,-.022],[.12,.02,-.07,-.022]);
 B(1,[.1,.012,.058,.13],[.14,.012,.058,.12],-.04);B(1,[.46,.006,.058,.13],[.49,.006,.058,.12]);
 M(1,[.6,.022,-.002,.042],[.66,.022,-.002,.042]);M(5,[.66,.03,-.01,.05],[.74,.075,-.055,.095]);M(5,[.74,.075,-.055,.095],[.82,.062,-.042,.082]);M(5,[.82,.062,-.042,.082],[.94,.012,.008,.032]);M(3,[.94,.012,.008,.032],[.965,.006,.014,.026]);
});
model("super",[0,.03,.9],["#eef3f8","#161b22","#b9c6d4","#58f4ff"],1,(B,M)=>{
 B(0,[-.5,.02,-.17,-.12],[-.45,.02,-.04,.05]);B(0,[-.45,.022,.0,.055],[-.2,.03,.005,.065]);B(2,[-.42,.024,.055,.07],[-.3,.024,.055,.07]);B(3,[-.4,.028,.018,.038],[-.28,.028,.018,.038]);
 B(0,[-.2,.042,-.05,.075],[.02,.05,-.06,.09]);for(const s of[-1,1]){B(1,[-.13,.006,-.028,.066],[-.05,.006,-.028,.066],s*.052);B(3,[-.11,.004,-.005,.043],[-.07,.004,-.005,.043],s*.06)}
 B(0,[.02,.046,-.06,.085],[.4,.036,-.07,.07]);B(0,[.4,.036,-.07,.07],[.82,.016,.005,.06]);B(1,[.1,.03,-.13,-.06],[.34,.02,-.1,-.065]);B(1,[-.1,.022,-.17,-.045],[-.04,.022,-.16,-.045]);
 for(const s of[-1,1])B(3,[.08,.004,-.012,.032],[.6,.004,.006,.038],s*.042);B(1,[.42,.012,.07,.082],[.74,.008,.058,.068]);B(2,[.82,.02,.0,.066],[.9,.012,.012,.052]);B(3,[.9,.008,.022,.04],[.93,.008,.022,.04]);
});
const sniperB=(B,M,H)=>{
 B(1,[-.62,.012,-.17,.085],[-.56,.02,-.17,.085]);B(0,[-.56,.022,.02,.075],[-.24,.032,0,.06]);B(4,[-.54,.014,-.15,-.11],[-.24,.026,-.05,-.01]);B(5,[-.5,.026,.076,.09],[-.3,.028,.076,.09]);
 B(0,[-.24,.048,-.06,.062],[.1,.052,-.066,.066]);B(0,[.1,.052,-.066,.066],[.36,.034,-.04,.05]);B(1,[-.12,.024,-.2,-.06],[-.05,.02,-.19,-.055]);
 B(1,[.36,.016,-.006,.032],[1.02,.011,.001,.025]);for(const s of[-1,1]){B(4,[.34,.008,-.045,-.02],[.94,.004,-.006,.006],s*.03);B(3,[-.2,.003,-.008,.01],[.34,.003,-.008,.01],s*.056)}
 B(3,[.36,.005,.046,.056],[.96,.004,.028,.034]);for(const z of[.5,.66,.82])B(2,[z,.026,-.012,.044],[z+.035,.026,-.012,.044]);
 B(1,[1.02,.03,-.014,.04],[1.14,.026,-.01,.036]);for(const s of[-1,1])B(2,[1.1,.008,-.012,.038],[1.24,.001,.01,.016],s*.03);B(3,[1.14,.008,.004,.022],[1.17,.008,.004,.022]);
 for(const s of[-1,1]){B(2,[-.2,.008,.02,.06],[.28,.002,.03,.04],s*.07);B(5,[-.34,.007,.0,.04],[-.04,.002,.015,.022],s*.082);B(2,[-.06,.006,-.05,-.02],[.3,.001,-.045,-.04],s*.072)}
 for(let i=0;i<5;i++){const z=-.5+i*.1;B(i%2?5:2,[z,.012,.075,.09],[z+.05,.001,.15+i*.008,.156+i*.008])}
 B(1,[-.14,.022,.115,.162],[.2,.022,.115,.162]);B(1,[.2,.032,.108,.17],[.29,.036,.104,.174]);B(3,[.29,.026,.115,.163],[.3,.026,.115,.163]);B(5,[-.16,.024,.113,.164],[-.14,.024,.113,.164]);
 B(1,[-.08,.01,.064,.115],[-.04,.01,.064,.115]);B(1,[.12,.01,.064,.115],[.16,.01,.064,.115]);
 for(const s of[-1,1])B(1,[.56,.005,-.02,-.005],[.34,.005,-.1,-.085],s*.045);
 M(1,[.03,.026,-.13,-.06],[.13,.026,-.125,-.055]);M(3,[.04,.028,-.1,-.085],[.12,.028,-.095,-.08]);H(2,[-.16,.02,.008,.034],[-.1,.02,.008,.034],.075);
};
model("sniper",[0,.012,1.22],["#1b3a5c","#070d17","#7fe8ff","#f2ffff","#1796cf","#9a4dff"],.93,sniperB);
model("revolver",[0,.046,.42],["#b9c0c9","#3c424b","#e3e8ee","#5fe8ff","#8a2f22","#9a4dff"],1,(B,M,H)=>{
 /* frame, top strap, barrel with rib and under-lug, ejector rod, crown and sights */
 B(0,[-.05,.027,0,.07],[.14,.028,0,.07]);B(0,[-.12,.02,.058,.08],[.14,.02,.062,.08]);B(1,[-.12,.014,.078,.092],[-.1,.014,.078,.092]);B(3,[-.108,.004,.08,.09],[-.1,.004,.08,.09]);
 B(1,[.14,.017,.033,.059],[.4,.015,.035,.057]);B(2,[.14,.007,.059,.072],[.4,.006,.057,.068]);B(1,[.16,.013,.011,.034],[.37,.012,.013,.034]);B(2,[.16,.004,.02,.026],[.36,.004,.02,.026],.016);
 B(2,[.4,.022,.029,.064],[.42,.022,.029,.064]);B(3,[.38,.005,.064,.088],[.405,.005,.064,.082]);B(1,[.2,.006,.007,.016],[.39,.006,.007,.016]);
 for(const s of[-1,1]){B(3,[.15,.003,.043,.049],[.4,.003,.043,.049],s*.0165);B(2,[-.04,.002,.0,.07],[.14,.002,.0,.07],s*.028)}
 /* hammer, trigger, guard */
 B(1,[-.15,.009,.055,.108],[-.115,.011,.045,.082]);B(2,[-.16,.011,.095,.108],[-.135,.012,.092,.108]);B(3,[-.055,.004,-.028,.016],[-.04,.004,-.03,.012]);B(1,[-.1,.006,-.045,-.036],[.02,.006,-.045,-.036]);B(1,[.02,.006,-.045,-.01],[.03,.006,-.045,-.01]);B(1,[-.1,.006,-.045,-.01],[-.09,.006,-.045,-.01]);
 /* grip with screws and butt plate */
 B(4,[-.2,.026,-.19,-.045],[-.12,.028,-.1,.035]);B(1,[-.215,.03,-.205,-.185],[-.19,.03,-.205,-.185]);B(2,[-.165,.0,-.12,-.1],[-.155,.0,-.12,-.1],.029);B(2,[-.165,.0,-.12,-.1],[-.155,.0,-.12,-.1],-.029);
 /* cylinder: flutes, chambers, centre pin */
 M(2,[.015,.036,.01,.078],[.13,.036,.01,.078]);M(1,[.014,.038,.036,.052],[.13,.038,.036,.052]);for(const z of[.04,.075,.11])for(const s of[-1,1])M(3,[z,.004,.014,.074],[z+.008,.004,.014,.074],s*.037);
 for(let i=0;i<6;i++){const a=i/6*Math.PI*2,cx=Math.cos(a)*.024,cy=.044+Math.sin(a)*.024;M(1,[.13,.0065,cy-.0065,cy+.0065],[.133,.0065,cy-.0065,cy+.0065],cx)}
 M(3,[.13,.004,.04,.048],[.137,.004,.04,.048]);
});
model("grenade",[0,0,0],["#59763a","#31491c","#a9c56f","#c9d98a"],1,(B)=>{
 B(1,[-.06,.025,-.025,.025],[-.045,.052,-.052,.052]);B(0,[-.045,.056,-.056,.056],[0,.068,-.068,.068]);B(1,[0,.07,-.07,.07],[.012,.07,-.07,.07]);B(0,[.012,.068,-.068,.068],[.055,.052,-.052,.052]);
 B(1,[.055,.024,-.024,.024],[.09,.024,-.024,.024]);B(2,[.09,.012,-.014,.05],[.104,.012,-.014,.05]);B(2,[-.02,.008,.068,.082],[.09,.008,.03,.044],.01);
});
const sgBody=(B,M,H)=>{
 B(0,[-.58,.032,-.2,-.03],[-.3,.034,-.12,.05]);B(1,[-.6,.034,-.205,-.19],[-.56,.034,-.205,-.19]);
 B(1,[-.3,.042,-.07,.065],[.06,.044,-.07,.065]);B(2,[-.22,.045,-.02,.035],[-.06,.045,-.02,.035]);B(3,[-.04,.046,.0,.01],[.02,.046,.0,.01]);
 B(0,[-.13,.024,-.2,-.07],[-.07,.024,-.19,-.07]);B(1,[-.02,.008,-.1,-.085],[.1,.008,-.1,-.085]);
 B(1,[.06,.022,-.004,.05],[1.0,.019,-.004,.05]);B(4,[.06,.017,-.052,-.012],[.82,.016,-.052,-.012]);
 for(const z of[.2,.5,.8])B(2,[z,.024,-.056,.054],[z+.03,.024,-.056,.054]);
 M(0,[.28,.03,-.075,-.005],[.56,.03,-.075,-.005]);M(2,[.28,.034,-.07,-.04],[.3,.034,-.07,-.04]);
 B(2,[.1,.034,.05,.11],[.55,.034,.05,.115]);B(2,[.12,.026,.11,.135],[.5,.026,.11,.135]);for(const z of[.16,.34,.52])B(5,[z,.038,.048,.118],[z+.025,.038,.048,.118]);
 B(3,[.3,.01,.118,.136],[.34,.01,.118,.136]);B(1,[.55,.012,.07,.092],[.62,.012,.062,.086]);
 B(1,[1.0,.027,-.012,.056],[1.07,.025,-.01,.054]);B(3,[1.07,.014,.006,.03],[1.085,.014,.006,.03]);
};
model("shotgun",[0,.02,1.06],["#5a4430","#16181c","#c79a45","#ff9a3a","#8a8f99","#7a2f22"],1,sgBody);
model("hook",[0,.03,.62],["#6b727c","#1c1f25","#c79a45","#5fe8ff","#8a8f99","#7a2f22"],1,(B,M,H)=>{
 B(0,[-.14,.036,-.06,.06],[.22,.04,-.06,.06]);B(2,[-.1,.04,.0,.04],[.18,.044,0,.04]);B(3,[-.02,.01,.06,.075],[.1,.01,.06,.075]);
 B(1,[-.12,.022,-.2,-.06],[-.06,.022,-.19,-.06]);B(1,[-.02,.008,-.1,-.085],[.1,.008,-.1,-.085]);
 B(1,[.22,.028,-.02,.04],[.5,.025,-.02,.04]);B(4,[.5,.03,-.03,.05],[.54,.03,-.03,.05]);
 for(const s of[-1,1]){B(2,[.54,.006,-.03,.06],[.66,.004,.0,.02],s*.035);B(2,[.62,.004,-.005,.02],[.7,.002,.01,.03],s*.02)}
 M(5,[-.14,.05,-.04,.04],[-.04,.05,-.04,.04]);for(const z of[-.12,-.08,-.04])M(4,[z,.054,-.044,.044],[z+.015,.054,-.044,.044]);
});
/* extra flair bolted onto every gun: glowing rings round the barrel, swept blades, light strips */
(function(){
 const flair=(id,{rings,r,cy,fins,strip})=>{const B=(mat,a,b,xo)=>addBlock(MODELS[id].parts.body,mat,a,b,xo);
  for(const z of rings){for(const s of[-1,1]){B(3,[z,.006,cy-r,cy+r],[z+.022,.006,cy-r,cy+r],s*r);B(3,[z,r,cy+s*r-.005,cy+s*r+.005],[z+.022,r,cy+s*r-.005,cy+s*r+.005])}}
  const[z0,y0,w,wk=1]=fins,M_=MODELS[id];M_.parts.wingL=[];M_.parts.wingR=[];
  for(const s of[-1,1]){const nm=s<0?"wingL":"wingR",Wn=(m,a,b,xo)=>addBlock(M_.parts[nm],m,a,b,xo);M_.parts[nm].hinge=[s*w,y0,z0];
   Wn(2,[z0,.018,y0-.01,y0+.02],[z0-.42*wk,.003,y0+.22*wk,y0+.236*wk],s*w);Wn(2,[z0+.22*wk,.015,y0-.01,y0+.015],[z0-.06*wk,.003,y0+.14*wk,y0+.15*wk],s*(w+.014));Wn(3,[z0-.02,.005,y0+.01,y0+.03],[z0-.32*wk,.002,y0+.18*wk,y0+.19*wk],s*w+s*.014);
   const[a,b,y,xo]=strip;B(3,[a,.004,y,y+.011],[b,.004,y,y+.011],s*xo)}};
 flair("rifle",{rings:[.66,.76,.86],r:.038,cy:.012,fins:[-.14,.05,.058],strip:[-.2,.42,-.004,.054]});
 flair("rpg",{rings:[.14,.3,.46],r:.062,cy:.02,fins:[-.24,.05,.066],strip:[-.05,.55,.014,.046]});
 flair("super",{rings:[.66,.76],r:.05,cy:.03,fins:[-.26,.06,.052],strip:[-.18,.3,-.04,.054]});
 flair("sniper",{rings:[.5,.68,.86],r:.042,cy:.012,fins:[-.3,.03,.09],strip:[-.2,.3,-.052,.05]});
 flair("revolver",{rings:[.24,.31],r:.028,cy:.046,fins:[-.04,.058,.024,.22],strip:[.06,.3,.043,.02]});
 const spikes=(id,z0,n,y0,step)=>{const B=(m,a,b,xo)=>addBlock(MODELS[id].parts.body,m,a,b,xo);for(let i=0;i<n;i++){const z=z0+i*step;B(i%2?5:2,[z,.014,y0,y0+.01],[z+step*.8,.002,y0+.07+(i%3)*.03,y0+.078+(i%3)*.03])}};
 spikes("hook",.2,5,.04,.1);spikes("rifle",.28,5,.04,.12);spikes("super",.3,4,.06,.12);spikes("rpg",.05,4,.06,.12);
 /* super rifle optic */
 const B=(mat,a,b)=>addBlock(MODELS.super.parts.body,mat,a,b);
 B(1,[-.12,.008,.08,.11],[-.09,.008,.08,.11]);B(1,[.08,.008,.075,.11],[.11,.008,.075,.11]);B(0,[-.18,.028,.108,.162],[.16,.028,.108,.162]);B(1,[.16,.038,.098,.172],[.21,.04,.096,.174]);B(3,[.21,.03,.106,.164],[.218,.03,.106,.164]);B(3,[-.19,.022,.114,.156],[-.18,.022,.114,.156]);
})();
/* ---- alternative looks ("原版"): same grip / magazine layout as the crystal guns so the hand animations still fit ---- */
const rifle2B=(B,M,H)=>{
 B(0,[-.56,.03,-.13,.045],[-.3,.032,-.09,.052]);B(1,[-.57,.032,-.135,.05],[-.555,.032,-.135,.05]);B(0,[-.3,.03,-.06,.052],[-.2,.032,-.05,.056]);
 B(1,[-.2,.042,-.055,.06],[.22,.042,-.055,.06]);B(2,[-.18,.036,.06,.072],[.2,.036,.06,.072]);B(4,[-.13,.022,-.2,-.05],[-.07,.022,-.19,-.05]);B(1,[-.02,.007,-.1,-.085],[.1,.007,-.1,-.085]);
 B(0,[.2,.042,-.05,.01],[.52,.036,-.04,.02]);B(0,[.22,.036,.02,.058],[.5,.03,.03,.056]);B(2,[.24,.012,.058,.078],[.66,.01,.058,.072]);
 B(1,[.5,.011,0,.03],[.9,.009,.004,.028]);B(1,[.8,.014,.02,.06],[.84,.014,.02,.06]);B(1,[.8,.004,.06,.09],[.82,.004,.06,.09]);B(2,[.9,.017,-.004,.04],[.97,.015,0,.036]);
 B(1,[.14,.011,.06,.09],[.19,.011,.06,.09]);B(5,[.2,.04,-.056,-.05],[.24,.04,-.056,-.05]);
 M(2,[-.01,.022,-.12,-.05],[.03,.022,-.14,-.06]);M(2,[.03,.022,-.14,-.06],[.08,.022,-.185,-.09]);M(2,[.08,.022,-.185,-.09],[.14,.022,-.22,-.14]);
 H(2,[-.12,.016,.01,.032],[-.07,.016,.01,.032],.062);
};
model("rifle2",[0,.012,.95],["#6b4222","#1b1c1f","#8a8f98","#c99a3c","#4a2c14","#55585e"],1,rifle2B);
MODELS.shotgunC={parts:MODELS.shotgun.parts,muzzle:MODELS.shotgun.muzzle,alpha:1,pal:["#1b3a5c","#070d17","#7fe8ff","#f2ffff","#1796cf","#9a4dff"]};
model("shotgun2",[0,.02,1.06],["#17181b","#0a0a0c","#2a2c31","#ff4a2a","#e8c23a","#7a1f1f"],1,(B,M,H)=>{sgBody(B,M,H);
 B(1,[.46,.1,.0,.22],[.92,.1,.0,.22]);B(1,[.5,.12,.03,.19],[.88,.12,.03,.19]);B(2,[.46,.102,.1,.12],[.92,.102,.1,.12]);
 B(3,[.56,.125,.1,.15],[.64,.125,.1,.15]);B(3,[.74,.125,.1,.15],[.82,.125,.1,.15]);B(3,[.62,.126,.04,.07],[.76,.126,.04,.07]);
 B(4,[.68,.012,.22,.3],[.7,.012,.22,.3]);B(3,[.68,.024,.3,.34],[.7,.024,.3,.34]);
 for(const s of[-1,1]){B(5,[.1,.026,-.15,-.09],[.7,.026,-.15,-.09],s*.05);B(4,[.7,.01,-.12,-.09],[.74,.01,-.12,-.09],s*.05)}
 B(3,[1.0,.03,-.01,.06],[1.04,.03,-.01,.06]);
});
model("rpg2",[0,.02,.95],["#eeeeee","#2a2a30","#e8412f","#ffcc33","#8a4b2a","#444"],1,(B,M)=>{
 B(0,[-.42,.05,-.04,.07],[.5,.05,-.04,.07]);B(2,[-.1,.052,-.02,.05],[.0,.052,-.02,.05]);B(2,[.3,.052,-.02,.05],[.4,.052,-.02,.05]);
 B(2,[.5,.05,-.04,.07],[.62,.045,-.036,.066]);
 B(2,[-.5,.003,-.16,.19],[-.3,.003,-.04,.07]);
 B(2,[-.5,.13,.012,.02],[-.3,.05,.012,.02]);
 B(3,[-.5,.03,-.02,.05],[-.42,.03,-.02,.05]);
 B(4,[-.05,.016,-.19,-.07],[.01,.016,-.19,-.07]);B(1,[-.02,.02,-.1,-.07],[.12,.02,-.1,-.07]);B(1,[.1,.012,.058,.13],[.14,.012,.058,.12],-.04);
 M(2,[.62,.045,-.036,.066],[.72,.037,-.028,.058]);M(2,[.72,.037,-.028,.058],[.82,.026,-.017,.047]);M(2,[.82,.026,-.017,.047],[.9,.013,-.004,.034]);M(3,[.9,.013,-.004,.034],[.95,.004,.004,.026]);
});
model("super2",[0,.03,.78],["#f2f5fa","#171a20","#c9d3df","#3fe9ff","#2a2f38","#8fa0b4"],1,(B,M,H)=>{
 B(1,[-.58,.03,-.13,.0],[-.3,.04,-.11,.07]);B(5,[-.3,.04,-.1,.07],[-.2,.045,-.1,.08]);
 B(0,[-.3,.052,-.08,.09],[.56,.058,-.08,.1]);B(0,[-.3,.05,.09,.115],[.5,.05,.1,.12]);B(2,[-.2,.04,.115,.125],[.4,.04,.12,.13]);
 for(const s of[-1,1]){B(3,[-.02,.004,.0,.06],[.5,.004,.0,.06],s*.06);B(1,[-.04,.003,-.01,.07],[.52,.003,-.01,.07],s*.061)}
 B(3,[-.26,.012,.01,.06],[-.2,.012,.01,.06],.06);B(1,[-.27,.003,.0,.07],[-.19,.003,.0,.07],.062);
 B(1,[-.3,.054,-.11,-.08],[.5,.058,-.11,-.08]);B(1,[-.2,.026,-.2,-.08],[-.12,.026,-.19,-.08]);B(1,[-.02,.007,-.12,-.1],[.1,.007,-.12,-.1]);
 B(1,[.56,.032,-.02,.075],[.78,.03,-.01,.068]);B(2,[.7,.036,-.03,.08],[.74,.036,-.03,.08]);B(3,[.78,.02,.01,.05],[.8,.02,.01,.05]);
 B(1,[.62,.01,.07,.125],[.66,.01,.07,.115]);B(1,[-.26,.012,.12,.16],[-.22,.012,.12,.16]);
 M(2,[.04,.028,-.2,-.1],[.14,.028,-.2,-.1]);
});
model("sniper2",[0,.016,1.25],["#2a2b2e","#101114","#55585e","#7fe8ff","#3a3b40","#70747c"],1,(B,M,H)=>{
 B(1,[-.64,.03,-.16,.05],[-.58,.03,-.16,.05]);B(0,[-.58,.032,-.13,.06],[-.3,.036,-.09,.06]);B(5,[-.56,.02,.06,.075],[-.3,.024,.06,.075]);
 B(0,[-.3,.042,-.07,.06],[.22,.046,-.07,.066]);B(1,[-.14,.022,-.2,-.06],[-.06,.022,-.19,-.06]);B(1,[-.02,.007,-.1,-.085],[.1,.007,-.1,-.085]);
 B(1,[.22,.02,-.012,.04],[1.06,.02,-.012,.04]);B(4,[.28,.028,-.026,.054],[.78,.028,-.026,.054]);
 B(2,[1.06,.04,-.03,.062],[1.26,.04,-.03,.062]);for(const z of[1.12,1.18,1.24])B(1,[z,.042,-.012,.044],[z+.02,.042,-.012,.044]);
 B(1,[-.2,.012,.062,.078],[.35,.012,.062,.078]);B(1,[-.08,.026,.078,.125],[.3,.026,.078,.125]);B(2,[-.1,.03,.072,.13],[-.07,.03,.072,.13]);B(2,[.26,.03,.072,.13],[.29,.03,.072,.13]);
 B(3,[.3,.02,.088,.118],[.305,.02,.088,.118]);B(1,[.3,.034,.082,.126],[.36,.034,.082,.126]);
 for(const s of[-1,1]){B(2,[.5,.006,-.26,-.03],[.66,.004,-.3,-.04],s*.05);B(2,[.5,.006,-.26,-.03],[.5,.04,-.26,-.03],s*.0)}
 M(1,[.0,.03,-.14,-.06],[.14,.03,-.14,-.06]);H(2,[-.2,.012,.02,.05],[-.12,.012,.02,.05],.07);
});
model("revolver2",[0,.07,.46],["#35a7d8","#1c4f78","#ffb0d6","#ffd34a","#e0353a","#e9f6ff"],1,(B,M,H)=>{
 B(0,[-.14,.05,-.005,.1],[.28,.058,-.01,.11]);B(1,[-.14,.052,-.012,0],[.28,.06,-.016,.0]);
 for(const s of[-1,1]){B(5,[.0,.003,.035,.08],[.08,.003,.035,.08],s*.059);B(5,[.12,.003,.03,.07],[.2,.003,.03,.07],s*.06)}
 B(1,[.26,.062,.0,.12],[.3,.062,.0,.12]);B(2,[.3,.005,-.03,.16],[.34,.005,-.03,.16]);B(2,[.3,.085,.045,.055],[.34,.085,.045,.055]);B(3,[.3,.022,.04,.066],[.36,.022,.04,.066]);
 B(4,[-.02,.007,-.09,-.01],[.04,.007,-.1,-.01]);B(0,[-.14,.026,-.15,-.01],[-.08,.026,-.14,-.01]);B(1,[-.1,.01,.1,.14],[.04,.01,.1,.14]);B(3,[.0,.02,.1,.15],[.07,.02,.1,.15]);
 M(0,[-.05,.03,-.12,-.01],[.1,.03,-.12,-.01]);M(0,[-.07,.056,-.2,-.12],[.12,.056,-.2,-.12]);M(0,[-.09,.07,-.24,-.2],[.14,.07,-.24,-.2]);
});
model("hook2",[0,.05,.72],["#f2d13a","#6b4a14","#c9a017","#fff3a0","#4a3410","#d9b320"],1,(B,M,H)=>{
 const arc=z=>.075*Math.sin((z+.14)/.9*Math.PI),wd=z=>.03+.026*Math.sin((z+.14)/.9*Math.PI);
 for(let i=0;i<9;i++){const z0=-.1+i*.09,z1=z0+.09;B(i===0?5:0,[z0,wd(z0),arc(z0)-.03,arc(z0)+.03],[z1,wd(z1),arc(z1)-.03,arc(z1)+.03])}
 B(1,[-.17,.018,arc(-.14)-.012,arc(-.14)+.03],[-.1,.026,arc(-.1)-.03,arc(-.1)+.03]);B(1,[.71,.016,arc(.71)-.012,arc(.71)+.012],[.76,.008,arc(.76)-.006,arc(.76)+.006]);
 B(3,[-.02,.004,arc(-.02)+.03,arc(-.02)+.036],[.6,.004,arc(.6)+.03,arc(.6)+.036],.01);
 for(const z of[.12,.3,.5])B(4,[z,.006,arc(z)-.02,arc(z)-.014],[z+.012,.006,arc(z)-.02,arc(z)-.014],.032);
 B(5,[-.12,.022,-.2,-.06],[-.06,.022,-.19,-.06]);B(1,[-.02,.008,-.1,-.085],[.1,.008,-.1,-.085]);
 M(4,[-.14,.03,-.03,.04],[-.04,.03,-.03,.04]);
});
const PAL={basic:["#2376d6","#132a4d","#86c8ff","#5ff4ff"],black:["#2a2e36","#111216","#565d6a","#ff3355"],hacker:["#03180d","#010a06","#073a1f","#35ff8c"],
 clear:["#4fc4f5","#1f86c8","#c8f3ff","#ffffff"],glass:["#bfe6ff","#8fbfe0","#eafaff","#ffffff"],rainbow:["#888","#1a1630","#eee","#ffffff"]};
const gsub=(a,b)=>[a[0]-b[0],a[1]-b[1],a[2]-b[2]];
/* view {cx,cy,f}; pose {x,y,z,yaw,pitch,roll} in camera space; off = per-part displacement */
function gunProject(view,pose){
 const cy=Math.cos(pose.yaw),sy=Math.sin(pose.yaw),cp=Math.cos(pose.pitch||0),sp=Math.sin(pose.pitch||0),cr=Math.cos(pose.roll||0),sr=Math.sin(pose.roll||0);
 const cam=([x,y,z])=>{let a=x*cr-y*sr,b=x*sr+y*cr,c=z;[b,c]=[b*cp+c*sp,c*cp-b*sp];[a,c]=[a*cy+c*sy,c*cy-a*sy];return[a+pose.x,b+pose.y,c+pose.z]};
 const scr=v=>[view.cx+view.f*v[0]/v[2],view.cy-view.f*v[1]/v[2]];
 return{cam,scr,at:p=>scr(cam(p))};
}
function drawGun(g,view,pose,skin,off={},id="rifle"){
 let forced=false;if(typeof skin==="string"&&skin.endsWith("!")){skin=skin.slice(0,-1);forced=true}
 if(!SKINS.includes(skin))skin="basic";const M=MODELS[id],P=gunProject(view,pose),faces=[];
 /* each weapon keeps its own colours on the basic wrap; other wraps repaint all of it */
 const own=!forced&&skin==="basic"&&M.pal,pal=own?M.pal:PAL[skin];
 const IDX=[[0,1,2,3],[4,5,6,7],[0,1,5,4],[3,2,6,7],[0,3,7,4],[1,2,6,5]];
 for(const name of["body","mag","handle","wingL","wingR"]){if(!M.parts[name])continue;const d=off[name]===undefined?[0,0,0]:off[name];if(!d)continue;const hg=M.parts[name].hinge,op=off.open===undefined?1:off.open,sg=name==="wingL"?-1:1,tf=hg?(p=>{const dx=p[0]-hg[0],dy=(p[1]-hg[1])*(.2+.8*op),f=op*1.1,c=Math.cos(f),s_=Math.sin(f)*sg;return[hg[0]+dx*c+dy*s_,hg[1]-dx*s_+dy*c,p[2]]}):(p=>p);
  for(const bk of M.parts[name]){const v=bk.p.map(p=>{p=tf(p);return P.cam([p[0]+d[0],p[1]+d[1],p[2]+d[2]])}),mid=[0,1,2].map(i=>v.reduce((s,q)=>s+q[i],0)/8);
   IDX.forEach((ix,fi)=>{if((fi===0&&!bk.first)||(fi===1&&!bk.last))return;
    const q=ix.map(i=>v[i]),c=[0,1,2].map(i=>(q[0][i]+q[1][i]+q[2][i]+q[3][i])/4),e=gsub(q[2],q[0]),h=gsub(q[3],q[1]);
    let n=[e[1]*h[2]-e[2]*h[1],e[2]*h[0]-e[0]*h[2],e[0]*h[1]-e[1]*h[0]];const len=Math.hypot(...n)||1;n=n.map(k=>k/len);
    const o=gsub(c,mid);if(n[0]*o[0]+n[1]*o[1]+n[2]*o[2]<0)n=n.map(k=>-k);
    if(n[0]*c[0]+n[1]*c[1]+n[2]*c[2]>=0||q.some(p=>p[2]<.05))return;
    faces.push({m:bk.m,q,z:Math.hypot(...c),lit:Math.max(0,-n[0]*.45+n[1]*.75-n[2]*.48),mz:bk.p[0][2]})})}}
 faces.sort((a,b)=>b.z-a.z);
 const see=skin==="clear"?.62:skin==="glass"?.24:own?M.alpha:1;
 g.save();g.lineJoin="round";
 for(const F_ of faces){const s=F_.q.map(P.scr),k=.5+.62*F_.lit;
  g.beginPath();s.forEach((p,i)=>i?g.lineTo(...p):g.moveTo(...p));g.closePath();
  let col=pal[F_.m]||pal[F_.m%3];
  if(skin==="rainbow"&&F_.m!==1&&F_.m!==3)col=`hsl(${((F_.mz+.5)*250+performance.now()/25)%360},85%,${Math.min(75,(F_.m===2?62:47)*k)}%)`;
  else if(F_.m!==3){const n=parseInt(col.slice(1),16),f=v=>Math.min(255,v*k)|0;col=`rgb(${f(n>>16)},${f(n>>8&255)},${f(n&255)})`}
  g.globalAlpha=F_.m===3?.8+.2*Math.sin(performance.now()/170+F_.mz*9):see;g.fillStyle=col;if(F_.m===3){g.shadowColor=col;g.shadowBlur=12}g.fill();g.shadowBlur=0;
  g.globalAlpha=1;g.lineWidth=1;g.strokeStyle=skin==="hacker"?"rgba(70,255,150,.8)":see<1?"rgba(235,252,255,.75)":F_.m===3?col:"rgba(160,215,255,.22)";g.stroke();
  if(skin==="hacker"&&F_.m!==3){const[a,b,c,d]=s,nu=Math.min(8,Math.hypot(b[0]-a[0],b[1]-a[1])/9|0),nv=Math.min(8,Math.hypot(d[0]-a[0],d[1]-a[1])/9|0);
   g.font="bold 10px monospace";g.textAlign="center";g.textBaseline="middle";g.fillStyle="#3dff93";
   for(let i=0;i<nu;i++)for(let j=0;j<nv;j++){const u=(i+.5)/nu,w=(j+.5)/nv,px=(a[0]*(1-u)+b[0]*u)*(1-w)+(d[0]*(1-u)+c[0]*u)*w,py=(a[1]*(1-u)+b[1]*u)*(1-w)+(d[1]*(1-u)+c[1]*u)*w;
    g.fillText((i*5+j*3+(F_.mz*40|0))%3<1?"0":"1",px,py)}}
 }
 g.restore();return P;
}
/* title pose: exact side view, level, with the barrel's centre line on screen height barrelY */
function drawTitleGun(g,midX,barrelY,width,skin){
 const z=20,f=width*z/1.45,pose={x:0,y:0,z,yaw:-Math.PI/2,pitch:0,roll:0},P=gunProject({cx:0,cy:0,f},pose);
 const xs=Object.values(PART).flat().flatMap(b=>b.p.map(p=>P.at(p)[0]));
 drawGun(g,{cx:midX-(Math.min(...xs)+Math.max(...xs))/2,cy:barrelY-P.at([0,.011,.6])[1],f},pose,skin);
}
/* side-on showcase used by the menu, the settings preview and the pickup */
function drawShowcase(g,cx,cy,width,skin,t){ /* t=0 gives the still title pose */
 const z=4;return drawGun(g,{cx,cy,f:width*z/1.42},{x:Math.sin(1.95+Math.sin(t/1600)*.22)*-.2,y:-.0,z,yaw:-1.2+Math.sin(t/1600)*.22,pitch:-.16,roll:.05},skin);
}

/* ---- KEY series: gold keys ---- */
model("rifle3",[0,.012,1.12],["#e8b923","#9a7410","#ffd84a","#fff3a0","#c58f0a","#7a5a08"],1,(B,M,H)=>{rifle2B(B,M,H);
 B(0,[.95,.018,-.06,.04],[1.1,.018,-.06,.04]);B(0,[1.0,.018,-.12,-.05],[1.03,.018,-.12,-.05]);B(0,[1.06,.018,-.12,-.05],[1.09,.018,-.12,-.05]);B(0,[1.12,.018,-.1,.05],[1.15,.018,-.1,.05]);
});
model("sniper3",[0,.016,1.4],["#e8b923","#9a7410","#ffd84a","#fff3a0","#c58f0a","#7a5a08"],1,(B,M,H)=>{sniperB(B,M,H);
 B(0,[1.2,.02,-.1,.045],[1.4,.02,-.1,.045]);B(0,[1.25,.016,-.16,-.09],[1.29,.016,-.16,-.09]);B(0,[1.32,.016,-.16,-.09],[1.36,.016,-.16,-.09]);B(0,[1.38,.02,-.14,-.09],[1.42,.02,-.14,-.09]);
 B(1,[.32,.012,.095,.115],[.36,.012,.095,.115]);
});
model("rpg3",[0,.02,.98],["#e8b923","#9a7410","#ffd84a","#fff3a0","#c58f0a","#7a5a08"],1,(B,M)=>{
 B(0,[-.45,.025,-.03,.03],[.95,.025,-.03,.03]);B(2,[-.5,.1,.045,.09],[-.3,.1,.045,.09]);B(2,[-.5,.1,-.09,-.045],[-.3,.1,-.045,-.045]);
 for(const s of[-1,1])B(2,[-.5,.02,-.09,.09],[-.3,.02,-.09,.09],s*.085);
 B(4,[-.3,.04,-.02,.02],[-.2,.04,-.02,.02]);
 B(0,[0,.06,-.015,.075],[.55,.06,-.015,.075]);B(2,[.05,.064,-.005,.065],[.12,.064,-.005,.065]);B(2,[.4,.064,-.005,.065],[.47,.064,-.005,.065]);
 B(0,[.8,.03,-.1,-.03],[.84,.03,-.1,-.03]);B(0,[.87,.03,-.1,-.03],[.91,.03,-.1,-.03]);B(0,[.94,.03,-.12,-.03],[.98,.03,-.12,-.03]);
 B(4,[-.02,.016,-.19,-.07],[.04,.016,-.19,-.07]);B(1,[0,.02,-.1,-.07],[.14,.02,-.1,-.07]);
 /* a very large bow ring at the back and big teeth at the muzzle */
 for(let i=0;i<16;i++){const a=i/16*6.2832,cx=Math.cos(a)*.2,cy=.03+Math.sin(a)*.2;B(2,[-.84,.034,cy-.034,cy+.034],[-.76,.034,cy-.034,cy+.034],cx)}
 B(2,[-.76,.02,-.03,.03],[-.3,.02,-.03,.03]);
 B(0,[.7,.04,-.3,-.03],[.76,.04,-.3,-.03]);B(0,[.8,.04,-.24,-.03],[.86,.04,-.24,-.03]);B(0,[.9,.04,-.34,-.03],[.97,.04,-.34,-.03]);B(0,[.7,.04,.06,.2],[.97,.04,.06,.2]);
 M(3,[.55,.06,-.015,.075],[.65,.04,0,.06]);
});
model("shotgun3",[0,.02,1.04],["#e8b923","#9a7410","#ffd84a","#fff3a0","#c58f0a","#7a5a08"],1,(B,M,H)=>{
 B(0,[-.3,.034,-.09,.09],[.06,.04,-.1,.1]);B(2,[-.3,.036,.09,.105],[.06,.042,.1,.115]);
 for(const s of[-1,1]){B(1,[-.24,.003,-.04,.06],[-.13,.003,-.04,.06],s*.036);B(1,[-.1,.003,-.07,.0],[.0,.003,-.07,.0],s*.042)}
 B(0,[.06,.026,.0,.06],[.96,.026,.0,.06]);B(2,[.06,.03,-.004,.064],[.12,.03,-.004,.064]);B(2,[.9,.03,-.004,.064],[.96,.03,-.004,.064]);
 for(const z of[.26,.44,.62]){B(0,[z,.05,-.05,.11],[z+.12,.05,-.05,.11]);B(2,[z,.052,.1,.118],[z+.12,.052,.1,.118]);for(const s of[-1,1])B(1,[z+.04,.004,.01,.07],[z+.08,.004,.01,.07],s*.05)}
 B(0,[.96,.02,-.08,.0],[1.02,.02,-.08,.0]);B(0,[1.04,.02,-.06,.0],[1.1,.02,-.06,.0]);B(0,[.96,.02,.06,.1],[1.1,.02,.06,.1]);
 B(0,[-.12,.008,-.12,-.1],[.0,.008,-.12,-.1]);B(1,[-.02,.006,-.1,-.05],[.0,.006,-.1,-.05]);
 H(0,[-.3,.032,-.3,-.09],[-.16,.032,-.3,-.09]);for(const s of[-1,1])H(1,[-.27,.004,-.26,-.13],[-.2,.004,-.26,-.13],s*.034);
 M(3,[.3,.02,-.09,-.06],[.4,.02,-.09,-.06]);
});
model("revolver3",[0,.04,.42],["#e8b923","#9a7410","#ffd84a","#fff3a0","#c58f0a","#7a5a08"],1,(B,M,H)=>{
 B(0,[-.14,.034,-.03,.09],[.1,.036,-.03,.09]);B(2,[-.14,.036,.09,.104],[.1,.038,.1,.114]);
 B(0,[.1,.026,.0,.07],[.34,.026,.0,.07]);B(2,[.1,.03,-.004,.074],[.16,.03,-.004,.074]);
 B(0,[.34,.02,-.07,.0],[.4,.02,-.07,.0]);B(0,[.42,.02,-.05,.0],[.46,.02,-.05,.0]);B(0,[.34,.02,.07,.11],[.46,.02,.07,.11]);
 for(const s of[-1,1])B(1,[-.06,.003,.0,.06],[.02,.003,.0,.06],s*.037);
 B(1,[-.1,.006,-.05,-.04],[.02,.006,-.05,-.04]);
 H(0,[-.2,.03,-.26,-.03],[-.12,.03,-.26,-.03]);H(0,[-.22,.03,-.32,-.26],[-.04,.03,-.32,-.26]);H(0,[-.22,.03,-.32,-.03],[-.19,.03,-.26,-.03]);H(0,[-.07,.03,-.32,-.1],[-.04,.03,-.26,-.1]);
 M(3,[.0,.02,-.02,.0],[.06,.02,-.02,.0]);
});
</script>
<script>"use strict";
/* a small true-perspective renderer: flat-shaded boxes, painter's order, shared camera */
let F=1;const CAM={x:0,y:1.6,z:0,cy:1,sy:0,cp:1,sp:0};
function setCamera(x_,y,z,yaw,pitch){CAM.x=x_;CAM.y=y;CAM.z=z;CAM.cy=Math.cos(yaw);CAM.sy=Math.sin(yaw);CAM.cp=Math.cos(pitch);CAM.sp=Math.sin(pitch)}
function view(px,py,pz){const dx=px-CAM.x,dy=py-CAM.y,dz=pz-CAM.z,a=dx*CAM.cy-dz*CAM.sy,c=dx*CAM.sy+dz*CAM.cy;return[a,dy*CAM.cp-c*CAM.sp,dy*CAM.sp+c*CAM.cp]}
const scr=v=>[W/2+F*v[0]/v[2],H/2-F*v[1]/v[2]];
const NEAR=.12;
function clipNear(pts){const out=[];for(let i=0;i<pts.length;i++){const a=pts[i],b=pts[(i+1)%pts.length],ia=a[2]>NEAR,ib=b[2]>NEAR;
 if(ia)out.push(a);if(ia!==ib){const k=(NEAR-a[2])/(b[2]-a[2]);out.push([a[0]+(b[0]-a[0])*k,a[1]+(b[1]-a[1])*k,NEAR])}}return out}
function line3(a,b){let p=view(...a),q=view(...b);if(p[2]<NEAR&&q[2]<NEAR)return;const s=clipNear([p,q]);if(s.length<2)return;x.moveTo(...scr(s[0]));x.lineTo(...scr(s[1]))}
function poly3(pts,fill){const c=clipNear(pts.map(p=>view(...p)));if(c.length<3)return;x.beginPath();c.forEach((p,i)=>i?x.lineTo(...scr(p)):x.moveTo(...scr(p)));x.closePath();x.fillStyle=fill;x.fill()}
let FACES=[];
const rgbOf={};
function shadeColor(hex,k){let n=rgbOf[hex];if(n===undefined)n=rgbOf[hex]=parseInt(hex.slice(1),16);return`rgb(${Math.min(255,(n>>16)*k)|0},${Math.min(255,(n>>8&255)*k)|0},${Math.min(255,(n&255)*k)|0})`}
const QUADS=[[0,1,2,3],[4,5,6,7],[0,1,5,4],[3,2,6,7],[0,3,7,4],[1,2,6,5]];
/* p: eight world points, same order as the weapon blocks */
function solid(p,color,o={}){
 const v=p.map(q=>view(...q));if(v.every(q=>q[2]<NEAR))return;
 const mid=[0,0,0];for(const q of v)for(let i=0;i<3;i++)mid[i]+=q[i]/8;
 QUADS.forEach((ix,fi)=>{const q=ix.map(i=>v[i]),c=[0,1,2].map(i=>(q[0][i]+q[1][i]+q[2][i]+q[3][i])/4);
  const e=[q[2][0]-q[0][0],q[2][1]-q[0][1],q[2][2]-q[0][2]],h=[q[3][0]-q[1][0],q[3][1]-q[1][1],q[3][2]-q[1][2]];
  let n=[e[1]*h[2]-e[2]*h[1],e[2]*h[0]-e[0]*h[2],e[0]*h[1]-e[1]*h[0]];const len=Math.hypot(...n)||1;n=n.map(k=>k/len);
  if(n[0]*(c[0]-mid[0])+n[1]*(c[1]-mid[1])+n[2]*(c[2]-mid[2])<0)n=n.map(k=>-k);
  if(n[0]*c[0]+n[1]*c[1]+n[2]*c[2]>=0)return;
  const pts=clipNear(q);if(pts.length<3)return;
  const light=o.glow?1:.55+.6*Math.max(0,-n[0]*.35+n[1]*.7-n[2]*.55);
  FACES.push({pts,d:Math.hypot(...c)-(o.lift||0),fill:o.tint||shadeColor(color,light),a:o.alpha===undefined?1:o.alpha})});
}
function flushFaces(g=x,pr=scr){
 FACES.sort((a,b)=>b.d-a.d);
 for(const f of FACES){g.globalAlpha=f.a;g.beginPath();f.pts.forEach((p,i)=>i?g.lineTo(...pr(p)):g.moveTo(...pr(p)));g.closePath();g.fillStyle=g.strokeStyle=f.fill;g.fill();g.lineWidth=.7;g.stroke()}
 g.globalAlpha=1;FACES=[];
}
/* a figure = local boxes placed on the floor, facing `head`, optionally toppled about its feet */
function figure(px,pz,head,o={}){
 const c=Math.cos(head),s=Math.sin(head),fall=o.fall||0,cf=Math.cos(fall),sf=Math.sin(fall),k=o.scale||1,drop=o.drop||1;
 const world=([a,b,d])=>{a*=k;b*=k*drop;d*=k;const y=b*cf+d*sf,z=d*cf-b*sf;return[px+a*c+z*s,(o.y||0)+y,pz-a*s+z*c]};
 const dd=Math.hypot(CAM.x-px,CAM.z-pz)||1,fr=((CAM.x-px)*s+(CAM.z-pz)*c)/dd;
 const put=(pts,col,extra)=>{if(extra&&extra.lift&&fr<-.2)return;solid(pts.map(world),col,{alpha:o.alpha,tint:o.tint,...extra});}
 return{
  box(cx,cy,cz,w,h,d,col,extra){const X=w/2,Y=h/2,Z=d/2;
   put([[cx-X,cy-Y,cz-Z],[cx+X,cy-Y,cz-Z],[cx+X,cy+Y,cz-Z],[cx-X,cy+Y,cz-Z],[cx-X,cy-Y,cz+Z],[cx+X,cy-Y,cz+Z],[cx+X,cy+Y,cz+Z],[cx-X,cy+Y,cz+Z]],col,extra)},
  /* a square rod from a to b, t0 thick at a and t1 at b */
  beam(a,b,t0,t1,col,extra){const d=[b[0]-a[0],b[1]-a[1],b[2]-a[2]],l=Math.hypot(...d)||1,n=d.map(v=>v/l),ref=Math.abs(n[1])>.9?[1,0,0]:[0,1,0];
   let u=[n[1]*ref[2]-n[2]*ref[1],n[2]*ref[0]-n[0]*ref[2],n[0]*ref[1]-n[1]*ref[0]];const ul=Math.hypot(...u)||1;u=u.map(v=>v/ul);
   const w=[n[1]*u[2]-n[2]*u[1],n[2]*u[0]-n[0]*u[2],n[0]*u[1]-n[1]*u[0]],pts=[];
   for(const[p,t]of[[a,t0/2],[b,t1/2]])for(const[i,j]of[[-1,-1],[1,-1],[1,1],[-1,1]])pts.push([0,1,2].map(m=>p[m]+u[m]*i*t+w[m]*j*t));
   put(pts,col,extra)},
 };
}
/* ---- characters ---- */
const LOOKS={
 king:{skin:"#5c9c46",dark:"#35662b",cloth:"#17171d",pants:"#101015",king:true},
 walker:{skin:"#8e9a86",dark:"#59665a",cloth:"#2b2a31",pants:"#211f26"},
 biter:{skin:"#96a878",dark:"#5d6b45",cloth:"#4a1f24",pants:"#1f2430"},
 statue:{skin:"#a6a8ad",dark:"#7b7e84",cloth:"#8c8f95",pants:"#777a80",stone:true},
 suit:{skin:"#93a084",dark:"#5d6a50",cloth:"#1d2433",pants:"#141926",tie:"#c33a3a"},
 doctor:{skin:"#9aa890",dark:"#66735c",cloth:"#e8ecef",pants:"#55606e",tie:"#3b7fd0"},
 jersey:{skin:"#8b9c80",dark:"#566449",cloth:"#d8452f",pants:"#f0f0f0",tie:"#ffffff"},
 hoodie:{skin:"#97a488",dark:"#606d52",cloth:"#3f7a52",pants:"#3a3f55",hood:true},
 overall:{skin:"#90a07e",dark:"#5a6a4c",cloth:"#d2a23a",pants:"#2f5597",tie:"#2f5597"},
};
function zombieModel(px,pz,head,look,a={}){
 const L=LOOKS[look],K=L.king,f=figure(px,pz,head,a),walk=a.walk||0,bite=a.bite||0,flail=a.flail||0,swipe=a.swipe||0,grab=a.grab||0,sleep=a.sleep||0,big=a.big||0,pound=a.pound||0,
  eye=L.stone?"#6d7076":sleep>.5?"#20261c":"#ff1f1f",bone=L.stone?"#bfc1c6":"#ddd3a8",sw=Math.sin(walk)*(.16+.34*big),wide=K?1.45:1,thick=K?1.8:1,mix=(p,q,k)=>p.map((v,i)=>v+(q[i]-v)*k);
 for(const s of[-1,1]){const step=sw*s,up=big*Math.max(0,Math.sin(walk+s*1.57))*.3;f.beam([s*.14*wide,.9,0],[s*.17*wide,.48+up*.6,step*.7+.03+up*.5],.17*thick,.14*thick,L.pants);f.beam([s*.17*wide,.48+up*.6,step*.7+.03+up*.5],[s*.18*wide,.07+up,step],.14*thick,.11*thick,L.pants);f.box(s*.18*wide,.05+up,step+.06,.15*thick,.1,.28,L.dark)}
 f.box(0,.96,0,.4*wide,.16,.24*wide,L.pants);f.beam([0,1,0],[0,1.5,.05],.38*wide,.5*wide,L.cloth);f.box(0,1.5,.04,.54*wide,.14,.3*wide,L.cloth);
 if(K){f.box(0,1.26,.33,.22,.5,.02,L.skin,{lift:.2});for(let i=0;i<3;i++)f.box(0,1.16+i*.13,.345,.2,.015,.01,L.dark,{lift:.3});
  for(let i=-3;i<4;i++)f.beam([i*.11,1.5,-.24],[i*.14,.5+Math.abs(i%2)*.16,-.36-Math.sin(walk+i)*.03],.13,.05,L.cloth);f.box(0,1.02,.2,.5,.09,.08,"#c9a13a",{lift:.2})}
 else if(L.tie)f.box(0,1.28,.26,.09,.34,.03,L.tie,{lift:.2});
 else if(!L.stone){f.box(.1,1.27,.23,.17,.3,.02,"#3b1216",{lift:.15});for(let i=0;i<4;i++)f.box(.1,1.38-i*.075,.25,.16,.03,.03,bone,{lift:.22})}
 for(const s of[-1,1]){const lift=bite*.3+flail+Math.sin(walk+s)*.04,sh=[s*.29*wide,1.5,.04];
  let el=[s*.36*wide,1.3+lift*.6,.2],hand=[s*.24*wide,1.2+lift,.55+bite*.1];
  if(big){const k=Math.sin(walk)*s;el=[s*.55*wide,1.3+k*.12,.1-k*.3];hand=[s*.62*wide,1.05+k*.35,.2-k*.7]}
  if(pound){const up=Math.min(pound,1),sl=Math.max(0,Math.min(1,pound-1));hand=[s*.3*wide,1.0+up*1.15-sl*1.95,.1+sl*.75];el=mix(sh,hand,.5);el[0]+=s*.15}
  /* one arm winds up high and rakes across */
  if(swipe&&s>0){const up=[.62,1.95,.1],across=[-.34,1.15,.72];hand=swipe<.45?mix(hand,up,swipe/.45):mix(up,across,Math.min(1,(swipe-.45)/.2));el=mix(sh,hand,.5);el[0]+=.14}
  if(grab){el=mix(el,[s*.34*wide,1.45,.35],grab);hand=mix(hand,[s*.2*wide,1.56,.74],grab)}
  if(sleep){el=mix(el,[s*.36*wide,1.14,.04],sleep);hand=mix(hand,[s*.34*wide,.76,.1],sleep)}
  f.beam(sh,el,.15*thick,.11*thick,L.cloth);f.beam(el,hand,.11*thick,.09*thick,L.skin);f.box(hand[0],hand[1],hand[2]+.04,.11*thick,.07*thick,.1*thick,L.skin);
  if(K)f.beam(mix(el,hand,.72),mix(el,hand,.9),.24,.24,"#c9a13a");
  for(let i=-1;i<2;i++)f.beam([hand[0]+i*.035*thick,hand[1],hand[2]+.08],[hand[0]+i*.05*thick,hand[1]-.09,hand[2]+.17],.03*thick,.008,bone)}
 const hz=.08+bite*.3+sleep*.14,hy=1.74-bite*.1-sleep*.16,jaw=a.jaw||0;
 f.beam([0,1.54,.04],[0,hy-.12,hz],.13*thick,.12*thick,L.dark);
 f.box(0,hy+.02,hz,.34,.3,.3,L.skin);f.box(0,hy-.16-jaw,hz+.03,.25*(K?1.25:1),.09,.24,L.dark);
 f.box(0,hy-.085-jaw/2-sleep*.03,hz+.152,.2,.05+jaw,.012,"#16050a",{lift:.3});
 for(let i=0;i<4;i++){f.box(-.07+i*.047,hy-.068-sleep*.03,hz+.165,.025,.035,.01,bone,{lift:.34});f.box(-.07+i*.047,hy-.105-jaw-sleep*.03,hz+.165,.025,.03,.01,bone,{lift:.34})}
 /* a sleeping one looks at the floor: eyes slide down under a dropped brow */
 for(const s of[-1,1]){const ey=hy+.05-sleep*.09;f.box(s*.08,ey,hz+.152,.1,.075*(1-sleep*.5),.012,"#0d0607",{lift:.3});if(!a.shut)f.box(s*.08,ey,hz+.163,.042,.038*(1-sleep*.6),.008,eye,{glow:!L.stone,lift:.36});
  f.beam([s*.15,hy+.135,hz+.16],[s*.03,hy+.095-sleep*.02,hz+.165],.03,.03,L.dark,{lift:.34})}
 if(K){for(let i=0;i<7;i++)f.beam([-.18+i*.06,hy+.15,hz+.1],[-.21+i*.07,hy+.02+(i%2)*.08,hz+.19],.07,.012,"#0b0b0e",{lift:.3});f.box(0,hy+.19,hz-.02,.38,.08,.34,"#0b0b0e");f.box(0,hy-.02,hz-.17,.38,.36,.07,"#0b0b0e");
  f.box(0,hy+.27,hz,.3,.07,.28,"#e2b93b");for(let i=-1;i<2;i++)f.beam([i*.11,hy+.29,hz+.12],[i*.13,hy+.45-Math.abs(i)*.05,hz+.12],.07,.01,"#ffd95a",{lift:.2})}
 else if(L.hood){f.box(0,hy+.2,hz-.02,.4,.09,.36,L.cloth);f.box(0,hy,hz-.19,.4,.4,.08,L.cloth)}
 else if(!L.stone)for(let i=0;i<5;i++)f.beam([-.13+i*.065,hy+.16,hz],[-.17+i*.085,hy+.25+(i%2)*.04,hz-.05],.025,.005,"#1c1f18");
 else f.box(0,.0,0,.9,.06,.9,"#8a8d93");
}
const BREEDS=[
 {fur:"#f2a55a",belly:"#ffe9cf",mark:"#d97a2a"},                      /* orange tabby */
 {fur:"#efe2cf",belly:"#fbf3e6",mark:null,point:"#4a3428",eye:"#57b7ff"},  /* siamese */
 {fur:"#2b2b33",belly:"#2b2b33",mark:null,eye:"#ffd23c"},              /* black shorthair */
 {fur:"#f4f1ec",belly:"#ffffff",mark:null,fluffy:true,eye:"#7ccf6a"},  /* persian */
 {fur:"#9aa3ad",belly:"#e8ecf0",mark:null,fold:true,eye:"#e8a020"},    /* scottish fold */
 {fur:"#d9a99a",belly:"#e6bdb0",mark:null,thin:true,eye:"#5fc9b0"},    /* sphynx */
 {fur:"#a58b6c",belly:"#d8c6a8",mark:"#4d3b2b"},                       /* brown tabby */
 {fur:"#fbf6ee",belly:"#ffffff",mark:"#ee8a2e",mark2:"#2c2a2c"},       /* calico */
];
function catModel(px,pz,head,n,t,scale=1.5,o={}){
 const wk=o.walk?Math.sin(t/110)*.11:0,B=BREEDS[n%BREEDS.length],hop=Math.max(0,Math.sin(t/260+n*2.3))*.07,f=figure(px,pz,head,{scale,y:hop,...o}),w=B.fluffy?1.25:B.thin?.78:1,P=B.point||B.fur;
 f.beam([0,.12,-.06],[0,.45,.02],.34*w,.24*w,B.fur);f.box(0,.27,.13*w,.17*w,.26,.04,B.belly,{lift:.1});
 for(const s of[-1,1]){f.beam([s*.08,.3,.1],[s*.09,.03,.17+wk*s],.08*w,.075*w,P);f.box(s*.09,.025,.2+wk*s,.1,.05,.13,P);f.box(s*.17*w,.09,-.04,.12*w,.18,.26,B.mark2&&s<0?B.mark2:B.fur)}
 const hw=.3*w,hy=.62;f.box(0,hy,.06,hw,.24*Math.min(1.1,w+.05),.24*w,B.fur);
 for(const s of[-1,1]){const top=B.fold?[s*.12,hy+.13,.14]:[s*(B.thin?.19:.13),hy+(B.thin?.34:.26),.04];f.beam([s*.09*w,hy+.1,.04],top,B.thin?.12:.1,.01,P);
  f.box(s*.07,hy+.025,.06+.122*w,.062,.056,.01,B.eye||"#6fe04a",{glow:true,lift:.2});f.box(s*.07,hy+.025,.06+.13*w,.016,.048,.006,"#101014",{lift:.26})}
 f.box(0,hy-.055,.06+.12*w,.13,.085,.03,B.point||B.belly,{lift:.22});f.box(0,hy-.035,.06+.14*w,.035,.025,.012,"#ff8fa3",{lift:.3});
 if(B.mark){for(let i=-1;i<2;i++)f.box(i*.06,hy+.125*w,.1,.025,.02,.14,i&&B.mark2?B.mark2:B.mark,{lift:.15});f.box(-.1*w,.34,-.03,.12,.1,.2,B.mark2||B.mark,{lift:.08});f.box(.11*w,.22,-.07,.12,.1,.2,B.mark,{lift:.08})}
 const sway=Math.sin(t/420+n)*.14;f.beam([0,.14,-.18],[.14+sway,.22,-.4],.09*w,.085*w,P);f.beam([.14+sway,.22,-.4],[.1+sway*2,.55,-.42],.085*w,(B.thin?.02:.06)*w,P);
}
function crowModel(px,pz,head,a={}){
 const f=figure(px,pz,head,a),straw="#d9b44a",wood="#6b4a2b";
 f.beam([0,0,0],[0,1.6,0],.12,.1,wood);f.beam([-.72,1.38,0],[.72,1.38,0],.08,.08,wood);
 f.beam([0,.82,0],[0,1.45,0],.46,.4,"#a24a34");for(const s of[-1,1]){f.beam([s*.2,1.38,0],[s*.6,1.38,0],.19,.14,"#a24a34");for(let i=-1;i<2;i++)f.beam([s*.62,1.38,0],[s*.82,1.34+i*.08,0],.05,.01,straw);
  f.beam([s*.13,.84,0],[s*.19,.62,.02],.07,.01,straw)}
 f.box(.1,1.05,.24,.13,.13,.02,"#3f6f9f",{lift:.2});f.box(0,1.66,0,.3,.3,.28,"#cdb183");
 for(const s of[-1,1])for(const d of[-1,1])f.beam([s*.075-.03,1.7-d*.03,.15],[s*.075+.03,1.7+d*.03,.15],.014,.014,"#2a1c10",{lift:.25});
 f.box(0,1.59,.145,.15,.016,.01,"#2a1c10",{lift:.25});f.box(0,1.83,0,.54,.05,.5,"#7a5a22");f.beam([0,1.85,0],[0,2.08,0],.3,.2,"#8a672a");
}
const ROBOT_COLS=[["#f2f4f7","#c9ced6"],["#e8605a","#b23c38"],["#5a8fe8","#3a63b5"],["#5ac878","#3a9455"],["#f2cf4a","#c29d2a"],["#9a6ae8","#7442b8"],["#444852","#272a31"]];
function robotModel(px,pz,head,t,o={}){
 const wk=o.walk||0,bob=Math.sin(t/500)*.04+(wk?Math.abs(Math.sin(wk))*.06:0),[white,grey]=ROBOT_COLS[o.rc||0],f=figure(px,pz,head,{y:.05+bob,scale:1.15,...o});
 for(const s of[-1,1])f.box(s*.14,.08+(wk?Math.max(0,Math.sin(wk+(s>0?0:Math.PI)))*.1:0),.02+(wk?Math.sin(wk+(s>0?0:Math.PI))*.14:0),.16,.14,.24,grey);
 f.beam([0,.14,0],[0,.3,0],.42,.56,white);f.beam([0,.3,0],[0,.62,0],.56,.56,white);f.beam([0,.62,0],[0,.82,0],.56,.3,white);
 f.box(0,.52,.29,.42,.27,.03,"#0c0e12",{lift:.2});for(const s of[-1,1]){f.box(s*.09,.53,.315,.055,t%2800<120?.015:.1,.012,"#eaffff",{glow:true,lift:.3});f.box(s*.31,.42,0,.08,.2,.2,grey);f.beam([s*.33,.38,0],[s*.44,.24,.1],.07,.05,white)}
 f.beam([0,.82,0],[0,.97,0],.03,.02,grey);f.box(0,1,0,.08,.08,.08,"#5ff4ff",{glow:true});
}
/* ---- maps ---- */
const TILE=12;
function digitMap(t){
 const g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,"#01040c");g.addColorStop(.5,"#051a38");g.addColorStop(1,"#01060f");x.fillStyle=g;x.fillRect(0,0,W,H);
 /* floor and square halls are rebuilt around the player, so there is no edge to reach */
 const bi=Math.floor(CAM.x/TILE),bj=Math.floor(CAM.z/TILE),R=4,x0=(bi-R)*TILE,x1=(bi+R+1)*TILE,z0=(bj-R)*TILE,z1=(bj+R+1)*TILE;
 x.lineWidth=1;x.strokeStyle="rgba(40,150,255,.2)";x.beginPath();
 for(let v=(bi-2)*TILE;v<=(bi+3)*TILE;v+=2)line3([v,0,(bj-2)*TILE],[v,0,(bj+3)*TILE]);
 for(let v=(bj-2)*TILE;v<=(bj+3)*TILE;v+=2)line3([(bi-2)*TILE,0,v],[(bi+3)*TILE,0,v]);x.stroke();
 x.lineWidth=2;x.strokeStyle="rgba(57,200,255,.55)";x.beginPath();
 for(let v=x0;v<=x1;v+=TILE){line3([v,0,z0],[v,0,z1]);line3([v,6,z0],[v,6,z1])}
 for(let v=z0;v<=z1;v+=TILE){line3([x0,0,v],[x1,0,v]);line3([x0,6,v],[x1,6,v])}
 for(let a=x0;a<=x1;a+=TILE)for(let b=z0;b<=z1;b+=TILE)if(Math.hypot(a-CAM.x,b-CAM.z)<40)line3([a,0,b],[a,6,b]);x.stroke();
 x.textAlign="center";x.textBaseline="middle";let size=0;
 for(let i=bi-R;i<=bi+R;i++)for(let j=bj-R;j<=bj+R;j++)for(const off of[-.45,0,.45]){
  const wx=(i+.5)*TILE+off,wz=(j+.5)*TILE,far=Math.hypot(wx-CAM.x,wz-CAM.z);if(far>46)continue;
  const seed=Math.abs(i*31+j*17+Math.round(off*9));
  for(let r=0;r<14;r++){const v=view(wx,.25+r*.46,wz);if(v[2]<.6)continue;const[sx,sy]=scr(v);if(sx<-30||sx>W+30||sy<-30||sy>H+30)continue;
   const z=Math.max(6,Math.min(90,Math.round(F*.34/v[2]/2)*2));if(z!==size){size=z;x.font=z+"px monospace"}
   const hot=(Math.floor(t/130)+seed)%14===13-r,a=Math.max(.12,1-far/48);
   x.fillStyle=hot?`rgba(215,253,255,${a})`:`rgba(30,190,255,${a*.7})`;x.fillText((seed*7+r*13+Math.floor(t/600+r))%5<2?"1":"0",sx,sy)}}
 x.textBaseline="alphabetic";
}
let RING=12.5,WALLS=20,LAMPS=[[-7,-7],[7,-7],[-7,7],[7,7]],SPECTATORS=[];
function setArena(r){RING=r;WALLS=r+7.5;const l=r*.56;LAMPS=[[-l,-l],[l,-l],[-l,l],[l,l]];
 const list=[],looks=["suit","doctor","jersey","hoodie","overall"],step=r*.32;let c=0,z=0;
 for(const[row,dist]of[[0,r+2.7],[1,r+4.7]])for(let i=-3;i<=3;i++){const u=i*step+(row?step/2:0),y=row*.6;
  list.push({kind:"cat",x:-dist,z:u,y,n:c++});list.push({kind:"cat",x:u,z:-dist,y,n:c++});
  list.push({kind:"zombie",x:dist,z:u,y,look:looks[z++%5]});list.push({kind:"zombie",x:u,z:dist,y,look:looks[z++%5]})}
 SPECTATORS=list}
setArena(12.5);
function arenaMap(t){
 const g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,"#05060a");g.addColorStop(.55,"#1a1622");g.addColorStop(1,"#0d0b10");x.fillStyle=g;x.fillRect(0,0,W,H);
 const W_=WALLS,R=RING;
 poly3([[-W_,-.01,-W_],[W_,-.01,-W_],[W_,-.01,W_],[-W_,-.01,W_]],"#1c1820");
 x.lineWidth=1;x.strokeStyle="rgba(190,170,220,.14)";x.beginPath();for(let v=-W_;v<=W_;v+=3.5){line3([v,0,-W_],[v,3.5,-W_]);line3([v,0,W_],[v,3.5,W_]);line3([-W_,0,v],[-W_,3.5,v]);line3([W_,0,v],[W_,3.5,v])}
 for(const y of[0,3.5]){line3([-W_,y,-W_],[W_,y,-W_]);line3([W_,y,-W_],[W_,y,W_]);line3([W_,y,W_],[-W_,y,W_]);line3([-W_,y,W_],[-W_,y,-W_])}x.stroke();
 poly3([[-R-.5,0,-R-.5],[R+.5,0,-R-.5],[R+.5,0,R+.5],[-R-.5,0,R+.5]],"#8d2f36");poly3([[-R,.005,-R],[R,.005,-R],[R,.005,R],[-R,.005,R]],"#d9d3c3");
 for(const[lx,lz]of LAMPS){for(const[r,a]of[[3.4,.1],[2.2,.13],[1,.16]]){const pts=[];for(let i=0;i<14;i++){const q=i/14*6.283;pts.push([lx+Math.cos(q)*r,.01,lz+Math.sin(q)*r])}poly3(pts,`rgba(255,244,205,${a})`)}}
 poly3([[-2.2,.012,-.12],[2.2,.012,-.12],[2.2,.012,.12],[-2.2,.012,.12]],"rgba(40,90,190,.35)");
}
/* posts, ropes, stands, crowd and the hanging lamps go through the face list so they overlap correctly */
function arenaProps(t){
 const R=RING,ring=figure(0,0,0);
 /* when the camera steps outside the ring, whatever sits right in front of the lens is left out */
 const near=(a,b)=>Math.max(Math.abs(CAM.x),Math.abs(CAM.z))>R-.3&&Math.hypot(a-CAM.x,b-CAM.z)<3.6;
 for(const[a,b]of[[-1,-1],[1,-1],[1,1],[-1,1]]){if(near(a*R,b*R))continue;ring.box(a*R,.72,b*R,.22,1.44,.22,"#20242e");ring.box(a*R,1.4,b*R,.3,.24,.3,a*b>0?"#d23b3b":"#2b62c9")}
 ["#e23b3b","#f2f2f2","#2f6ad9"].forEach((col,i)=>{const y=.55+i*.34;for(let k=0;k<10;k++){const u=-R+k*R/5,v=u+R/5;
  for(const s of[-R,R]){if(!near((u+v)/2,s))ring.beam([u,y,s],[v,y,s],.045,.045,col);if(!near(s,(u+v)/2))ring.beam([s,y,u],[s,y,v],.045,.045,col)}}});
 for(const s of[-1,1])for(let u=-(R+2.5);u<=R+2.5;u+=6){ring.box(s*(R+5.9),.3,u,1.8,.6,5.9,"#2c2733");ring.box(u,.3,s*(R+5.9),5.9,.6,1.8,"#2c2733")}
 for(const p of SPECTATORS){const head=Math.atan2(-p.x,-p.z);
  /* shot spectators topple backwards, then get up again */
  const down=p.down>0?Math.min(1,(3.5-p.down)*4,p.down*1.6):0,ice=p.frozen>0?"#8fd8ff":undefined;
  const bj=p.cheer>0?Math.abs(Math.sin(t/110+p.x*2))*.55*Math.min(1,p.cheer):0;
  if(view(p.x,1,p.z)[2]<-.5||Math.hypot(p.x-CAM.x,p.z-CAM.z)>55)continue;
  if(p.kind==="cat")catModel(p.x,p.z,head,p.n,ice?0:t,1.7+p.y*.1,bj>0?{tint:ice,y:bj}:{tint:ice});
  else zombieModel(p.x,p.z,head,p.look,{y:p.y+bj,scale:.95,fall:down*1.45,tint:ice,walk:ice||down?0:t/600+p.x+p.z,flail:down?down*.6:ice?0:p.cheer>0?.95:Math.max(0,Math.sin(t/300+p.x*3+p.z))*.35})}
 for(const[lx,lz]of LAMPS){const f=figure(lx,lz,0);f.beam([0,9,0],[0,4.35,0],.04,.04,"#3a3d46");f.beam([0,4.35,0],[0,3.9,0],.2,.95,"#14151a");f.box(0,3.88,0,.62,.04,.62,"#fff3c4",{glow:true})}
}
function arenaBeams(){
 for(const[lx,lz]of LAMPS){const top=view(lx,3.85,lz);if(top[2]<.6)continue;const a=view(lx,0,lz);if(a[2]<.6)continue;
  const[tx,ty]=scr(top),[bx,by]=scr(a),w0=F*.3/top[2],w1=F*1.9/a[2],g=x.createLinearGradient(tx,ty,bx,by);g.addColorStop(0,"rgba(255,244,200,.2)");g.addColorStop(1,"rgba(255,244,200,.015)");
  x.fillStyle=g;x.beginPath();x.moveTo(tx-w0,ty);x.lineTo(tx+w0,ty);x.lineTo(bx+w1,by);x.lineTo(bx-w1,by);x.fill()}
}

/* ---- the horn colossus: an original boss. a=walk,stomp(0-1),noise(0-1),turn(radians of head yaw) ---- */
function bossModel(px,pz,head,a={}){
 const mv=a.moving?1:0,wk0=a.walk||0,f=figure(px,pz,head,{...a,y:(a.y||0)+mv*Math.abs(Math.sin(wk0))*.24*(a.scale||1),fall:(a.fall||0)-mv*.11}),walk=wk0,st=a.stomp||0,nz=a.noise||0,hy=(a.turn||0)+mv*Math.sin(wk0*.5)*.32,IR="#4a3f52",DK="#1d1a22",BR="#c79a45",PL="#6a5a78";
 const hc=Math.cos(hy),hs=Math.sin(hy),H=(p,q,r)=>[p*hc+r*hs,q,-p*hs+r*hc];
 for(const s of[-1,1]){const lift=s>0?st:0,sw=Math.sin(walk+(s>0?0:Math.PI))*.4,fy=.1+lift*.95,fz=sw+lift*.5;
  f.beam([s*.3,1.0,0],[s*.32,.55+lift*.5,fz*.5],.46,.4,IR);f.beam([s*.32,.55+lift*.5,fz*.5],[s*.34,fy,fz],.4,.34,DK);f.box(s*.34,fy-.02,fz+.12,.5,.18,.7,PL);f.box(s*.34,fy+.2,fz,.5,.1,.5,BR)}
 f.box(0,1.05,0,.9,.3,.6,DK);f.beam([0,1.05,0],[0,1.75,.05],.95,1.12,IR);f.box(0,1.45,.3,.8,.55,.08,PL);
 for(const k of[-1,0,1])f.box(k*.26,1.45,.35,.06,.5,.04,BR);f.box(0,1.12,.04,1.0,.09,.66,BR);f.box(0,1.74,.04,1.18,.09,.64,BR);
 for(const s of[-1,1]){const sw=Math.sin(walk+(s>0?Math.PI:0))*(.25+mv*.35);f.beam([s*.7,1.62,0],[s*.86,.95,sw*.5],.34,.28,IR);f.beam([s*.86,.95,sw*.5],[s*.9,.35,sw],.28,.3,DK);f.box(s*.9,.28,sw+.05,.42,.36,.42,PL);f.box(s*.7,1.72,0,.5,.3,.5,BR)}
 f.beam([0,1.75,.05],H(0,2.0,.12),.3,.26,DK);
 const bell=[H(0,2.05,.2),H(0,2.05,.95)];f.beam(bell[0],bell[1],.34,1.2,BR);f.beam(H(0,2.05,.2),H(0,2.05,.55),.5,.8,"#a8793a");
 for(const[p,q]of[[1,1],[-1,1],[-1,-1],[1,-1]]){const c1=H(p*.64,2.05+q*.64,.95),c2=H(-p*.64,2.05+q*.64,.95);f.beam(c1,c2,.1,.1,"#e6c070")}
 f.beam(H(0,2.05,.8),H(0,2.05,.98),.95,.95,DK);f.beam(H(0,2.05,.9),H(0,2.05,1.0),.7+nz*.2,.7+nz*.2,nz>0?"#9fe8ff":"#5a0610",{glow:true});f.box(...H(0,2.05,.96),.26,.26,.1,nz>0?"#ffffff":"#ff2a2a",{glow:true});
 f.beam(H(0,2.3,-.05),H(0,2.95,-.1),.2,.6,"#a8793a");f.beam(H(0,2.95,-.1),H(0,2.98,-.1),.64,.64,DK);
 for(const s of[-1,1])f.box(...H(s*.36,2.4,.4),.16,.16,.16,nz>0?"#ffffff":"#ff2020",{glow:true});
 /* the frightening bits: teeth in the horn, claws, ribs and blood */
 for(let i=0;i<10;i++){const an=i/10*6.283,p=Math.cos(an)*.62,q=Math.sin(an)*.62;f.beam(H(p,2.05+q,1.0),H(p*.55,2.05+q*.55,.8),.12,.02,"#efe6c8")}
 for(const s of[-1,1]){const sw=Math.sin(walk+(s>0?Math.PI:0))*(.25+mv*.35);for(const k of[-.16,0,.16])f.beam([s*.9+k,.3,sw+.2],[s*.9+k*1.5,.1,sw+.95],.1,.015,"#e6dcc0")}
 for(const k of[-1,0,1])f.box(k*.26,1.45,.37,.05,.42,.03,"#ff2a2a",{glow:true});
 f.box(.3,1.25,.36,.14,.55,.02,"#6a0d14");f.box(-.25,1.5,.36,.22,.3,.02,"#6a0d14");f.box(.05,.98,.34,.3,.2,.02,"#6a0d14");
 for(const s of[-1,1]){f.beam([s*.7,1.75,0],[s*.95,2.15,-.1],.2,.02,"#e6dcc0")}
 f.beam(H(0,2.95,-.1),H(0,3.5,-.15),.1,.01,"#e6dcc0");
 for(let i=0;i<6;i++){f.beam([0,.95+i*.17,-.32],[0,1.05+i*.17,-.7],.12,.01,"#e6dcc0")}
 for(const s of[-1,1])for(let i=0;i<3;i++)f.beam([s*.5,1.7+i*.12,-.2],[s*(.8+i*.2),1.95+i*.3,-.45],.1,.01,"#e6dcc0");
}
function whiteMap(t){
 const g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,"#ffffff");g.addColorStop(.55,"#eef3f8");g.addColorStop(1,"#dfe7ef");x.fillStyle=g;x.fillRect(0,0,W,H);
 poly3([[-300,0,-300],[300,0,-300],[300,0,300],[-300,0,300]],"#f6f8fb");
 poly3([[-50,.006,-50],[50,.006,-50],[50,.006,50],[-50,.006,50]],"#ffffff");
 x.strokeStyle="rgba(120,140,170,.35)";x.lineWidth=1;x.beginPath();for(let v=-50;v<=50;v+=10){line3([v,.01,-50],[v,.01,50]);line3([-50,.01,v],[50,.01,v])}x.stroke();
 x.strokeStyle="rgba(90,110,140,.8)";x.lineWidth=3;x.beginPath();for(let v=-50;v<50;v+=3){line3([v,.03,-50],[v+1.6,.03,-50]);line3([v,.03,50],[v+1.6,.03,50]);line3([-50,.03,v],[-50,.03,v+1.6]);line3([50,.03,v],[50,.03,v+1.6])}x.stroke();
}

/* 眼不見為淨: things outside the view are not drawn; they fade in when they come back into sight */
function culled(px,pz,r){const v=view(px,1,pz);if(v[2]<-r)return true;const lim=(v[2]+r)*(W/(2*F))*1.15+r;return Math.abs(v[0])>lim}
const SEEN=new WeakMap();
function fadeIn(o,hidden,dt){let a=SEEN.get(o);if(a===undefined)a=1;a=hidden?0:Math.min(1,a+(dt||.016)*5);SEEN.set(o,a);return a}
</script>
<script>"use strict";
/* the player's own cat seen from outside, and its five dances */
const DANCES=["hello","takel","possessed","ninja","exercise"];
function playerCat(px,pz,head,dance,t,o={}){
 const c=COATS[cfg.coat]||COATS.orange,fur=c[0],dk=c[2]||c[1],tipC=c[3],s=t/1000,sin=Math.sin,moving=o.moving,
  step=moving||dance==="ninja"?sin(s*(dance==="ninja"?17:9)):0;
 let bob=Math.abs(step)*.06,lean=0,tilt=0,side=0,squat=0,shake=0,eyes="#5fe06a";
 /* paws relative to the body: [sideways, height, forward] */
 let hands=[[-.34,.72,.06],[.34,.72,.06]],elbows=null,feet=[[-.14,.06,step*.28],[.14,.06,-step*.28]];
 if(dance==="hello"){hands[1]=[.5+sin(s*9)*.17,1.62,.1];elbows=[null,[.45,1.2,.06]];tilt=sin(s*4.5)*.12;bob+=Math.abs(sin(s*4.5))*.05}
 if(dance==="takel"){const k=sin(s*8);bob+=Math.abs(k)*.16;hands=[[-.42,.9+k*.08,.12],[.05,1.62,.3]];elbows=[null,[.42,1.25,.22]];
  if(!moving)feet=[[-.14-Math.max(0,k)*.32,.06+Math.max(0,k)*.24,.05],[.14+Math.max(0,-k)*.32,.06+Math.max(0,-k)*.24,.05]];side=k*.08}
 if(dance==="possessed"){const n=Math.floor(s*9),r=i=>hash(n*7+i)-.5;eyes="#ff2030";lean=-.45+r(1)*.35;tilt=r(2)*1.1;side=r(3)*.22;shake=r(4)*.09;bob+=r(5)*.08;
  hands=[[-.55+r(6)*.5,1.05+r(7)*1.1,r(8)*.6],[.55+r(9)*.5,1.05+r(10)*1.1,r(11)*.6]]}
 if(dance==="ninja"){lean=.75;hands=[[-.36,.82,-.72+sin(s*17)*.03],[.36,.82,-.72-sin(s*17)*.03]];feet=[[-.13,.06+Math.max(0,step)*.3,step*.52],[.13,.06+Math.max(0,-step)*.3,-step*.52]];bob=Math.abs(step)*.1}
 if(dance==="exercise"){const beat=Math.floor(s/1.2)%4,k=Math.abs(sin(s/1.2*Math.PI*2));
  if(beat===0)hands=[[-.3-.1*(1-k),.75+k*1.15,.06],[.3+.1*(1-k),.75+k*1.15,.06]];
  else if(beat===1){hands=[[-.34-k*.42,1.2,.05],[.34+k*.42,1.2,.05]];feet=[[-.14-k*.18,.06,0],[.14+k*.18,.06,0]]}
  else if(beat===2){lean=k*1.05;hands=[[-.2,1.0-k*.7,.1+k*.45],[.2,1.0-k*.7,.1+k*.45]]}
  else{squat=k*.28;hands=[[-.2,1.18-squat,.55],[.2,1.18-squat,.55]]}}
 /* cats sit: legs out in front, whatever the dance */
 feet=[[-.16,.06,.46],[.16,.06,.46]];squat=0;side*=.5;
 if(dance==="takel"||dance==="exercise"){hands=[[-.3,.62,.35],[.3,.62,.35]];elbows=null;lean=0;bob=0}
 if(dance==="ninja")lean=.25;
 const front=((CAM.x-px)*Math.sin(head)+(CAM.z-pz)*Math.cos(head))>-.05;
 const f=figure(px,pz,head,{y:(o.y||0)+bob,alpha:o.alpha,tint:o.tint,scale:.62}),hip=.34,cl=Math.cos(lean),sl=Math.sin(lean);
 /* everything above the hips leans and sways together */
 const up=([a,b,d])=>{const h=b-hip;return[a+side*Math.min(1,h)+shake,hip+h*cl-d*sl-.28,d*cl+h*sl]};
 const box=(p,w,h,d,col,extra)=>{const q=up(p);f.box(q[0],q[1],q[2],w,h,d,col,extra)},rod=(a,b,t0,t1,col,extra)=>f.beam(up(a),up(b),t0,t1,col,extra);
 for(const[i,k]of[[0,-1],[1,1]]){const ft=feet[i],knee=[(k*.13+ft[0])/2,(hip+ft[1])/2,ft[2]/2+.1+squat*.6];f.beam([k*.13,hip,0],knee,.18,.14,fur);f.beam(knee,ft,.14,.11,fur);f.box(ft[0],ft[1],ft[2]+.06,.16,.11,.24,tipC)}
 const tail=[sin(s*5)*.2,hip+.35,-.5];f.beam([0,hip,-.14],tail,.1,.09,fur);f.beam(tail,[tail[0]*2,hip+.75,-.42],.09,.05,dk);
 rod([0,hip,0],[0,1.22,0],.36,.42,fur);box([0,.9,.19],.22,.36,.03,tipC,{lift:.12});box([0,1.2,0],.44,.09,.34,"#1d5fa8",{lift:.05});box([0,1.16,.2],.08,.08,.04,"#ffd34d",{lift:.3});
 if(c[2])for(const y of[.76,.95])box([0,y,-.2],.34,.06,.04,c[2],{lift:.05});
 for(const[i,k]of[[0,-1],[1,1]]){const sh=[k*.22,1.12,0],hand=hands[i],el=(elbows&&elbows[i])||[(sh[0]+hand[0])/2+k*.07,(sh[1]+hand[1])/2,(sh[2]+hand[2])/2];
  rod(sh,el,.14,.12,fur);rod(el,hand,.12,.1,fur);box(hand,.16,.15,.16,tipC)}
 if(false){rod([.05,1.62,.36],[.05,1.92,.36],.05,.05,"#5fe8ff",{glow:true,lift:.3});rod([.05,1.64,.36],[.23,1.64,.36],.05,.05,"#5fe8ff",{glow:true,lift:.3})}
 const hx=tilt*.18,hy=1.5;
 box([hx,hy,.02],.52,.42,.4,fur);if(front){box([hx,hy-.11,.23],.24,.15,.05,tipC,{lift:.2});box([hx,hy-.07,.262],.06,.045,.02,"#ff8fa3",{lift:.3})}
 for(const k of[-1,1]){rod([hx+k*.16,hy+.17,0],[hx+k*.24+tilt*.12,hy+.43-k*tilt*.08,-.02],.17,.01,fur);if(front){box([hx+k*.12,hy+.05,.23],.1,.09,.02,eyes,{glow:true,lift:.25});box([hx+k*.12,hy+.05,.245],.028,.08,.01,"#101014",{lift:.32})}}
}
</script>
<script>
"use strict";
const T={
zh:{skin:"包裝",basic:"基本",rainbow:"彩虹",hacker:"駭客",black:"黑色",clear:"透明藍",glass:"全透明",tutorial:"新手教學",versus:"配對",nomatch:"目前還沒有真人對戰功能，請先玩新手教學",zname:"殭屍",title:"蒼藍終焉：星爆火線",dice:"隨機中二名",down:"你被咬倒了，再來一次！",coat:"貓咪",tabby:"虎斑貓",orange:"橘貓",blackcat:"黑貓",white:"白貓",tuxedo:"黑白貓",calico:"三花貓",naming:"輸入你的名字",ok:"確認",quit:"離開",matching:"配對中…",matched:"配對完成",pc:"新手教學需要鍵盤和滑鼠",gname:"星爆 MK-I",g0:"歡迎來到蒼藍終焉：星爆火線",g1:"按 WASD 移動看看",g2:"很好，然後前進拿去那把槍吧！",g3:"很好，試著用滑鼠左鍵射擊看看吧！",g4:"朝殭屍射擊看看",g5:"教學完畢",lock:"點一下畫面控制視角（按 Esc 離開教學）",play:"開始遊玩",lang:"語言",set:"設定",back:"返回",music:"音樂",sfx:"音效",sens:"靈敏度",depth:"深度"},
ja:{skin:"スキン",basic:"ベーシック",rainbow:"レインボー",hacker:"ハッカー",black:"ブラック",clear:"クリアブルー",glass:"全透明",tutorial:"チュートリアル",versus:"マッチング",nomatch:"対人戦はまだありません。先にチュートリアルをどうぞ",zname:"ゾンビ",title:"蒼き終焉：星爆の火線",dice:"中二ネーム抽選",down:"噛み倒された！もう一回！",coat:"ねこ",tabby:"キジトラ",orange:"茶トラ",blackcat:"黒猫",white:"白猫",tuxedo:"白黒猫",calico:"三毛猫",naming:"名前を入力",ok:"決定",quit:"退出",matching:"マッチング中…",matched:"マッチング完了",pc:"チュートリアルにはキーボードとマウスが必要です",gname:"星爆 MK-I",g0:"蒼き終焉：星爆の火線へようこそ",g1:"WASDで動いてみよう",g2:"いいね、前に進んであの銃を取ろう！",g3:"いいね、左クリックで撃ってみよう！",g4:"ゾンビを撃ってみよう",g5:"チュートリアル完了",lock:"画面をクリックで視点操作（Escで終了）",play:"ゲーム開始",lang:"言語",set:"設定",back:"戻る",music:"音楽",sfx:"効果音",sens:"感度",depth:"深度"},
en:{skin:"SKINS",basic:"Basic",rainbow:"Rainbow",hacker:"Hacker",black:"Black",clear:"Clear blue",glass:"Glass",tutorial:"TUTORIAL",versus:"MATCH",nomatch:"Online play is not available yet. Try the tutorial.",zname:"Zombie",title:"AZURE ENDFIRE",dice:"RANDOM NAME",down:"You were bitten down. Try again!",coat:"CAT",tabby:"Tabby",orange:"Orange",blackcat:"Black",white:"White",tuxedo:"Black & white",calico:"Calico",naming:"ENTER YOUR NAME",ok:"CONFIRM",quit:"QUIT",matching:"MATCHING…",matched:"MATCH FOUND",pc:"The tutorial needs a keyboard and mouse",gname:"STARBURST MK-I",g0:"Welcome to Azure Endfire",g1:"Try moving with WASD",g2:"Good. Now go forward and grab that gun!",g3:"Good. Try shooting with the left mouse button!",g4:"Try shooting the zombie",g5:"Tutorial complete",lock:"Click to control the view (Esc leaves the tutorial)",play:"PLAY",lang:"LANGUAGE",set:"SETTINGS",back:"BACK",music:"Music",sfx:"Sound FX",sens:"Sensitivity",depth:"Depth"}};
T.zh.equip="設備";T.ja.equip="装備";T.en.equip="LOADOUT";
const $=id=>document.getElementById(id);
const cfg={music:80,sfx:80,sens:50,lang:"zh",skin:"basic",coat:"orange"};
try{Object.assign(cfg,JSON.parse(localStorage.getItem("azure-cfg")||"{}"))}catch(e){}
if(!T[cfg.lang])cfg.lang="zh";
const save=()=>{try{localStorage.setItem("azure-cfg",JSON.stringify(cfg))}catch(e){}};

/* audio: synthesized, unlocked by the first user gesture */
let ac,mg,sg,step=0,nextT=0;
function audio(){
 if(!ac){const A=window.AudioContext||window.webkitAudioContext;if(!A)return;
  ac=new A();mg=ac.createGain();sg=ac.createGain();mg.connect(ac.destination);sg.connect(ac.destination);vol();nextT=ac.currentTime;
  setInterval(()=>{if(ac.state!=="running")return;if(nextT<ac.currentTime)nextT=ac.currentTime;
   while(nextT<ac.currentTime+.4){const n=[110,165,220,165,131,196,262,196,87,131,175,131,98,147,196,247][step++%16];tone(n,nextT,.3,"triangle",.16,mg);if(step%4===1)tone(n/2,nextT,.9,"sine",.25,mg);nextT+=.24}},100)}
 if(ac.state==="suspended")ac.resume();
}
function vol(){if(ac){mg.gain.value=cfg.music/100;sg.gain.value=cfg.sfx/100}}
function tone(f,t,d,type,v,out,end){const o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.setValueAtTime(f,t);if(end)o.frequency.exponentialRampToValueAtTime(end,t+d);g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+d);o.connect(g);g.connect(out);o.start(t);o.stop(t+d)}
let noiseBuf;
function noise(dur,f0,f1,v,delay=0){if(!ac)return;if(!noiseBuf){noiseBuf=ac.createBuffer(1,ac.sampleRate,ac.sampleRate);const d=noiseBuf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1}
 const t=ac.currentTime+delay,n=ac.createBufferSource(),f=ac.createBiquadFilter(),g=ac.createGain();n.buffer=noiseBuf;f.type="lowpass";f.frequency.setValueAtTime(f0,t);f.frequency.exponentialRampToValueAtTime(f1,t+dur);
 g.gain.setValueAtTime(v,t);g.gain.exponentialRampToValueAtTime(.001,t+dur);n.connect(f);f.connect(g);g.connect(sg);n.start(t);n.stop(t+dur)}
const SFX={
 shot(){if(!ac)return;noise(.16,5200,350,.9);tone(170,ac.currentTime,.13,"sine",.8,sg,42);tone(1500,ac.currentTime,.07,"sawtooth",.12,sg,240)},
 magOut(){noise(.05,3000,900,.5);noise(.08,900,200,.45,.07)},magIn(){noise(.07,1200,200,.7);noise(.03,5000,2000,.45,.09)},
 rack(){noise(.09,4200,1200,.5);noise(.07,5000,900,.65,.17)},empty(){noise(.03,4000,2500,.35)},
 bite(){if(!ac)return;const t=ac.currentTime;tone(95,t,.45,"sawtooth",.45,sg,45);tone(61,t,.5,"square",.22,sg,38);noise(.12,1600,250,.8,.12)},
 growl(){if(ac)tone(78,ac.currentTime,.8,"sawtooth",.16,sg,52)}};
const beep=(f,end,d,type="square")=>{if(ac)tone(f,ac.currentTime,d,type,.2,sg,end)};
addEventListener("pointerdown",audio);addEventListener("keydown",audio);
document.addEventListener("visibilitychange",()=>{if(ac)document.hidden?ac.suspend():ac.resume()});

/* ui state */
let avPick="cat:0";
let scene="menu",ready=false,cam=0,from=0,to=0,camStart=-1e9,busy=false,nick="",matchStart=0;
function show(){
 for(const k of["menu","set","skin","coat","lang","name","mode","dsel","maps","bcard","equip","eqav","eqgun","eqlook","eqxh"]){const e=$(k);if(e)e.classList.toggle("on",scene===k&&ready)}
 $("title").classList.toggle("on",scene==="menu");
 cv.style.cursor=scene==="game"?"none":"default";
}
function titleText(){const h=$("title"),chars=[...T[cfg.lang].title];if(h.dataset.lang===cfg.lang)return;h.dataset.lang=cfg.lang;h.setAttribute("aria-label",T[cfg.lang].title);
 const line=document.createElement("div");line.setAttribute("aria-hidden","true");line.append(...chars.map((c,i)=>{const s=document.createElement("i");s.textContent=c;s.style.animationDelay=(i*2.2/Math.max(1,chars.length-1))+"s";return s}));h.replaceChildren(line)}
function text(){
 titleText();
 document.querySelectorAll("[data-t]").forEach(e=>e.textContent=T[cfg.lang][e.dataset.t]);
 document.querySelectorAll("[data-lang]").forEach(e=>e.setAttribute("aria-pressed",e.dataset.lang===cfg.lang));
 lockMark();
 document.documentElement.lang={zh:"zh-Hant",ja:"ja",en:"en"}[cfg.lang];
}
function fade(fn){busy=true;$("black").classList.add("on");setTimeout(()=>{fn();show();setTimeout(()=>{$("black").classList.remove("on");busy=false},400)},700)}
function go(next){
 if(busy||next===scene)return;
 if(next==="skin"&&!cfg.skinUnlocked){toast(dt("lockSkin"));beep(200,120,.15,"square");return}
 if(next==="coat"&&!(cfg.tutDone&&cfg.matchPlayed)){toast(dt("lockCat"));beep(200,120,.15,"square");return}
 beep(700,1400,.12);
 if(next==="play"&&cfg.nick){fade(()=>{scene="mode";cam=from=to=0;nick=cfg.nick;$("who").textContent=nick});return}
 if(next==="play"){fade(()=>{scene="name";cam=from=to=0;$("nick").value=cfg.nick||"";avRender();setTimeout(()=>$("nick").focus(),300)});return}
 if(scene==="game"||(next==="menu"&&["name","mode","dsel","maps","equip"].includes(scene))){fade(()=>{if(scene==="game")endGame();scene=next;cam=from=to=0});return}
 if(next==="mode"){scene=next;cam=from=to=0;show();return}
 if(next==="equip"){scene=next;cam=from=to=0;show();eqRender();return}
 if(next==="set")lockMark();
 scene=next;from=cam;to={menu:0,set:1,skin:1,coat:1,lang:-1}[next];camStart=from===to?camStart:performance.now();show();
}
function avRender(){
 avPick=AV_LIST.includes(cfg.avatar)?cfg.avatar:"cat:0";const row=$("avrow");row.innerHTML="";
 for(const k of AV_LIST){const b=document.createElement("button");b.type="button";b.className="avb";const c=document.createElement("canvas");c.width=c.height=128;const a=avSplit(k);drawAvatar(c.getContext("2d"),a.kind,a.v,64,64,60);b.append(c);
  b.setAttribute("aria-pressed",k===avPick);b.onclick=()=>{avPick=k;row.querySelectorAll(".avb").forEach((e,i)=>e.setAttribute("aria-pressed",AV_LIST[i]===k));beep(1000,1500,.12,"sine")};row.appendChild(b)}
}
let toastT=0;function toast(s){const e=$("toast");e.textContent=s;e.classList.add("on");clearTimeout(toastT);toastT=setTimeout(()=>e.classList.remove("on"),1800)}
function lockMark(){if(typeof dt!=="function")return;const a=document.querySelector('#set [data-go=skin]'),b=document.querySelector('#set [data-go=coat]');
 if(a){if(!cfg.skinUnlocked){a.textContent="🔒 "+dt("lockSkin");a.classList.add("lockb")}else{a.textContent=T[cfg.lang].skin;a.classList.remove("lockb")}}
 if(!(cfg.tutDone&&cfg.matchPlayed)){b.textContent="🔒 "+T[cfg.lang].coat;b.classList.add("lockb")}else{b.textContent=T[cfg.lang].coat;b.classList.remove("lockb")}
 const ab=$("autoBtn");ab.style.display=cfg.lock?"":"none";ab.textContent=cfg.autoOff?dt("autoOff"):dt("autoOn")}
$("autoBtn").onclick=()=>{cfg.autoOff=!cfg.autoOff;save();lockMark();beep(900,1300,.1)};
$("bback").onclick=()=>duelBack();
$("dropHome").onclick=()=>{closeModals();$("dropc").classList.remove("on");go("menu")};
$("dropStay").onclick=()=>{$("dropc").classList.remove("on");resume()};
$("rematch").onclick=()=>duelAgain();
$("dback").onclick=()=>duelBack();
$("nameForm").onsubmit=e=>{e.preventDefault();if(busy||scene!=="name")return;
 nick=cfg.nick=$("nick").value.trim()||"PLAYER";cfg.avatar=avPick;save();$("nick").blur();$("who").textContent=nick;beep(700,1400,.12);scene="mode";show()};
function enterGame(opt){if(busy)return;beep(700,1400,.12);if(!(opt&&opt.mode==="practice"&&opt.map!=="rail")&&!(opt&&opt.duel))lockMouse();cv.style.cursor="none";fade(()=>{scene="game";if(typeof eqRoll==="function")eqRoll();startGame(opt)})}
document.querySelectorAll("[data-mode]").forEach(b=>b.onclick=()=>{if(busy||scene!=="mode")return;const m=b.dataset.mode;
 if(m==="tutorial")enterGame();else if(m==="practice"){beep(700,1400,.12);scene="maps";show();mapPreviews()}else{beep(700,1400,.12);scene="dsel";duelOpen();show()}});
document.querySelectorAll("[data-map]").forEach(b=>b.onclick=()=>{if(scene==="maps")enterGame({mode:"practice",map:b.dataset.map})});
function mapPreviews(){
 let c=$("mapDigit").getContext("2d");c.fillStyle="#04132c";c.fillRect(0,0,320,190);c.strokeStyle="#2b8fe0";c.beginPath();for(let i=-6;i<=6;i++){c.moveTo(160+i*6,80);c.lineTo(160+i*70,190)}for(let j=1;j<6;j++){c.moveTo(0,80+j*j*4.4);c.lineTo(320,80+j*j*4.4)}c.stroke();
 c.fillStyle="#3fc8ff";c.font="13px monospace";for(const px of[20,44,100,208,264,290])for(let i=0;i<9;i++)c.fillText((i*7+px)%3?"0":"1",px,14+i*15);
 c=$("mapArena").getContext("2d");c.fillStyle="#141019";c.fillRect(0,0,320,190);
 for(const lx of[90,230]){const g=c.createLinearGradient(0,20,0,170);g.addColorStop(0,"rgba(255,244,200,.55)");g.addColorStop(1,"rgba(255,244,200,.05)");c.fillStyle=g;c.beginPath();c.moveTo(lx-10,28);c.lineTo(lx+10,28);c.lineTo(lx+58,160);c.lineTo(lx-58,160);c.fill();c.fillStyle="#000";c.fillRect(lx-1,0,3,18);c.beginPath();c.moveTo(lx-18,32);c.lineTo(lx-6,16);c.lineTo(lx+6,16);c.lineTo(lx+18,32);c.fill()}
 c.fillStyle="#8d2f36";c.beginPath();c.moveTo(20,180);c.lineTo(80,105);c.lineTo(240,105);c.lineTo(300,180);c.fill();c.fillStyle="#d9d3c3";c.beginPath();c.moveTo(48,170);c.lineTo(92,112);c.lineTo(228,112);c.lineTo(272,170);c.fill();
 ["#e23b3b","#f2f2f2","#2f6ad9"].forEach((col,i)=>{c.strokeStyle=col;c.lineWidth=2.5;c.strokeRect(80,62+i*13,160,0);c.beginPath();c.moveTo(80,62+i*13);c.lineTo(20,100+i*24);c.moveTo(240,62+i*13);c.lineTo(300,100+i*24);c.stroke()});
}
function preview(){
 document.querySelectorAll("[data-skin]").forEach(b=>b.setAttribute("aria-pressed",b.dataset.skin===cfg.skin))}
document.querySelectorAll("[data-skin]").forEach(b=>b.onclick=()=>{cfg.skin=b.dataset.skin;save();preview();beep(900,1200,.1)});
preview();
function coatPreview(){document.querySelectorAll("[data-coat]").forEach(b=>b.setAttribute("aria-pressed",b.dataset.coat===cfg.coat))}
document.querySelectorAll("[data-coat]").forEach(b=>b.onclick=()=>{cfg.coat=b.dataset.coat;save();coatPreview();beep(1000,1500,.12,"sine")});
coatPreview();
function lockMouse(){if(!document.pointerLockElement&&cv.requestPointerLock){try{const p=cv.requestPointerLock();if(p)p.catch(()=>{})}catch(_){}}}
function drawPreviews(t){
 if(scene==="skin"){const p=$("preview").getContext("2d");p.clearRect(0,0,474,315);drawShowcase(p,237,160,430,cfg.skin,t)}
 if(scene==="coat"){const c=$("pawview").getContext("2d");c.clearRect(0,0,440,260);paw(130,90,1.15,.25,true,c);paw(310,90,1.15,-.25,false,c)}
}
const NAMES={zh:[["漆黑","蒼藍","終焉","虛空","深淵","血月","滅世","闇影","星爆","絕界","冥王","零式"],["の裁決者","墮天使","魔眼使","弒神者","支配者","龍騎士","狙神","執行官","噬魂者","暴君"]],
 ja:[["漆黒","蒼炎","終焉","虚空","深淵","紅月","滅界","闇影"],["の裁定者","堕天使","魔眼","神殺し","支配者","龍騎士","狙撃王","執行者"]],
 en:[["Void","Doom","Dark","Zero","Abyss","Blood","Night","Hex"],["Reaper","Slayer","Angel","Tyrant","Fang","Wraith","King","Blade"]]};
$("dice").onclick=()=>{const[a,b]=NAMES[cfg.lang],pick=l=>l[Math.random()*l.length|0];let n=pick(a)+pick(b);if(Math.random()<.4)n="†"+n+"†";
 $("nick").value=n.replace("の",cfg.lang==="ja"?"の":"之");beep(500,1600,.18,"sawtooth")};
document.querySelectorAll("[data-go]").forEach(b=>b.onclick=()=>go(b.dataset.go));
document.querySelectorAll("[data-lang]").forEach(b=>b.onclick=()=>{cfg.lang=b.dataset.lang;save();text();beep(900,1200,.1)});
for(const[id,o]of[["music","om"],["sfx","os"],["sens","oe"]]){
 $(id).value=cfg[id];$(o).textContent=cfg[id]+"%";
 $(id).oninput=e=>{cfg[id]=+e.target.value;$(o).textContent=cfg[id]+"%";vol();save()};
 if(id==="sfx")$(id).onchange=()=>beep(600,900,.15);
}
addEventListener("keydown",e=>{if(e.key==="Escape"&&scene!=="menu"&&scene!=="game"){if(scene==="dsel"||scene==="bcard")duelBack();else go(scene==="skin"||scene==="coat"||scene==="lang"?"set":scene==="maps"?"mode":"menu")}});
/* canvas */
const cv=$("c"),x=cv.getContext("2d");let W,H,lines=[],S=1;
const rnd=(a,b)=>a+Math.random()*(b-a);
function resize(){const d=Math.min(devicePixelRatio||1,1.25);W=innerWidth;H=innerHeight;cv.width=W*d;cv.height=H*d;x.setTransform(d,0,0,d,0,0);S=Math.min(W/560,H/600,1.4);
 lines=Array.from({length:Math.round(Math.min(46,18+W/45))},()=>newLine(performance.now()-rnd(0,3000)))}
function newLine(now){
 const[gx,gy]=gunTop(),sx=rnd(-.1,1.1)*W,sy=H+10;
 const my=rnd(gy+90*S,H-20),p=[[sx,sy],[sx,my+40],[sx+Math.sign(gx-sx)*Math.min(40,Math.abs(gx-sx)/2),my],[gx,gy+70*S],[gx,gy]];
 const acc=[0];for(let i=1;i<p.length;i++)acc.push(acc[i-1]+Math.hypot(p[i][0]-p[i-1][0],p[i][1]-p[i-1][1]));
 const D=acc[acc.length-1];
 return{p,acc,D,len:rnd(60,360),born:now,dur:D/rnd(.22,.45),w:rnd(1,2.6)};
}
function at(l,d){let i=1;while(i<l.acc.length-1&&l.acc[i]<d)i++;const s=l.acc[i]-l.acc[i-1]||1,k=(d-l.acc[i-1])/s,a=l.p[i-1],b=l.p[i];return[a[0]+(b[0]-a[0])*k,a[1]+(b[1]-a[1])*k]}
function poly(pts,fill,stroke){x.beginPath();pts.forEach((p,i)=>i?x.lineTo(p[0],p[1]):x.moveTo(p[0],p[1]));x.closePath();if(fill){x.fillStyle=fill;x.fill()}if(stroke){x.strokeStyle=stroke;x.stroke()}}
const gunW=()=>Math.min(470*S,W*.94),gunY=()=>H/2;
function gunTop(){const k=Math.random();return[W/2+(k-.5)*gunW()*.8,gunY()+(k-.5)*gunW()*.12]}
const gunLayer=document.createElement("canvas");
function gun(t){
 if(gunLayer.width!==cv.width||gunLayer.height!==cv.height){gunLayer.width=cv.width;gunLayer.height=cv.height}
 const c=gunLayer.getContext("2d");c.setTransform(cv.width/W,0,0,cv.height/H,0,0);c.clearRect(0,0,W,H);
 drawTitleGun(c,W/2,gunY(),gunW(),cfg.skin);
 x.save();x.shadowColor="#2cc4ff";x.shadowBlur=30;x.drawImage(gunLayer,0,0,W,H);x.restore()}
function menu(t,now){
 x.lineWidth=1;x.strokeStyle=grad(0,H,[[0,"rgba(70,160,255,0)"],[.25,"rgba(70,160,255,.12)"],[.75,"rgba(70,160,255,.12)"],[1,"rgba(70,160,255,0)"]]);x.beginPath();
 for(let i=0;i<W;i+=46){x.moveTo(i,0);x.lineTo(i,H)}for(let j=0;j<H;j+=46){x.moveTo(0,j);x.lineTo(W,j)}x.stroke();
 for(let i=0;i<3;i++){x.strokeStyle=`rgba(80,200,255,${.35-i*.09})`;x.lineWidth=2;x.beginPath();x.ellipse(W/2,gunY()+130*S,(150+i*55)*S,(30+i*12)*S,0,t/900+i*2,t/900+i*2+5);x.stroke()}
 gun(t);
 const A=x.globalAlpha;x.save();x.globalCompositeOperation="lighter";x.lineCap="round";x.lineJoin="round";
 lines.forEach((l,n)=>{
  const k=(now-l.born)/l.dur;if(k>=1){lines[n]=newLine(now);return}
  const head=k*l.D,tail=Math.max(0,head-l.len*(1-k));
  x.beginPath();x.moveTo(...at(l,tail));
  for(let i=1;i<l.p.length-1;i++)if(l.acc[i]>tail&&l.acc[i]<head)x.lineTo(...l.p[i]);
  const h=at(l,head);x.lineTo(...h);
  x.globalAlpha=A;x.strokeStyle="rgba(20,130,255,.3)";x.lineWidth=l.w*4;x.stroke();
  x.strokeStyle="#7fe9ff";x.lineWidth=l.w;x.stroke();
  x.fillStyle="#fff";x.beginPath();x.arc(h[0],h[1],l.w*(1-k*.6),0,7);x.fill();
 });
 x.restore();
}
const wrap=(t,v,off,pad)=>((t*v+off)%(W+pad*2))-pad;
const grad=(y0,y1,stops)=>{const g=x.createLinearGradient(0,y0,0,y1);stops.forEach(([p,c])=>g.addColorStop(p,c));return g};
function path(d,fill){const p=new Path2D(d);x.fillStyle=fill;x.fill(p);return p}
/* side-view animals drawn facing right, about 200 units long; the rear half bends with the swim phase */
function creature(kind,px,py,s,dir,t,alpha){
 x.save();x.globalAlpha*=alpha;x.translate(px,py);x.scale(s*dir,s);
 const w=Math.sin(t/(kind==="whale"?520:kind==="shark"?260:110)+py)*(kind==="clown"?9:7);
 if(kind==="whale"){
  const skin=grad(-40,42,[[0,"#14304a"],[.55,"#35607f"],[.75,"#a9c3d1"],[1,"#d3e2e8"]]);
  path(`M100 4C96 -24 62 -38 18 -36C-28 -34 -62 -16 -96 ${-6+w}L-122 ${-28+w*1.8}C-116 ${-8+w*1.6} -112 ${w*1.6} -104 ${2+w*1.5}C-112 ${6+w*1.6} -116 ${14+w*1.6} -124 ${30+w*1.8}L-94 ${8+w}C-64 22 -30 40 16 42C60 43 98 28 100 4Z`,skin);
  x.strokeStyle="rgba(30,60,80,.35)";x.lineWidth=1;for(let i=0;i<6;i++){x.beginPath();x.moveTo(94-i*3,12+i*4);x.quadraticCurveTo(55,24+i*4,4,26+i*3);x.stroke()}
  x.beginPath();x.moveTo(99,8);x.quadraticCurveTo(70,12,48,4);x.stroke();
  path(`M30 20C18 42 -4 ${58+w} -30 ${66+w}C-14 46 -6 32 4 22Z`,"#1d3f5c");
  path("M48 -4a3.5 3 0 1 0 .1 0Z","#04121c");
 }else if(kind==="shark"){
  const skin=grad(-24,26,[[0,"#3c5360"],[.52,"#6f8a97"],[.6,"#c9d8de"],[1,"#eef4f6"]]);
  path(`M102 4C74 -12 40 -24 2 -22C-30 -20 -60 -10 -84 ${-4+w}L-116 ${-44+w*1.8}C-102 ${-18+w*1.5} -98 ${-6+w*1.4} -97 ${1+w*1.4}L-108 ${24+w*1.7}L-82 ${5+w}C-56 14 -20 26 22 24C58 22 86 14 102 4Z`,skin);
  path("M20 -21C8 -36 -2 -52 -16 -56C-12 -40 -12 -30 -16 -19Z","#46606e");
  path(`M26 14C12 30 -8 ${46+w*.5} -30 ${50+w*.5}C-12 34 -6 24 -2 16Z`,"#4c6775");
  path(`M-52 ${-12+w*.6}L-66 ${-20+w*.8}L-64 ${-8+w*.8}Z`,"#46606e");
  x.strokeStyle="rgba(15,30,40,.55)";x.lineWidth=1.3;for(let i=0;i<5;i++){x.beginPath();x.moveTo(44-i*6,-7);x.quadraticCurveTo(40-i*6,3,43-i*6,11);x.stroke()}
  x.beginPath();x.moveTo(90,10);x.quadraticCurveTo(74,15,62,11);x.stroke();
  path("M76 -4a3 3 0 1 0 .1 0Z","#05090c");
 }else{
  path(`M-52 0C-66 ${-10+w*.4} -80 ${-30+w} -96 ${-26+w}C-86 ${-8+w} -86 ${8+w} -96 ${26+w}C-80 ${30+w} -66 ${10+w*.4} -52 0Z`,"#d85a12");
  path("M30 -36C6 -60 -34 -58 -44 -26Z","#c9500f");path("M4 36C-10 58 -36 52 -42 24Z","#c9500f");
  const b=path("M74 2C68 -28 36 -44 -2 -40C-32 -36 -50 -14 -60 0C-50 14 -32 36 -2 40C36 44 68 30 74 2Z",grad(-40,40,[[0,"#a83c08"],[.45,"#f7791c"],[1,"#ffab4a"]]));
  x.save();x.clip(b);x.strokeStyle="#111";x.lineWidth=17;const band=()=>{for(const i of[36,-6,-48]){x.beginPath();x.moveTo(i,-50);x.quadraticCurveTo(i+14,0,i,50);x.stroke()}};band();x.strokeStyle="#eef6f7";x.lineWidth=11;band();x.restore();
  path(`M26 8C16 ${30+w} -2 ${32+w} -8 ${22+w}C0 12 12 6 26 8Z`,"rgba(230,100,25,.85)");
  path("M57 -16a7.5 7.5 0 1 0 .1 0Z","#f4b43a");path("M58 -13a4.5 4.5 0 1 0 .1 0Z","#0a0a0c");path("M59.5 -12a1.3 1.3 0 1 0 .1 0Z","#fff");
 }
 x.restore();
}
function coral(px,py,len,ang,depth,color,t){
 const a=ang+Math.sin(t/1100+px)*.03,qx=px+Math.sin(a)*len,qy=py-Math.cos(a)*len;
 x.strokeStyle=color;x.lineWidth=depth*2.2*S;x.beginPath();x.moveTo(px,py);x.quadraticCurveTo(px+Math.sin(ang)*len*.6,py-len*.4,qx,qy);x.stroke();
 if(depth>1){coral(qx,qy,len*.74,ang-.5,depth-1,color,t);coral(qx,qy,len*.68,ang+.45,depth-1,color,t)}
}
function ocean(t){
 const tt=t-camStart;
 for(let i=0;i<7;i++){const a=i*W/6+Math.sin(t/1900+i*2)*50;x.fillStyle=grad(0,H,[[0,"rgba(170,230,255,0)"],[.3,"rgba(170,230,255,.1)"],[1,"rgba(170,230,255,0)"]]);x.beginPath();x.moveTo(a,0);x.lineTo(a+36,0);x.lineTo(a-70,H);x.lineTo(a-210,H);x.fill()}
 creature("whale",wrap(tt,.025,300+W*.2,300),H*.2,1.8*S,1,t,.8);
 creature("shark",W-wrap(tt,.07,170+W*.2,170),H*.57,1.25*S,-1,t,.95);
 for(let i=0;i<26;i++){const a=wrap(t,.06,i*13+(i%5)*9,120),b=H*.4+(i%6)*13*S+Math.sin(t/500+i)*6;x.fillStyle="rgba(160,205,220,.5)";x.beginPath();x.ellipse(a,b,7*S,2.2*S,0,0,7);x.moveTo(a-6*S,b);x.lineTo(a-11*S,b-3*S);x.lineTo(a-11*S,b+3*S);x.fill()}
 x.fillStyle="#0a2733";x.beginPath();x.moveTo(0,H);for(let i=0;i<=W+60;i+=60)x.quadraticCurveTo(i-30,H-34-(i*7%23),i,H-18);x.lineTo(W,H);x.fill();
 x.lineCap="round";const cs=["#a5485c","#b06a3c","#7a4f94","#9c8740"];
 for(let i=0,px=30;px<W;i++,px+=115){coral(px,H-14,(24+i*37%18)*S,0,4,cs[i%4],t)}
 for(let i=0;i<3;i++)creature("clown",wrap(t,.028,i*95+W*.12,80),H*.8+Math.sin(t/600+i*2)*12,.36*S,1,t,1);
 x.fillStyle="rgba(220,250,255,.28)";for(let i=0;i<60;i++){x.beginPath();x.arc((i*137+Math.sin(t/900+i)*8)%W,H-((t*.012*(1+i%3)+i*91)%H),.7+i%3*.6,0,7);x.fill()}
}
function plane(px,py,s,dir){
 x.save();x.translate(px,py);x.scale(dir*s,s);
 for(const o of[-3,6]){x.fillStyle=(()=>{const g=x.createLinearGradient(-380,0,-60,0);g.addColorStop(0,"rgba(255,255,255,0)");g.addColorStop(1,"rgba(255,255,255,.45)");return g})();x.fillRect(-380,o,320,2.4)}
 path("M-14 -2L-46 -30L-36 -30L12 -4Z","#8ea3bd");
 path("M-66 -3L-84 -34L-70 -34L-44 -6Z","#3f7fb8");
 path("M-72 -2C-40 -10 30 -10 62 -7C78 -5 86 1 78 5C60 10 -30 9 -52 7Z",grad(-9,9,[[0,"#f2f7fb"],[1,"#8298b2"]]));
 path("M2 3L-44 36L-30 37L30 5Z","#a9bbd0");path("M-6 14h20a4 4 0 0 1 0 8h-20Z","#5b708a");
 x.fillStyle="#274766";for(let i=-40;i<52;i+=8)x.fillRect(i,-3,3,2.5);path("M66 -6L76 -2L64 -1Z","#1d3450");
 x.restore();
}
function sky(t){
 for(let i=0;i<9;i++){const a=wrap(t,.006+i%3*.003,i*(W+500)/9,250),b=H*(.08+(i*37%68)/100),r=(70+i*23%60)*S;
  for(let j=0;j<5;j++){const cx=a+(j-2)*r*.7,cy=b+(j%2)*r*.18,g=x.createRadialGradient(cx,cy,0,cx,cy,r);g.addColorStop(0,"rgba(226,238,250,.2)");g.addColorStop(1,"rgba(226,238,250,0)");x.fillStyle=g;x.fillRect(cx-r,cy-r,r*2,r*2)}}
 plane(wrap(t,.11,W*.3,420),H*.16,1.1*S,1);plane(W-wrap(t,.06,500+W*.2,420),H*.8,.6*S,-1);
}
/* one tall gradient behind all three places, so moving between them never shows a seam */
function backdrop(){
 x.fillStyle=grad((-1-cam)*H,(2-cam)*H,[[0,"#173a6b"],[.12,"#3f74a8"],[.2,"#6f9ec4"],[.28,"#1c3f70"],[.34,"#020818"],[.52,"#04163c"],[.66,"#063260"],[.72,"#085d86"],[.86,"#05344d"],[1,"#010a14"]]);
 x.fillRect(0,0,W,H);
}

let prev=performance.now();
function frame(now){
 const dt=Math.min(50,now-prev);prev=now;
 if(scene==="game")gameFrame(now,dt);else if(/^eq/.test(scene)){x.fillStyle="#fff";x.fillRect(0,0,W,H)}else{
  const k=Math.max(0,Math.min(1,(now-camStart)/1000)),e=k<.5?2*k*k:1-(-2*k+2)**2/2;cam=from+(to-from)*e;
  backdrop();
  for(const[pos,draw]of[[-1,sky],[0,menu],[1,ocean]]){const off=(pos-cam)*H,a=1-Math.abs(pos-cam);if(a<=0)continue;x.save();x.translate(0,off);x.globalAlpha=Math.min(1,a*1.3);draw(now,now);x.restore()}
  if(cam>.02){x.fillStyle="#dff6ff";x.font="800 16px Orbitron,sans-serif";x.textAlign="left";x.fillText(T[cfg.lang].depth+" "+Math.round(Math.min(1,cam)*500)+" m",16,28)}
 }
 drawPreviews(now);
 requestAnimationFrame(frame);
}
addEventListener("resize",resize);resize();text();show();requestAnimationFrame(frame);
setTimeout(()=>{ready=true;show()},5000);
</script>
<script>"use strict";
/* ---------- 設備: cat, avatar + frame, per-weapon name / wrap / style ---------- */
const EQT={
zh:{title:"設備",cat:"貓咪",look:"外觀",avatar:"頭像",frame:"頭像框",rename:"點兩下可以改名",back:"返回",breed:"貓咪品種",lookT:"貓咪外觀",avT:"頭像",
 primary:"主武器",allpack:"統一包裝（圖案）",allstyle:"統一造型",alts:"進階組合",secondary:"副武器",melee:"近戰",util:"輔助道具",gun:"武器",name:"名稱",style:"樣式",crystal:"水晶",paw:"貓手",random:"隨機",pack:"包裝",
 f_none:"無",f_chuuni:"中二",f_metal:"金屬",f_fantasy:"奇幻",f_rainbow:"彩色",
 b:["橘虎斑","暹羅貓","黑貓","波斯貓","摺耳貓","無毛貓","棕虎斑","三花貓"],lockCat:"請先完成新手教學並玩一場配對",lockPack:"打贏警笛怪物解鎖包裝",hint:"點兩下名字可以改名"},
en:{title:"LOADOUT",cat:"Cat",look:"Look",avatar:"Avatar",frame:"Frame",rename:"Double-click to rename",back:"BACK",breed:"Cat breed",lookT:"CAT LOOK",avT:"AVATAR",
 primary:"Primary",allpack:"All weapons: wrap",allstyle:"All weapons: look",alts:"Advanced",secondary:"Secondary",melee:"Melee",util:"Utility",gun:"WEAPON",name:"Name",style:"Style",crystal:"Crystal",paw:"Cat paw",random:"Random",pack:"Wrap",
 f_none:"None",f_chuuni:"Edgy",f_metal:"Metal",f_fantasy:"Fantasy",f_rainbow:"Rainbow",
 b:["Orange tabby","Siamese","Black cat","Persian","Scottish fold","Sphynx","Brown tabby","Calico"],lockCat:"Finish the tutorial and play one match first",lockPack:"Beat the Horn Colossus to unlock wraps",hint:"Double-click the name to rename"}};
const et=k=>(EQT[cfg.lang]||EQT.en)[k]||EQT.en[k]||k;
const FRAMES=["none","chuuni","metal","fantasy","rainbow"];
const BREED_COAT=["orange","white","black","white","tabby","orange","tabby","calico"];

/* ---------- frames, drawn in the avatar's 50-unit space ---------- */
function drawFrame(c,st){
 const t=performance.now();
 c.save();c.lineJoin="round";
 if(st==="chuuni"){
  c.shadowColor="#ff2a55";c.shadowBlur=12;
  for(let i=0;i<12;i++){const a=i/12*6.283+Math.PI/12,r0=48,r1=i%2?58:64;c.fillStyle=i%2?"#3a0a1a":"#b01034";c.beginPath();c.moveTo(Math.cos(a-.13)*r0,Math.sin(a-.13)*r0);c.lineTo(Math.cos(a)*r1,Math.sin(a)*r1);c.lineTo(Math.cos(a+.13)*r0,Math.sin(a+.13)*r0);c.fill()}
  c.strokeStyle="#16060c";c.lineWidth=7;c.beginPath();c.arc(0,0,48,0,7);c.stroke();
  c.strokeStyle="#ff2a55";c.lineWidth=2.4;c.beginPath();c.arc(0,0,50,0,7);c.stroke();c.strokeStyle="#7a1030";c.lineWidth=1.6;c.beginPath();c.arc(0,0,45.5,0,7);c.stroke();
  c.shadowBlur=0;c.fillStyle="#ff2a55";c.font="bold 13px serif";c.textAlign="center";c.textBaseline="middle";c.fillText("†",0,-53)}
 else if(st==="metal"){
  const g=c.createLinearGradient(-50,-50,50,50);g.addColorStop(0,"#f4f7fb");g.addColorStop(.25,"#8d97a5");g.addColorStop(.5,"#e2e8ef");g.addColorStop(.75,"#6b7480");g.addColorStop(1,"#d5dbe3");
  c.strokeStyle=g;c.lineWidth=8;c.beginPath();c.arc(0,0,51,0,7);c.stroke();
  c.strokeStyle="rgba(20,26,34,.7)";c.lineWidth=1.4;c.beginPath();c.arc(0,0,47,0,7);c.stroke();c.beginPath();c.arc(0,0,55,0,7);c.stroke();
  for(let i=0;i<8;i++){const a=i/8*6.283;c.fillStyle="#38404b";c.beginPath();c.arc(Math.cos(a)*51,Math.sin(a)*51,2.3,0,7);c.fill();c.fillStyle="#cfd6df";c.beginPath();c.arc(Math.cos(a)*51-.6,Math.sin(a)*51-.6,1,0,7);c.fill()}}
 else if(st==="fantasy"){
  c.shadowColor="#ffe28a";c.shadowBlur=10+3*Math.sin(t/400);
  const g=c.createLinearGradient(0,-52,0,52);g.addColorStop(0,"#fff1a8");g.addColorStop(.5,"#d9a52e");g.addColorStop(1,"#fff1a8");
  c.strokeStyle=g;c.lineWidth=5;c.beginPath();c.arc(0,0,50,0,7);c.stroke();c.shadowBlur=0;
  for(let i=0;i<10;i++){const a=i/10*6.283,x0=Math.cos(a)*53,y0=Math.sin(a)*53;c.save();c.translate(x0,y0);c.rotate(a+Math.PI/2);c.fillStyle="#4fbf6a";c.beginPath();c.ellipse(-4,0,7,3,-.6,0,7);c.ellipse(4,0,7,3,.6,0,7);c.fill();c.restore()}
  for(const[a,col]of[[-Math.PI/2,"#6fe0ff"],[Math.PI/6,"#ff6fb5"],[Math.PI*5/6,"#b78bff"]]){const x0=Math.cos(a)*51,y0=Math.sin(a)*51;c.fillStyle=col;c.strokeStyle="#fff7d0";c.lineWidth=1.5;c.beginPath();c.moveTo(x0,y0-6);c.lineTo(x0+5,y0);c.lineTo(x0,y0+6);c.lineTo(x0-5,y0);c.closePath();c.fill();c.stroke()}}
 else if(st==="rainbow"){
  for(let i=0;i<24;i++){const a0=i/24*6.283+t/900;c.strokeStyle=`hsl(${(i*15+t/12)%360},95%,60%)`;c.lineWidth=7;c.beginPath();c.arc(0,0,51,a0,a0+6.283/24+.05);c.stroke()}
  c.strokeStyle="rgba(255,255,255,.7)";c.lineWidth=1.2;c.beginPath();c.arc(0,0,47.4,0,7);c.stroke()}
 else{c.strokeStyle="#6fdcff";c.lineWidth=3;c.beginPath();c.arc(0,0,48,0,7);c.stroke()}
 c.restore();
}

/* ---------- per-weapon look: style (crystal / alternative model) and wrap (applies to both) ---------- */
const ALTN={zh:{rifle:"AK47",shotgun:"爆炸霰彈槍",rpg:"火箭",super:"白金步槍",sniper:"巴雷特",revolver:"泡泡槍",shuriken:"紙飛機",shield:"盾牌",hook:"香蕉",food:"水",fists:"拳擊手套",katana:"雙刀",grenade:"水球",ice:"魚"},
 en:{rifle:"AK-47",shotgun:"Blast shotgun",rpg:"Rocket",super:"Platinum rifle",sniper:"Barrett",revolver:"Bubble gun",shuriken:"Paper plane",shield:"Elven shield",hook:"Banana",food:"Water",fists:"Boxing gloves",katana:"Twin blades",grenade:"Water balloon",ice:"Fish"}};
const altName=id=>((ALTN[cfg.lang]||ALTN.en)[id])||ALTN.en[id]||id;
const GW=()=>(cfg.gw=cfg.gw||{});
const RS={};
const RP={};
function eqRoll(){if(typeof GUNS!=="undefined")GUNS.shuriken.reload=isKey("shuriken")?1.6:.6;for(const k in RS)delete RS[k];for(const k in RP)delete RP[k]}
const KEYIDS=["rifle","shotgun","sniper","rpg","revolver","shuriken","fists","shield","grenade","katana","ice","food","hook"];
function wvar(id){const g=GW()[id]||{};let st=g.style;
 if(st==="random"){if(!RS[id]){const o=["crystal","alt"];if(KEYIDS.includes(id))o.push("key");RS[id]=o[Math.random()*o.length|0]}return RS[id]}
 return st==="alt"?"alt":st==="key"&&KEYIDS.includes(id)?"key":"crystal"}
function gpack(id){const g=GW()[id]||{};let p=g.pack||cfg.skin||"basic";if(p==="random"){if(!RP[id]){const pool=cfg.skinUnlocked?SKINS:["basic"];RP[id]=pool[Math.random()*pool.length|0]}p=RP[id]}return p}
const gskin=gpack;
function gmodel(id){if(wvar(id)==="alt"&&MODELS[id+"2"])return id+"2";if(wvar(id)==="key"&&MODELS[id+"3"])return id+"3";return id==="shotgun"&&MODELS.shotgunC?"shotgunC":id}
function wname(id){const g=GW()[id];return g&&g.name?g.name:T[cfg.lang]["w_"+id]}
/* a canvas filter that recolours the non-gun weapons (shuriken, katana, fists, ice ...) with the chosen wrap */
function packFilter(id){const p=gpack(id);if(p==="basic")return"";const t=performance.now();
 return p==="rainbow"?`hue-rotate(${(t/18)%360|0}deg) saturate(1.8)`:p==="hacker"?"grayscale(1) sepia(1) hue-rotate(75deg) saturate(5) brightness(.8)":p==="black"?"grayscale(1) brightness(.32) contrast(1.3)":p==="clear"?"opacity(.62) saturate(.8) brightness(1.2)":"opacity(.3) brightness(1.5)"}

const isAlt=id=>wvar(id)==="alt",isKey=id=>wvar(id)==="key",isCrystal=id=>wvar(id)==="crystal";
const WATER=[0,28,55,120,205,250,285];
function withPack(g,id,fn){const f=packFilter(id);if(!f){fn();return}g.save();g.filter=f;fn();g.restore()}
function paperPlane(g,cx,cy,r,a){g.save();g.translate(cx,cy);g.rotate(a);g.lineJoin="round";
 g.fillStyle="#ffffff";g.beginPath();g.moveTo(0,-r);g.lineTo(-r*.62,r*.72);g.lineTo(-r*.06,r*.4);g.closePath();g.fill();
 g.fillStyle="#dde5f2";g.beginPath();g.moveTo(0,-r);g.lineTo(r*.62,r*.72);g.lineTo(r*.06,r*.4);g.closePath();g.fill();
 g.fillStyle="#aebbd2";g.beginPath();g.moveTo(0,-r);g.lineTo(-r*.06,r*.4);g.lineTo(0,r*.78);g.lineTo(r*.06,r*.4);g.closePath();g.fill();
 g.strokeStyle="rgba(60,80,110,.55)";g.lineWidth=Math.max(1,r*.03);g.beginPath();g.moveTo(0,-r);g.lineTo(-r*.62,r*.72);g.lineTo(0,r*.78);g.lineTo(r*.62,r*.72);g.closePath();g.stroke();g.restore()}
function starShape(g,cx,cy,r,a){withPack(g,"shuriken",()=>{if(isKey("shuriken"))keyDagger(g,cx,cy,r*1.15,a);else if(isAlt("shuriken"))paperPlane(g,cx,cy,r*1.05,a*.2);else shurikenShape(g,cx,cy,r,a)})}
function fishShape(g,cx,cy,r,a){g.save();g.translate(cx,cy);g.rotate(a);g.lineJoin="round";
 g.fillStyle="#44688a";g.beginPath();g.moveTo(-r*.8,0);g.lineTo(-r*1.2,-r*.45);g.lineTo(-r*1.15,0);g.lineTo(-r*1.2,r*.45);g.closePath();g.fill();
 g.beginPath();g.moveTo(-r*.1,-r*.3);g.lineTo(r*.15,-r*.62);g.lineTo(r*.3,-r*.28);g.closePath();g.fill();
 const gr=g.createLinearGradient(0,-r*.4,0,r*.4);gr.addColorStop(0,"#7fa6c6");gr.addColorStop(.5,"#dcebf7");gr.addColorStop(1,"#f4fbff");g.fillStyle=gr;g.beginPath();g.moveTo(r*.95,0);g.quadraticCurveTo(r*.3,-r*.5,-r*.8,-r*.08);g.lineTo(-r*.8,r*.08);g.quadraticCurveTo(r*.3,r*.5,r*.95,0);g.fill();
 g.fillStyle="#fff";g.beginPath();g.arc(r*.6,-r*.08,r*.09,0,7);g.fill();g.fillStyle="#111";g.beginPath();g.arc(r*.62,-r*.08,r*.045,0,7);g.fill();
 g.strokeStyle="rgba(30,50,80,.6)";g.lineWidth=Math.max(1,r*.03);g.beginPath();g.moveTo(r*.45,r*.05);g.quadraticCurveTo(r*.55,0,r*.45,-r*.18);g.stroke();g.restore()}
function iceItem(g,cx,cy,r,a){if(isKey("ice"))clockItem(g,cx,cy,r*1.2,a);else if(isAlt("ice"))fishShape(g,cx,cy,r*1.5,a-.3);else iceCube(g,cx,cy,r,a)}
function balloonShape(g,cx,cy,r,hue){g.save();g.translate(cx,cy);const c=`hsl(${hue},85%,55%)`,gr=g.createRadialGradient(-r*.3,-r*.4,r*.1,0,0,r*1.2);gr.addColorStop(0,`hsl(${hue},90%,80%)`);gr.addColorStop(.6,c);gr.addColorStop(1,`hsl(${hue},80%,35%)`);
 g.fillStyle=gr;g.beginPath();g.moveTo(0,-r*1.25);g.bezierCurveTo(r*1.05,-r*.5,r*.95,r*.85,0,r);g.bezierCurveTo(-r*.95,r*.85,-r*1.05,-r*.5,0,-r*1.25);g.fill();
 g.fillStyle=`hsl(${hue},80%,40%)`;g.beginPath();g.moveTo(0,r);g.lineTo(-r*.14,r*1.2);g.lineTo(r*.14,r*1.2);g.fill();
 g.fillStyle="rgba(255,255,255,.7)";g.beginPath();g.ellipse(-r*.38,-r*.5,r*.14,r*.28,.4,0,7);g.fill();g.restore()}
function bubbleShape(g,cx,cy,r,al=1){g.save();g.globalAlpha*=al;const gr=g.createRadialGradient(cx-r*.3,cy-r*.3,r*.1,cx,cy,r);gr.addColorStop(0,"rgba(255,255,255,.65)");gr.addColorStop(.6,"rgba(170,225,255,.18)");gr.addColorStop(.9,"rgba(255,170,230,.45)");gr.addColorStop(1,"rgba(130,255,230,.7)");
 g.fillStyle=gr;g.beginPath();g.arc(cx,cy,r,0,7);g.fill();g.strokeStyle="rgba(255,255,255,.7)";g.lineWidth=Math.max(1,r*.07);g.stroke();g.restore()}
function gloveShape(g,cx,cy,s,lean){if(isKey("fists")){keyClaws(g,cx,cy,s,lean);return}g.save();g.translate(cx,cy);g.rotate(lean||0);g.scale(s,s);g.lineJoin="round";
 g.fillStyle="#eee8dc";g.fillRect(-56,70,112,60);g.strokeStyle="#bdb5a4";g.lineWidth=3;g.strokeRect(-56,70,112,60);
 const gr=g.createRadialGradient(-30,-20,10,0,10,120);gr.addColorStop(0,"#ff6a72");gr.addColorStop(.5,"#e0232f");gr.addColorStop(1,"#a3121c");g.fillStyle=gr;
 g.beginPath();g.moveTo(-60,70);g.bezierCurveTo(-96,10,-86,-90,-20,-100);g.bezierCurveTo(50,-110,98,-60,92,10);g.bezierCurveTo(90,50,70,60,60,70);g.closePath();g.fill();g.strokeStyle="#8a0f18";g.lineWidth=4;g.stroke();
 g.fillStyle="#a3121c";g.beginPath();g.ellipse(-48,24,24,38,.3,0,7);g.fill();
 g.strokeStyle="rgba(255,255,255,.45)";g.lineWidth=5;g.beginPath();g.moveTo(-30,-70);g.quadraticCurveTo(10,-90,52,-60);g.stroke();
 g.strokeStyle="#c9c2b2";g.lineWidth=3;for(let i=0;i<4;i++){g.beginPath();g.moveTo(-40+i*26,76);g.lineTo(-40+i*26,124);g.stroke()}g.restore()}
/* props drawn in place of the usual weapon image; returns true when it handled the id */
function altIcon(g,cx,cy,width,id){
 if(id==="grenade"&&isCrystal("grenade")){galaxyBall(g,cx,cy,width*.2);return true}
 if(isKey(id)){
  if(id==="katana"){withPack(g,id,()=>keyScythe(g,cx+width*.05,cy+width*.12,width/900,1.0));return true}
  if(id==="shuriken"){withPack(g,id,()=>{keyDagger(g,cx-width*.17,cy,width*.17,.3);keyDagger(g,cx+width*.17,cy,width*.17,-.3)});return true}
  if(id==="ice"){withPack(g,id,()=>clockItem(g,cx,cy,width*.17,0));return true}
  if(id==="grenade"){withPack(g,id,()=>keyGrenade(g,cx,cy+width*.02,width*.15,0));return true}
  if(id==="fists"){withPack(g,id,()=>{keyClaws(g,cx-width*.2,cy,width/540,.2);keyClaws(g,cx+width*.2,cy,width/540,-.2)});return true}
  return false}
 if(!isAlt(id))return false;
 if(id==="fists"){withPack(g,id,()=>{gloveShape(g,cx-width*.2,cy-4,width/520,.2);gloveShape(g,cx+width*.2,cy-4,width/520,-.2)});return true}
 if(id==="katana"){withPack(g,id,()=>{katana(g,cx-width*.34,cy+width*.2,width/700,1.1);katana(g,cx+width*.34,cy+width*.2,width/700,-1.1)});return true}
 if(id==="shuriken"){withPack(g,id,()=>{paperPlane(g,cx-width*.17,cy,width*.2,.35);paperPlane(g,cx+width*.17,cy,width*.2,-.35)});return true}
 if(id==="ice"){withPack(g,id,()=>{fishShape(g,cx-width*.14,cy+width*.02,width*.2,-.15);fishShape(g,cx+width*.14,cy-width*.03,width*.2,.15)});return true}
 if(id==="grenade"){withPack(g,id,()=>{balloonShape(g,cx-width*.12,cy,width*.14,WATER[4]);balloonShape(g,cx+width*.12,cy,width*.14,WATER[0])});return true}
 return false}

/* ---------- ui ---------- */
(function(){
const css=document.createElement("style");css.textContent=`
.ui.eq.on,.ui.eq.on *{pointer-events:auto}
.ui.eq{background:#fff;color:#10233f;justify-content:flex-start;gap:14px;padding:22px 16px 90px}
.eq h2{text-shadow:none;margin:0}
.eq button{color:#10233f;background:#f2f5fa;border:2px solid #10233f;clip-path:none;border-radius:14px;min-width:0;letter-spacing:1px;padding:10px 18px;backdrop-filter:none}
.eq button:hover,.eq button:focus-visible,.eq button[aria-pressed=true]{background:#cfe3ff}
.eq button[aria-pressed=true]{border-color:#1b6fe0;box-shadow:0 0 0 2px #1b6fe0 inset}
.eqcol{width:min(760px,100%);display:flex;flex-direction:column;gap:14px;align-items:stretch}
.eqslot{display:flex;align-items:center;gap:18px;border:2px solid #10233f;border-radius:16px;padding:14px;background:#f7faff}
.eqslot canvas{position:static;flex:none}
.eqname{font-size:28px;font-weight:800;cursor:text;user-select:none}
.eqname input{font:800 26px Orbitron,"Noto Sans TC",sans-serif;color:#10233f;background:#fff;border:2px solid #1b6fe0;width:100%;padding:4px 8px}
.eqsub{font-size:13px;opacity:.65;margin-top:4px}
.eqcat{font-size:13px;letter-spacing:3px;color:#4a6a96;margin-top:4px}
.eqrow{display:flex;gap:10px;flex-wrap:wrap}
.eqg{width:150px;padding:6px!important;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:13px}
.eqg canvas{position:static;width:130px;height:71px}
.eqback{position:fixed;left:18px;bottom:18px;z-index:2;font-size:18px}
.eqsplit{width:min(900px,100%);display:grid;grid-template-columns:1fr auto 1fr;gap:20px;align-items:start}
.eqgrid{display:flex;flex-wrap:wrap;gap:10px;justify-content:center}
.eqgrid button{padding:6px!important;display:flex;flex-direction:column;align-items:center;gap:2px;font-size:13px}
.eqgrid canvas{position:static;width:78px;height:78px}
.eqbig{display:flex;flex-direction:column;align-items:center;gap:8px}
.eqbig canvas{position:static}
.eqlook{width:min(900px,100%);display:grid;grid-template-columns:1fr 1fr;gap:20px;align-items:center}
.eqlook canvas{position:static}
.eqinp{font:700 20px Orbitron,"Noto Sans TC",sans-serif;color:#10233f;background:#fff;border:2px solid #10233f;border-radius:10px;padding:8px 12px;width:100%}
.eq .lock{opacity:.5}
@media (max-width:640px){.eqsplit,.eqlook{grid-template-columns:1fr}}
`;document.head.appendChild(css);
for(const id of["equip","eqav","eqlook","eqgun","eqxh"]){const s=document.createElement("section");s.id=id;s.className="ui eq";document.body.appendChild(s)}
})();

const eqEl=id=>document.getElementById(id);
function eqScene(id){scene=id;show();document.querySelectorAll(".eq").forEach(e=>e.classList.toggle("on",e.id===id&&ready))}
let eqTick=0;
function avCanvas(kind,v,fr,size){const c=document.createElement("canvas");c.width=c.height=size*2;c.style.width=c.style.height=size+"px";
 const g=c.getContext("2d"),r=size*2*.37;drawAvatar(g,kind,v,size,size,r,fr);c._redraw=()=>{g.clearRect(0,0,c.width,c.height);drawAvatar(g,kind,v,size,size,r,fr)};return c}
function backBtn(fn){const b=document.createElement("button");b.className="eqback";b.textContent="◀ "+et("back");b.onclick=()=>{beep(600,900,.1);fn()};return b}

function eqRender(){
 const root=eqEl("equip");root.innerHTML="";
 const col=document.createElement("div");col.className="eqcol";root.appendChild(col);
 const h=document.createElement("h2");h.textContent=et("title");col.appendChild(h);
 /* the cat slot */
 const slot=document.createElement("div");slot.className="eqslot";col.appendChild(slot);
 const a=avSplit(cfg.avatar),ac=avCanvas(a.kind,a.v,cfg.frame||"none",120);ac.style.cursor="pointer";ac.title=et("avatar");ac.onclick=()=>{beep(900,1300,.1);eqAvatar()};slot.appendChild(ac);
 const mid=document.createElement("div");mid.style.flex="1";slot.appendChild(mid);
 const cat=document.createElement("div");cat.className="eqcat";cat.textContent=et("cat");mid.appendChild(cat);
 const nm=document.createElement("div");nm.className="eqname";nm.textContent=cfg.nick||"PLAYER";mid.appendChild(nm);
 const sub=document.createElement("div");sub.className="eqsub";sub.textContent=et("hint");mid.appendChild(sub);
 nm.ondblclick=()=>{const inp=document.createElement("input");inp.maxLength=16;inp.value=cfg.nick||"";nm.textContent="";nm.appendChild(inp);inp.focus();inp.select();
  const done=()=>{const v=inp.value.trim();if(v){cfg.nick=nick=v;save();$("who").textContent=v}nm.textContent=cfg.nick||"PLAYER"};
  inp.onblur=done;inp.onkeydown=e=>{e.stopPropagation();if(e.key==="Enter")inp.blur();if(e.key==="Escape"){inp.value=cfg.nick||"";inp.blur()}}};
 const bs=document.createElement("div");bs.style.cssText="display:flex;flex-direction:column;gap:8px";slot.appendChild(bs);
 const lk=!(cfg.tutDone&&cfg.matchPlayed);
 const b1=document.createElement("button");b1.textContent=(lk?"🔒 ":"")+et("look");if(lk)b1.classList.add("lock");b1.onclick=()=>{if(lk){toast(et("lockCat"));beep(200,120,.15,"square");return}beep(900,1300,.1);eqLook()};bs.appendChild(b1);
 const b2=document.createElement("button");b2.textContent=et("avatar");b2.onclick=()=>{beep(900,1300,.1);eqAvatar()};bs.appendChild(b2);
 /* one setting for every weapon: wrap and look */
 {const ALLW=[...PRIMARY,"revolver","shuriken","hook","fists","katana","shield","grenade","ice","food"],box=document.createElement("div");box.className="eqall";box.style.cssText="margin:6px 0 4px";col.appendChild(box);
  const row=(title,items,fn,pressed)=>{const t=document.createElement("div");t.className="eqcat";t.textContent=title;box.appendChild(t);const r=document.createElement("div");r.className="eqrow";box.appendChild(r);
   items.forEach(([k,lab,lk])=>{const b=document.createElement("button");b.textContent=(lk?"🔒 ":"")+lab;if(lk)b.classList.add("lock");b.dataset.k=k;b.setAttribute("aria-pressed",pressed(k));b.onclick=()=>{if(lk){toast(et("lockPack"));beep(200,120,.15,"square");return}fn(k);eqRoll();save();r.querySelectorAll("button").forEach(e=>e.setAttribute("aria-pressed",e.dataset.k===k));beep(1000,1500,.1,"sine");eqRender()};r.appendChild(b)})};
  const same=f=>{const v=ALLW.map(f);return v.every(q=>q===v[0])?v[0]:""};
  row(et("allpack"),[...SKINS,"random"].map(p=>[p,p==="random"?et("random"):T[cfg.lang][p],p!=="basic"&&p!=="random"&&!cfg.skinUnlocked]),k=>{for(const id of ALLW){GW()[id]=GW()[id]||{};GW()[id].pack=k}},k=>same(id=>(GW()[id]||{}).pack||cfg.skin||"basic")===k);
  row(et("allstyle"),[["crystal",et("crystal")],["alt",et("alts")],["key","KEY"],["random",et("random")]],k=>{for(const id of ALLW){GW()[id]=GW()[id]||{};GW()[id].style=k==="key"&&!KEYIDS.includes(id)?"crystal":k}},k=>ALLW.filter(id=>k!=="key"||KEYIDS.includes(id)).every(id=>((GW()[id]||{}).style||"crystal")===k))}
 /* weapon rows */
 const L=T[cfg.lang];
 for(const[title,list]of[[et("primary"),PRIMARY],[et("secondary"),["revolver","shuriken","hook"]],[et("melee"),cfg.shield?["fists","katana","shield"]:["fists","katana"]],[et("util"),["grenade","ice","food"]]]){
  const t=document.createElement("div");t.className="eqcat";t.textContent=title;col.appendChild(t);
  const row=document.createElement("div");row.className="eqrow";col.appendChild(row);
  for(const id of list){const b=document.createElement("button");b.className="eqg";const c=document.createElement("canvas");c.width=220;c.height=120;weaponIcon(c.getContext("2d"),110,60,200,id);
   const s=document.createElement("span");s.textContent=wname(id);b.append(c,s);b.onclick=()=>{beep(900,1300,.1);eqGun(id)};row.appendChild(b)}}
 {const t=document.createElement("div");t.className="eqcat";t.textContent=XT("xh");col.appendChild(t);
  const b=document.createElement("button");b.className="eqg";const c=document.createElement("canvas");c.width=220;c.height=120;c.style.background="#10243a";c.style.borderRadius="10px";const g_=c.getContext("2d");g_.fillStyle="#10243a";g_.fillRect(0,0,220,120);drawXh(g_,110,60,2);
  const s=document.createElement("span");s.textContent=XT("xh");b.append(c,s);b.onclick=()=>{beep(900,1300,.1);eqXh()};col.appendChild(b)}
 root.appendChild(backBtn(()=>go("menu")));
 eqScene("equip");
 clearInterval(eqTick);eqTick=setInterval(()=>{if(scene==="equip"&&ac._redraw&&cfg.frame==="rainbow"||scene==="equip"&&cfg.frame==="fantasy")ac._redraw();else if(scene!=="equip"&&scene!=="eqav")clearInterval(eqTick)},60);
}

function eqAvatar(){
 const root=eqEl("eqav");root.innerHTML="";
 const h=document.createElement("h2");h.textContent=et("avT");root.appendChild(h);
 const sp=document.createElement("div");sp.className="eqsplit";root.appendChild(sp);
 const left=document.createElement("div"),mid=document.createElement("div"),right=document.createElement("div");
 left.className="eqgrid";right.className="eqgrid";mid.className="eqbig";sp.append(left,mid,right);
 let prev;const drawPrev=()=>{mid.innerHTML="";const a=avSplit(cfg.avatar);prev=avCanvas(a.kind,a.v,cfg.frame||"none",170);mid.appendChild(prev)};drawPrev();
 const lb=document.createElement("div");lb.className="eqcat";lb.textContent=et("avatar");
 AV_LIST.forEach(k=>{const a=avSplit(k),b=document.createElement("button");b.setAttribute("aria-pressed",k===cfg.avatar);b.appendChild(avCanvas(a.kind,a.v,"none",78));
  b.onclick=()=>{cfg.avatar=k;save();left.querySelectorAll("button").forEach((e,i)=>e.setAttribute("aria-pressed",AV_LIST[i]===k));drawPrev();beep(1000,1500,.1,"sine")};left.appendChild(b)});
 const a0=avSplit(cfg.avatar),fb=[];
 FRAMES.forEach(f=>{const b=document.createElement("button");b.setAttribute("aria-pressed",(cfg.frame||"none")===f);const c=avCanvas(a0.kind,a0.v,f,78);b.appendChild(c);fb.push(c);
  const s=document.createElement("span");s.textContent=et("f_"+f);b.appendChild(s);
  b.onclick=()=>{cfg.frame=f;save();right.querySelectorAll("button").forEach((e,i)=>e.setAttribute("aria-pressed",FRAMES[i]===f));drawPrev();beep(1000,1500,.1,"sine")};right.appendChild(b)});
 root.appendChild(backBtn(()=>{clearInterval(eqTick);eqRender()}));
 eqScene("eqav");
 clearInterval(eqTick);eqTick=setInterval(()=>{if(scene!=="eqav"){clearInterval(eqTick);return}if(prev&&(cfg.frame==="rainbow"||cfg.frame==="fantasy"))prev._redraw();fb.forEach((c,i)=>{if(FRAMES[i]==="rainbow"||FRAMES[i]==="fantasy")c._redraw()})},60);
}

function eqLook(){
 const root=eqEl("eqlook");root.innerHTML="";
 const h=document.createElement("h2");h.textContent=et("lookT");root.appendChild(h);
 const sp=document.createElement("div");sp.className="eqlook";root.appendChild(sp);
 const left=document.createElement("div");left.style.cssText="display:flex;justify-content:center";sp.appendChild(left);
 const big=document.createElement("canvas");big.width=360;big.height=520;big.style.cssText="width:min(300px,60vw);height:auto;background:#eaf1fb;border-radius:16px";left.appendChild(big);
 const cur=()=>cfg.breed===undefined?CATV[avSplit(cfg.avatar).kind==="cat"?avSplit(cfg.avatar).v:0]:cfg.breed;
 const drawBig=()=>bodyIcon(big,{look:"cat",breed:cur(),wp:0});drawBig();
 const right=document.createElement("div");right.style.cssText="display:flex;flex-direction:column;gap:10px";sp.appendChild(right);
 const t=document.createElement("div");t.className="eqcat";t.textContent=et("breed");right.appendChild(t);
 const grid=document.createElement("div");grid.className="eqgrid";right.appendChild(grid);
 EQT[cfg.lang]&&0;
 for(let i=0;i<8;i++){const b=document.createElement("button");b.setAttribute("aria-pressed",cur()===i);const c=document.createElement("canvas");c.width=120;c.height=170;c.style.cssText="width:70px;height:99px";bodyIcon(c,{look:"cat",breed:i,wp:0});
  const s=document.createElement("span");s.textContent=et("b")[i];b.append(c,s);
  b.onclick=()=>{cfg.breed=i;cfg.coat=BREED_COAT[i];const ci=CATV.indexOf(i);if(ci>=0)cfg.avatar="cat:"+ci;save();coatPreview();grid.querySelectorAll("button").forEach((e,j)=>e.setAttribute("aria-pressed",j===i));drawBig();beep(1000,1500,.12,"sine")};grid.appendChild(b)}
 root.appendChild(backBtn(()=>eqRender()));
 eqScene("eqlook");
}

function eqGun(id){
 const root=eqEl("eqgun");root.innerHTML="";
 const g=GW();g[id]=g[id]||{};const o=g[id];
 const col=document.createElement("div");col.className="eqcol";root.appendChild(col);
 const h=document.createElement("h2");h.textContent=wname(id);col.appendChild(h);
 const pv=document.createElement("canvas");pv.width=640;pv.height=300;pv.style.cssText="position:static;width:min(520px,100%);height:auto;align-self:center;background:#eaf1fb;border-radius:16px";col.appendChild(pv);
 const draw=()=>{const c=pv.getContext("2d");c.clearRect(0,0,640,300);weaponIcon(c,330,150,400,id)};draw();
 const lab=t=>{const d=document.createElement("div");d.className="eqcat";d.textContent=t;col.appendChild(d)};
 lab(et("name"));const inp=document.createElement("input");inp.className="eqinp";inp.maxLength=16;inp.value=o.name||T[cfg.lang]["w_"+id];
 inp.onkeydown=e=>e.stopPropagation();inp.oninput=()=>{const v=inp.value.trim();if(v&&v!==T[cfg.lang]["w_"+id])o.name=v;else delete o.name;save()};col.appendChild(inp);
 lab(et("style"));const sr=document.createElement("div");sr.className="eqrow";col.appendChild(sr);
 const cur=()=>o.style==="alt"||o.style==="random"||(o.style==="key"&&KEYIDS.includes(id))?o.style:"crystal",sb=[];
 for(const k of KEYIDS.includes(id)?["crystal","alt","key","random"]:["crystal","alt","random"]){const b=document.createElement("button");b.textContent=k==="crystal"?(id==="fists"?et("paw"):id==="food"?(cfg.lang==="en"?"Fruit":"水果"):et("crystal")):k==="alt"?altName(id):k==="key"?"KEY":et("random");b.setAttribute("aria-pressed",cur()===k);b.onclick=()=>{o.style=k;save();sb.forEach(x=>x.setAttribute("aria-pressed",x.dataset.k===k));if(k==="random")delete RS[id];else RS[id]=k==="alt"?"alt":"crystal";draw();beep(1000,1500,.1,"sine")};b.dataset.k=k;sb.push(b);sr.appendChild(b)}
 const packBox=document.createElement("div");col.appendChild(packBox);
 function showPack(){packBox.innerHTML="";
  const t=document.createElement("div");t.className="eqcat";t.textContent=et("pack");packBox.appendChild(t);
  const r=document.createElement("div");r.className="eqrow";r.style.marginTop="8px";packBox.appendChild(r);
  const PL=[...SKINS,"random"];for(const p of PL){const b=document.createElement("button");const lk=p!=="basic"&&!cfg.skinUnlocked;b.textContent=(lk?"🔒 ":"")+(p==="random"?et("random"):T[cfg.lang][p]);if(lk)b.classList.add("lock");b.setAttribute("aria-pressed",(o.pack||cfg.skin||"basic")===p);
   b.onclick=()=>{if(lk){toast(et("lockPack"));beep(200,120,.15,"square");return}o.pack=p;delete RP[id];save();r.querySelectorAll("button").forEach((e,i)=>e.setAttribute("aria-pressed",PL[i]===p));draw();beep(1000,1500,.1,"sine")};r.appendChild(b)}}
 showPack();
 root.appendChild(backBtn(()=>eqRender()));
 eqScene("eqgun");
}

/* ---------- crosshair ---------- */
const XDEF={len:12,gap:5,w:2,col:"#dffcff",dot:"square",dsz:3,dcol:"#7fffd4"};
const XTXT={zh:{xh:"準星",len:"十字大小",gap:"十字距離",w:"十字寬度",col:"十字顏色",dot:"中心點",dsz:"中心點大小",dcol:"中心點顏色",square:"正方形",circle:"圓形",triangle:"三角形",none:"沒有",reset:"還原預設"},
 en:{xh:"Crosshair",len:"Cross size",gap:"Cross gap",w:"Cross width",col:"Cross color",dot:"Center dot",dsz:"Dot size",dcol:"Dot color",square:"Square",circle:"Circle",triangle:"Triangle",none:"None",reset:"Reset"}};
const XT=k=>(XTXT[cfg.lang]||XTXT.en)[k];
function xhCfg(){return Object.assign({},XDEF,cfg.xh||{})}
function drawXh(g,cx,cy,sz){const o=xhCfg(),k=sz||1;g.save();g.lineCap="butt";
 if(o.len>0&&o.w>0){g.strokeStyle=o.col;g.lineWidth=o.w;g.beginPath();for(const[a,b]of[[1,0],[-1,0],[0,1],[0,-1]]){g.moveTo(cx+a*o.gap*k,cy+b*o.gap*k);g.lineTo(cx+a*(o.gap+o.len)*k,cy+b*(o.gap+o.len)*k)}g.stroke()}
 g.fillStyle=o.dcol;const r=o.dsz*k;
 if(o.dot==="square")g.fillRect(cx-r/2,cy-r/2,r,r);else if(o.dot==="circle"){g.beginPath();g.arc(cx,cy,r/2,0,7);g.fill()}else if(o.dot==="triangle"){g.beginPath();g.moveTo(cx,cy-r*.6);g.lineTo(cx+r*.6,cy+r*.5);g.lineTo(cx-r*.6,cy+r*.5);g.closePath();g.fill()}
 g.restore()}
function eqXh(){
 const root=eqEl("eqxh");root.innerHTML="";
 const col=document.createElement("div");col.className="eqcol";root.appendChild(col);
 const h=document.createElement("h2");h.textContent=XT("xh");col.appendChild(h);
 const pv=document.createElement("canvas");pv.width=400;pv.height=240;pv.style.cssText="position:static;width:min(400px,100%);height:auto;align-self:center;border-radius:16px;background:#10243a";col.appendChild(pv);
 const draw=()=>{const c=pv.getContext("2d");c.fillStyle="#10243a";c.fillRect(0,0,400,240);c.strokeStyle="rgba(120,180,255,.2)";for(let i=0;i<400;i+=40){c.beginPath();c.moveTo(i,0);c.lineTo(i,240);c.stroke()}drawXh(c,200,120,3)};draw();
 const set=(k,v)=>{cfg.xh=cfg.xh||{};cfg.xh[k]=v;save();draw()};
 const cur=xhCfg();
 const slider=(k,min,max)=>{const l=document.createElement("label");l.className="eqcat";l.style.cssText="display:flex;align-items:center;gap:12px";const t=document.createElement("span");t.textContent=XT(k);t.style.minWidth="110px";const r=document.createElement("input");r.type="range";r.min=min;r.max=max;r.value=cur[k];r.style.flex="1";const o=document.createElement("output");o.textContent=cur[k];r.oninput=()=>{o.textContent=r.value;set(k,+r.value)};l.append(t,r,o);col.appendChild(l)};
 const color=k=>{const l=document.createElement("label");l.className="eqcat";l.style.cssText="display:flex;align-items:center;gap:12px";const t=document.createElement("span");t.textContent=XT(k);t.style.minWidth="110px";const r=document.createElement("input");r.type="color";r.value=cur[k];r.oninput=()=>set(k,r.value);l.append(t,r);col.appendChild(l)};
 slider("len",0,40);slider("gap",0,30);slider("w",1,8);color("col");
 const l=document.createElement("div");l.className="eqcat";l.textContent=XT("dot");col.appendChild(l);
 const row=document.createElement("div");row.className="eqrow";col.appendChild(row);
 for(const k of["square","circle","triangle","none"]){const b=document.createElement("button");b.textContent=XT(k);b.setAttribute("aria-pressed",cur.dot===k);b.onclick=()=>{set("dot",k);row.querySelectorAll("button").forEach(e=>e.setAttribute("aria-pressed",e===b));beep(1000,1500,.08,"sine")};row.appendChild(b)}
 slider("dsz",1,24);color("dcol");
 const rs=document.createElement("button");rs.textContent=XT("reset");rs.onclick=()=>{delete cfg.xh;save();eqXh()};col.appendChild(rs);
 root.appendChild(backBtn(()=>eqRender()));
 eqScene("eqxh");
}
</script>
<script>/* 食物：輔助武器。左鍵吃一口(1 秒 +20)、右鍵全部吃完(3 秒 +50)。水果(蘋果/香蕉)或水。 */
(function(){
const bit=document.createElement("canvas");bit.width=bit.height=320;const bx=bit.getContext("2d");
function body(g,kind,r){ /* drawn around (0,0) */
 if(kind==="apple"){const gr=g.createRadialGradient(-r*.3,-r*.3,r*.1,0,0,r*1.1);gr.addColorStop(0,"#ff8a7a");gr.addColorStop(.5,"#e0262e");gr.addColorStop(1,"#8f0f1c");g.fillStyle=gr;
  g.beginPath();g.moveTo(0,-r*.75);g.bezierCurveTo(r*.5,-r*1.05,r*1.1,-r*.4,r*.95,r*.25);g.bezierCurveTo(r*.8,r*.85,r*.35,r*1.05,0,r*.9);g.bezierCurveTo(-r*.35,r*1.05,-r*.8,r*.85,-r*.95,r*.25);g.bezierCurveTo(-r*1.1,-r*.4,-r*.5,-r*1.05,0,-r*.75);g.closePath();g.fill();
  g.strokeStyle="#5a3a1a";g.lineWidth=r*.1;g.lineCap="round";g.beginPath();g.moveTo(0,-r*.7);g.quadraticCurveTo(r*.05,-r*1.05,r*.2,-r*1.2);g.stroke();
  g.fillStyle="#4caf3a";g.beginPath();g.ellipse(r*.38,-r*1.0,r*.28,r*.13,-.5,0,7);g.fill();
  g.fillStyle="rgba(255,255,255,.4)";g.beginPath();g.ellipse(-r*.45,-r*.3,r*.13,r*.25,.4,0,7);g.fill()}
 else if(kind==="banana"){g.rotate(-.35);g.lineJoin="round";
  const gr=g.createLinearGradient(0,-r*.6,0,r*.9);gr.addColorStop(0,"#fff08a");gr.addColorStop(.5,"#ffd92b");gr.addColorStop(1,"#d9a40f");g.fillStyle=gr;
  g.beginPath();g.moveTo(-r*1.05,-r*.35);g.bezierCurveTo(-r*.95,r*.55,-r*.2,r*1.0,r*.55,r*.85);g.bezierCurveTo(r*1.05,r*.72,r*1.3,r*.3,r*1.38,-r*.35);g.lineTo(r*1.2,-r*.38);g.bezierCurveTo(r*1.05,r*.15,r*.75,r*.5,r*.35,r*.5);g.bezierCurveTo(-r*.2,r*.5,-r*.6,r*.2,-r*.8,-r*.4);g.closePath();g.fill();
  g.strokeStyle="#9a6e08";g.lineWidth=r*.06;g.stroke();
  g.strokeStyle="rgba(150,100,10,.55)";g.lineWidth=r*.04;g.beginPath();g.moveTo(-r*.85,-r*.15);g.bezierCurveTo(-r*.6,r*.4,-r*.1,r*.72,r*.5,r*.68);g.bezierCurveTo(r*.95,r*.55,r*1.2,r*.2,r*1.28,-r*.25);g.stroke();
  g.strokeStyle="rgba(255,255,255,.55)";g.lineWidth=r*.07;g.beginPath();g.moveTo(-r*.7,r*.0);g.bezierCurveTo(-r*.45,r*.42,-r*.05,r*.62,r*.4,r*.6);g.stroke();
  g.fillStyle="#6b4a10";g.beginPath();g.moveTo(r*1.2,-r*.38);g.lineTo(r*1.38,-r*.35);g.lineTo(r*1.36,-r*.52);g.lineTo(r*1.25,-r*.55);g.closePath();g.fill();
  g.fillStyle="#7a6a1c";g.fillRect(-r*1.1,-r*.62,r*.26,r*.32);g.strokeRect(-r*1.1,-r*.62,r*.26,r*.32)}
 else{ /* water bottle */
  g.fillStyle="rgba(120,200,255,.35)";g.strokeStyle="#7fc4f0";g.lineWidth=r*.06;g.beginPath();g.moveTo(-r*.3,-r*.7);g.lineTo(-r*.3,-r*.95);g.lineTo(r*.3,-r*.95);g.lineTo(r*.3,-r*.7);g.bezierCurveTo(r*.7,-r*.5,r*.62,-r*.3,r*.62,0);g.lineTo(r*.62,r*.85);g.quadraticCurveTo(r*.62,r*1.05,r*.4,r*1.05);g.lineTo(-r*.4,r*1.05);g.quadraticCurveTo(-r*.62,r*1.05,-r*.62,r*.85);g.lineTo(-r*.62,0);g.bezierCurveTo(-r*.62,-r*.3,-r*.7,-r*.5,-r*.3,-r*.7);g.closePath();g.fill();g.stroke()}}
/* bites are cut out of the shape */
function foodShape(g,kind,cx,cy,r,bites,tilt,level){
 g.save();
 if(kind==="water"){g.translate(cx,cy);g.rotate(tilt||0);
  const lv=level==null?1:level;g.save();g.beginPath();g.moveTo(-r*.3,-r*.7);g.bezierCurveTo(-r*.7,-r*.5,-r*.62,-r*.3,-r*.62,0);g.lineTo(-r*.62,r*.85);g.quadraticCurveTo(-r*.62,r*1.05,-r*.4,r*1.05);g.lineTo(r*.4,r*1.05);g.quadraticCurveTo(r*.62,r*1.05,r*.62,r*.85);g.lineTo(r*.62,0);g.bezierCurveTo(r*.62,-r*.3,r*.7,-r*.5,r*.3,-r*.7);g.closePath();g.clip();
  g.fillStyle="#3aa8ff";g.fillRect(-r,r*1.05-lv*r*1.7,r*2,r*2);g.fillStyle="rgba(255,255,255,.35)";g.fillRect(-r,r*1.05-lv*r*1.7,r*2,r*.06);g.restore();
  body(g,"water",r);g.fillStyle="#2f7fd0";g.fillRect(-r*.34,-r*1.1,r*.68,r*.2);g.restore();return}
 const n=bites||0;
 if(n===0){g.translate(cx,cy);body(g,kind,r);g.restore();return}
 bx.clearRect(0,0,320,320);bx.save();bx.translate(160,160);const k=140/(r*1.5);bx.scale(k,k);body(bx,kind,r);bx.globalCompositeOperation="destination-out";
 const cuts=[[-.75,-.2,.55],[-.7,.35,.5],[-.45,.7,.5]];for(let i=0;i<Math.min(3,n);i++){const[a,b,c]=cuts[i];bx.beginPath();bx.arc(a*r,b*r,c*r,0,7);bx.fill()}
 bx.restore();g.translate(cx,cy);g.drawImage(bit,-160/k*1,-160/k*1,320/k,320/k);g.restore()}
window.foodShape=foodShape;
window.foodIcon=function(g,cx,cy,width,id){
 if(wvar("food")==="key"){const go=()=>catDraw(g,cx,cy+width*.04,width*.16,catBreed(),{});if(typeof withPack==="function")withPack(g,id,go);else go();return}
 const alt=wvar("food")==="alt",go=()=>{if(alt)foodShape(g,"water",cx,cy,width*.17,0,0,.8);else{foodShape(g,"apple",cx-width*.17,cy,width*.14,0);foodShape(g,"banana",cx+width*.17,cy,width*.14,0)}};
 if(typeof withPack==="function")withPack(g,id,go);else go()};
/* ---- state ---- */
function catBreed(){const a=avSplit(cfg.avatar),n=cfg.breed!==undefined?cfg.breed:(a.kind==="cat"&&typeof CATV!=="undefined"?CATV[a.v]:0);return BREEDS[(n||0)%BREEDS.length]}
function catDraw(g,cx,cy,r,B,o){
 o=o||{};const fur=B.fur,belly=B.belly||"#fff",P=B.point||fur,ln="rgba(40,25,10,.55)";g.save();g.translate(cx,cy);g.lineJoin="round";g.lineWidth=r*.04;g.strokeStyle=ln;
 const sq=o.squish||0;
 g.strokeStyle=fur;g.lineWidth=r*.22;g.lineCap="round";g.beginPath();g.moveTo(r*.55,r*.95);g.bezierCurveTo(r*1.2,r*.9,r*1.2,r*.1+(o.tail||0)*r,r*.85,r*-.1+(o.tail||0)*r);g.stroke();g.strokeStyle=ln;g.lineWidth=r*.035;
 g.fillStyle=fur;g.beginPath();g.ellipse(0,r*.55,r*.72*(1+sq*.1),r*.78*(1-sq*.06),0,0,7);g.fill();g.stroke();
 g.fillStyle=belly;g.beginPath();g.ellipse(0,r*.7,r*.4,r*.52,0,0,7);g.fill();
 g.fillStyle=P;for(const s of[-1,1]){g.beginPath();g.ellipse(s*r*.34,r*1.2,r*.22,r*.14,0,0,7);g.fill();g.stroke()}
 g.fillStyle=fur;g.beginPath();g.ellipse(0,-r*.3,r*.74,r*.62*(1-sq*.1),0,0,7);g.fill();g.stroke();
 for(const s of[-1,1]){g.fillStyle=fur;g.beginPath();g.moveTo(s*r*.2,-r*.78);g.lineTo(s*r*.62,-r*1.12);g.lineTo(s*r*.7,-r*.52);g.closePath();g.fill();g.stroke();g.fillStyle="#f6a9b8";g.beginPath();g.moveTo(s*r*.3,-r*.78);g.lineTo(s*r*.56,-r*1.0);g.lineTo(s*r*.6,-r*.62);g.closePath();g.fill()}
 if(B.mark){g.fillStyle=B.mark;for(let i=-1;i<2;i++)g.fillRect(i*r*.12-r*.03,-r*.88,r*.06,r*.24)}
 g.fillStyle=belly;g.beginPath();g.ellipse(0,-r*.15,r*.3,r*.22,0,0,7);g.fill();
 const ec=B.eye||"#6fe04a";
 for(const s of[-1,1]){if(o.happy){g.strokeStyle="#2a1a0a";g.lineWidth=r*.06;g.beginPath();g.arc(s*r*.27,-r*.28,r*.13,Math.PI*1.1,Math.PI*1.9);g.stroke()}
  else{g.fillStyle=ec;g.beginPath();g.ellipse(s*r*.27,-r*.3,r*.12,r*.15,0,0,7);g.fill();g.fillStyle="#111";g.beginPath();g.ellipse(s*r*.27,-r*.3,r*.045,r*.12,0,0,7);g.fill();g.fillStyle="#fff";g.beginPath();g.arc(s*r*.3,-r*.35,r*.03,0,7);g.fill()}}
 g.fillStyle="#ff8fa3";g.beginPath();g.moveTo(-r*.06,-r*.14);g.lineTo(r*.06,-r*.14);g.lineTo(0,-r*.07);g.closePath();g.fill();
 g.strokeStyle="#2a1a0a";g.lineWidth=r*.03;g.beginPath();g.moveTo(0,-r*.07);g.lineTo(0,-r*.02);g.arc(-r*.06,-r*.02,r*.06,0,Math.PI*.8);g.moveTo(0,-r*.02);g.arc(r*.06,-r*.02,r*.06,Math.PI,Math.PI*.2,true);g.stroke();
 g.strokeStyle="rgba(255,255,255,.8)";g.lineWidth=r*.02;for(const s of[-1,1])for(const dy of[-.04,.04]){g.beginPath();g.moveTo(s*r*.2,-r*.1+dy*r);g.lineTo(s*r*.62,-r*.14+dy*r*3);g.stroke()}
 g.restore()}
window.catDraw=catDraw;
function hearts(g,cx,cy,u,e,n){for(let i=0;i<n;i++){const q=((e*1.6+i/n)%1),hx=cx+Math.sin(i*2.3+e*2)*70*u,hy=cy-q*160*u;g.globalAlpha=Math.sin(q*Math.PI);g.fillStyle="#ff5a8a";g.font='900 '+(26+8*(i%3))*u+'px sans-serif';g.textAlign="center";g.fillText("♥",hx,hy)}g.globalAlpha=1}
window.catView=function(t,u,sway,dip){
 const E=G.eat,B=catBreed(),e=E?E.t:0;
 if(!E){const bob=Math.sin(t/500)*4*u;paw(W/2+230*u+sway,H-70*u+dip,1.2*u,-.3,false);catDraw(x,W/2+215*u+sway,H-300*u+dip+bob,135*u,B,{tail:Math.sin(t/400)*.2});return}
 if(!E.full){ /* two strokes on the head */
  const cx=W/2+40*u,cy=H-330*u+dip,stroke=Math.sin(e*Math.PI*4);
  catDraw(x,cx,cy,230*u,B,{happy:e>.15,squish:Math.abs(stroke)*.5,tail:Math.sin(e*12)*.3});
  const up=Math.min(1,e/.15)*(e>.95?Math.max(0,1-(e-.95)/.1):1),py=cy-250*u-Math.abs(stroke)*20*u,px=cx+stroke*70*u;
  paw(px,py+80*u*(1-up)+130*u*(1-up),1.2*u,.1+stroke*.15,false);hearts(x,cx,cy-130*u,u,e,3);return}
 /* lift the cat, bury the face in it and breathe in */
 const lift=Math.min(1,e/.6)*(e>2.6?Math.max(0,1-(e-2.6)/.4):1),sn=e>.6&&e<2.6?(Math.sin(e*5)*.5+.5):0;
 const r=(190+lift*300+sn*25)*u,cx=W/2+Math.sin(e*3)*8*u,cy=H-(150-lift*10)*u+(1-lift)*120*u-lift*r*.62;
 catDraw(x,cx,cy,r,B,{happy:lift>.3,squish:sn,tail:Math.sin(e*8)*.4});
 paw(W/2-r*.55,H-60*u+(1-lift)*140*u,1.2*u,.5,false);paw(W/2+r*.55,H-60*u+(1-lift)*140*u,1.2*u,-.5,false);
 if(e>.6&&e<2.6){x.fillStyle=`rgba(255,200,230,${.12+.08*Math.sin(e*5)})`;x.fillRect(0,0,W,H);x.fillStyle="#fff";x.globalAlpha=.8;x.font='900 '+40*u+'px "Noto Sans TC",sans-serif';x.textAlign="center";x.fillText("~ 吸 ~",W/2+Math.sin(e*4)*30*u,H*.22);x.globalAlpha=1}
 hearts(x,W/2,H*.5,u,e,5)};
const dur=full=>full?3:1;
window.foodStart=function(full){
 if(!G||G.eat||G.dance||stuck()||!armed())return;
 if(G.foodCd>0){if(!G.foodMsg||G.foodMsg<=G.clock){G.foodMsg=G.clock+1;toast("食物冷卻中 "+Math.ceil(G.foodCd)+" 秒");beep(220,140,.1,"square")}return}
 const alt=wvar("food")==="alt",ct=wvar("food")==="key",kind=ct?"cat":alt?"water":(Math.random()<.5?"apple":"banana");
 const choke=alt&&full&&Math.random()<.1;
 G.eat={kind,full,t:0,dur:dur(full),choke,bites:0,healed:0,done:false,coughed:false};G.reload=-1;G.punch=0;
 if(ac)beep(500,800,.06,"sine")};
window.foodTick=function(s){
 const E=G.eat;if(!E)return;if(G.w!=="food"||G.ghost>0||stuck()||G.hp<=0){G.eat=null;return}
 const pt=E.t;E.t+=s;const t=E.t;
 const heal=(n)=>{const h=Math.min(100-G.hp,n);if(h>0){G.hp+=h;E.healed+=h}};
 if(E.kind==="cat"){
  if(!E.full){for(const b of[.25,.65])if(pt<b&&t>=b&&ac){tone(180,ac.currentTime,.3,"sine",.14,sg,150);tone(900,ac.currentTime,.12,"sine",.08,sg,1200)}if(t>.2&&t<.9)heal(20*s/.7)}
  else{for(const b of[.9,1.7])if(pt<b&&t>=b&&ac){noise(.5,1200,2600,.25);tone(140,ac.currentTime,.5,"sine",.15,sg,200)}if(t>.5&&t<2.6)heal(50*s/2.1)}}
 else if(E.kind==="water"){
  if(!E.full){ /* small sip: tilt .25-.75 */
   if(pt<.45&&t>=.45){if(ac){noise(.12,900,300,.4);tone(260,ac.currentTime,.1,"sine",.2,sg,180)}}
   if(t>.3&&t<.8)heal(20*s/.5)}
  else{ /* big gulps from .4 to 2.4 */
   for(const gt of[.8,1.4,2.0])if(pt<gt&&t>=gt&&ac){noise(.14,700,250,.45);tone(200,ac.currentTime,.12,"sine",.3,sg,120)}
   if(E.choke){if(!E.coughed&&t>=1.5){E.coughed=true;G.hp=Math.max(1,G.hp-10);G.ouch=.3;G.shake=Math.max(G.shake,.4);G.pops.push({x:G.px,y:eye(),z:G.pz,n:"-10 咳!",life:1.2});if(ac){noise(.2,1500,300,.7);tone(150,ac.currentTime,.25,"sawtooth",.3,sg,90)}}}
   else if(t>.4&&t<2.5)heal(50*s/2.1)}}
 else{
  const bt=E.full?[.7,1.4,2.1]:[.45];
  for(const b of bt)if(pt<b&&t>=b){E.bites++;if(ac){noise(.09,2600,600,.7);tone(520+Math.random()*80,ac.currentTime,.08,"square",.15,sg,260)}for(let i=0;i<8;i++)G.parts.push({sp:true,x:G.px+Math.sin(G.yaw)*.5,y:eye()-.4,z:G.pz+Math.cos(G.yaw)*.5,vx:rnd(-1,1),vy:rnd(0,2),vz:rnd(-1,1),life:.4,h:E.kind==="apple"?5:50});heal(E.full?50/3:20)}}
 if(t>=E.dur){G.foodCd=30;if(E.healed>0)G.pops.push({x:G.px,y:eye(),z:G.pz,n:"+"+Math.round(E.healed),life:1.2});G.eat=null}};
/* ---- first-person view ---- */
window.foodView=function(t,u,sway,dip){
 if(wvar("food")==="key"){catView(t,u,sway,dip);return}
 const E=G.eat,kind=E?E.kind:(wvar("food")==="alt"?"water":"apple");
 const idle=[W/2+230*u+sway,H-110*u+dip],mouth=[W/2+30*u,H-150*u];
 let q=0,tilt=0,bites=E?E.bites:0,wipe=0,ex=0,ey=0,toss=0,level=1;
 if(E){const e=E.t,d=E.dur;
  if(E.kind==="water"){const up=E.full?Math.min(1,e/.4)*(1-Math.min(1,Math.max(0,(e-2.4)/.2))):Math.min(1,e/.3)*(1-Math.min(1,Math.max(0,(e-.75)/.25)));q=up;
   tilt=-up*(E.full?.9+Math.sin(e*7)*.06*(E.full?1:0):.55);level=1-(E.full?Math.min(.6,Math.max(0,(e-.4)/2)*.6):Math.min(.2,Math.max(0,(e-.3)/.5)*.2));
   if(E.choke&&E.coughed){ex=Math.sin(e*60)*8*u;ey=Math.cos(e*50)*6*u}}
  else if(E.full){q=Math.min(1,e/.4)*(1-Math.min(1,Math.max(0,(e-2.4)/.1)));const cr=[.7,1.4,2.1].reduce((m,b)=>Math.max(m,Math.abs(e-b)<.12?1-Math.abs(e-b)/.12:0),0);ey=cr*24*u+Math.sin(e*28)*(e>.7?4:0)*u;wipe=e>2.5?Math.sin((e-2.5)/.5*Math.PI*3):0}
  else{q=Math.min(1,e/.3)*(e<.6?1:Math.max(0,1-(e-.6)/.1));const cr=Math.abs(e-.45)<.12?1-Math.abs(e-.45)/.12:0;ey=cr*24*u;toss=e>.6?(e-.6)/.4:0}}
 const px=idle[0]+(mouth[0]-idle[0])*q+ex,py=idle[1]+(mouth[1]-idle[1])*q+ey;
 const g_=()=>{
  if(toss>0){const tx=px+toss*300*u,ty=py-toss*220*u+toss*toss*420*u;paw(idle[0]-10*u,idle[1]+30*u,1.1*u,-.3,false);foodShape(x,kind,tx,ty,62*u,bites,toss*8,1)}
  else{paw(px,py+70*u,1.15*u,-.3+q*.15,false);foodShape(x,kind,px-10*u,py-30*u*(kind==="water"?0:1),(kind==="water"?72:64)*u*(1+q*.9),bites,tilt,level)}
  if(wipe!==0){const wx=W/2+wipe*130*u;paw(wx,H-90*u,1.2*u,.3,false)}};
 g_();
 if(E&&E.kind!=="water"){for(const b of(E.full?[.7,1.4,2.1]:[.45])){const k=E.t-b;if(k>0&&k<.5){x.fillStyle=E.kind==="apple"?"#f4e6b0":"#ffe97a";for(let i=0;i<9;i++){const a=i*.7+b*3,d=k*260*u*(.5+(i%3)*.3);x.globalAlpha=1-k/.5;x.beginPath();x.arc(px+Math.cos(a)*d,py-60*u+Math.sin(a)*d*.8+k*k*300*u,(5-k*6)*u,0,7);x.fill()}x.globalAlpha=1;x.fillStyle="#fff";x.font='900 '+30*u+'px "Noto Sans TC",sans-serif';x.textAlign="center";x.globalAlpha=1-k/.5;x.fillText("喀嚓!",px+80*u,py-150*u-k*60*u);x.globalAlpha=1}}}
 if(E&&E.kind==="water"&&E.full&&E.t>.4&&E.t<2.4&&!E.choke){x.fillStyle="rgba(120,200,255,.5)";for(let i=0;i<4;i++){x.beginPath();x.arc(W/2+Math.sin(E.t*9+i*2)*30*u,H-70*u-((E.t*90+i*40)%80)*u,3*u,0,7);x.fill()}}
};
})();
</script>
<script>"use strict";
/* ---------- KEY series: gold, key-shaped versions of the non-gun weapons ---------- */
const KG=["#fff1a8","#f7c52a","#b9830a","#7a5206"];
function kgrad(g,x0,y0,x1,y1){const r=g.createLinearGradient(x0,y0,x1,y1);r.addColorStop(0,KG[0]);r.addColorStop(.45,KG[1]);r.addColorStop(1,KG[2]);return r}
function oct(g,r,cx,cy,rot){g.moveTo(cx+Math.cos(rot)*r,cy+Math.sin(rot)*r);for(let i=1;i<8;i++){const a=rot+i*Math.PI/4;g.lineTo(cx+Math.cos(a)*r,cy+Math.sin(a)*r)}g.closePath()}
function keyhole(g,cx,cy,s,col){g.fillStyle=col||"#3a2604";g.beginPath();g.arc(cx,cy-s*.18,s*.3,0,7);g.fill();g.beginPath();g.moveTo(cx-s*.14,cy);g.lineTo(cx+s*.14,cy);g.lineTo(cx+s*.22,cy+s*.5);g.lineTo(cx-s*.22,cy+s*.5);g.closePath();g.fill()}
function goldGlow(g,cx,cy,r){const s=g.createRadialGradient(cx,cy,0,cx,cy,r);s.addColorStop(0,"rgba(255,235,140,.55)");s.addColorStop(1,"rgba(255,220,100,0)");g.fillStyle=s;g.fillRect(cx-r,cy-r,r*2,r*2)}
/* key sickle (katana): blade runs toward -y, handle toward +y, guard at the origin */
function keyScythe(g,cx,cy,s,a){
 g.save();g.translate(cx,cy);g.rotate(a);g.scale(s*1.25,s);g.lineJoin="round";
 g.fillStyle=kgrad(g,-10,0,10,0);g.strokeStyle=KG[3];g.lineWidth=3;
 g.fillRect(-10,-40,20,300);g.strokeRect(-10,-40,20,300);
 for(const[y,w]of[[200,34],[236,26]]){g.fillRect(10,y,w,16);g.strokeRect(10,y,w,16)}
 g.fillRect(-14,250,28,12);
 g.beginPath();oct(g,40,0,-95,Math.PI/8);oct(g,22,0,-95,Math.PI/8);g.fill("evenodd");g.stroke();
 g.beginPath();oct(g,40,0,-170,Math.PI/8);oct(g,22,0,-170,Math.PI/8);g.fill("evenodd");g.stroke();
 g.fillStyle=kgrad(g,0,-240,200,-420);g.beginPath();g.moveTo(14,-200);g.bezierCurveTo(70,-300,170,-330,260,-270);g.bezierCurveTo(300,-240,330,-190,350,-150);g.bezierCurveTo(250,-205,150,-215,40,-170);g.closePath();g.fill();g.stroke();
 g.strokeStyle="rgba(255,255,255,.7)";g.lineWidth=3;g.beginPath();g.moveTo(40,-215);g.bezierCurveTo(110,-290,200,-295,270,-255);g.stroke();
 g.restore()}
/* key dagger (shuriken): octagon bow, shaft, forked blade; points toward -y */
function keyDagger(g,cx,cy,r,a){
 g.save();g.translate(cx,cy);g.rotate(a);g.lineJoin="round";const k=r/60;g.scale(k,k);
 g.fillStyle=kgrad(g,-40,0,40,0);g.strokeStyle=KG[3];g.lineWidth=3;
 g.beginPath();oct(g,48,0,62,Math.PI/8);oct(g,27,0,62,Math.PI/8);g.fill("evenodd");g.stroke();
 g.fillRect(-11,-20,22,52);g.strokeRect(-11,-20,22,52);g.fillRect(-15,-26,30,10);
 g.beginPath();g.moveTo(-20,-30);g.lineTo(-26,-48);g.lineTo(-14,-48);g.lineTo(-14,-58);g.lineTo(14,-58);g.lineTo(14,-48);g.lineTo(26,-48);g.lineTo(20,-30);g.closePath();g.fill();g.stroke();
 g.beginPath();g.moveTo(-26,-58);g.lineTo(0,-130);g.lineTo(26,-58);g.closePath();g.fill();g.stroke();
 g.fillStyle="rgba(60,40,0,.65)";g.beginPath();g.moveTo(-3,-66);g.lineTo(0,-112);g.lineTo(3,-66);g.closePath();g.fill();
 g.restore()}
/* gold claw gauntlet in place of the boxing glove (same local space as gloveShape) */
function keyClaws(g,cx,cy,s,lean){
 g.save();g.translate(cx,cy);g.rotate(lean||0);g.scale(s,s);g.lineJoin="round";
 g.fillStyle=kgrad(g,-60,70,60,130);g.strokeStyle=KG[3];g.lineWidth=4;g.fillRect(-56,70,112,60);g.strokeRect(-56,70,112,60);
 for(let i=0;i<4;i++){g.beginPath();g.moveTo(-40+i*26,76);g.lineTo(-40+i*26,124);g.stroke()}
 g.fillStyle=kgrad(g,-90,-100,90,70);g.beginPath();g.moveTo(-60,70);g.bezierCurveTo(-96,10,-86,-60,-30,-70);g.bezierCurveTo(30,-80,98,-50,92,10);g.bezierCurveTo(90,50,70,60,60,70);g.closePath();g.fill();g.stroke();
 for(const px of[-46,0,46]){g.fillStyle=kgrad(g,px-18,-70,px+18,-240);g.beginPath();g.moveTo(px-17,-62);g.lineTo(px-9,-190);g.lineTo(px,-238);g.lineTo(px+9,-190);g.lineTo(px+17,-62);g.closePath();g.fill();g.stroke();
  g.fillStyle="rgba(60,40,0,.6)";g.beginPath();g.moveTo(px-3,-100);g.lineTo(px,-176);g.lineTo(px+3,-100);g.closePath();g.fill()}
 keyhole(g,5,0,40,"#5a3c04");g.restore()}
/* golden key shield */
function keyShield(g,r){
 g.save();g.lineJoin="round";
 const body=()=>{g.beginPath();g.moveTo(0,-r*.98);g.lineTo(r*.3,-r*.82);g.lineTo(r*.66,-r*.9);g.lineTo(r*.78,-r*.55);g.lineTo(r*.8,-r*.1);g.bezierCurveTo(r*.78,r*.5,r*.4,r*.8,0,r*.98);g.bezierCurveTo(-r*.4,r*.8,-r*.78,r*.5,-r*.8,-r*.1);g.lineTo(-r*.78,-r*.55);g.lineTo(-r*.66,-r*.9);g.lineTo(-r*.3,-r*.82);g.closePath()};
 g.shadowColor="rgba(255,200,60,.6)";g.shadowBlur=r*.12;g.fillStyle=kgrad(g,-r,-r,r,r);body();g.fill();g.shadowBlur=0;g.strokeStyle=KG[3];g.lineWidth=r*.04;g.stroke();
 g.save();g.scale(.82,.84);g.translate(0,r*.02);g.fillStyle="#e8a90e";body();g.fill();g.strokeStyle="#8a5e08";g.lineWidth=r*.03;g.stroke();g.restore();
 const c=[0,-r*.05];
 g.fillStyle="#fbd44a";g.beginPath();g.moveTo(-r*.62,-r*.6);g.lineTo(c[0],c[1]);g.lineTo(r*.62,-r*.6);g.lineTo(r*.0,-r*.78);g.closePath();g.fill();
 g.fillStyle="#d79a0a";g.beginPath();g.moveTo(-r*.62,-r*.6);g.lineTo(c[0],c[1]);g.lineTo(-r*.55,r*.3);g.closePath();g.fill();
 g.fillStyle="#e8ae12";g.beginPath();g.moveTo(r*.62,-r*.6);g.lineTo(c[0],c[1]);g.lineTo(r*.55,r*.3);g.closePath();g.fill();
 g.fillStyle="#c78a08";g.beginPath();g.moveTo(-r*.55,r*.3);g.lineTo(c[0],c[1]);g.lineTo(r*.55,r*.3);g.lineTo(0,r*.72);g.closePath();g.fill();
 goldGlow(g,0,-r*.1,r*.7);keyhole(g,0,-r*.18,r*.3,"#4a3004");
 g.fillStyle="#fff3b0";for(const[px,py]of[[-.74,-.5],[.74,-.5],[-.76,0],[.76,0],[-.5,.5],[.5,.5]]){g.beginPath();g.arc(px*r,py*r,r*.03,0,7);g.fill()}
 g.restore()}
/* golden key grenade: faceted ball with a keyhole and a ring handle */
function keyGrenade(g,cx,cy,r,a){
 g.save();g.translate(cx,cy);g.rotate(a||0);g.lineJoin="round";g.strokeStyle=KG[3];g.lineWidth=r*.06;
 g.fillStyle=kgrad(g,-r*.5,-r*1.6,r*.5,-r*.9);g.beginPath();oct(g,r*.48,0,-r*1.45,Math.PI/8);oct(g,r*.26,0,-r*1.45,Math.PI/8);g.fill("evenodd");g.stroke();
 g.fillStyle=kgrad(g,-r*.4,-r*1.2,r*.4,-r*.8);g.fillRect(-r*.28,-r*1.12,r*.56,r*.36);g.strokeRect(-r*.28,-r*1.12,r*.56,r*.36);
 const gr=g.createRadialGradient(-r*.3,-r*.3,r*.1,0,0,r*1.1);gr.addColorStop(0,KG[0]);gr.addColorStop(.5,KG[1]);gr.addColorStop(1,KG[2]);g.fillStyle=gr;g.beginPath();g.arc(0,0,r,0,7);g.fill();g.stroke();
 for(const[px,py,k]of[[0,-.45,.42],[-.62,-.2,.34],[.62,-.2,.34],[-.4,.55,.36],[.4,.55,.36],[0,0,.0],[-.2,-.8,.2],[.25,-.82,.2]]){if(!k)continue;g.fillStyle=kgrad(g,px*r-k*r,py*r-k*r,px*r+k*r,py*r+k*r);g.beginPath();oct(g,r*k,px*r,py*r,Math.PI/8);g.fill();g.stroke()}
 g.fillStyle=kgrad(g,-r*.3,0,r*.3,r*.5);g.beginPath();oct(g,r*.34,0,r*.1,Math.PI/8);g.fill();g.stroke();keyhole(g,0,r*.0,r*.3,"#3a2604");
 g.restore()}
/* alarm clock (ice) */
function clockItem(g,cx,cy,r,a){
 g.save();g.translate(cx,cy);g.rotate((a||0)*.3);g.lineJoin="round";
 g.fillStyle="#d9a21b";g.strokeStyle=KG[3];g.lineWidth=r*.05;
 for(const s of[-1,1]){g.beginPath();g.arc(s*r*.62,-r*.95,r*.3,Math.PI,0);g.closePath();g.fill();g.stroke()}
 g.fillStyle=kgrad(g,-r,-r,r,r);g.beginPath();g.arc(0,0,r,0,7);g.fill();g.stroke();
 g.fillStyle="#fff9e6";g.beginPath();g.arc(0,0,r*.8,0,7);g.fill();g.stroke();
 g.strokeStyle="#4a3606";g.lineWidth=r*.05;g.lineCap="round";for(let i=0;i<12;i++){const t=i/12*6.283,l=i%3?.12:.2;g.beginPath();g.moveTo(Math.sin(t)*r*(.74-l),-Math.cos(t)*r*(.74-l));g.lineTo(Math.sin(t)*r*.74,-Math.cos(t)*r*.74);g.stroke()}
 const T=performance.now()/1000;g.lineWidth=r*.08;g.beginPath();g.moveTo(0,0);g.lineTo(Math.sin(T*.5)*r*.45,-Math.cos(T*.5)*r*.45);g.stroke();g.lineWidth=r*.05;g.strokeStyle="#c0302a";g.beginPath();g.moveTo(0,0);g.lineTo(Math.sin(T*3)*r*.6,-Math.cos(T*3)*r*.6);g.stroke();
 g.fillStyle="#4a3606";g.beginPath();g.arc(0,0,r*.06,0,7);g.fill();
 g.strokeStyle=KG[3];g.lineWidth=r*.1;g.beginPath();g.moveTo(-r*.5,r*.9);g.lineTo(-r*.7,r*1.15);g.moveTo(r*.5,r*.9);g.lineTo(r*.7,r*1.15);g.stroke();
 g.restore()}
/* crystal-ball grenade: a little universe in glass */
function galaxyBall(g,cx,cy,r,t){
 g.save();g.translate(cx,cy);
 const sh=g.createRadialGradient(0,r*1.05,r*.1,0,r*1.05,r*1.1);sh.addColorStop(0,"rgba(120,200,255,.5)");sh.addColorStop(1,"rgba(120,200,255,0)");g.fillStyle=sh;g.beginPath();g.ellipse(0,r*1.05,r*1.1,r*.25,0,0,7);g.fill();
 g.save();g.beginPath();g.arc(0,0,r,0,7);g.clip();
 const b=g.createRadialGradient(-r*.2,-r*.3,r*.1,0,0,r);b.addColorStop(0,"#27408a");b.addColorStop(.55,"#0d1a4a");b.addColorStop(1,"#040a22");g.fillStyle=b;g.fillRect(-r,-r,r*2,r*2);
 g.globalCompositeOperation="lighter";const T=(t||performance.now())/4000;
 for(let i=0;i<5;i++){g.strokeStyle=`rgba(${90+i*20},${170+i*10},255,${.22-i*.03})`;g.lineWidth=r*(.22-i*.035);g.beginPath();g.moveTo(-r,r*(.2+i*.06));g.bezierCurveTo(-r*.4,-r*(.5-Math.sin(T+i)*.1),r*.3,r*(.7+Math.cos(T+i)*.1),r,-r*(.2+i*.05));g.stroke()}
 for(let i=0;i<26;i++){const a=hash(i)*6.283,d=Math.sqrt(hash(i+30))*r*.95;g.fillStyle=`rgba(255,255,255,${.4+.5*hash(i+60)})`;g.beginPath();g.arc(Math.cos(a+T*.2)*d,Math.sin(a+T*.2)*d,r*(.012+.02*hash(i+90)),0,7);g.fill()}
 g.globalCompositeOperation="source-over";
 for(const[px,py,k,c]of[[.18,.12,.11,"#8fd8ff"],[-.15,.45,.08,"#cde9ff"],[.35,-.25,.06,"#9fe0ff"]]){const q=g.createRadialGradient((px-.03)*r,(py-.03)*r,0,px*r,py*r,k*r);q.addColorStop(0,"#fff");q.addColorStop(1,c);g.fillStyle=q;g.beginPath();g.arc(px*r,py*r,k*r,0,7);g.fill()}
 g.restore();
 g.strokeStyle="rgba(190,230,255,.85)";g.lineWidth=r*.05;g.beginPath();g.arc(0,0,r,0,7);g.stroke();
 g.fillStyle="rgba(255,255,255,.9)";g.beginPath();g.ellipse(-r*.38,-r*.55,r*.3,r*.13,-.7,0,7);g.fill();
 g.strokeStyle="rgba(255,255,255,.35)";g.lineWidth=r*.03;g.beginPath();g.arc(0,0,r*.9,.5,1.4);g.stroke();
 g.restore()}
/* a little depth: the same shape stacked a few times, darker behind */
function ext(g,n,dx,dy,fn){for(let i=n;i>=1;i--){g.save();g.translate(dx*i,dy*i);g.filter="brightness(.5)";fn();g.restore()}fn()}
{const _d=keyDagger,_g=keyGrenade,_s=keyScythe,_c=clockItem,_k=keyClaws;
 keyDagger=function(g,cx,cy,r,a){ext(g,5,r*.016,r*.016,()=>_d(g,cx,cy,r,a))};
 keyGrenade=function(g,cx,cy,r,a){ext(g,5,r*.02,r*.02,()=>_g(g,cx,cy,r,a))};
 keyScythe=function(g,cx,cy,s,a){ext(g,4,s*5,s*5,()=>_s(g,cx,cy,s,a))};
 clockItem=function(g,cx,cy,r,a){ext(g,5,r*.025,r*.025,()=>_c(g,cx,cy,r,a))};
 keyClaws=function(g,cx,cy,s,l){ext(g,4,s*7,s*7,()=>_k(g,cx,cy,s,l))}}
/* twinkling glints for gold things */
function glints(g,cx,cy,spread,u,t){
 g.save();g.globalCompositeOperation="lighter";
 for(let i=0;i<9;i++){const ph=((t/900)+hash(i*7+3))%1,a=Math.sin(ph*Math.PI),px=cx+(hash(i)-.5)*spread*2,py=cy+(hash(i+20)-.5)*spread*1.2,r=(10+hash(i+40)*22)*u*a;if(r<1)continue;
  g.fillStyle=`rgba(255,244,190,${.9*a})`;g.beginPath();g.moveTo(px,py-r*2);g.quadraticCurveTo(px,py,px+r*2,py);g.quadraticCurveTo(px,py,px,py+r*2);g.quadraticCurveTo(px,py,px-r*2,py);g.quadraticCurveTo(px,py,px,py-r*2);g.fill();
  g.fillStyle=`rgba(255,255,255,${a})`;g.beginPath();g.arc(px,py,r*.25,0,7);g.fill()}
 g.restore()}
/* green 0/1 smoke for the hacker wrap */
function digitSmoke(g,cx,cy,spread,u,t){
 g.save();g.textAlign="center";g.font='700 '+Math.round(22*u)+'px monospace';
 for(let i=0;i<22;i++){const ph=((t/2400)+hash(i*5+1))%1,px=cx+(hash(i)-.5)*spread*2+Math.sin(ph*6+i)*18*u,py=cy-ph*260*u,a=Math.sin(ph*Math.PI)*.8,sz=(.7+hash(i+60)*.9);
  g.globalAlpha=a;g.fillStyle=i%3?"#38ff8a":"#b9ffd6";g.font='700 '+Math.round(22*u*sz)+'px monospace';g.fillText(hash(i+9+Math.floor(t/700))>.5?"1":"0",px,py)}
 g.globalAlpha=.1;const gr=g.createRadialGradient(cx,cy-60*u,10*u,cx,cy-60*u,spread);gr.addColorStop(0,"rgba(56,255,138,.5)");gr.addColorStop(1,"rgba(56,255,138,0)");g.fillStyle=gr;g.fillRect(cx-spread,cy-spread-60*u,spread*2,spread*2);
 g.restore()}
/* the frog that holds the key hook: body, bulging eyes, and an optional tongue */
function frogDraw(g,cx,cy,r,open){
 g.save();g.translate(cx,cy);g.lineJoin="round";g.strokeStyle="#1d5a24";g.lineWidth=r*.05;
 g.fillStyle="#3fae45";g.beginPath();g.ellipse(0,r*.15,r*.95,r*.75,0,0,7);g.fill();g.stroke();
 g.fillStyle="#9fe38a";g.beginPath();g.ellipse(0,r*.4,r*.6,r*.42,0,0,7);g.fill();
 for(const s of[-1,1]){g.fillStyle="#3fae45";g.beginPath();g.arc(s*r*.42,-r*.52,r*.3,0,7);g.fill();g.stroke();g.fillStyle="#fff";g.beginPath();g.arc(s*r*.42,-r*.54,r*.2,0,7);g.fill();g.fillStyle="#111";g.beginPath();g.ellipse(s*r*.44,-r*.54,r*.08,r*.15,0,0,7);g.fill();
  g.fillStyle="#3fae45";g.beginPath();g.ellipse(s*r*.8,r*.6,r*.28,r*.16,s*.5,0,7);g.fill();g.stroke()}
 g.strokeStyle="#1d5a24";g.lineWidth=r*.06;g.lineCap="round";g.beginPath();if(open){g.fillStyle="#7a1d2a";g.ellipse(0,-r*.05,r*.4,r*.18,0,0,7);g.fill()}else{g.moveTo(-r*.45,-r*.08);g.quadraticCurveTo(0,r*.08,r*.45,-r*.08);g.stroke()}
 g.restore()}
</script>
<script>"use strict";
/* game rules, input, first-person weapons and HUD (tutorial + practice range) */
for(const[k,v]of Object.entries({
 zh:{practice:"練習場",pickmap:"選擇地圖",arena:"格鬥場",leaveQ:"是否要離開？",yes:"是",no:"不是",armory:"選擇武器",primary:"主武器",secondary:"副武器",melee:"進戰",throwable:"投擲",done:"完成",
  w_food:"食物",w_rifle:"步槍",w_rpg:"RPG 火箭筒",w_super:"超級步槍",w_sniper:"狙擊槍",w_revolver:"左輪手槍",w_fists:"拳頭",w_shield:"盾牌",w_grenade:"手榴彈",w_claw:"爪刀",w_cleaver:"菜刀",skip:"跳過",w_shotgun:"汽爆霰彈槍",w_shovel:"煤鏟",w_hook:"鉤索",rail:"蒸汽列車",power:"你變強了!!",lockp:"鎖頭掛 解鎖進度",lockhint:"開鏡會自動瞄準敵人頭部",w_katana:"武士刀",nodance:"貓咪不是人類，不會跳這支舞",dmenu:"選擇舞蹈",d_hello:"Hello",d_takel:"Take the L",d_possessed:"中邪",d_ninja:"火影忍者跑",d_exercise:"健康操",iced:"你被冰住了",w_shuriken:"手里劍",w_ice:"冰塊",statue:"不攻擊的殭屍",biter:"只會攻擊的殭屍",pressE:"按 E 選擇武器",sure:"確定",normal:"正常殭屍",stone:"石化殭屍",still:"不移動殭屍",king:"殭屍王",zmenu:"殭屍數量（最多 10 隻）",ghost:"你變成靈魂貓了",revive:"秒後復活",
  keys:"1-4 武器・5 殭屍數量・E 選武器・G 投擲・T 跳舞・F 快速攻擊・C 滑鏟・Esc 離開",down:"復活了，再來一次！",lock:"點一下畫面控制視角（按 Esc 開啟離開選單）"},
 ja:{practice:"練習場",pickmap:"マップ選択",arena:"格闘場",leaveQ:"退出しますか？",yes:"はい",no:"いいえ",armory:"武器を選ぶ",primary:"メイン",secondary:"サブ",melee:"近接",throwable:"投げ物",done:"完了",
  w_food:"食べ物",w_rifle:"ライフル",w_rpg:"RPG",w_super:"スーパーライフル",w_sniper:"スナイパー",w_revolver:"リボルバー",w_fists:"こぶし",w_grenade:"手榴弾",w_claw:"爪ナイフ",w_cleaver:"中華包丁",skip:"スキップ",w_shotgun:"蒸気ショットガン",w_shovel:"石炭シャベル",w_hook:"グラップル",rail:"蒸気機関車",power:"強くなった!!",lockp:"ヘッドロック解放",lockhint:"スコープで頭を自動ロック",w_katana:"日本刀",nodance:"猫は人間ではないので踊れません",dmenu:"ダンスを選ぶ",d_hello:"Hello",d_takel:"Take the L",d_possessed:"憑依ダンス",d_ninja:"忍者走り",d_exercise:"体操",iced:"凍ってしまった",w_shuriken:"手裏剣",w_ice:"氷",statue:"攻撃しないゾンビ",biter:"攻撃だけするゾンビ",pressE:"Eで武器を選ぶ",sure:"決定",normal:"ゾンビ",stone:"石化ゾンビ",still:"動かないゾンビ",king:"ゾンビキング",zmenu:"ゾンビの数（最大10体）",ghost:"魂の猫になった",revive:"秒後に復活",
  keys:"1-4 武器・5 ゾンビ数・E 武器選択・G 手榴弾・F 近接・C スライディング・Esc 退出",lock:"画面をクリックで視点操作（Escでメニュー）"},
 en:{practice:"PRACTICE",pickmap:"CHOOSE A MAP",arena:"Fight arena",leaveQ:"Leave the game?",yes:"Yes",no:"No",armory:"WEAPONS",primary:"Primary",secondary:"Secondary",melee:"Melee",throwable:"Throwable",done:"DONE",
  w_food:"Food",w_rifle:"Rifle",w_rpg:"RPG",w_super:"Super rifle",w_sniper:"Sniper",w_revolver:"Revolver",w_fists:"Fists",w_shield:"Shield",w_grenade:"Grenade",w_claw:"Claw knife",w_cleaver:"Cleaver",skip:"Skip",w_shotgun:"Steam shotgun",w_shovel:"Coal shovel",w_hook:"Grapple",rail:"Steam train",power:"You got stronger!!",lockp:"Head-lock unlock",lockhint:"Scoping auto-locks onto heads",w_katana:"Katana",nodance:"Cats are not human and cannot do this dance",dmenu:"CHOOSE A DANCE",d_hello:"Hello",d_takel:"Take the L",d_possessed:"Possessed",d_ninja:"Ninja run",d_exercise:"Exercises",iced:"You are frozen",w_shuriken:"Shuriken",w_ice:"Ice",statue:"Passive zombie",biter:"Attack-only zombie",pressE:"Press E for weapons",sure:"OK",normal:"Zombie",stone:"Stone zombie",still:"Rooted zombie",king:"Zombie king",zmenu:"Zombies (max 10)",ghost:"You are a spirit cat",revive:"s to revive",
  keys:"1-4 weapons · 5 zombies · E armory · G grenade · F punch · C slide · Esc leave",lock:"Click to control the view (Esc opens the menu)"}}))Object.assign(T[k],v);
text();

const GUNS={
 rifle:{mag:20,res:100,cd:130,auto:true,reload:3,hip:[.2,-.196,.76],yaw:-.13},
 rpg:{mag:1,res:9,cd:300,reload:.5,hip:[.22,-.22,.8],yaw:-.11},
 super:{mag:Infinity,res:0,cd:400,auto:true,reload:0,hip:[.21,-.2,.74],yaw:-.13},
 sniper:{mag:1,res:9,cd:200,reload:.5,hip:[.21,-.2,.78],yaw:-.11},
 revolver:{mag:6,res:18,cd:240,reload:2.4,hip:[.12,-.115,.7],yaw:-.09},
 fists:{mag:0,res:0,cd:450},
 shield:{mag:0,res:0,cd:300},
 food:{mag:0,res:0,cd:300},
 grenade:{mag:0,res:0,cd:800},
 shuriken:{mag:2,res:Infinity,cd:150,reload:.6},
 claw:{mag:0,res:0,cd:500},
 cleaver:{mag:0,res:0,cd:500},
 katana:{mag:0,res:0,cd:500},
 shotgun:{mag:6,res:30,cd:700,reload:999,hip:[.2,-.2,.74],yaw:-.12},
 shovel:{mag:0,res:0,cd:600},
 hook:{mag:0,res:0,cd:300,hip:[.18,-.17,.68],yaw:-.1},
 ice:{mag:0,res:0,cd:800},
};
let side="revolver",meleeW="fists",nadeW="grenade";
const KNIVES=["katana","shovel"];
/* the shield: a round steel buckler with a red-gold crest. hpf = how much is left (1..0) */
function shardPoly(g,bx,by,w,h,ang,c1,c2,c3){g.save();g.translate(bx,by);g.rotate(ang);
 const P=(pts,col)=>{g.fillStyle=col;g.beginPath();pts.forEach((p,i)=>i?g.lineTo(p[0],p[1]):g.moveTo(p[0],p[1]));g.closePath();g.fill()};
 const sh=h*.22;P([[-w,0],[-w*.9,-h*.72],[0,-h],[0,0]],c1);P([[0,0],[0,-h],[w*.9,-h*.72],[w,0]],c2);P([[-w,0],[0,sh],[w,0],[0,0]],c3);
 g.strokeStyle="rgba(255,255,255,.55)";g.lineWidth=Math.max(1,w*.08);g.beginPath();g.moveTo(-w*.55,-h*.15);g.lineTo(-w*.45,-h*.65);g.stroke();
 g.strokeStyle="rgba(40,20,90,.5)";g.lineWidth=Math.max(1,w*.06);g.beginPath();g.moveTo(0,0);g.lineTo(0,-h);g.stroke();g.restore()}
function crystalShield(g,r){
 /* a cluster of amethyst crystals on a rock base */
 g.fillStyle="#b9733f";g.beginPath();g.moveTo(-r*.95,r*.75);g.lineTo(-r*.7,r*.4);g.lineTo(-r*.2,r*.5);g.lineTo(r*.3,r*.38);g.lineTo(r*.8,r*.45);g.lineTo(r*.95,r*.8);g.lineTo(r*.3,r*.95);g.lineTo(-r*.5,r*.92);g.closePath();g.fill();
 g.fillStyle="#8a4f2a";g.beginPath();g.moveTo(-r*.95,r*.75);g.lineTo(-r*.5,r*.92);g.lineTo(r*.3,r*.95);g.lineTo(r*.95,r*.8);g.lineTo(r*.6,r*.7);g.lineTo(-r*.4,r*.72);g.closePath();g.fill();
 const C=[[-.62,.5,.2,.78,-.45,"#8f7ae6","#6f5ad0","#d8a6ef"],[.62,.5,.2,.74,.5,"#9a86ee","#6b55c8","#e2b3f0"],[-.3,.5,.22,1.05,-.16,"#a9b4ff","#7a70e8","#e5c0f5"],[.3,.5,.22,1.0,.2,"#c9a0f0","#8a60d8","#f0c8f5"],[0,.52,.26,1.32,0,"#c4c8ff","#8a86f0","#f0d0ff"],[-.08,.5,.15,.62,.62,"#e0a0e8","#b070d8","#ffd8f0"]];
 for(const[x0,y0,w,h,an,c1,c2,c3]of C)shardPoly(g,x0*r,y0*r,w*r,h*r,an,c1,c2,c3);
 g.fillStyle="rgba(255,255,255,.7)";for(const[x0,y0]of[[-.05,-.62],[.35,-.3],[-.4,-.25]]){g.beginPath();g.arc(x0*r,y0*r,r*.03,0,7);g.fill()}}
function elvenShield(g,r){
 const body=()=>{g.beginPath();g.moveTo(0,-r*1.05);g.bezierCurveTo(r*.25,-r*.95,r*.35,-r*.85,r*.7,-r*.95);g.bezierCurveTo(r*.78,-r*.55,r*.95,-r*.2,r*.72,r*.2);g.bezierCurveTo(r*.55,r*.55,r*.25,r*.8,0,r*1.12);g.bezierCurveTo(-r*.25,r*.8,-r*.55,r*.55,-r*.72,r*.2);g.bezierCurveTo(-r*.95,-r*.2,-r*.78,-r*.55,-r*.7,-r*.95);g.bezierCurveTo(-r*.35,-r*.85,-r*.25,-r*.95,0,-r*1.05);g.closePath()};
 let gr=g.createLinearGradient(-r,-r,r,r);gr.addColorStop(0,"#d8dfe8");gr.addColorStop(.5,"#8e9aab");gr.addColorStop(1,"#c3ccd8");g.fillStyle=gr;body();g.fill();
 g.save();g.scale(.9,.92);gr=g.createLinearGradient(0,-r,0,r);gr.addColorStop(0,"#27408f");gr.addColorStop(1,"#142a66");g.fillStyle=gr;body();g.fill();g.restore();
 g.strokeStyle="#59d3ff";g.globalAlpha=.55;g.lineWidth=r*.025;g.save();g.scale(.8,.82);body();g.stroke();g.restore();g.globalAlpha=1;
 g.strokeStyle="#cfd8e6";g.lineWidth=r*.03;for(const s of[-1,1]){g.beginPath();g.moveTo(s*r*.22,r*.1);g.bezierCurveTo(s*r*.6,-r*.1,s*r*.55,-r*.5,s*r*.35,-r*.6);g.bezierCurveTo(s*r*.2,-r*.4,s*r*.4,-r*.2,s*r*.3,0);g.stroke();
  g.beginPath();g.moveTo(s*r*.2,r*.5);g.bezierCurveTo(s*r*.5,r*.4,s*r*.55,r*.2,s*r*.45,r*.05);g.stroke()}
 g.fillStyle="#c9d2df";g.beginPath();g.moveTo(-r*.22,-r*1.08);g.lineTo(0,-r*1.32);g.lineTo(r*.22,-r*1.08);g.lineTo(0,-r*.95);g.closePath();g.fill();
 g.save();g.shadowColor="#5fe8ff";g.shadowBlur=r*.2;gr=g.createLinearGradient(0,-r*.55,0,r*.5);gr.addColorStop(0,"#d9fbff");gr.addColorStop(.5,"#47c8ff");gr.addColorStop(1,"#1d7fe0");g.fillStyle=gr;
 g.beginPath();g.moveTo(0,-r*.6);g.bezierCurveTo(r*.14,-r*.3,r*.14,r*.2,0,r*.55);g.bezierCurveTo(-r*.14,r*.2,-r*.14,-r*.3,0,-r*.6);g.closePath();g.fill();g.restore();
 g.strokeStyle="#e6edf5";g.lineWidth=r*.03;g.stroke()}
function shieldShape(g,cx,cy,r,hpf,t){
 g.save();g.translate(cx,cy);g.shadowColor="rgba(0,0,0,.4)";g.shadowBlur=r*.1;
 const st=typeof wvar==="function"?wvar("shield"):"crystal",fn=()=>{g.save();g.shadowBlur=0;if(st==="key")keyShield(g,r*.95);else if(st==="alt")elvenShield(g,r*.95);else crystalShield(g,r*.95);g.restore()};
 if(typeof withPack==="function")withPack(g,"shield",fn);else fn();
 g.shadowBlur=0;
 if(hpf<.66){g.strokeStyle="rgba(20,20,30,.85)";g.lineWidth=r*.025;g.beginPath();g.moveTo(r*.1,-r*.9);g.lineTo(r*.02,-r*.45);g.lineTo(r*.2,-r*.2);g.lineTo(r*.12,r*.1);g.stroke();
  if(hpf<.33){g.beginPath();g.moveTo(-r*.6,r*.6);g.lineTo(-r*.25,r*.25);g.lineTo(-r*.3,0);g.lineTo(-r*.7,-r*.2);g.moveTo(r*.2,r*.1);g.lineTo(r*.55,r*.5);g.lineTo(r*.5,r*.85);g.stroke()}}
 g.restore();
}
/* shield damage soak: returns what is left to hurt the player */
function shieldSoak(n){
 if(G.w!=="shield"||!(G.shieldHp>0))return n;
 const a=Math.min(n,G.shieldHp);G.shieldHp-=a;G.shieldHit=.25;SFX.shing&&noise(.12,3500,1500,.5);beep(900,500,.08,"square");
 if(G.shieldHp<=0){G.shieldHp=0;G.shieldGone=true;noise(.5,1800,200,.9);beep(300,60,.4,"sawtooth");G.pops.push({x:G.px,y:eye(),z:G.pz,n:"💥",life:1});G.switchCd=0;setTimeout(()=>{if(G&&G.w==="shield")equip(loadout)},0)}
 return n-a}
function bubbleSnd(){if(!ac)return;const t0=ac.currentTime;tone(320,t0,.09,"sine",.35,sg,900);tone(520,t0+.05,.08,"sine",.28,sg,1300);noise(.05,5000,2500,.25)}
function boxing(){return(isAlt("fists")||isKey("fists"))&&!G.fistPlain}
function throwShield(){
 if(!(G.shieldHp>0)||G.ghost>0)return;const o=origin(),d=aimDir();G.shieldGone=true;G.shieldHp=0;noise(.25,2500,600,.6);SFX.shing();
 G.sAnim=.4;G.shots.push({kind:"star",shield:true,dmg:250,x:o[0],y:o[1]-.2,z:o[2],vx:d[0]*38,vy:d[1]*38,vz:d[2]*38,life:1.6});
 G.switchCd=0;equip("fists");G.fistPlain=true}

const PRIMARY=["rifle","shotgun","rpg","super","sniper"];
let loadout="rifle";
Object.assign(SFX,{
 growl(p=1,v=1){if(!ac)return;const t=ac.currentTime,o=ac.createOscillator(),f=ac.createBiquadFilter(),g=ac.createGain(),l=ac.createOscillator(),lg=ac.createGain();
  o.type="sawtooth";o.frequency.setValueAtTime(100*p,t);o.frequency.linearRampToValueAtTime(68*p,t+.95);l.frequency.value=6+Math.random()*5;lg.gain.value=10*p;l.connect(lg);lg.connect(o.frequency);
  f.type="bandpass";f.Q.value=3;f.frequency.setValueAtTime(450,t);f.frequency.linearRampToValueAtTime(950,t+.35);f.frequency.linearRampToValueAtTime(400,t+.95);
  g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(.55*v,t+.12);g.gain.exponentialRampToValueAtTime(.001,t+1);o.connect(f);f.connect(g);g.connect(sg);o.start(t);l.start(t);o.stop(t+1);l.stop(t+1);noise(.6,1400,300,.18*v)},
 zhurt(){if(!ac)return;const t=ac.currentTime;tone(220,t,.25,"sawtooth",.22,sg,110);tone(165,t,.3,"square",.1,sg,80);noise(.15,1800,400,.3)},
 zdie(p=1){if(!ac)return;const t=ac.currentTime,o=ac.createOscillator(),f=ac.createBiquadFilter(),g=ac.createGain();o.type="sawtooth";o.frequency.setValueAtTime(180*p,t);o.frequency.exponentialRampToValueAtTime(45*p,t+1.3);f.type="bandpass";f.Q.value=2.5;f.frequency.setValueAtTime(900,t);f.frequency.exponentialRampToValueAtTime(250,t+1.3);g.gain.setValueAtTime(.5,t);g.gain.exponentialRampToValueAtTime(.001,t+1.4);o.connect(f);f.connect(g);g.connect(sg);o.start(t);o.stop(t+1.4);noise(.4,1500,200,.25)},
 clang(){if(!ac)return;const t=ac.currentTime;tone(1800,t,.5,"triangle",.25,sg,1750);tone(2700,t,.4,"sine",.15,sg,2650);tone(900,t,.3,"square",.08,sg,700);noise(.1,9000,3000,.6)},
 step(run){if(!ac)return;noise(.07,run?1500:900,200,run?.42:.28);tone(70,ac.currentTime,.06,"sine",.18,sg,45)},
 jump(){noise(.1,1400,500,.22)},land(){if(!ac)return;noise(.12,700,100,.55);tone(60,ac.currentTime,.12,"sine",.5,sg,35)},
 swish(f=4000){noise(.16,f,500,.45)},
 shing(){if(!ac)return;const t=ac.currentTime;tone(2600,t,.5,"sine",.1,sg,3500);tone(3900,t+.02,.45,"triangle",.06,sg,4800);noise(.25,9000,3000,.35)},
 sheath(){if(!ac)return;noise(.08,3000,800,.4);tone(900,ac.currentTime+.08,.05,"square",.1,sg,500)},
 slice(){if(!ac)return;noise(.14,7000,1200,.7);tone(220,ac.currentTime,.1,"sawtooth",.2,sg,70)},
 click(){noise(.025,4500,2500,.3)},
 servo(){if(!ac)return;const t=ac.currentTime;tone(300,t,.28,"sawtooth",.06,sg,800);noise(.15,6000,3000,.15)},
 pop(){if(!ac)return;tone(300,ac.currentTime,.12,"sine",.45,sg,900)},
 zstep(d){noise(.08,500,120,Math.max(.06,.5-d/30))},
 tick(){if(!ac)return;tone(1800,ac.currentTime,.04,"square",.15,sg)},
 launch(){if(!ac)return;noise(.5,3000,200,.9);tone(120,ac.currentTime,.45,"sawtooth",.3,sg,40)},
 heart(){if(!ac)return;const t=ac.currentTime;tone(55,t,.15,"sine",.55,sg,40);tone(50,t+.2,.15,"sine",.4,sg,35)},
 ui(){if(!ac)return;tone(900,ac.currentTime,.05,"sine",.12,sg,1300)},
 glitch(){if(!ac)return;const t=ac.currentTime;for(let i=0;i<10;i++)tone(300+Math.random()*2100,t+i*.045,.05,"square",.1,sg)},
 chime(){if(!ac)return;const t=ac.currentTime;[523,659,784,1047].forEach((f,i)=>tone(f,t+i*.08,.3,"sine",.18,sg))},
 thud(){noise(.15,600,80,.55)},breath(){noise(.3,1500,600,.18)},
 grunt(){if(!ac)return;tone(130,ac.currentTime,.18,"sawtooth",.25,sg,80)},
 scream(){if(!ac)return;tone(700,ac.currentTime,.5,"sawtooth",.12,sg,160)}
});
let G=null,keys={},mouseDown=false,aimDown=false,dragFrom=null;
const locked=()=>document.pointerLockElement===cv;
const fresh=()=>Object.fromEntries(Object.entries(GUNS).map(([k,v])=>[k,{mag:v.mag,res:v.res}]));
const target=(type,px,pz,extra)=>{const max=type==="king"?1000:100;return{type,x:px,z:pz,hx:px,hz:pz,hp:max,max,sc:type==="king"?1.55:1,awake:type!=="normal"&&type!=="king",wake:0,hurt:0,dead:0,walk:0,atk:0,kind:null,rest:0,head:Math.atan2(-px,-pz),...extra}};
const TYPES=["normal","stone","still","king","ai"];

function startGame(opt={}){
 keys={};mouseDown=aimDown=false;
 const practice=opt.mode==="practice",map=opt.map||"digit";setArena(opt.duel&&map==="arena"?50:12.5);
 G={practice,map,paused:false,menu:false,step:practice?"practice":"intro",t:0,clock:0,px:0,pz:map==="arena"?-3:0,yaw:0,pitch:practice?0:-.55,y:0,vy:0,vx:0,vz:0,jumps:0,slide:0,slideCd:0,dx:0,dz:1,
    walked:0,hasGun:practice,pickup:null,w:practice?loadout:"rifle",ammo:fresh(),reload:-1,cool:0,burst:0,burstT:0,flash:0,recoil:0,punch:0,punchHit:false,throwT:0,ads:0,hp:100,ouch:0,note:0,
    stamina:1,tired:false,nade:1,ice:1,iceT:0,cine:null,kout:0,sdir:1,rings:[],shake:0,drawT:0,fruitKill:false,stab:0,stabHit:false,dance:null,iced:0,airPunch:false,fruits:[],trail:0,beat:0,sniped:0,tossed:false,cylScr:null,spin:0,ghost:0,held:null,thrown:null,counts:{normal:0,stone:0,still:0,king:0,ai:0},bob:0,moving:false,targets:[],shots:[],beams:[],booms:[],parts:[],casings:[],pops:[],bits:[],fw:[],nextFw:0,robot:null};
 for(const p of SPECTATORS)p.down=p.frozen=0;
 if(map==="arena"){G.px=G.pz=-4.6;G.yaw=Math.PI/4}
 if(map==="station")G.solids=STSOL;
 if(practice&&map!=="rail"&&map!=="white"&&!opt.duel&&!opt.boss){G.cine={t:0,total:map==="arena"?14.5:map==="station"?12.8:map==="desert"?8.2:parkTotal(),s:0,seg:-1};$("skip").classList.add("on");cv.style.cursor="default"}
 /* the endless map starts completely empty */
 if(practice&&map==="arena")G.robot={x:4.2,z:-1.2};
 if(map==="rail")railInit();
 if(opt.duel)duelInit(opt.duel);
 if(opt.boss)bossInit(opt.boss);
}
const MODALS=["confirm","armory","zmenu","dance","dropc"],closeModals=()=>MODALS.forEach(m=>$(m).classList.remove("on"));
function endGame(){if(G&&G.map==="rail")railEnd();$("skip").classList.remove("on");G=null;keys={};mouseDown=aimDown=false;closeModals();if(document.pointerLockElement)document.exitPointerLock()}
function setStep(s){G.step=s;G.t=0;if(s==="done"&&!G.practice&&!cfg.tutDone){cfg.tutDone=true;save();lockMark()}if(s!=="intro")beep(520,1040,.18,"sine")}

/* ---- leave dialog and weapon menu ---- */
function pause(which){
 G.paused=true;G.soft=which==="armory"&&!!G.duel;keys={};mouseDown=aimDown=false;dragFrom=null;$(which).classList.add("on");cv.style.cursor="default";
 if(document.pointerLockElement)document.exitPointerLock();
}
function resume(){if(!G)return;closeModals();G.paused=false;G.soft=false;if(G.cine)cv.style.cursor="default";else{cv.style.cursor="none";lockMouse()}}
const askLeave=()=>{if(scene==="game"&&G&&!G.paused&&!busy&&G.step!=="done")pause("confirm")};
$("yes").onclick=()=>{$("confirm").classList.remove("on");go("menu")};
$("no").onclick=()=>{beep(700,1000,.1);resume()};
let pick=null;
$("armoryDone").onclick=()=>{loadout=pick[1];side=pick[2];meleeW=pick[3];nadeW=pick[4];G.nade=1;resume();equip(pick.w,true)};
/* while the mouse is captured the browser keeps Esc for itself, so losing the capture opens the dialog too */
document.addEventListener("pointerlockchange",()=>{dragFrom=null;if(!document.pointerLockElement)setTimeout(()=>{if(!document.hidden&&document.hasFocus()&&!(G&&G.duel&&G.duel.phase==="over"))askLeave()},80)});
addEventListener("beforeunload",e=>{if(scene==="game"){e.preventDefault();e.returnValue=""}});
function openArmory(){SFX.chime();
 const box=$("cards");box.innerHTML="";const L=T[cfg.lang];pick={1:loadout,2:side,3:meleeW,4:nadeW,w:G.w};
 const cards=[],mark=()=>cards.forEach(([id,b,slot])=>b.setAttribute("aria-pressed",pick[slot]===id));let slot=0;
 for(const[title,list]of[[L.primary,PRIMARY],[L.secondary,["revolver","shuriken","hook"]],[L.melee,cfg.shield?["fists","katana","shield"]:["fists","katana"]],[L.throwable,["grenade","ice","food"]]]){
  const k=++slot;
  const h=document.createElement("h3");h.textContent=title;box.appendChild(h);const row=document.createElement("div");row.className="cardrow";box.appendChild(row);
  for(const id of list){const b=document.createElement("button");b.className="card";const c=document.createElement("canvas");c.width=220;c.height=120;weaponIcon(c.getContext("2d"),110,60,200,id);
   const s=document.createElement("span");s.textContent=wname(id);b.append(c,s);cards.push([id,b,k]);
   b.onclick=()=>{pick[k]=id;pick.w=id;mark();beep(900,1400,.12)};row.appendChild(b)}}
 mark();pause("armory");
}

/* ---- opening cutscenes ---- */
function endCine(){if(!G||!G.cine)return;if(G.boss&&typeof bossAfterCine==="function")bossAfterCine();G.cine=null;$("skip").classList.remove("on");cv.style.cursor="none";lockMouse()}
$("skip").onclick=endCine;
const PARK_TREES=[[-4,6],[5,8],[-7,1],[8,-2],[-3,14],[5,17],[-9,11],[10,12],[-6,-6],[7,-8],[-11,4],[12,6]];
function parkMap(t,hole){
 const g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,"#3f93e8");g.addColorStop(.45,"#9fd2ff");g.addColorStop(.7,"#e6f4ff");g.addColorStop(1,"#f3fbff");x.fillStyle=g;x.fillRect(0,0,W,H);
 const sun=x.createRadialGradient(W*.8,H*.12,0,W*.8,H*.12,H*.32);sun.addColorStop(0,"rgba(255,252,220,1)");sun.addColorStop(.12,"rgba(255,244,190,.95)");sun.addColorStop(1,"rgba(255,244,190,0)");x.fillStyle=sun;x.fillRect(0,0,W,H);
 x.fillStyle="rgba(255,255,255,.85)";for(let i=0;i<7;i++){const cx=((hash(i)*1.4+t/90000*(.4+hash(i+9)))%1.4-.2)*W,cy=H*(.05+hash(i+3)*.2);for(let k=0;k<5;k++){x.beginPath();x.ellipse(cx+k*W*.028-W*.05,cy+Math.sin(k*1.7)*H*.012,W*(.03+hash(i+k)*.025),H*.03,0,0,7);x.fill()}}
 /* far hills and a small town on the horizon */
 poly3([[-200,0,95],[-200,9,95],[-140,26,95],[-90,12,95],[-40,30,95],[10,14,95],[60,34,95],[120,16,95],[200,24,95],[200,0,95]],"#79a9a0");
 poly3([[-200,0,70],[-200,5,70],[-120,13,70],[-70,7,70],[-10,16,70],[50,8,70],[110,15,70],[200,6,70],[200,0,70]],"#5f9a6a");
 for(let i=0;i<14;i++){const bx=-60+i*9+hash(i)*3,h=3+hash(i+5)*6;poly3([[bx,0,60],[bx+4,0,60],[bx+4,h,60],[bx,h,60]],["#b9c4d6","#a8b4c8","#cdd5e2"][i%3])}
 poly3([[-120,0,-40],[120,0,-40],[120,0,90],[-120,0,90]],"#5aa84c");
 for(let i=0;i<46;i++){const gx=-24+hash(i)*48,gz=-8+hash(i+60)*60,w=2+hash(i+9)*5,d=2+hash(i+19)*5;poly3([[gx,.004,gz],[gx+w,.004,gz],[gx+w,.004,gz+d],[gx,.004,gz+d]],i%2?"#68b958":"#4d9a42")}
 for(let i=-5;i<6;i++)poly3([[i*8-1.5,.006,-40],[i*8+1.5,.006,-40],[i*8+1.5,.006,90],[i*8-1.5,.006,90]],"#62b553");
 /* path with kerbs, a worn middle and pebbles */
 poly3([[-1.75,.012,-40],[1.75,.012,-40],[1.75,.012,90],[-1.75,.012,90]],"#aaa397");
 poly3([[-1.5,.016,-40],[1.5,.016,-40],[1.5,.016,90],[-1.5,.016,90]],"#d8c7a0");
 poly3([[-.5,.018,-40],[.6,.018,-40],[.6,.018,90],[-.5,.018,90]],"#cdb88c");
 for(let i=0;i<40;i++){const f=figure(-1.3+hash(i)*2.6,-6+hash(i+30)*30,0);f.box(0,.02,0,.08,.04,.08,i%2?"#9a8f78":"#b8aa8c")}
 /* pond with a stone rim and lily pads */
 const P=(a,r,rx,rz)=>{const o=[];for(let n=0;n<28;n++){const q=n/28*6.283;o.push([a[0]+Math.cos(q)*rx*r,.014,a[1]+Math.sin(q)*rz*r])}return o};
 poly3(P([-7.5,7],1.15,3.4,2.2),"#8c8f94");poly3(P([-7.5,7],1,3.4,2.2),"#2f86c9");poly3(P([-8,6.6],.55,3.4,2.2),"#58b0ea");
 for(let i=0;i<5;i++){const f=figure(-9+hash(i+70)*3.4,6+hash(i+80)*2,0);f.box(0,.03,0,.32,.03,.32,"#2f8a3c")}
 /* trees: round broadleaf and layered pines, various sizes */
 for(let i=0;i<34;i++){const a=(i<17?-1:1)*(4+hash(i)*14)+(hash(i+3)-.5)*2,b=-6+hash(i+11)*44;if(Math.abs(a+7.5)<5&&Math.abs(b-7)<4)continue;const s=.8+hash(i+20)*.9,f=figure(a,b,0);
  if(i%4===3){f.box(0,.6*s,0,.28*s,1.2*s,.28*s,"#5a3d22");for(let L=0;L<4;L++)f.box(0,(1.4+L*.8)*s,0,(2.2-L*.5)*s,.9*s,(2.2-L*.5)*s,L%2?"#2d7a43":"#256b3a")}
  else{f.box(0,1.1*s,0,.5*s,2.2*s,.5*s,"#6b4a2b");f.box(.35*s,.3*s,.2*s,.3*s,.6*s,.3*s,"#6b4a2b");const c=["#3f9e4a","#4fb85a","#378a41"][i%3];f.box(0,3*s,0,2.6*s,1.8*s,2.6*s,c);f.box(.3*s,3.9*s,-.2*s,1.8*s,1.3*s,1.8*s,"#5cc468");f.box(-.5*s,2.5*s,.5*s,1.5*s,1.1*s,1.5*s,"#348a40")}}
 /* bushes and low hedges along the path */
 for(let i=0;i<22;i++){const s=1+hash(i+90)*.7,f=figure((i%2?-1:1)*(2.4+hash(i+33)*1.6),-5+i*1.6,0);f.box(0,.35*s,0,.9*s,.7*s,.9*s,"#2f8a3f");f.box(.3*s,.55*s,.1*s,.6*s,.5*s,.6*s,"#44a553")}
 /* benches, lamps, bins and a signpost */
 for(const z of[1,6,11]){const f=figure(2.6,z,0);f.box(0,.45,0,.5,.1,1.5,"#8a5a2b");f.box(.22,.85,0,.08,.8,1.5,"#8a5a2b");f.box(0,.2,.6,.1,.4,.1,"#333");f.box(0,.2,-.6,.1,.4,.1,"#333");const h=figure(-2.6,z+2,0);h.box(0,.45,0,.5,.1,1.5,"#8a5a2b");h.box(-.22,.85,0,.08,.8,1.5,"#8a5a2b");h.box(0,.2,.6,.1,.4,.1,"#333");h.box(0,.2,-.6,.1,.4,.1,"#333")}
 for(const z of[-4,3,10,17]){const f=figure(2.1,z,0);f.beam([0,0,0],[0,3.2,0],.13,.09,"#2b2f38");f.box(0,3.3,0,.55,.3,.55,"#fff3c4",{glow:true});const h=figure(-2.1,z+3,0);h.beam([0,0,0],[0,3.2,0],.13,.09,"#2b2f38");h.box(0,3.3,0,.55,.3,.55,"#fff3c4",{glow:true})}
 { const f=figure(2.0,4.4,0);f.box(0,.4,0,.5,.8,.5,"#3a6b4a");f.box(0,.85,0,.58,.08,.58,"#2a4f38");const h=figure(-2.2,2.2,0);h.box(0,.5,0,.1,1,.1,"#5a3d22");h.box(0,1.1,0,.9,.4,.1,"#c9a56a") }
 /* low fence and flower beds */
 for(let i=-12;i<=12;i++){const f=figure(i*1.4,22,0);f.box(0,.5,0,.1,1,.1,"#c9b38a");if(i<12)f.box(.7,.75,0,1.4,.08,.06,"#c9b38a")}
 for(let n=0;n<4;n++){const bx=[4.5,-4.5,6,-5.8][n],bz=[2,-1,12,14][n];poly3([[bx-1.1,.02,bz-.8],[bx+1.1,.02,bz-.8],[bx+1.1,.02,bz+.8],[bx-1.1,.02,bz+.8]],"#5b3b24");
  for(let i=0;i<14;i++){const f=figure(bx-.9+hash(i+n*20)*1.8,bz-.65+hash(i+n*20+9)*1.3,0);f.box(0,.14,0,.03,.28,.03,"#2f8a3c");f.box(0,.32,0,.16,.12,.16,["#ff6b9a","#ffd93b","#ffffff","#a98aff","#ff8a3d"][(i+n)%5])}}
 if(hole>0){const R=1.45*hole,pts=[],in_=[],rim=[];for(let i=0;i<24;i++){const a=i/24*6.283;rim.push([Math.cos(a)*R*1.18,.03,1.9+Math.sin(a)*R*1.18]);pts.push([Math.cos(a)*R,.034,1.9+Math.sin(a)*R]);in_.push([Math.cos(a)*R*.85,.038,1.9+Math.sin(a)*R*.85])}poly3(rim,"#7a5a36");poly3(pts,"#3a2412");poly3(in_,"#000")}
}
function parkSegs(){const sp=[1,1.5,2,2.6,3.4],a=[];sp.forEach((s,i)=>{a.push({t:"park",walk:i===0,dur:(i===0?4.8:1.4)/s,s});a.push({t:"space",dur:2.2/s,s})});a.push({t:"land",dur:3.8,s:1});return a}
const parkTotal=()=>parkSegs().reduce((n,s)=>n+s.dur,0);
function flash(a){if(a>0){x.fillStyle=`rgba(255,255,255,${Math.min(1,a)})`;x.fillRect(0,0,W,H)}}
function parkCine(t,k,c,look){
 c.segs=c.segs||parkSegs();let acc=0,idx=0;for(;idx<c.segs.length-1;idx++){if(k<acc+c.segs[idx].dur)break;acc+=c.segs[idx].dur}
 const seg=c.segs[idx],u=Math.min(1,(k-acc)/seg.dur);
 if(c.seg!==idx){c.seg=idx;if(seg.t!=="land")beep(seg.t==="park"?400:900,seg.t==="park"?900:90,.5/seg.s,"sine")}
 if(seg.t==="park"){
  look(4.2,2.4,-3.2,0,.9,2);let hole=1,cz=1.9,cy=0,fall=0,walk=false;
  if(seg.walk){hole=ease((u-.2)/.25);const wq=Math.min(1,u/.72);cz=-8+wq*9.9;walk=u<.72;if(!walk){const q=(u-.72)/.28;cy=-q*q*7;fall=Math.min(1.5,q*5)}}
  else{cy=8-u*u*16;fall=Math.min(1.5,u*4)}
  if(walk){const n=Math.floor(k*3.2);if(c.fs!==n){c.fs=n;SFX.step()}}
  parkMap(t,hole);catModel(0,cz,0,0,t,1.6,{y:cy+(walk?Math.abs(Math.sin(t/110))*.05:0),fall,walk});flushFaces();if(!seg.walk)flash(1-u/.25);
 }else if(seg.t==="space"){
  const y=-u*u*10;look(2.8,y+1.1,-3.6,0,y,0);digitMap(t);catModel(0,0,0,0,t,1.6,{y,fall:1.2+u*6});flushFaces();
  x.textAlign="center";for(let i=0;i<50;i++){const sp_=(380+hash(i+9)*500)*seg.s,sy=H-((hash(i+50)*H+k*sp_)%H);x.font=(12+hash(i)*22|0)+"px monospace";x.fillStyle=`rgba(90,210,255,${.25+hash(i+7)*.4})`;x.fillText(hash(i+3)>.5?"1":"0",hash(i)*W,sy)}
  flash((u-.88)*8);
 }else{
  /* fall into the endless space, land, then the camera pushes in until it is the player's own view */
  const k2=k-acc,fT=1.5,ex=G.px,ez=G.pz,zq=ease(Math.max(0,(k2-1.9)/(seg.dur-1.9))),y=k2<fT?Math.pow(1-k2/fT,2)*9:0;
  if(k2>=fT&&!c.landed){c.landed=true;SFX.land();G.shake=.8}
  const c0=[ex+2.8,1.7,ez-3.6],c1=[ex,1.62,ez-.05],cx=c0[0]+(c1[0]-c0[0])*zq,cy=c0[1]+(c1[1]-c0[1])*zq,cz=c0[2]+(c1[2]-c0[2])*zq;
  const ty=Math.atan2(ex-cx,ez-cz),tp=Math.atan2(1.0-cy,Math.hypot(ex-cx,ez-cz)),dy=((G.yaw-ty+Math.PI*3)%(Math.PI*2))-Math.PI;
  const trackY=k2<fT?Math.atan2(ex-c0[0],ez-c0[2]):ty;
  setCamera(cx,cy,cz,zq>0?ty+dy*zq:trackY,zq>0?tp+(G.pitch-tp)*zq:Math.atan2(1.0+y*.5-cy,Math.hypot(ex-cx,ez-cz)));
  F=Math.max(W,H*1.2)*.62*(1+zq*1.1);
  digitMap(t);if(zq<.55)catModel(ex,ez,G.yaw,0,t,1.6,{y,fall:y>0?1.2:0});flushFaces();
  if(k2>=fT&&k2<fT+.25)flash((1-(k2-fT)/.25)*.5);
 }
}
function arenaCine(t,k,c,look){
 if(k<5.5){const a=k/5.5*Math.PI*2+Math.PI*1.25;look(Math.sin(a)*8,3.4,Math.cos(a)*8,0,1.1,0);arenaMap(t);arenaProps(t);if(G.robot)robotModel(G.robot.x,G.robot.z,Math.atan2(-G.robot.x,-G.robot.z),t);flushFaces();arenaBeams();return}
 /* three fights, each in its own corner of the arena and its own camera angle */
 const n=Math.min(2,Math.floor((k-5.5)/3)),u=k-5.5-n*3,spot=[[-3.4,0],[0,3.2],[3.4,-1.4]][n],ang=[0,1.5708,-1.5708][n]+u*.07,L=T[cfg.lang];
 look(spot[0]+Math.sin(ang)*4.4,1.7,spot[1]-Math.cos(ang)*4.4,spot[0],1.1,spot[1]);
 arenaMap(t);arenaProps(t);
 const px=Math.cos(ang),pz=Math.sin(ang),ph=u*6.5,lunge=Math.max(0,Math.sin(ph)),beat=Math.floor(ph/Math.PI);
 const Z=[spot[0]-px*.9,spot[1]-pz*.9],head=(a,b)=>Math.atan2(b[0]-a[0],b[1]-a[1]);
 const hitTint=Math.sin(ph)>.8?"#ff3a52":undefined;
 const cat=(off,i,phase)=>{const l=Math.max(0,Math.sin(ph+phase)),p=[spot[0]+px*(1.0-l*.55)+pz*off,spot[1]+pz*(1.0-l*.55)-px*off];catModel(p[0],p[1],head(p,Z),i,t,1.7,{y:Math.abs(Math.sin(ph+phase))*.5,fall:-l*.35})};
 if(n===0){zombieModel(Z[0],Z[1],head(Z,[spot[0]+px,spot[1]+pz]),"statue",{walk:0,tint:hitTint,swipe:0});cat(0,1,0)}
 else if(n===1){zombieModel(Z[0],Z[1],head(Z,[spot[0]+px,spot[1]+pz]),"walker",{walk:t/300,swipe:Math.min(.99,(ph/6.283)%1*1.4),tint:hitTint});cat(0,3,.5)}
 else{const a=(ph/6.283)%1;zombieModel(Z[0]-px*.4,Z[1]-pz*.4,head(Z,[spot[0]+px,spot[1]+pz]),"king",{scale:1.55,pound:a<.45?a/.45:1+Math.min(1,(a-.45)/.2),tint:hitTint});cat(-1.1,4,0);cat(1.1,6,1.6)}
 if(beat!==c.s){c.s=beat;noise(.12,1500,250,.5);beep(rnd(300,700),rnd(120,300),.1,"sawtooth")}
 flushFaces();
 x.textAlign="center";x.font='800 22px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=5;x.strokeStyle="#000";x.fillStyle="#eaffff";const cap=[L.stone,L.normal,"x2 vs "+L.king][n];x.strokeText(cap,W/2,H*.86);x.fillText(cap,W/2,H*.86);
}
function cineFrame(t){
 const c=G.cine,k=c.t,look=(cx,cy,cz,tx,ty,tz)=>setCamera(cx,cy,cz,Math.atan2(tx-cx,tz-cz),Math.atan2(ty-cy,Math.hypot(tx-cx,tz-cz)));
 F=Math.max(W,H*1.2)*.62;
 if(c.boss)bossCine(t,k,c,look);else if(G.map==="arena")arenaCine(t,k,c,look);else if(G.map==="station"||G.map==="desert")westCine(t,k,c,look);else parkCine(t,k,c,look);
 x.fillStyle="#000";x.fillRect(0,0,W,H*.08);x.fillRect(0,H*.92,W,H*.08);
}

/* ---- dance menu ---- */
let pickedDance="hello";
function openDance(){SFX.click();
 const box=$("dlist"),L=T[cfg.lang];box.innerHTML="";
 for(const id of DANCES){const b=document.createElement("button");b.className="card";b.textContent=L["d_"+id];b.setAttribute("aria-pressed",id===pickedDance);
  b.onclick=()=>{pickedDance=id;for(const o of box.children)o.setAttribute("aria-pressed",o===b);beep(900,1400,.12)};box.appendChild(b)}
 pause("dance");
}
$("dDone").onclick=()=>{SFX.chime();G.dance=pickedDance;G.beat=0;G.reload=-1;G.burst=0;G.ads=0;G.punch=0;G.stab=0;resume()};

/* ---- zombie count menu ---- */
let want=null;
const total=()=>TYPES.reduce((n,k)=>n+want[k],0);
/* a small head-and-shoulders render of each kind, using the same 3D model as in the game */
function zombieIcon(c,type){
 if(type==="ai"){drawAvatar(c.getContext("2d"),"cat",1,56,56,50);return}
 const g=c.getContext("2d"),oldF=F;F=type==="king"?150:250;setCamera(0,type==="king"?2.35:1.5,3.1,Math.PI,0);
 zombieModel(0,0,0,type==="stone"?"statue":type==="king"?"king":type==="still"?"biter":"walker",{scale:type==="king"?1.55:1});
 flushFaces(g,v=>[c.width/2+F*v[0]/v[2],c.height/2-F*v[1]/v[2]]);F=oldF;
}
function openZombies(){
 want={...G.counts};const box=$("zlist"),L=T[cfg.lang];box.innerHTML="";const rows=[];
 const sync=()=>{for(const[k,n,minus,plus]of rows){n.textContent=want[k];minus.disabled=!want[k];plus.disabled=total()>=10}$("ztotal").textContent=total()+" / 10"};
 for(const k of TYPES){const row=document.createElement("div");row.className="zrow";const c=document.createElement("canvas");c.width=c.height=112;zombieIcon(c,k);
  const name=document.createElement("span");name.textContent=L[k]||dt(k);const n=document.createElement("b"),btn=(txt,d)=>{const b=document.createElement("button");b.textContent=txt;b.setAttribute("aria-label",L[k]+" "+txt);b.onclick=()=>{want[k]=Math.max(0,want[k]+d);beep(d>0?900:600,d>0?1400:400,.08);sync()};return b};
  const minus=btn("−",-1),plus=btn("+",1);row.append(c,name,minus,n,plus);box.appendChild(row);rows.push([k,n,minus,plus])}
 sync();pause("zmenu");
}
function spawnZombies(){
 G.counts={...want};G.held=G.thrown=null;G.y=0;
 const list=TYPES.flatMap(k=>Array(G.counts[k]).fill(k));
 G.targets=list.map((k,i)=>{const mk=(kk,a,b,ex)=>kk==="ai"?makeAI(a,b):target(kk,a,b,ex);
  if(G.map==="arena"){/* spread inside the ring, away from the player */
   const spots=[[0,3.6],[-2.4,3.6],[2.4,3.6],[-4.6,2],[4.6,2],[-4.6,-.4],[4.6,1],[-2.4,1.4],[2.4,1.4],[0,.8],[-4.6,-3],[4.6,-4]].filter(([a,b])=>Math.hypot(a-G.px,b-G.pz)>2.6);
   const[a,b]=spots[i%spots.length];return mk(k,a,b,{head:Math.atan2(G.px-a,G.pz-b)})}
  const ang=G.yaw+((i%5)-2)*.27,d=6+Math.floor(i/5)*3.5+(i%2),a=G.px+Math.sin(ang)*d,b=G.pz+Math.cos(ang)*d;return mk(k,a,b,{head:Math.atan2(G.px-a,G.pz-b)})});
}
$("zDone").onclick=()=>{spawnZombies();resume()};
/* side view of a weapon, used for the menu cards and the corner of the HUD */
function weaponIcon(g,cx,cy,width,id){
 if(typeof altIcon==="function"&&altIcon(g,cx,cy,width,id))return;
 if(id==="fists"){withPack(g,id,()=>paw(cx,cy-8,width/300,0,false,g,330));return}
 if(id==="shield"){shieldShape(g,cx,cy,width*.28,1,0);return}
 if(id==="food"){foodIcon(g,cx,cy,width,id);return}
 if(id==="claw"){karambit(g,cx+width*.2,cy-width*.1,width/250,.9);return}
 if(id==="katana"){katana(g,cx-width*.3,cy+width*.14,width/560,1.25);return}
 if(id==="shovel"){shovel(g,cx-width*.28,cy+width*.2,width/760,1.2);return}
 if(id==="shuriken"){starShape(g,cx-width*.12,cy,width*.17,.3);starShape(g,cx+width*.17,cy,width*.17,-.2);return}
 if(id==="ice"){iceCube(g,cx-width*.14,cy+width*.02,width*.13,.1);iceCube(g,cx+width*.14,cy-width*.02,width*.13,-.2);return}
 const M=MODELS[gmodel(id)],pts=Object.values(M.parts).flat().flatMap(b=>b.p),zs=pts.map(p=>p[2]),ys=pts.map(p=>p[1]),len=Math.max(...zs)-Math.min(...zs),hi=Math.max(...ys)-Math.min(...ys);
 const z=20,f=Math.min(width/len,width*.52/hi)*z,mz=(Math.max(...zs)+Math.min(...zs))/2,my=(Math.max(...ys)+Math.min(...ys))/2;
 drawGun(g,{cx:cx-f*mz/z,cy:cy+f*my/z,f},{x:0,y:0,z,yaw:-Math.PI/2,pitch:0,roll:0},gskin(id),{},gmodel(id));
}
function drawSound(id){
 noise(.4,500,2400,.35);tone(330,ac.currentTime,.3,"sine",.2,sg,990);
 if(id==="sniper"){const n=ac.currentTime;noise(.09,5000,1500,.9);tone(220,n,.12,"square",.35,sg,90);noise(.12,3000,800,.8,.16);tone(500,n+.2,.4,"sine",.3,sg,1900);tone(1900,n+.55,.18,"triangle",.25,sg,1900)}
 else if(id==="revolver"){const n=ac.currentTime;for(let i=0;i<11;i++)tone(1500+i*70,n+i*.068,.03,"square",.18,sg,700);noise(.08,4000,1500,.6,.76)}
 else SFX.magIn();
}
function equip(id,again){if(G&&G.shieldHp===undefined)G.shieldHp=cfg.shield?100:0;if(G)G.fistPlain=false;G&&(G.inspect=0);if(G&&id==="shield"&&!(G.shieldHp>0)){beep(220,140,.12,"square");if(G.practice&&G.w!=="fists"){toast(cfg.lang==="en"?"Shield recovering…":cfg.lang==="ja"?"盾は回復中…":"盾牌恢復中…（"+Math.max(0,Math.ceil(20-(G.shieldT||0)))+" 秒）");equip("fists")}return}if(G&&G.boss&&G.w!==id&&G.switchCd>0){beep(200,120,.1,"square");return}if(!G||(!G.practice&&id!=="rifle")||(G.map==="rail"&&id!=="fists"&&!G.own[id])||G.ghost>0||G.iced>0||G.dance||G.held||G.thrown)return;if(G.w===id&&!again)return;if(G.boss&&G.w!==id)G.switchCd=4;if(G.w==="rifle"&&G.reload>=2.3)finishReload();G.w=id;G.reload=-1;G.burst=0;G.cool=250;G.ads=0;G.drawT=id==="katana"?2:0;G.stab=0;G.kout=0;SFX.click();if(["rifle","rpg","super","sniper","revolver"].includes(id))setTimeout(SFX.servo,120);G.shots=G.shots.filter(p=>p.kind!=="mag"&&p.kind!=="star");G.casings=[];G.beams=[];G.parts=[];G.spin=id==="revolver"?.8:0;G.spinD=0;if(ac)drawSound(id);
 if(G){G.eqT=id==="katana"||G.ghost>0?0:.45;G.inspect=0}
 const a=G.ammo[id];if(a&&GUNS[id].mag&&a.mag===0)startReload()}

/* ---- input ---- */
const MOVEK=["KeyW","KeyA","KeyS","KeyD","ShiftLeft","ShiftRight","Space","ControlLeft","ControlRight","KeyC"];
const GAMEKEYS=["KeyW","KeyA","KeyS","KeyD","ShiftLeft","ShiftRight","ControlLeft","ControlRight","KeyC","Space","KeyR","KeyF","KeyG","KeyE","KeyQ","KeyB","KeyT","Digit1","Digit2","Digit3","Digit4","Digit5","ArrowLeft","ArrowRight","ArrowUp","ArrowDown"];
addEventListener("keydown",e=>{
 if(scene!=="game"||!G)return;
 if(e.code==="KeyV"){if(!e.repeat&&!G.paused&&G.hp>0&&G.reload<0&&!G.dance&&G.punch<=0&&G.hasGun&&!G.eat&&!G.held&&!G.thrown){G.inspect=3;if(ac)noise(.06,2500,800,.3)}return}
 if(G.inspect>0&&e.code!=="ShiftLeft")G.inspect=0;
 if(e.key==="Escape"){e.preventDefault();if(!G.paused)askLeave();else if(!e.repeat&&!$("confirm").classList.contains("on"))resume();return}
 if((G.paused&&!(G.soft&&MOVEK.includes(e.code)))||G.cine||!GAMEKEYS.includes(e.code))return;
 e.preventDefault();keys[e.code]=true;if(e.repeat||G.step==="intro")return;
 if(e.code==="Space")jump();
 if(e.code==="ControlLeft"||e.code==="ControlRight"||e.code==="KeyC")slide();
 if(e.code==="KeyR")startReload();
 if(e.code==="KeyF"){if((meleeW==="katana"||meleeW==="shovel")&&G.w===meleeW)stab();else punch()}
 if(G.map==="rail"&&railKey(e))return;
 if(G.duel&&(e.code==="KeyT"||e.code==="Digit5"))return;
 if(!G.practice)return;
 if(e.code==="KeyG")throwItem(true);
 const slot={Digit1:loadout,Digit2:side,Digit3:meleeW,Digit4:nadeW}[e.code];if(slot)equip(slot);
 if(G.ghost>0||G.held||G.thrown||G.iced>0)return;
 if(e.code==="KeyT"){if(G.dance){G.dance=null;beep(500,250,.12)}else openDance();return}
 if(G.dance)return;
 if(e.code==="KeyE"&&(!G.robot||Math.hypot(G.robot.x-G.px,G.robot.z-G.pz)<4))openArmory();
 if(e.code==="Digit5")openZombies();
});
addEventListener("keyup",e=>{keys[e.code]=false});
addEventListener("blur",()=>{keys={};mouseDown=aimDown=false});
cv.addEventListener("mousedown",e=>{
 if(scene!=="game"||!G||G.paused||G.cine||busy||(e.button!==0&&e.button!==2))return;
 e.preventDefault();dragFrom={x:e.clientX,y:e.clientY};lockMouse();
 if(e.button===2){aimDown=true;G.inspect=0;SFX.click();if(G.w==="shield")throwShield();if(G.w==="food")foodStart(true);if(G.w==="revolver")burst();if(G.w==="katana"&&!(G.raise>0)&&!(G.raiseCd>0)&&G.stab<=0&&G.ghost<=0&&!G.dance){G.raise=2;SFX.shing();tone(180,ac.currentTime,.4,"sawtooth",.18,sg,520)}}else{mouseDown=true;attack()}
});
addEventListener("mouseup",e=>{if(e.button===2)aimDown=false;if(e.button===0)mouseDown=false;if(!mouseDown&&!aimDown)dragFrom=null});
cv.addEventListener("contextmenu",e=>e.preventDefault());
cv.addEventListener("pointermove",e=>{
 if(scene!=="game"||!G||G.paused||G.step==="intro")return;
 let dx=0,dy=0;
 if(locked()){dx=e.movementX;dy=e.movementY;if(Math.abs(dx)>300||Math.abs(dy)>300)return}else if(dragFrom){dx=e.clientX-dragFrom.x;dy=e.clientY-dragFrom.y;dragFrom={x:e.clientX,y:e.clientY}}
 const k=(.2+cfg.sens/100*1.8)*.0025*(1-G.ads*(G.w==="sniper"?.75:G.w==="super"?.65:.45));G.yaw+=dx*k;G.pitch=Math.max(-1.48,Math.min(1.48,G.pitch-dy*k));
});

/* ---- actions ---- */
const stuck=()=>G.ghost>0||!!G.held||!!G.thrown||G.iced>0;
const armed=()=>G.hasGun&&!G.dance&&!stuck()&&!(G.duel&&G.duel.lock)&&(G.practice||G.step==="shoot"||G.step==="zombie");
function jump(){
 if(G.step==="welcome"||G.paused||stuck())return;
 /* a second jump in mid-air while the fists are out or swinging */
 /* a knife jumps once; punching in mid-air earns the second jump */
 const max=["fists","shuriken"].includes(G.w)||G.punch>0||G.airPunch?2:1;
 if(G.y<=0)G.jumps=0;else if(G.jumps===0)G.jumps=1;
 if(G.jumps<max){G.vy=G.w==="fists"?(G.jumps?7.6:7):(G.jumps?5.4:4.8);G.jumps++;G.slide=0;beep(G.jumps>1?330:220,G.jumps>1?700:440,.12,"sine");SFX.jump()}
}
function slide(){if(G.dance||stuck()||G.slide>0||G.slideCd>0||G.y>0||!G.moving)return;G.slide=.7;G.slideCd=1;noise(.6,900,200,.5)}
function punch(){
 if(G.punch>0||G.step==="welcome"||G.dance||stuck())return;if(G.y>0)G.airPunch=true;
 G.pside=G.pside===1?-1:1;G.pkat=meleeW==="katana"||meleeW==="shovel";if(G.pkat){G.sc=(G.sc||0)+1;G.sdir=G.sc%2?-1:1}
 G.punch=.34;G.punchHit=false;noise(.12,1500,300,.4);SFX.swish(3000);
 if(G.w==="fists"&&boxing()){G.bxK=(G.bxN||0)%2;G.bxN=(G.bxN||0)+1}
 if(G.w!=="fists")G.reload=-1;
}
const eye=()=>1.6+G.y+(G.gh||0)+(G.ghost>0?Math.min(1.5,(10-G.ghost)*1.4):0)-(G.slide>0?.75*Math.min(1,G.slide/.15,(.7-G.slide)/.1):0);
function aimDir(){const cp=Math.cos(G.pitch);return[Math.sin(G.yaw)*cp,Math.sin(G.pitch),Math.cos(G.yaw)*cp]}
const origin=()=>[G.px,eye(),G.pz];
function shellStep(s){const a=G.ammo.shotgun,m=GUNS.shotgun.mag;G.sgT=(G.sgT||0)+s;if(G.sgT>=.5){G.sgT-=.5;if(a.res>0&&a.mag<m){a.mag++;a.res--;SFX.magIn()}if(a.mag>=m||a.res<=0){G.reload=-1;G.sgT=0;SFX.rack()}}}
function startReload(){
 if(!G||!armed()||G.reload>=0)return;const S_=GUNS[G.w],a=G.ammo[G.w];
 if(!S_.reload||a.mag>=S_.mag||a.res<=0)return;G.reload=0;G.cue=0;G.sgT=0;
 /* a spent magazine is flung forward */
 G.tossed=(G.w==="rifle"&&a.mag===0)||(G.w==="sniper"&&G.sniped>0&&G.sniped%10===0);
 if(G.tossed)tossMag(G.w);
 if(G.w==="sniper")SFX.rack();
 if(G.w==="revolver")SFX.magOut();
}
function tossMag(w){const o=origin(),d=aimDir(),c=Math.cos(G.yaw),s=Math.sin(G.yaw);noise(.12,2000,600,.5);
 G.shots.push({kind:"mag",w,x:o[0]+d[0]*.7+c*.15,y:o[1]-.25,z:o[2]+d[2]*.7-s*.15,vx:d[0]*6,vy:d[1]*6+2,vz:d[2]*6,r:0,life:2.5})}
function stab(){if(!armed()||G.stab>0||G.punch>0)return;G.sc=(G.sc||0)+1;G.sdir=G.sc%2?-1:1;G.kout=.9;G.stab=.5;G.stabHit=false;noise(.12,3500,900,.5);SFX.swish(4200);noise(.3,700,2200,.35,.04);if(G.w==="cleaver")tone(200,ac.currentTime+.12,.2,"square",.25,sg,60)}
function finishReload(){
 const S_=GUNS[G.w],a=G.ammo[G.w],n=Math.min(S_.mag-a.mag,a.res);a.mag+=n;a.res-=n;G.reload=-1;if(G.w==="rifle"){G.pull=.45;setTimeout(()=>{if(G&&G.w==="rifle"){noise(.03,3500,1500,.5);SFX.click&&SFX.click()}},170)}
 if(G.practice&&a.res<=0&&G.w!=="fists")a.res=S_.res;
}
function attack(){
 if(!G||G.paused)return;
 if(G.dance)return;
 G.inspect=0;G.eqT=0;if(G.drawT<1.5){G.drawT=2;G.cool=0}
 if(G.w==="shield")return;
 if(G.w==="fists"&&G.practice){punch();return}
 if(G.w==="food"){foodStart(false);return}
 if(G.w==="grenade"||G.w==="ice"){throwItem(false);return}
 if(G.w==="hook"){hookFire();return}
 if(KNIVES.includes(G.w)){stab(-1);return}
 shoot();
}
function fireSound(){
 if(isKey(G.w)&&G.w!=="rpg"){const t0=ac.currentTime;tone(1760,t0,.5,"sine",.22,sg,1700);tone(2637,t0+.02,.4,"sine",.15,sg,2500);tone(3520,t0+.04,.3,"triangle",.08,sg,3300);noise(.03,6000,3000,.2);return}
 if(isKey(G.w)){const t0=ac.currentTime;noise(.5,2500,200,.6);tone(1320,t0,.7,"sine",.2,sg,1300);tone(1980,t0+.03,.6,"sine",.12,sg,1900);return}
 if(G.w==="rpg"){noise(.7,2500,150,1);tone(90,ac.currentTime,.5,"sawtooth",.5,sg,40)}
 else if(G.w==="super"){tone(900,ac.currentTime,.25,"sawtooth",.35,sg,180);tone(1800,ac.currentTime,.18,"sine",.3,sg,400)}
 else if(G.w==="sniper"){noise(.3,5000,300,.4);tone(120,ac.currentTime,.3,"sine",.4,sg,30)}
 else if(G.w==="shotgun"&&isAlt("shotgun")){noise(1.1,6000,60,1.6);noise(.5,9000,800,1.4);tone(50,ac.currentTime,.9,"sine",1.8,sg,18);tone(180,ac.currentTime,.4,"sawtooth",.7,sg,40);noise(1.6,700,40,1.2,.06)}
 else if(G.w==="revolver"){noise(.22,4200,250,1);tone(140,ac.currentTime,.18,"sine",.8,sg,38)}
 else SFX.shot();
 /* every gun gets the same low punch and a hiss of blue flame */
 tone(75,ac.currentTime,.22,"sine",.6,sg,35);noise(.32,1300,180,.45,.02);tone(1400,ac.currentTime,.12,"sine",.14,sg,2600);
}
function burst(){
 if(!armed()||G.reload>=0||G.burst>0||G.punch>0||G.spin>0)return;
 if(G.ammo.revolver.mag<=0){SFX.empty();startReload();return}
 G.burst=Math.min(6,G.ammo.revolver.mag);G.burstT=0;
}
/* damage falls off with distance for the rifle: 10 up close, 4 from 16 m */
const damageAt=d=>Math.round(Math.max(4,Math.min(10,10-(d-4)*.5)));
function shoot(forced){
 if(!armed()||(G.reload>=0&&!(G.w==="shotgun"&&G.ammo.shotgun.mag>0))||G.punch>0||(G.spin>0&&!forced)||(G.cool>0&&!forced))return;
 const id=G.w,a=G.ammo[id];if(id==="shotgun")G.reload=-1;if(!a||!GUNS[id].mag)return;
 if(a.mag<=0){SFX.empty();startReload();return}
 if(id==="shuriken"){a.mag=0;G.cool=GUNS[id].cd;noise(.14,4500,1200,.6);const o=origin();
  const yaw0=G.yaw,pit0=G.pitch,tgt=origin();
  [-1,1].forEach((k,i)=>setTimeout(()=>{if(!G||G.paused)return;const o2=origin(),cp=Math.cos(pit0),d=[Math.sin(yaw0)*cp,Math.sin(pit0),Math.cos(yaw0)*cp],px=o2[0]+Math.cos(yaw0)*k*.18,py=o2[1]-.06,pz=o2[2]-Math.sin(yaw0)*k*.18,ax=o2[0]+d[0]*20,ay=o2[1]+d[1]*20,az=o2[2]+d[2]*20,dd=[ax-px,ay-py,az-pz],L=Math.hypot(...dd);
   G.shots.push({kind:"star",x:px,y:py,z:pz,vx:dd[0]/L*32,vy:dd[1]/L*32+.15,vz:dd[2]/L*32,life:2,alt:isAlt("shuriken"),key:isKey("shuriken")});noise(.1,4500,1200,.5)},i*110));return}
 a.mag--;G.cool=GUNS[id].cd;G.flash=60;if(id==="revolver"&&!forced){G.spin=G.spinD=.55}if(id==="sniper"&&isKey("sniper")){G.spin=G.spinD=GUNS.sniper.cd}G.recoil=id==="rpg"?2:id==="sniper"?1.1:1;if(ac)fireSound();
 const o=origin(),d=aimDir();
 /* the bolt has to be worked, which knocks you out of the scope */
 if(id==="sniper"){aimDown=false;G.ads=0;G.sniped++;G.boltDelay=.08}
 if(id==="rpg"){SFX.launch();G.shots.push({kind:"rocket",x:o[0],y:o[1]-.05,z:o[2],vx:d[0]*28,vy:d[1]*28,vz:d[2]*28,life:3,hk:gskin("rpg")==="hacker",alt:isAlt("rpg")});return}
 if(id==="shotgun"){G.shake=Math.max(G.shake,.3);noise(.3,500,90,.9);G.pump=.6;G.spin=G.spinD=.75;setTimeout(()=>{if(G&&G.w==="shotgun")SFX.rack()},200);
  for(let i=0;i<8;i++){const dd=[d[0]+(Math.random()-.5)*.14,d[1]+(Math.random()-.5)*.14,d[2]+(Math.random()-.5)*.14],l=Math.hypot(...dd),dn=dd.map(v=>v/l);if(i<3)tracer(o,dn);
   const h=nearestHit(o,dn,30);if(h){const dm=Math.round(14*Math.max(.35,1-h.dist/25)*(h.head?2:1));hurt(h.z,dm,...o.map((v,j)=>v+dn[j]*h.dist))}}return}
 if(id==="super"){trace(o,d);return}
 if(id==="revolver"&&isAlt("revolver")){const T=Math.min(90,surface(o,d).t),h0=nearestHit(o,d,T),dist=h0?h0.dist:T,sp=40;G.shots.push({kind:"bub",x:o[0]+d[0]*.7,y:o[1]-.1+d[1]*.7,z:o[2]+d[2]*.7,vx:d[0]*sp,vy:d[1]*sp,vz:d[2]*sp,life:Math.max(.05,dist/sp),ph:Math.random()*6,r2:.3});bubbleSnd()}else tracer(o,d);
 const hit=nearestHit(o,d,Math.min(90,surface(o,d).t));
 if(hit){const dmg=id==="sniper"?(hit.head?100:50):id==="revolver"?(forced?20:30):damageAt(hit.dist);const q=o.map((v,i)=>v+d[i]*hit.dist);hurt(hit.z,dmg,...q);spark(...q)}
 else impact(o,d,90);
}
function tracer(o,d){const wall=surface(o,d),hit=nearestHit(o,d,wall.t),t=hit?hit.dist:Math.min(wall.t,60),c=Math.cos(G.yaw),s=Math.sin(G.yaw);
 G.beams.push({thin:true,warm:!isCrystal(G.w),pts:[[o[0]+c*.14+d[0]*.9,o[1]-.13+d[1]*.9,o[2]-s*.14+d[2]*.9],o.map((v,i)=>v+d[i]*t)],life:.09})}
function spark(px,py,pz){if(G.w==="revolver"){G.booms.push({x:px,y:py,z:pz,life:.4,k:.3});noise(.3,1500,150,.8)}for(let i=0;i<16;i++)G.parts.push({sp:true,x:px,y:py,z:pz,vx:rnd(-5,5),vy:rnd(-2,6),vz:rnd(-5,5),life:rnd(.12,.35),h:rnd(30,55)})}
/* the crowd outside the ring can be knocked over */
function crowdHit(o,d,max){
 if(G.map!=="arena")return null;let best=null;
 for(const p of SPECTATORS){if(p.kind!=="zombie"||p.down>0)continue;const h=rayTarget([o[0],o[1]-p.y,o[2]],d,{x:p.x,z:p.z,sc:.95,type:"still",wake:1});if(h&&h.dist<max&&(!best||h.dist<best.dist))best={dist:h.dist,p}}
 return best;
}
const knock=p=>{if(p.kind==="zombie"&&!(p.down>0)&&!cfg.lock&&G&&G.practice){cfg.ko=(cfg.ko||0)+1;if(cfg.ko>=20){cfg.lock=true;G.power=5;SFX.chime();SFX.glitch()}save()}p.down=3.5;beep(140,50,.25,"square");SFX.thud()};
/* a shot that missed every target still strikes something: a spectator, a wall or the floor */
function impact(o,d,max){
 const wall=surface(o,d),c=crowdHit(o,d,Math.min(max,wall.t));
 const t=c?c.dist:wall.n?wall.t:null;if(t===null||t>max)return false;
 if(c)knock(c.p);spark(...o.map((v,i)=>v+d[i]*(t-.03)));return true;
}
function throwItem(quick){
 const kind=nadeW;
 if(!G.practice||G.throwT>0||G.step==="welcome"||G.dance||stuck())return;if(!(kind==="ice"?G.ice:G.nade)){SFX.empty();return}if(kind==="ice")G.ice--;else G.nade--;G.throwT=.8;noise(.1,900,300,.35);
 const o=origin(),d=aimDir(),v=grenadeVelocity(quick,d);
 if(kind==="ice")v[1]+=3.4;
 G.shots.push({kind,x:o[0]+d[0]*.3,y:o[1]-.15,z:o[2]+d[2]*.3,vx:v[0],vy:v[1],vz:v[2],life:kind==="grenade"?1:5,hk:gskin(kind)==="hacker",alt:isAlt(kind),clock:kind==="ice"&&isKey("ice"),wh:WATER[Math.random()*7|0]});
}
const grenadeVelocity=(quick,d)=>quick?[Math.sin(G.yaw)*7,-1.5,Math.cos(G.yaw)*7]:[d[0]*12,d[1]*12+2.5,d[2]*12];

/* ---- hits ---- */
const alive=()=>G.targets.filter(z=>z.hp>0);
/* distance along the ray to a target's head sphere or body capsule */
function rayTarget(o,d,z){
 const sc=z.sc,low=z.type==="normal"?(1-z.wake):0,hy=z.hy||1.73*sc-.17*low,oc=[z.x-o[0],hy-o[1],z.z-o[2]],tc=oc[0]*d[0]+oc[1]*d[1]+oc[2]*d[2];
 if(tc>0&&Math.hypot(oc[0]-d[0]*tc,oc[1]-d[1]*tc,oc[2]-d[2]*tc)<(z.hr||.23*sc)*1.7)return{dist:tc,head:true};
 const h2=d[0]*d[0]+d[2]*d[2];
 let t=h2>1e-6?((z.x-o[0])*d[0]+(z.z-o[2])*d[2])/h2:0;if(t<=0)return null;
 const y=o[1]+d[1]*t;let cy=Math.max(.15,Math.min(z.bh||1.42*sc,y));
 t=(z.x-o[0])*d[0]+(cy-o[1])*d[1]+(z.z-o[2])*d[2];
 return t>0&&Math.hypot(o[0]+d[0]*t-z.x,o[1]+d[1]*t-cy,o[2]+d[2]*t-z.z)<.36*sc*(sc>1?1.15:1)*1.6?{dist:t,head:false}:null;
}
function nearestHit(o,d,max){let best=null;for(const z of alive()){const h=rayTarget(o,d,z);if(h&&h.dist<max&&(!best||h.dist<best.dist))best={...h,z}}return best}
function hurt(z,dmg,px,py,pz){
 if(z.hp<=0)return;if(z.duel&&G.duel&&!G.duel.live)return;if(z.frozen>0)dmg=Math.max(1,Math.ceil(dmg/2));{const was=z.hp;z.hp=Math.max(0,z.hp-dmg);if(z.duel&&G.duel)G.duel.dP+=was-z.hp}z.hurt=260;if(!z.awake){z.awake=true;SFX.growl()}beep(160,80,.1,"square");SFX.zhurt();
 G.pops.push({x:px+rnd(-.3,.3),y:py+rnd(0,.35),z:pz,n:dmg,life:1});
 if(!z.hp){z.dead=.001;if(G.fruitKill){z.fruit=true;fruitBurst(z)}else{beep(300,40,1.1,"sawtooth");SFX.zdie(z.type==="king"?.55:1)}}
}
const FRUIT=["melon","orange","apple","banana","grape"];
function fruitBurst(z){SFX.pop();setTimeout(SFX.pop,90);setTimeout(SFX.pop,200);
 noise(.3,1400,200,.8);beep(500,900,.15,"sine");
 for(let i=0,n=z.type==="king"?26:12;i<n;i++)G.fruits.push({kind:FRUIT[(i+Math.random()*5|0)%5],x:z.x+rnd(-.25,.25),y:rnd(.5,1.7)*z.sc,z:z.z+rnd(-.25,.25),vx:rnd(-2.6,2.6),vy:rnd(1,5),vz:rnd(-2.6,2.6),r:rnd(0,6),spin:rnd(-7,7),life:rnd(3,4.2),size:rnd(.16,.27)*(z.type==="king"?1.35:1)});
}
/* the super rifle's blue ray mirrors off floor, ceiling and walls or pillars; a bounced hit is worth more */
/* solid boxes (station hut and train): [x0,x1,z0,z1,height] */
function boxRay(o,d,b){let t0=0,t1=1e9,n=null;const lo=[b[0],0,b[2]],hi=[b[1],b[4],b[3]];
 for(let i=0;i<3;i++){if(Math.abs(d[i])<1e-9){if(o[i]<lo[i]||o[i]>hi[i])return null;continue}
  let a=(lo[i]-o[i])/d[i],c=(hi[i]-o[i])/d[i],sg=-1;if(a>c){[a,c]=[c,a];sg=1}
  if(a>t0){t0=a;n=[0,0,0];n[i]=sg}if(c<t1)t1=c;if(t0>t1)return null}
 return t0>.02&&n?{t:t0,n}:null}
function blockPush(o,r){if(!G||!G.solids)return;for(const b of G.solids){if(o.x>b[0]-r&&o.x<b[1]+r&&o.z>b[2]-r&&o.z<b[3]+r){
  const dl=[o.x-(b[0]-r),b[1]+r-o.x,o.z-(b[2]-r),b[3]+r-o.z],m=Math.min(...dl);
  if(m===dl[0])o.x=b[0]-r;else if(m===dl[1])o.x=b[1]+r;else if(m===dl[2])o.z=b[2]-r;else o.z=b[3]+r}}}
function surface(o,d){
 let best={t:80,n:null};const add=(t,n)=>{if(t>.02&&t<best.t)best={t,n}};
 if(G.solids)for(const b of G.solids){const r=boxRay(o,d,b);if(r)add(r.t,r.n)}
 if(d[1]<0)add(-o[1]/d[1],[0,1,0]);const top=G.map==="arena"?9:6;if(d[1]>0)add((top-o[1])/d[1],[0,-1,0]);
 if(G.map==="arena"){for(const i of[0,2])if(d[i])add(((d[i]>0?WALLS:-WALLS)-o[i])/d[i],i?[0,0,-Math.sign(d[i])]:[-Math.sign(d[i]),0,0])}
 else{const h2=d[0]*d[0]+d[2]*d[2];if(h2>1e-6){const bi=Math.floor(o[0]/TILE),bj=Math.floor(o[2]/TILE);
  for(let i=bi-4;i<=bi+4;i++)for(let j=bj-4;j<=bj+4;j++){const px=(i+.5)*TILE,pz=(j+.5)*TILE,ex=o[0]-px,ez=o[2]-pz,b=(ex*d[0]+ez*d[2])/h2,c=(ex*ex+ez*ez-.81)/h2,q=b*b-c;if(q<0)continue;
   const t=-b-Math.sqrt(q);if(t>.02&&t<best.t)add(t,[(ex+d[0]*t)/.9,0,(ez+d[2]*t)/.9])}}}
 return best;
}
function trace(o,d){
 let p=o,dir=d;const c=Math.cos(G.yaw),s=Math.sin(G.yaw),pts=[[o[0]+c*.14+d[0]*.8,o[1]-.13+d[1]*.8,o[2]-s*.14+d[2]*.8]];
 for(let b=0;b<=3;b++){
  const wall=surface(p,dir),hit=nearestHit(p,dir,wall.t);
  if(hit){const q=p.map((v,i)=>v+dir[i]*hit.dist);pts.push(q);hurt(hit.z,b?25:10,...q);spark(...q);break}
  const c_=crowdHit(p,dir,wall.t);if(c_){const q=p.map((v,i)=>v+dir[i]*c_.dist);pts.push(q);knock(c_.p);spark(...q);break}
  const q=p.map((v,i)=>v+dir[i]*wall.t);pts.push(q);if(!wall.n)break;spark(...q);
  const k=2*(dir[0]*wall.n[0]+dir[1]*wall.n[1]+dir[2]*wall.n[2]);dir=dir.map((v,i)=>v-k*wall.n[i]);p=q.map((v,i)=>v+wall.n[i]*.01);
 }
 G.beams.push({pts,life:.3,warm:!isCrystal(G.w)});
}
function explode(px,py,pz,hack,opt){
 opt=opt||{};const wat=opt.water!==undefined,big=!!opt.big,py2=Math.max(.2,py);
 if(wat){noise(.5,6000,900,1);noise(.9,2500,200,.8,.04);if(ac)tone(320,ac.currentTime,.3,"sine",.4,sg,80)}
 else{noise(.9,1800,80,1);noise(1.4,600,40,.8,.05);if(ac)tone(60,ac.currentTime,.8,"sine",1,sg,25);
  if(big){noise(2.2,900,30,1.4,.1);noise(1.2,3200,100,1.2);noise(.5,8000,500,1,.2);if(ac){tone(38,ac.currentTime,1.6,"sine",1.6,sg,16);tone(110,ac.currentTime+.15,.9,"sawtooth",.5,sg,30)}}}
 if(hack){SFX.glitch();for(let i=0;i<140;i++){const a=rnd(0,6.28),u=rnd(-.6,1),v=rnd(2,11);G.parts.push({dig:1,ch:Math.random()<.5?"0":"1",x:px,y:py2,z:pz,vx:Math.cos(a)*v*(1-Math.abs(u)*.4),vy:u*v+2,vz:Math.sin(a)*v*(1-Math.abs(u)*.4),life:rnd(.8,1.7)})}}
 if(wat){G.booms.push({x:px,y:py2,z:pz,life:.55,h:opt.water});G.booms.push({x:px,y:py2+.3,z:pz,life:.8,k:1.5,h:opt.water})}
 else if(big){for(const[k,l,dy]of[[1.4,.7,0],[2.6,1.1,.4],[4,1.5,.9]])G.booms.push({x:px,y:py2+dy,z:pz,life:l,k,o:1});G.booms.push({x:px,y:py2+1.8,z:pz,life:1.3,k:3,o:1})}
 else{G.booms.push({x:px,y:py2,z:pz,life:.55,g:!!hack});G.booms.push({x:px,y:py2+.3,z:pz,life:.85,k:1.7,g:!!hack})}
 G.rings.push({x:px,z:pz,life:.7});if(big){G.rings.push({x:px,z:pz,life:1.1});G.rings.push({x:px,z:pz,life:1.5})}
 {const dd=Math.hypot(G.px-px,G.pz-pz);if(!wat)G.bflash={t:big?.9:.5,g:!!hack,o:big,k:big?1:Math.max(.25,1-dd/16)};G.shake=Math.max(G.shake,big?1.4:Math.min(1,1.6-dd/8))}
 if(wat){for(let i=0;i<150;i++){const a=rnd(0,6.28),u=rnd(-.2,1),v=rnd(2,10);G.parts.push({x:px,y:py2,z:pz,vx:Math.cos(a)*v*(1-Math.abs(u)*.4),vy:u*v+2,vz:Math.sin(a)*v*(1-Math.abs(u)*.4),life:rnd(.6,1.3),h:opt.water+rnd(-8,8)})}}
 else{
  if(!hack)for(let i=0;i<(big?120:40);i++){const a=rnd(0,6.28),v=rnd(1,big?12:6);G.parts.push({sp:true,x:px,y:py2,z:pz,vx:Math.cos(a)*v,vy:rnd(1,big?16:9),vz:Math.sin(a)*v,life:rnd(.3,big?1.1:.7),h:big?rnd(15,55):rnd(185,215)})}
  for(let i=0;i<(big?260:80);i++){const a=rnd(0,6.28),u=rnd(-.2,1),v=rnd(3,big?24:15);G.parts.push({x:px,y:Math.max(.1,py),z:pz,vx:Math.cos(a)*v*(1-Math.abs(u)*.5),vy:u*v,vz:Math.sin(a)*v*(1-Math.abs(u)*.5),life:rnd(.4,big?1.5:.9),h:big?rnd(5,50):rnd(185,230)})}}
 for(const z of alive())if(Math.hypot(z.x-px,1-py,z.z-pz)<9)hurt(z,50,z.x,1.5*z.sc,z.z);
 if(G.map==="arena")for(const p of SPECTATORS)if(p.kind==="zombie"&&Math.hypot(p.x-px,p.z-pz)<9)knock(p);
 /* rocket jumping: the blast shoves the player away from where it went off */
 const dx=G.px-px,dz=G.pz-pz,h=Math.hypot(dx,dz),dist=Math.hypot(dx,G.y+.8-py,dz);
 if(!stuck()&&dist<6){const k=1-dist/6;if(h>.05){G.vx+=dx/h*14*k;G.vz+=dz/h*14*k}G.vy=Math.max(G.vy,0)+4+5*k;G.y=Math.max(G.y,.02);G.jumps=1;G.slide=0}
}

function stabStrike(){
 const d=[Math.sin(G.yaw),Math.cos(G.yaw)];
 for(const z of alive()){const dx=z.x-G.px,dz=z.z-G.pz,dist=Math.hypot(dx,dz)||1;if(dist>2.7+(z.sc-1)||(dx*d[0]+dz*d[1])/dist<.5)continue;
  /* from behind: the zombie is facing away from you */
  const back=(Math.sin(z.head)*-dx+Math.cos(z.head)*-dz)/dist<-.3,y=1.4*z.sc;
  G.fruitKill=G.w==="katana"||meleeW==="katana";hurt(z,back?z.hp:(G.w==="shovel"||G.pkat&&meleeW==="shovel"?35:20),z.x,y,z.z);G.fruitKill=false;if(z.hp>0){z.kb=[dx/dist*20.8,dz/dist*20.8];z.kind=null;z.atk=0;z.rest=Math.max(z.rest||0,.7)}spark(z.x-dx/dist*.3,y,z.z-dz/dist*.3);noise(.15,900,120,.9);SFX.slice();break}
}
function shatter(px,py,pz,direct,hk,fish,clk){
 if(clk){G.clocks=G.clocks||[];G.clocks.push({x:px,z:pz,t:5,k:0,n:0});if(ac){tone(1500,ac.currentTime,.3,"sine",.3,sg,1200);noise(.15,3000,800,.4)}for(const z of alive())if(z===direct||Math.hypot(z.x-px,z.z-pz)<2.2)z.frozen=5;if(G.ghost<=0&&!G.held&&!G.thrown&&Math.hypot(G.px-px,G.pz-pz)<2.2){G.iced=5;G.dance=null;G.slide=0;G.vx=G.vz=0;G.burst=0;G.reload=-1;G.punch=0;mouseDown=aimDown=false}return}
 if(hk){SFX.glitch();for(let i=0;i<70;i++){const a=rnd(0,6.28),v=rnd(2,7);G.parts.push({dig:1,ch:Math.random()<.5?"0":"1",x:px,y:Math.max(.2,py),z:pz,vx:Math.cos(a)*v,vy:rnd(0,6),vz:Math.sin(a)*v,life:rnd(.7,1.4)})}}
 if(fish&&direct){for(let i=0;i<4;i++)setTimeout(()=>{if(G){SFX.bite();G.pops.push({x:direct.x+rnd(-.2,.2),y:1.3*(direct.sc||1)+rnd(0,.3),z:direct.z,n:"🐟",life:.8})}},i*220)}
 noise(.35,7000,2500,.9);if(ac)tone(1800,ac.currentTime,.4,"sine",.3,sg,500);
 for(let i=0;i<34;i++)G.parts.push({x:px,y:py,z:pz,vx:rnd(-4,4),vy:rnd(0,6),vz:rnd(-4,4),life:rnd(.3,.8),h:rnd(185,205)});
 for(const z of alive())if(z===direct||Math.hypot(z.x-px,z.z-pz)<1.6)z.frozen=5;
 if(G.ghost<=0&&!G.held&&!G.thrown&&Math.hypot(G.px-px,G.pz-pz)<1.6&&Math.abs(G.y+.9-py)<2){G.iced=5;G.dance=null;G.slide=0;G.vx=G.vz=0;G.burst=0;G.reload=-1;G.punch=0;mouseDown=aimDown=false}
 if(G.map==="arena")for(const p of SPECTATORS)if(Math.hypot(p.x-px,p.z-pz)<1.8)p.frozen=5;
}
/* ---- simulation ---- */
 /* ---- zombies ---- */
function parry(z){
 G.parryT=.35;SFX.clang();G.shake=Math.max(G.shake,.3);const a=[Math.sin(G.yaw),Math.cos(G.yaw)];
 for(let i=0;i<14;i++)G.parts.push({sp:true,x:G.px+a[0]*.9,y:1.3,z:G.pz+a[1]*.9,vx:rnd(-5,5),vy:rnd(-2,5),vz:rnd(-5,5),life:rnd(.15,.4),h:rnd(180,200)});
 if(!z)z=alive().filter(q=>q.kind).sort((p,q)=>Math.hypot(p.x-G.px,p.z-G.pz)-Math.hypot(q.x-G.px,q.z-G.pz))[0];
 if(!z||z.hp<=0)return;const dx=z.x-G.px,dz=z.z-G.pz,d=Math.hypot(dx,dz)||1;
 z.kind=null;z.atk=0;z.rest=2;z.x+=dx/d*2.4;z.z+=dz/d*2.4;hurt(z,25,z.x,1.4*z.sc,z.z)
}
function damage(n,z){if(G.guard&&G.hp>0&&G.ghost<=0){parry(z);return}if(G.ghost>0||!G.hp)return;if(G.iced>0)n=Math.ceil(n/2);n=shieldSoak(n);if(n<=0)return;{const was=G.hp;G.hp=Math.max(0,G.hp-n);if(G.duel)G.duel.dO+=was-G.hp}G.ouch=.6;SFX.bite()}
function release(){const h=G.held;if(!h)return;G.held=null;G.y=Math.max(G.y,.02);G.vy=0;h.z.rest=1.4;h.z.atk=0;h.z.kind=null}
function updateTargets(dt,s){
 const ghost=G.ghost>0;
 for(const z of G.targets){z.hurt=Math.max(0,z.hurt-dt);z.rest=Math.max(0,z.rest-s);z.moving=false;
  const dx=G.px-z.x,dz=G.pz-z.z,d=Math.hypot(dx,dz)||1;
  if(z.duel||z.boss)continue;
  if(z.hp<=0){if(G.held&&G.held.z===z)release();const was=z.dead;z.dead+=s;
   
   if(z.dead>3.6&&G.step==="zombie")setStep("done");
   if(G.practice&&G.map!=="rail"&&z.dead>5)Object.assign(z,target(z.type,z.hx,z.hz));continue}
  if(z.frozen>0){z.frozen-=s;z.kind=null;z.atk=0;if(G.held&&G.held.z===z)release();continue}
  if(!z.awake&&!ghost&&d<2){z.awake=true;SFX.growl()}
  z.wake=Math.max(0,Math.min(1,z.wake+(z.awake?s*2.2:-s*2)));
  if(G.held&&G.held.z===z){z.head=Math.atan2(dx,dz);continue}
  if(z.type==="stone"){const nx=z.hx+Math.sin(G.clock*.5+z.hz)*2;z.head=Math.cos(G.clock*.5+z.hz)>0?Math.PI/2:-Math.PI/2;z.walk+=s*3;z.x=nx;continue}
  if(!z.awake||z.wake<.9){z.atk=0;z.kind=null;continue}
  if(ghost&&z.kind){z.kind=null;z.atk=0}
  z.head=Math.atan2(dx,dz);
  if(z.kv!==undefined){z.kv-=22*s;z.ky=(z.ky||0)+z.kv*s;if(z.ky<=0){z.ky=0;z.kv=undefined;G.rings.push({x:z.x,z:z.z,life:.4})}}
  if(z.kb){z.x+=z.kb[0]*s;z.z+=z.kb[1]*s;const dc=Math.exp(-s/.12);z.kb[0]*=dc;z.kb[1]*=dc;if(G.map==="arena"&&!G.duel){const L_=RING-.5;z.x=Math.max(-L_,Math.min(L_,z.x));z.z=Math.max(-L_,Math.min(L_,z.z))}if(Math.hypot(z.kb[0],z.kb[1])<.8)z.kb=null}
  const rooted=z.type==="still",reach=1.55+(z.sc-1)*1.1,speed=z.type==="king"?3.4:z.type==="walker"?2.4:4.4;
  if(!ghost&&z.type==="king"&&!z.kind&&z.rest===0&&!G.held&&!G.thrown&&d>4&&d<10&&Math.random()<s*.7){z.kind="leap";z.atk=0;z.sx=z.x;z.sz=z.z;z.lx=G.px-dx/d*1.1;z.lz=G.pz-dz/d*1.1;SFX.growl()}
  if(z.kind==="leap"){z.atk+=s;const q=Math.max(0,Math.min(1,(z.atk-.45)/.55));z.x=z.sx+(z.lx-z.sx)*q;z.z=z.sz+(z.lz-z.sz)*q;z.jy=Math.sin(q*Math.PI)*2.8;
   if(z.atk>=1){z.jy=0;z.kind=null;z.atk=0;z.rest=1.5;G.rings.push({x:z.x,z:z.z,life:.7});G.shake=.7;noise(.5,300,40,.9);
    if(Math.hypot(G.px-z.x,G.pz-z.z)<2.4&&G.y<1.3&&!G.held&&!G.thrown){if(G.guard){parry(z);z.kind=null}else G.held={z,t:0,kind:"throw"};G.dance=null;G.iced=0;G.slide=0;G.burst=0;G.reload=-1;G.punch=0;G.ads=0}}
   continue}
  if(!z.kind&&!rooted&&d>reach-.3){z.x+=dx/d*speed*s;z.z+=dz/d*speed*s;z.moving=true;const was=z.walk;z.walk+=s*(z.type==="walker"?8:z.type==="king"?7:11);if(Math.floor(was/Math.PI)!==Math.floor(z.walk/Math.PI)&&d<16)SFX.zstep(d);if(z.type==="king"&&Math.floor(was/Math.PI)!==Math.floor(z.walk/Math.PI))beep(70,35,.18,"sine");if(Math.random()<s*.3)SFX.growl(z.type==="king"?.55:.85+Math.random()*.4,Math.max(.15,1-d/20))}
  if(!ghost&&!z.kind&&z.rest===0&&!G.held&&!G.thrown&&d<reach){z.kind=z.type==="king"?(Math.random()<.45?"pound":"throw"):z.type!=="walker"&&Math.random()<.35?"grab":"swipe";z.atk=0;SFX.growl(z.type==="king"?.5:1.1,1)}
  if(z.kind){const was=z.atk;z.atk+=s;
   if(z.kind==="pound"){if(was<.7&&z.atk>=.7){G.rings.push({x:z.x,z:z.z,life:.7});noise(.7,300,40,1);if(ac)tone(50,ac.currentTime,.6,"sine",1,sg,25);G.shake=1;if(d<5.5&&G.y<.5)damage(z.type==="king"?30:15,z)}}
   else if(was<.55&&z.atk>=.55&&d<reach+.15&&G.y<1&&!G.held&&!G.thrown){
    if(z.kind==="swipe"){damage(z.type==="king"?30:12,z);noise(.15,1200,200,.7)}else if(G.guard){parry(z)}else{G.held={z,t:0,kind:z.kind};G.dance=null;G.iced=0;G.slide=0;G.burst=0;G.reload=-1;G.punch=0;G.ads=0}}
   if(z.atk>1.2){z.kind=null;z.atk=0;z.rest=.35}}
 }
 /* keep bodies apart, and inside the ring */
 const live=alive();
 for(let i=0;i<live.length;i++)for(let j=i+1;j<live.length;j++){const a=live[i],b=live[j],dx=b.x-a.x,dz=b.z-a.z,d=Math.hypot(dx,dz)||.01,min=.45*(a.sc+b.sc);
  if(d<min){const push=(min-d)/2;a.x-=dx/d*push;a.z-=dz/d*push;b.x+=dx/d*push;b.z+=dz/d*push}}
 if(G.map==="arena"&&!G.duel){const R_=RING-.4;for(const z of live){z.x=Math.max(-R_,Math.min(R_,z.x));z.z=Math.max(-R_,Math.min(R_,z.z))}}
}
/* caught: lifted to the zombie's face, then bitten, or thrown 5 m by the king */
function updateHeld(s){
 const h=G.held;
 if(h){const z=h.z;h.t+=s;let dx=G.px-z.x,dz=G.pz-z.z;const d=Math.hypot(dx,dz)||1;dx/=d;dz/=d;
  const hold=z.hd||.8*z.sc,k=Math.min(1,h.t*5);G.px=z.x+dx*(d+(hold-d)*k);G.pz=z.z+dz*(d+(hold-d)*k);G.y=(z.lift!==undefined?z.lift:z.type==="king"?1.05:.3)*Math.min(1,h.t*3);
  const turn=Math.atan2(-dx,-dz),diff=Math.atan2(Math.sin(turn-G.yaw),Math.cos(turn-G.yaw));G.yaw+=diff*Math.min(1,s*10);G.pitch+=(Math.atan2((z.lift!==undefined?z.lift*.9:1.68*z.sc)-eye(),hold)-G.pitch)*Math.min(1,s*9);
  if(h.kind==="grab"){if(!h.done&&h.t>.75){h.done=true;damage(z.type==="king"?50:12)}if(h.t>1.25)release()}
  else if(h.t>.9){G.held=null;z.rest=2;z.kind=null;z.atk=0;damage(z.gdmg||(z.type==="king"?30:20));noise(.35,900,150,.9);
   let vx=dx,vz=dz;const R_=RING-.35;
   if(G.map==="arena"&&(Math.abs(G.px+vx*5)>R_||Math.abs(G.pz+vz*5)>R_)){const l=Math.hypot(G.px,G.pz)||1;vx=-G.px/l;vz=-G.pz/l;if(l<1){vx=1;vz=0}}
   G.thrown={x:G.px,z:G.pz,vx,vz,y:G.y,t:0,far:z.tr}}}
 const f=G.thrown;
 if(f){f.t+=s;const q=Math.min(1,f.t/.8);G.px=f.x+f.vx*(f.far||5)*q;G.pz=f.z+f.vz*(f.far||5)*q;
  if(G.map==="arena"&&!G.duel){const R_=RING-.35;G.px=Math.max(-R_,Math.min(R_,G.px));G.pz=Math.max(-R_,Math.min(R_,G.pz))}
  G.y=Math.max(0,f.y*(1-q)+Math.sin(q*Math.PI)*(f.far?f.far*.16:1.3));G.pitch+=(0-G.pitch)*Math.min(1,s*3);
  if(q>=1){G.thrown=null;G.y=0;G.vy=0;G.jumps=0;noise(.2,500,100,.8)}}
}
function die(){
 G.ghost=10;G.held=G.thrown=null;G.dance=null;G.iced=0;G.y=0;G.vy=G.vx=G.vz=0;G.slide=0;G.burst=0;G.reload=-1;G.punch=0;G.ads=0;mouseDown=aimDown=false;G.pitch=-.12;
 /* the soul drifts clear of whatever did it */
 const near=alive().map(z=>[Math.hypot(G.px-z.x,G.pz-z.z),z]).sort((a,b)=>a[0]-b[0])[0];
 if(near&&near[0]<3){const[d,z]=near;const k=(3.5-d)/(d||1);G.px+=(G.px-z.x)*k;G.pz+=(G.pz-z.z)*k;G.yaw=Math.atan2(z.x-G.px,z.z-G.pz);
  if(G.map==="arena"&&!G.duel){const R_=RING-.35;G.px=Math.max(-R_,Math.min(R_,G.px));G.pz=Math.max(-R_,Math.min(R_,G.pz))}}
 G.pitch=-.28;
 for(const z of G.targets){z.kind=null;z.atk=0}
 beep(900,200,.9,"sine");noise(.8,2000,200,.4);SFX.scream();
}
function revive(){
 G.ghost=0;G.hp=100;G.note=2.5;if(G.map!=="rail")G.nade=1;beep(300,1200,.5,"sine");SFX.chime();
 /* everyone goes back to where they started, so nothing is waiting on top of you */
 for(const z of G.targets){if(z.hp<=0)continue;if(G.practice){z.x=z.hx;z.z=z.hz;z.awake=z.type!=="normal"&&z.type!=="king";z.wake=0}
  else{z.x=G.px+Math.sin(G.yaw)*7;z.z=G.pz+Math.cos(G.yaw)*7}z.kind=null;z.atk=0}
}
function update(dt){
 const s=dt/1000;G.t+=s;G.clock+=s;if(G.shieldGone){G.shieldT=(G.shieldT||0)+s;if(G.shieldT>=20){G.shieldGone=false;G.shieldT=0;G.shieldHp=100;SFX.chime();G.pops.push({x:G.px,y:eye(),z:G.pz,n:"🛡 OK",life:1.2})}}else G.shieldT=0;if(G.sAnim>0)G.sAnim-=s;if(G.eat)foodTick(s);if(G.clocks){for(const c of G.clocks){c.t-=s;c.k+=s;const n=Math.floor(c.k/.5);if(n!==c.n){c.n=n;if(ac){tone(n%2?1300:980,ac.currentTime,.07,"square",.2,sg,n%2?1100:800);noise(.03,3500,1500,.3)}}}G.clocks=G.clocks.filter(c=>c.t>0)}if(G.pull>0)G.pull-=s;if(G.eqT>0)G.eqT-=s;if(G.foodCd>0)G.foodCd-=s;if(G.inspect>0)G.inspect-=s;if(G.shieldHp===undefined)G.shieldHp=cfg.shield?100:0;G.shieldHit=Math.max(0,(G.shieldHit||0)-s);G.switchCd=Math.max(0,(G.switchCd||0)-s);G.cool-=dt;G.drawT+=s;{const k0=G.kout;G.kout=Math.max(0,G.kout-s);}G.shake=Math.max(0,G.shake-s*1.5);G.flash-=dt;G.recoil=Math.max(0,G.recoil-s*9);G.slide=Math.max(0,G.slide-s);G.slideCd=Math.max(0,G.slideCd-s);G.throwT=Math.max(0,G.throwT-s);
 for(const p of SPECTATORS){p.down=Math.max(0,p.down-s);p.frozen=Math.max(0,p.frozen-s);if(p.cheer>0)p.cheer-=s}
 if(G.stab>0){G.stab=Math.max(0,G.stab-s);if(!G.stabHit&&G.stab<.35){G.stabHit=true;stabStrike()}}
 if(G.raise>0){G.raise-=s;if(G.raise<=0){G.raise=0;G.raiseCd=5}}else G.raiseCd=Math.max(0,(G.raiseCd||0)-s);
 G.guard=G.w==="katana"&&G.raise>0&&G.stab<=0&&G.ghost<=0&&!G.held&&!G.thrown&&G.iced<=0&&!G.dance;G.gt=Math.max(0,Math.min(1,(G.gt||0)+(G.guard?s:-s)*8));G.parryT=Math.max(0,(G.parryT||0)-s);if(G.bflash)G.bflash.t-=s;
 G.power=Math.max(0,(G.power||0)-s);G.pump=Math.max(0,(G.pump||0)-s);
 const zoom=aimDown&&armed()&&G.reload<0&&["rifle","sniper","super","rpg"].includes(G.w)&&!(G.w==="super"&&isAlt("super"));G.ads=Math.max(0,Math.min(1,G.ads+(zoom?s:-s)*(G.w==="sniper"||G.w==="super"?3.2:7)));
 if(cfg.lock&&!cfg.autoOff&&G.practice&&G.ads>.5&&G.ghost<=0&&!G.held&&!G.thrown&&!(G.iced>0)){const o=origin(),d=aimDir();let best=null,bs=1e9;
  for(const z of alive()){const hy=1.73*z.sc-.17*(z.type==="normal"?1-z.wake:0),dx=z.x-o[0],dy=hy-o[1],dz=z.z-o[2],Ln=Math.hypot(dx,dy,dz);if(Ln<.5)continue;const cs=(dx*d[0]+dy*d[1]+dz*d[2])/Ln;if(cs<.5)continue;if(1-cs<bs){bs=1-cs;best={dx,dy,dz,Ln}}}
  if(best){const ty=Math.atan2(best.dx,best.dz),tp=Math.asin(best.dy/best.Ln),dyw=((ty-G.yaw+Math.PI*3)%(Math.PI*2))-Math.PI,kk=Math.min(1,s*14);G.yaw+=dyw*kk;G.pitch+=(tp-G.pitch)*kk;if(G.ads>.9&&Math.abs(dyw)<.05&&Math.abs(tp-G.pitch)<.05&&GUNS[G.w]&&GUNS[G.w].mag)shoot()}}
 if(G.step==="intro"){G.pitch=G.t<3.2?-.55:-.55*Math.max(0,1-(G.t-3.2)/1.1);if(G.t>4.5)setStep("welcome");return}
 if(G.step==="welcome"&&G.t>2.6)setStep("move");
 const free=G.step!=="welcome"&&!G.held&&!G.thrown&&!(G.iced>0)&&!(G.duel&&G.duel.lock);G.iced=Math.max(0,G.iced-s);
 if(G.dance){G.beat-=s;if(G.beat<=0){const n=Math.floor(G.clock*4)%8,f=[523,659,784,659,587,740,880,740][n];G.beat=G.dance==="ninja"?.17:G.dance==="possessed"?.11:.3;beep(G.dance==="possessed"?rnd(90,400):f,G.dance==="possessed"?60:f,.1,"triangle")}}G.spin=Math.max(0,G.spin-s);
 G.yaw+=(!!keys.ArrowRight-!!keys.ArrowLeft)*s*1.9;G.pitch=Math.max(-1.48,Math.min(1.48,G.pitch+(!!keys.ArrowUp-!!keys.ArrowDown)*s*1.3));
 const f=free?!!keys.KeyW-!!keys.KeyS:0,r=free?!!keys.KeyD-!!keys.KeyA:0,n=Math.hypot(f,r);G.moving=n>0;
 if(!free){G.slide=0;G.vx=G.vz=0}
 const run=G.moving&&G.slide<=0&&(keys.ShiftLeft||keys.ShiftRight)&&!G.tired&&G.stamina>0;
 G.stamina=Math.max(0,Math.min(1,G.stamina+(run?-.35:.28)*s));if(G.stamina===0)G.tired=true;if(G.stamina>.3)G.tired=false;
 const ox=G.px,oz=G.pz;
 if(n&&G.slide<=0){const c=Math.cos(G.yaw),si=Math.sin(G.yaw);G.dx=(si*f+c*r)/n;G.dz=(c*f-si*r)/n;const v=(run?7.4:4.2)*(G.ghost>0?1.4:1)*(G.w==="fists"||G.w==="shuriken"?1.4:1)*s;G.px+=G.dx*v;G.pz+=G.dz*v;G.bob+=s*(run?13:9);G.sa=(G.sa||0)+v;if(G.y<=0&&G.sa>(run?2.3:1.6)){G.sa=0;SFX.step(run)}}
 if(G.slide>0){const v=(4+9*G.slide/.7)*s;G.px+=G.dx*v;G.pz+=G.dz*v}
 G.px+=G.vx*s;G.pz+=G.vz*s;if(G.solids&&G.y<2.9){const q={x:G.px,z:G.pz};blockPush(q,.45);G.px=q.x;G.pz=q.z}const drag=Math.exp(-(G.y>0?.6:7)*s);G.vx*=drag;G.vz*=drag;
 G.gh=terr(G.px,G.pz);if(G.y>0||G.vy>0){G.vy-=13*s;G.y=Math.max(0,G.y+G.vy*s);if(G.y===0){G.vy=0;G.jumps=0;G.airPunch=false;SFX.land()}}
 if(G.map==="arena"&&!G.duel){const L=RING-.35;G.px=Math.max(-L,Math.min(L,G.px));G.pz=Math.max(-L,Math.min(L,G.pz))}
 G.walked+=Math.hypot(G.px-ox,G.pz-oz);
 {const sn=Math.sin(G.yaw),cs=Math.cos(G.yaw),vx_=(G.px-ox)/s,vz_=(G.pz-oz)/s;G.vF=vx_*sn+vz_*cs;G.vR=vx_*cs-vz_*sn;const k_=1-Math.exp(-s/.1);G.lgF=(G.lgF||0)+(G.vF-(G.lgF||0))*k_;G.lgR=(G.lgR||0)+(G.vR-(G.lgR||0))*k_}
 if(G.map==="rail")railUpdate(s);else{G.hookCd=Math.max(0,(G.hookCd||0)-s);hookStep(s,0)}
 if(G.robot&&Math.hypot(G.robot.x-G.px,G.robot.z-G.pz)<4&&Math.random()<s*1.2)beep(800+Math.random()*700,800+Math.random()*700,.05,"sine");
 G.mn=(G.mn||0)-s;if(G.mn<=0){G.mn=.8+Math.random()*1.6;const zs=alive().filter(q=>q.awake&&!q.kind);if(zs.length){const q=zs[Math.random()*zs.length|0];SFX.growl(q.type==="king"?.55:.8+Math.random()*.5,Math.max(.12,1-Math.hypot(q.x-G.px,q.z-G.pz)/22))}else if(G.map==="arena"&&Math.random()<.5)SFX.growl(.8+Math.random()*.4,.18)}
 if(G.practice&&G.map!=="rail"&&G.ice<5){G.iceT+=s;if(G.iceT>=30){G.iceT=0;G.ice++;SFX.chime()}}
 G.hb=(G.hb||0)-s;if(G.hp>0&&G.hp<30&&G.ghost<=0&&G.hb<=0){G.hb=.8;SFX.heart()}
 G.br=(G.br||0)-s;if(G.tired&&G.br<=0){G.br=.9;SFX.breath()}

 if(G.step==="move"&&G.walked>4){G.pickup={x:G.px+Math.sin(G.yaw)*6,z:G.pz+Math.cos(G.yaw)*6};setStep("fetch")}
 if(G.step==="fetch"&&Math.hypot(G.pickup.x-G.px,G.pickup.z-G.pz)<1.3){G.pickup=null;G.hasGun=true;G.drawT=0;SFX.rack();setStep("shoot")}

 /* weapons */
 if(mouseDown&&armed()&&GUNS[G.w].auto)shoot();
 if(G.burst>0){G.burstT-=s;if(G.burstT<=0){shoot(true);G.burst--;G.burstT=.2;if(G.ammo.revolver.mag<=0)G.burst=0}}
 if(G.punch>0){G.punch=Math.max(0,G.punch-s);
  if(!G.punchHit&&G.punch<.22){G.punchHit=true;const d=G.pkat?(stabStrike(),[0,0,0]):[Math.sin(G.yaw),0,Math.cos(G.yaw)];
   for(const z of G.pkat?[]:alive()){const dx=z.x-G.px,dz=z.z-G.pz,dist=Math.hypot(dx,dz);if(dist<2.3+(z.sc-1)&&(dx*d[0]+dz*d[2])/dist>.7){hurt(z,G.w==="fists"&&boxing()&&G.bxK>=2?30:20,z.x,1.45*z.sc,z.z);noise(.1,700,150,.8);SFX.thud();if(G.w==="fists"&&boxing()&&z.hp>0){if(G.bxK>=2){z.kv=21;z.ky=.02;z.kb=null;z.kind=null;z.atk=0;z.rest=Math.max(z.rest||0,2.3)}else{z.kb=[dx/dist*83,dz/dist*83];z.kind=null;z.atk=0;z.rest=Math.max(z.rest||0,.9)}G.shake=Math.max(G.shake,.4)}break}}}}
 const a=G.ammo[G.w],S_=GUNS[G.w];
 if(armed()&&S_.mag&&a.mag===0&&G.reload<0&&G.burst===0&&G.punch===0&&!(G.spin>0)){
  if(G.boltDelay>0)G.boltDelay-=s;else if(a.res<=0){a.res=S_.res}else if(G.cool<=0||G.w==="rifle")startReload()}
 if(G.reload>=0){G.reload+=s;if(G.w==="shotgun")shellStep(s);
  const shell=()=>{if(isAlt("revolver"))return;const[cx,cy]=G.cylScr||[W*.55,H*.7];beep(1900,900,.05,"square");G.casings.push({x:cx,y:cy,vx:rnd(-160,80),vy:rnd(-200,-60),r:rnd(0,6),life:.8})},seat=()=>beep(700,1300,.05,"square");
  const cues=G.w==="shotgun"?[]:G.w==="rifle"?[[.4,SFX.magOut],[2.05,SFX.magIn],[2.5,SFX.rack]]:G.w==="rpg"?[[.25,SFX.magIn],[.42,SFX.rack]]:G.w==="sniper"?[[.3,SFX.rack]]:G.w==="revolver"?[...[0,1,2,3,4,5].map(i=>[.33+i/6,shell]),...[0,1,2,3,4,5].map(i=>[1.38+i*.158,seat]),[2.3,SFX.magIn]]:[];
  cues.forEach(([at_,play],i)=>{if(G.reload>at_&&!(G.cue>>i&1)){G.cue|=1<<i;play()}});
  if(G.reload>=S_.reload){finishReload();
   if(G.step==="shoot"){G.targets=[target("walker",G.px+Math.sin(G.yaw)*7,G.pz+Math.cos(G.yaw)*7)];setStep("zombie")}}}

 /* rockets and grenades */
 for(const p of G.shots){p.life-=s;
  if(p.kind==="bub"){p.x+=p.vx*s;p.y+=p.vy*s+Math.sin(G.clock*9+p.ph)*.01;p.z+=p.vz*s;p.r2=Math.min(1,(p.r2||.2)+s*3);if(p.life<=0){for(let i=0;i<10;i++)G.parts.push({x:p.x,y:p.y,z:p.z,vx:rnd(-2,2),vy:rnd(-1,3),vz:rnd(-2,2),life:rnd(.2,.5),h:rnd(170,320)});if(ac)noise(.08,6000,3000,.4)}continue}
  if(p.kind==="star"){const len=Math.hypot(p.vx,p.vy,p.vz)*s,d=[p.vx,p.vy,p.vz].map(v=>v*s/len),o=[p.x,p.y,p.z],hit=nearestHit(o,d,len);
   if(hit){const q=o.map((v,i)=>v+d[i]*hit.dist);hurt(hit.z,p.dmg||10,...q);spark(...q);p.life=0}else if(impact(o,d,len))p.life=0;else{p.x+=p.vx*s;p.y+=p.vy*s;p.z+=p.vz*s;p.vy-=.5*s}
   continue}
  if(p.kind==="mag"){p.vy-=12*s;p.x+=p.vx*s;p.y+=p.vy*s;p.z+=p.vz*s;p.r+=s*11;if(p.y<.08){p.y=.08;if(p.vy<-1)beep(400,200,.07,"square");p.vy=-p.vy*.3;p.vx*=.5;p.vz*=.5;p.r=1.57}continue}
  if(p.kind==="ice"){const len=Math.hypot(p.vx,p.vy,p.vz)*s,d=[p.vx,p.vy,p.vz].map(v=>v*s/len),hit=nearestHit([p.x,p.y,p.z],d,len+.1);
   p.vy-=12*s;p.x+=p.vx*s;p.y+=p.vy*s;p.z+=p.vz*s;const out=G.map==="arena"&&(Math.abs(p.x)>RING+4.8||Math.abs(p.z)>RING+4.8);
   if(hit||p.y<.08||out){p.life=0;shatter(p.x,Math.max(.1,p.y),p.z,hit&&hit.z,p.hk,p.alt,p.clock)}continue}
  if(p.kind==="rocket"){const len=Math.hypot(p.vx,p.vy,p.vz)*s,d=[p.vx,p.vy,p.vz].map(v=>v*s/len),o=[p.x,p.y,p.z],hit=nearestHit(o,d,len);
   let k=hit?hit.dist/len:1,boom=!!hit;if(!hit){const w=surface(o,d);if(w.n&&w.t<=len){k=w.t/len;boom=true}}
   if(!boom)for(const z of alive())if(Math.hypot(z.x-p.x,1.1*z.sc-p.y,z.z-p.z)<1.3*z.sc)boom=true;
   p.x+=p.vx*s*k;p.y+=p.vy*s*k;p.z+=p.vz*s*k;if(boom||p.life<=0){p.life=0;explode(p.x,p.y,p.z,p.hk,p.alt?{big:true}:null)}
   else if(p.hk)G.parts.push({dig:1,ch:Math.random()<.5?"0":"1",x:p.x,y:p.y,z:p.z,vx:rnd(-.5,.5),vy:rnd(-.2,.6),vz:rnd(-.5,.5),life:.6});else G.parts.push({x:p.x,y:p.y,z:p.z,vx:rnd(-.3,.3),vy:rnd(-.3,.3),vz:rnd(-.3,.3),life:.3,h:195})}
  else{p.vy-=12*s;p.x+=p.vx*s;p.y+=p.vy*s;p.z+=p.vz*s;
   if(p.y<.07){p.y=.07;if(p.vy<-1)noise(.05,1800,500,.3);p.vy=-p.vy*.35;p.vx*=.65;p.vz*=.65}
   if(G.map==="arena")for(const k of["x","z"])if(Math.abs(p[k])>WALLS){p[k]=Math.sign(p[k])*WALLS;p["v"+k]*=-.4}
   if(Math.floor(p.life*4)!==Math.floor((p.life+s)*4))SFX.tick();
   if(p.life<=0)explode(p.x,p.y,p.z,p.hk,p.alt?{water:p.wh}:null)}}
 G.shots=G.shots.filter(p=>p.life>0);

 /* targets */
 G.ouch=Math.max(0,G.ouch-s);G.note=Math.max(0,G.note-s);
 updateTargets(dt,s);
 if(!G.duel)for(const z of G.targets)if(z.ai)aiStep(z,s,G.ghost<=0);
 if(G.boss)bossUpdate(s);
 updateHeld(s);
 if(G.duel)duelUpdate(s);
 else if(G.ghost>0){G.ghost-=s;if(G.ghost<=0)revive()}
 else if(!G.hp)die();
 for(const[list,life]of[[G.pops,.7],[G.bits,0],[G.parts,0],[G.beams,0],[G.booms,0],[G.casings,0]])for(const p of list)if(list!==G.parts&&list!==G.casings){p.life-=s;if(list===G.pops)p.y+=s*life;if(list===G.bits)p.y+=p.v*s}
 for(const p of G.parts){p.life-=s;p.vy-=(p.dig?1.5:9)*s;p.x+=p.vx*s;p.y=Math.max(.02,p.y+p.vy*s);p.z+=p.vz*s}
 for(const p of G.casings){p.life-=s;p.vy+=900*s;p.x+=p.vx*s;p.y+=p.vy*s;p.r+=s*12}
 for(const r of G.rings)r.life-=s;G.rings=G.rings.filter(r=>r.life>0);
 for(const p of G.fruits){p.life-=s;p.vy-=10*s;p.x+=p.vx*s;p.y+=p.vy*s;p.z+=p.vz*s;p.r+=p.spin*s;if(p.y<p.size*.7){p.y=p.size*.7;p.vy=Math.abs(p.vy)*.4;p.vx*=.75;p.vz*=.75;p.spin*=.7}}
 G.fruits=G.fruits.filter(p=>p.life>0);
 for(const k of["pops","bits","parts","beams","booms","casings"])G[k]=G[k].filter(p=>p.life>0);

 if(G.step==="done"){
  G.nextFw-=s;
  if(G.nextFw<=0&&G.t<4){G.nextFw=.28;const h=rnd(0,360),cx=rnd(W*.12,W*.88),cy=rnd(H*.15,H*.55);
   for(let i=0;i<60;i++){const a2=rnd(0,7),v=rnd(40,260);G.fw.push({x:cx,y:cy,vx:Math.cos(a2)*v,vy:Math.sin(a2)*v,life:1.3,h})}beep(rnd(500,900),80,.4,"triangle")}
  for(const p of G.fw){p.life-=s;p.x+=p.vx*s;p.y+=p.vy*s;p.vy+=120*s;p.vx*=1-s}
  G.fw=G.fw.filter(p=>p.life>0);
  if(G.t>5.5)go("menu");
 }
}
const LINE={welcome:"g0",move:"g1",fetch:"g2",shoot:"g3",zombie:"g4",done:"g5"};
/* round kitten paw; beans=true turns the pink pads to the player. coat = [fur, shade, stripes, paw tip, pads] */
const COATS={tabby:["#b59a7c","#7d654e","#4a392d","#c9b298","#e58f9a"],orange:["#ffcf96","#f0a45c","#e07f2e","#fff1df","#ff9db5"],black:["#3a3a44","#17171c",null,"#3a3a44","#8d6b78"],
 white:["#fffdf9","#dcd6d2",null,"#fffdf9","#ff9db5"],tuxedo:["#2c2c34","#141418",null,"#fffdf9","#ff9db5"],calico:["#fffaf2","#e2d6c8",null,"#fffaf2","#ff9db5"]};
const hash=i=>{const v=Math.sin(i*12.9898)*43758.5453;return v-Math.floor(v)};
function paw(px,py,s,lean,beans,x_=x,len=1600){
 const c=COATS[cfg.coat]||COATS.orange,x=x_;
 x.save();x.translate(px,py);x.rotate(lean);x.scale(s,s);x.lineCap="round";
 const fur=(a,b)=>{const g=x.createRadialGradient(-14,-10,8,0,40,190);g.addColorStop(0,a);g.addColorStop(.5,a);g.addColorStop(1,b);return g};
 /* forearm: narrow wrist, thicker towards the elbow, with soft tufts along both edges */
 const arm=new Path2D(`M-46 20C-54 90 -52 130 -66 230C-80 330 -86 500 -96 ${len}L96 ${len}C86 500 80 330 66 230C52 130 54 90 46 20Z`);x.fillStyle=fur(c[0],c[1]);x.fill(arm);
 x.save();x.clip(arm);
 if(c[2]){x.strokeStyle=c[2];for(let n=0,y=92;y<Math.min(len,620);y+=48,n++){x.lineWidth=11+hash(n)*9;x.beginPath();x.moveTo(-90,y+hash(n+40)*14);x.quadraticCurveTo(0,y+28,90,y-6+hash(n+80)*12);x.stroke()}}
 if(cfg.coat==="calico")for(const[a,b,rx,ry,col]of[[-36,92,48,42,"#ee8a2e"],[44,170,44,58,"#2a2628"],[-40,252,50,38,"#2a2628"],[38,286,40,32,"#ee8a2e"]]){x.fillStyle=col;x.beginPath();x.ellipse(a,b,rx,ry,.5,0,7);x.fill()}
 const shade=x.createLinearGradient(-80,0,80,0);shade.addColorStop(0,"rgba(0,0,0,.28)");shade.addColorStop(.35,"rgba(255,255,255,.1)");shade.addColorStop(1,"rgba(0,0,0,.2)");x.fillStyle=shade;x.fillRect(-100,0,200,Math.min(len,900));
 x.restore();
 const light=cfg.coat==="tuxedo"?"#d8d2d0":c[1],tip=()=>fur(c[3],light);
 x.fillStyle=tip();x.beginPath();x.ellipse(0,20,60,52,0,0,7);x.fill();
 /* four separate toes, each rounded and shaded, claws just showing */
 for(const[a,b,r,n]of[[-44,-14,21,-.5],[44,-13,21,.5],[-16,-36,24,-.14],[17,-36,24,.14]]){
  if(!beans){x.fillStyle="#f4ece4";x.beginPath();x.moveTo(a-5,b-r+3);x.quadraticCurveTo(a+n*10,b-r-13,a+n*16,b-r-7);x.lineTo(a+5,b-r+4);x.fill()}
  const g=x.createRadialGradient(a-6,b-9,2,a,b,r+3);g.addColorStop(0,c[3]);g.addColorStop(.65,c[3]);g.addColorStop(1,light);x.fillStyle=g;x.beginPath();x.ellipse(a,b,r*.92,r*1.08,n*.5,0,7);x.fill();
  x.strokeStyle="rgba(90,55,40,.35)";x.lineWidth=2.5;x.beginPath();x.ellipse(a,b,r*.92,r*1.08,n*.5,.15,2.99);x.stroke()}
 if(cfg.coat==="calico"){x.fillStyle="#ee8a2e";x.beginPath();x.ellipse(30,6,27,22,-.4,0,7);x.fill()}
 if(beans){x.fillStyle=c[4];x.beginPath();x.moveTo(-28,44);x.bezierCurveTo(-36,10,-12,6,0,14);x.bezierCurveTo(12,6,36,10,28,44);x.bezierCurveTo(16,52,8,40,0,46);x.bezierCurveTo(-8,40,-16,52,-28,44);x.fill();
  for(const[a,b]of[[-43,-12],[-16,-33],[17,-33],[43,-11]]){x.beginPath();x.ellipse(a,b,11,13,a/150,0,7);x.fill()}}
 x.fillStyle="#1d5fa8";x.fillRect(-58,108,116,20);x.fillStyle="#7fe9ff";x.fillRect(-58,115,116,4);
 x.fillStyle="#ffd34d";x.beginPath();x.arc(0,132,11,0,7);x.fill();x.fillStyle="#8a6410";x.fillRect(-9,132,18,3);
 x.restore();
}
/* a paw holding a gun: one toe stretches onto the trigger and curls when it fires */
function triggerPaw(tx,ty,s,curl){
 const c=COATS[cfg.coat]||COATS.orange,px=tx+62*s,py=ty+66*s;
 paw(px,py,s,-.62,false);
 const a=[px-40*s,py-22*s],b=[tx+curl*9*s,ty+curl*11*s],m=[(a[0]+b[0])/2-6*s,(a[1]+b[1])/2-(14-curl*8)*s];
 x.save();x.lineCap="round";const stroke=(w,col)=>{x.strokeStyle=col;x.lineWidth=w*s;x.beginPath();x.moveTo(...a);x.quadraticCurveTo(...m,...b);x.stroke()};
 stroke(31,"rgba(70,40,25,.45)");stroke(26,c[3]);x.fillStyle=c[3];x.beginPath();x.arc(b[0],b[1],15*s,0,7);x.fill();
 x.strokeStyle="#f4ece4";x.lineWidth=4*s;x.beginPath();x.moveTo(b[0]-10*s,b[1]-8*s);x.lineTo(b[0]-20*s,b[1]-13*s);x.stroke();x.restore();
}
function karambit(g,cx,cy,s,a){
 g.save();g.translate(cx,cy);g.rotate(a);g.scale(s,s);g.lineJoin="round";
 g.fillStyle="#23262e";g.beginPath();g.moveTo(-13,12);g.quadraticCurveTo(-18,60,-2,92);g.lineTo(24,86);g.quadraticCurveTo(8,55,12,14);g.fill();g.fillStyle="#c9a13a";for(const y of[34,66]){g.beginPath();g.arc(2,y,5,0,7);g.fill()}
 const blade=g.createLinearGradient(-40,90,40,170);blade.addColorStop(0,"#f4f8fc");blade.addColorStop(1,"#7b8794");g.fillStyle=blade;g.strokeStyle="#39414d";g.lineWidth=2;
 g.beginPath();g.moveTo(-2,90);g.bezierCurveTo(-14,140,-42,166,-86,170);g.bezierCurveTo(-26,192,30,158,26,84);g.closePath();g.fill();g.stroke();
 g.strokeStyle="#8b929e";g.lineWidth=11;g.beginPath();g.arc(0,0,19,0,7);g.stroke();g.strokeStyle="#e6ebf0";g.lineWidth=3;g.beginPath();g.arc(0,0,22,3.4,5.4);g.stroke();g.restore();
}
function cleaver(g,cx,cy,s,a){
 g.save();g.translate(cx,cy);g.rotate(a);g.scale(s,s);g.lineJoin="round";
 g.fillStyle="#5a3320";g.fillRect(-13,-18,26,150);g.fillStyle="#c9a13a";for(const y of[4,32,58,86,114]){g.beginPath();g.arc(0,y,4.5,0,7);g.fill()}
 const b=g.createLinearGradient(-90,-170,40,-30);b.addColorStop(0,"#f8fbff");b.addColorStop(.6,"#aab6c4");b.addColorStop(1,"#5f6b7a");g.fillStyle=b;g.strokeStyle="#39414d";g.lineWidth=3;
 g.beginPath();g.moveTo(22,-18);g.lineTo(22,-178);g.lineTo(-56,-188);g.quadraticCurveTo(-84,-182,-82,-150);g.lineTo(-72,-24);g.closePath();g.fill();g.stroke();
 g.save();g.fillStyle="#2f6bff";g.font="bold 46px serif";g.textAlign="center";g.fillText("滅",-30,-80);g.restore();
 g.fillStyle="#20242c";g.beginPath();g.arc(2,-160,9,0,7);g.fill();g.strokeStyle="#5fe8ff";g.lineWidth=6;g.beginPath();g.moveTo(-74,-30);g.lineTo(-80,-155);g.stroke();g.restore();
}
const hsl2hex=(h,l=.6)=>{h=((h%360)+360)%360;const f=n=>{const k=(n+h/30)%12,a=.9*Math.min(l,1-l),c=l-a*Math.max(-1,Math.min(k-3,9-k,1));return Math.round(c*255).toString(16).padStart(2,"0")};return"#"+f(0)+f(8)+f(4)};
const mixHex=(hx,rd)=>{const n=parseInt(hx.slice(1),16),r=n>>16,g=n>>8&255,b=n&255;return`rgb(${r+(255-r)*rd|0},${g+(34-g)*rd|0},${b+(34-b)*rd|0})`};
const nowH=()=>performance.now()/9;
/* weapon wrap shared by katana, grenade and ice (fists and shuriken keep their look) */
function kSkin(w){const s=gskin(w||"katana"),h=nowH();
 if(s==="black")return{blade:["#2c2f38","#868d9e","#1b1d24"],glow:"#ff3355",handle:"#050506",wrap:"#aa1d38",gold:"#6a6f7a",wing:"#cc2244",saya:"#050506",alpha:1,nade:"#2a2e36",fuse:"#ff3355",ice:"#4a4d5c"};
 if(s==="hacker")return{blade:["#052a16","#1fbf68","#031a0d"],glow:"#35ff8c",handle:"#010a06",wrap:"#0fa355",gold:"#0d5a30",wing:"#0a7a40",saya:"#010a06",alpha:1,nade:"#073a1f",fuse:"#35ff8c",ice:"#1fbf68"};
 if(s==="clear")return{blade:["#9fdcff","#f2fbff","#78c5f0"],glow:"#ffffff",handle:"#4fc4f5",wrap:"#c8f3ff",gold:"#7ad0f8",wing:"#4fc4f5",saya:"#2a86c8",alpha:.62,nade:"#4fc4f5",fuse:"#ffffff",ice:"#7ad0f8"};
 if(s==="glass")return{blade:["#dff3ff","#ffffff","#bfe0f5"],glow:"#ffffff",handle:"#bfe6ff",wrap:"#eafaff",gold:"#eafaff",wing:"#bfe6ff",saya:"#8fbfe0",alpha:.34,nade:"#bfe6ff",fuse:"#ffffff",ice:"#eafaff"};
 if(s==="rainbow"){const c=hsl2hex(h,.6);return{blade:[hsl2hex(h+40,.55),"#ffffff",hsl2hex(h+200,.55)],glow:c,handle:"#14101e",wrap:hsl2hex(h+120,.6),gold:hsl2hex(h+60,.6),wing:hsl2hex(h+240,.6),saya:"#14101e",alpha:1,nade:hsl2hex(h+30,.5),fuse:c,ice:hsl2hex(h+150,.7)}}
 return{blade:["#8ea3bd","#ffffff","#6e8099"],glow:"#5fe8ff",handle:"#0d0f17",wrap:"#2f6bff",gold:"#d9b24a",wing:"#2a6bff",saya:"#07080d",alpha:1,nade:"#59763a",fuse:"#c9d98a",ice:"#bfeaff"}}
function shovel(g,cx,cy,s,a){
 g.save();g.translate(cx,cy);g.rotate(a);g.scale(s,s);g.lineJoin="round";
 g.fillStyle="#7a5230";g.fillRect(-9,-40,18,330);g.fillStyle="#9a6a3c";g.fillRect(-9,-40,6,330);
 g.strokeStyle="#7a5230";g.lineWidth=16;g.beginPath();g.moveTo(-34,262);g.quadraticCurveTo(-34,322,0,322);g.quadraticCurveTo(34,322,34,262);g.stroke();
 g.fillStyle="#c79a45";g.fillRect(-13,-48,26,14);g.fillRect(-12,150,24,8);
 g.fillStyle="#5d636d";g.beginPath();g.moveTo(-15,-34);g.lineTo(15,-34);g.lineTo(64,-118);g.lineTo(-64,-118);g.closePath();g.fill();
 const b=g.createLinearGradient(-90,0,90,0);b.addColorStop(0,"#c3ccd6");b.addColorStop(.5,"#8c95a1");b.addColorStop(1,"#4a5059");g.fillStyle=b;g.strokeStyle="#2b2f36";g.lineWidth=3;
 g.beginPath();g.moveTo(-64,-118);g.lineTo(64,-118);g.bezierCurveTo(110,-230,70,-320,0,-346);g.bezierCurveTo(-70,-320,-110,-230,-64,-118);g.closePath();g.fill();g.stroke();
 g.strokeStyle="rgba(255,255,255,.55)";g.lineWidth=4;g.beginPath();g.moveTo(-38,-130);g.bezierCurveTo(-62,-230,-40,-300,-6,-330);g.stroke();
 g.fillStyle="#1b1b1f";for(const[a_,b_,r_]of[[-26,-186,17],[22,-232,14],[-4,-276,11],[40,-170,10]]){g.beginPath();g.moveTo(a_-r_,b_+r_*.6);g.lineTo(a_-r_*.3,b_-r_);g.lineTo(a_+r_,b_-r_*.2);g.lineTo(a_+r_*.6,b_+r_);g.closePath();g.fill()}
 g.fillStyle="#ff7a2a";g.shadowColor="#ff7a2a";g.shadowBlur=14;for(const[a_,b_]of[[-26,-190],[22,-234]]){g.beginPath();g.arc(a_,b_,4,0,7);g.fill()}g.shadowBlur=0;
 g.restore();
}
function katana(g,cx,cy,s,a,sheath){
 if(isKey("katana")){if(sheath!==2)keyScythe(g,cx,cy,s*1.6,a);return}
 const K=kSkin();g.save();g.globalAlpha*=K.alpha;g.translate(cx,cy);g.rotate(a);g.scale(s*1.6,s);g.lineJoin="round";
 if(sheath===2){
  g.save();g.scale(1,1.78);g.fillStyle=K.saya;g.beginPath();g.moveTo(-16,-8);g.lineTo(16,-8);g.lineTo(11,-366);g.quadraticCurveTo(0,-384,-11,-366);g.closePath();g.fill();g.strokeStyle=K.wrap;g.lineWidth=2;g.stroke();
  g.fillStyle=K.gold;g.fillRect(-17,-30,34,16);g.fillRect(-14,-200,28,7);g.fillRect(-12,-320,24,6);
  g.fillStyle=K.wing;g.shadowColor=K.glow;g.shadowBlur=12;g.fillRect(-15,-90,30,9);g.fillStyle=K.glow;g.fillRect(-2.5,-340,5,290);g.shadowBlur=0;g.restore();g.restore();return}
 /* handle: wrap with glowing thread, menuki, crystal kashira */
 g.fillStyle=K.handle;g.fillRect(-17,0,34,210);g.strokeStyle=K.wrap;g.lineWidth=4;g.shadowColor=K.glow;g.shadowBlur=8;
 for(let i=0;i<10;i++){g.beginPath();g.moveTo(-17,i*21+4);g.lineTo(17,i*21+25);g.moveTo(17,i*21+4);g.lineTo(-17,i*21+25);g.stroke()}
 g.shadowBlur=0;g.fillStyle=K.gold;for(const y of[60,150]){g.beginPath();g.ellipse(0,y,9,6,0,0,7);g.fill()}
 g.fillStyle=K.gold;g.fillRect(-21,204,42,14);g.fillStyle=K.glow;g.shadowColor=K.glow;g.shadowBlur=14;g.beginPath();g.moveTo(0,212);g.lineTo(12,228);g.lineTo(0,250);g.lineTo(-12,228);g.closePath();g.fill();g.shadowBlur=0;
 g.save();g.scale(1,1.78);
 const b=g.createLinearGradient(-12,0,12,0);b.addColorStop(0,K.blade[0]);b.addColorStop(.45,K.blade[1]);b.addColorStop(1,K.blade[2]);g.fillStyle=b;g.strokeStyle="#3f4c60";g.lineWidth=2;
 g.shadowColor=K.glow;g.shadowBlur=16;
 g.beginPath();g.moveTo(-9,-6);g.lineTo(9,-6);g.bezierCurveTo(12,-120,8,-250,-20,-360);g.bezierCurveTo(-14,-250,-10,-120,-9,-6);g.closePath();g.fill();g.stroke();g.shadowBlur=0;
 g.strokeStyle="rgba(60,80,110,.7)";g.lineWidth=1.5;g.beginPath();g.moveTo(-2,-8);g.lineTo(-4,-330);g.stroke();
 g.strokeStyle="rgba(255,255,255,.9)";g.lineWidth=2;g.beginPath();g.moveTo(5,-10);for(let k=1;k<=16;k++)g.lineTo(5+Math.sin(k*1.3)*2.4-k*.85,-10-k*20);g.stroke();
 g.strokeStyle=K.glow;g.lineWidth=2.5;g.shadowColor=K.glow;g.shadowBlur=10;g.beginPath();g.moveTo(8,-12);g.bezierCurveTo(11,-120,8,-250,-17,-352);g.stroke();
 g.fillStyle=K.glow;for(let k=0;k<6;k++){const y=-50-k*48;g.beginPath();g.moveTo(-5,y);g.lineTo(-2,y-7);g.lineTo(1,y);g.lineTo(-2,y+7);g.closePath();g.fill()}g.shadowBlur=0;g.restore();
 g.fillStyle=K.gold;g.strokeStyle="#6b5420";g.lineWidth=3;g.beginPath();for(let i=0;i<16;i++){const an=i/16*Math.PI*2,r=i%2?26:46;g.lineTo(Math.cos(an)*r,Math.sin(an)*r*.34)}g.closePath();g.fill();g.stroke();g.fillStyle="#2a1d08";g.beginPath();g.ellipse(0,0,17,6,0,0,7);g.fill();
 g.fillStyle=K.gold;for(let k=0;k<4;k++){const y=-34-k*28;g.beginPath();g.moveTo(-7,y);g.lineTo(0,y-10);g.lineTo(7,y);g.lineTo(0,y-4);g.closePath();g.fill()}
 g.fillStyle=K.wing;g.shadowColor=K.glow;g.shadowBlur=8;for(const sd of[-1,1]){g.beginPath();g.moveTo(sd*34,0);g.lineTo(sd*60,-16);g.lineTo(sd*52,2);g.lineTo(sd*62,14);g.lineTo(sd*34,6);g.closePath();g.fill()}g.shadowBlur=0;
 g.fillStyle=K.glow;g.shadowColor=K.glow;g.shadowBlur=10;g.beginPath();g.arc(0,0,5,0,7);g.fill();g.shadowBlur=0;
 if(isCrystal("katana")){const tt=performance.now();g.strokeStyle=K.glow;g.lineWidth=2;g.shadowColor=K.glow;g.shadowBlur=12;for(let n=0;n<2;n++){g.beginPath();let y=-20;g.moveTo(-6,y);for(let k=0;k<12;k++){y-=50;g.lineTo(Math.sin(tt/60+k*2.1+n*3)*(8+k*.8)-8,y)}g.stroke()}
  g.fillStyle="#fff";for(let i=0;i<10;i++){const ph=(tt/700+i/10)%1;g.fillRect(-16+Math.sin(i*5.1)*24,-30-ph*590,3,3)}g.shadowBlur=0}
 g.restore();
}
function fog(px,py,r,t,amt){
 x.save();x.globalCompositeOperation="lighter";
 for(let i=0;i<9;i++){const ph=(t/1400+hash(i))%1,ax=px+Math.cos(i*2.1+t/700)*r*(.6+ph*.6),ay=py+Math.sin(i*1.7)*r*.7-ph*r*.5,rr=r*(.5+hash(i+3)*.4),c=i%2?"60,255,190":"70,150,255",g=x.createRadialGradient(ax,ay,0,ax,ay,rr);
  g.addColorStop(0,`rgba(${c},${.28*amt*Math.sin(ph*Math.PI)})`);g.addColorStop(1,`rgba(${c},0)`);x.fillStyle=g;x.fillRect(ax-rr,ay-rr,rr*2,rr*2)}
 x.restore();
}
function shurikenShape(g,cx,cy,r,a){
 g.save();g.translate(cx,cy);g.rotate(a);
 for(let i=0;i<4;i++){g.rotate(Math.PI/2);for(const[side,col]of[[-1,"#3d414b"],[1,"#101116"]]){g.fillStyle=col;g.beginPath();g.moveTo(0,0);g.lineTo(side*r*.27,-r*.27);g.lineTo(0,-r);g.fill()}
  g.strokeStyle="#8d96a8";g.lineWidth=Math.max(1,r*.025);g.beginPath();g.moveTo(-r*.27,-r*.27);g.lineTo(0,-r);g.stroke()}
 g.fillStyle="#1b1d23";g.beginPath();g.arc(0,0,r*.34,0,7);g.arc(0,0,r*.19,0,7,true);g.fill();g.strokeStyle="#a9b2c2";g.lineWidth=Math.max(1,r*.035);g.beginPath();g.arc(0,0,r*.19,0,7);g.stroke();g.restore();
}
function iceTint(){const s=gskin("ice");
 if(s==="black")return["rgba(190,192,205,.95)","rgba(95,98,112,.9)","rgba(55,58,70,.9)"];
 if(s==="hacker")return["rgba(170,255,205,.95)","rgba(40,210,120,.9)","rgba(10,130,70,.9)"];
 if(s==="clear")return["rgba(235,250,255,.7)","rgba(160,220,250,.6)","rgba(110,190,240,.6)"];
 if(s==="glass")return["rgba(240,250,255,.4)","rgba(200,235,255,.32)","rgba(170,215,245,.32)"];
 if(s==="rainbow"){const h=nowH();return[`hsla(${h%360},100%,85%,.95)`,`hsla(${(h+60)%360},100%,70%,.9)`,`hsla(${(h+160)%360},100%,60%,.9)`]}
 return["rgba(225,248,255,.95)","rgba(140,210,250,.88)","rgba(90,170,235,.88)"]}
function iceCube(g,cx,cy,r,a){
 g.save();g.translate(cx,cy);g.rotate(a);const face=(p,col)=>{g.fillStyle=col;g.beginPath();p.forEach((q,i)=>i?g.lineTo(q[0]*r,q[1]*r):g.moveTo(q[0]*r,q[1]*r));g.closePath();g.fill();g.strokeStyle="rgba(255,255,255,.85)";g.lineWidth=Math.max(1,r*.035);g.stroke()};
 const IC=iceTint();face([[-.9,-.4],[0,-.9],[.9,-.4],[0,.1]],IC[0]);face([[-.9,-.4],[0,.1],[0,1],[-.9,.5]],IC[1]);face([[.9,-.4],[0,.1],[0,1],[.9,.5]],IC[2]);
 g.strokeStyle="rgba(255,255,255,.7)";g.beginPath();g.moveTo(-r*.6,r*.05);g.lineTo(-r*.35,r*.45);g.stroke();g.restore();
}
const ease=v=>Math.max(0,Math.min(1,v)),lerp3=(a,b,q)=>a.map((v,i)=>v+(b[i]-v)*q);
/* additive blue flames; used around weapons, blades and muzzles */
function flame(px,py,r,t,seed,alpha=.5){
 return;
 x.save();
 for(let k=0;k<3;k++){const ph=(t/260+hash(seed+k*5))%1,rr=r*(1-ph*.7),cy=py-ph*r*2.4,cx=px+Math.sin(t/90+seed+k*2)*r*.3*ph;
  for(const[q,col,a]of[[1,ph<.55?"#1668ff":"#3b27c9",1.25],[.5,"#63e6ff",1.4]]){const v=rr*q,by=cy+rr*(1-q)*.5;
   x.globalAlpha=Math.min(1,alpha*a*(1-ph));x.fillStyle=col;x.beginPath();x.moveTo(cx+Math.sin(t/60+seed)*v*.25,by-v*2.1);x.quadraticCurveTo(cx+v,by-v*.4,cx,by+v*.7);x.quadraticCurveTo(cx-v,by-v*.4,cx+Math.sin(t/60+seed)*v*.25,by-v*2.1);x.fill()}}
 x.restore();
}
/* drifting green and blue haze hugging the gun */
function mist(P,M,t,u){
 x.save();x.globalCompositeOperation="lighter";
 for(let i=0;i<10;i++){const ph=(t/2800+hash(i+5))%1,z=-.45+(M.muzzle[2]+.45)*hash(i),[sx,sy]=P.at([(hash(i+9)-.5)*.16,-.02+ph*.14,z]),r=(55+hash(i+3)*55)*u*(1+ph*.6),c=i%2?"60,255,190":"70,150,255",g=x.createRadialGradient(sx,sy,0,sx,sy,r);
  g.addColorStop(0,`rgba(${c},${.22*Math.sin(ph*Math.PI)})`);g.addColorStop(1,`rgba(${c},0)`);x.fillStyle=g;x.fillRect(sx-r,sy-r,r*2,r*2)}
 x.restore();
}
/* flames rising from the spine of a gun, drawn first so the gun stays readable in front */
function aura(view_,pose,M,t,u){
 const P=gunProject(view_,pose),pts=Object.values(M.parts).flat().flatMap(b=>b.p),zs=pts.map(p=>p[2]),a=Math.min(...zs),b=Math.max(...zs);
 for(let i=0;i<13;i+=3){const z=a+(b-a)*(.12+.86*i/12),near=pts.filter(p=>Math.abs(p[2]-z)<.12),top=near.length?Math.max(...near.map(p=>p[1])):.04,c=P.cam([0,top,z]);
  if(c[2]<.15)continue;const[sx,sy]=P.scr(c);flame(sx,sy+6*u,Math.min(46*u,view_.f*.028/c[2]),t,i*11,.4)}
}
/* one paw grips the handle (local y=120); the arm always runs down to the bottom edge, and the grip never leaves the bottom band */
const isShovel=()=>G.w==="shovel"||(G.pkat&&meleeW==="shovel"&&G.w!=="katana");
function kGrip(gx,gy,a,u,lean,alpha){const k=1.1*u;x.globalAlpha=alpha==null?1:alpha;(isShovel()?shovel:katana)(x,gx+120*k*Math.sin(a),gy-120*k*Math.cos(a),k,a);x.globalAlpha=1;paw(gx,gy,.6*u,lean,false)}
function kslash(q,d,u,t,sway,m){
 const k=1.1*u,pose=q=>({gx:W/2+(m?-150:150)*u+d*(2*q-1)*400*u,gy:H-118*u-30*u*Math.sin(q*Math.PI),a:d*(1.05+.4*q)}),p=pose(q),K_=kSkin(),dir=a=>[Math.sin(a),-Math.cos(a)],pts=[];
 for(let qq=Math.max(0,q-.55);qq<=q+1e-6;qq+=.05){const g_=pose(qq),dd=dir(g_.a);pts.push([g_.gx+dd[0]*250*k,g_.gy+dd[1]*250*k,g_.gx+dd[0]*500*k,g_.gy+dd[1]*500*k])}
 if(pts.length>1){x.save();x.globalAlpha=.4;x.fillStyle=K_.glow;x.shadowColor=K_.glow;x.shadowBlur=26;x.beginPath();pts.forEach((p_,i)=>i?x.lineTo(p_[2],p_[3]):x.moveTo(p_[2],p_[3]));for(let i=pts.length-1;i>=0;i--)x.lineTo(pts[i][0],pts[i][1]);x.closePath();x.fill();
  x.globalAlpha=.95;x.strokeStyle="#fff";x.lineWidth=3.5*u;x.lineCap="round";x.beginPath();pts.forEach((p_,i)=>i?x.lineTo(p_[2],p_[3]):x.moveTo(p_[2],p_[3]));x.stroke();x.restore()}
 kGrip(p.gx,p.gy,p.a,u,p.a*.1);
}
function viewModel(t){const u=Math.min(W,H*1.6)/1000;if(G.sAnim>0){const q=1-G.sAnim/.4,cx=W/2-80*u+q*160*u,cy=H-200*u-q*H*.32;x.save();x.globalAlpha=Math.min(1,G.sAnim*5);x.translate(cx,cy);x.rotate(q*9);x.translate(-cx,-cy);shieldShape(x,cx,cy,380*u*(1-.8*q),1,t);x.restore()}x.save();{const lk=1-Math.min(1,G.ads*1.4);x.translate(-((G.vR||0)-(G.lgR||0))*7*u*lk,((G.vF||0)-(G.lgF||0))*3.5*u*lk)}
 if(G.eqT>0){const q=ease(1-G.eqT/.45);x.translate(W*.12*(1-q),H*.5*(1-q));x.translate(W/2,H);x.rotate(-.35*(1-q));x.translate(-W/2,-H)}
 if(G.inspect>0&&["fists","shield","katana","shovel","claw","shuriken","ice","grenade","food"].includes(G.w)){const k_=3-G.inspect,e=ease(Math.min(1,k_/.5))*ease(Math.min(1,G.inspect/.4));x.translate(W/2,H*.62);x.scale(1+.25*e,1+.25*e);x.rotate(Math.sin(k_*1.7)*.35*e);x.translate(-W/2,-H*.62-H*.08*e)}
 const dual=(G.w==="shotgun"||G.w==="revolver")&&isKey(G.w);
 if(dual){const r0=G.reload,dur=GUNS[G.w].reload||1;let e=0,vis=1;if(r0>=0){const p=r0/dur;if(p<.3)e=ease(p/.3);else if(p<.5){e=1;vis=0}else e=1-ease((p-.5)/.5)}
  G.reload=-1;const sp=W*.1;
  for(const s of[1,-1]){if(!vis)continue;x.save();x.translate(W/2,H);x.translate(s*sp,e*H*.75);x.rotate(s*e*.9);x.translate(-W/2,-H);if(s<0){x.translate(W,0);x.scale(-1,1)}viewModel0(t);x.restore()}
  G.reload=r0}
 else viewModel0(t);
 x.restore();
 {const u2=Math.min(W,H*1.6)/1000,lp=["fists","shield","katana","shovel","claw","shuriken","ice","grenade","food"].includes(G.w)?[W*.5,H*.62]:[W*.66,H*.68];
  if(isKey(G.w)&&!G.hasGun===false)glints(x,lp[0],lp[1],260*u2,u2,performance.now());
  if(gskin(G.w)==="hacker")digitSmoke(x,lp[0],lp[1]+60*u2,230*u2,u2,performance.now())}}
function viewModel0(t){
 const u=Math.min(W,H*1.6)/1000,sway=G.moving&&G.slide<=0?Math.sin(G.bob)*10*u:0,dip=G.moving&&G.slide<=0?Math.abs(Math.cos(G.bob))*9*u:Math.sin(t/900)*3*u;
 const swing=G.punch>0?1-G.punch/.34:-1;
 if(G.ghost>0){x.globalAlpha=.42;for(const k of[-1,1])paw(W/2+k*260*u+sway,H-150*u+Math.sin(t/300+k)*16*u,1.25*u,-.4*k,false);x.globalAlpha=1;return}
 if(G.held||G.thrown)return;
 /* the right paw sweeps from upper right down to the lower left */
 const PS=G.pside===-1?-1:1,MX=v=>W/2+(v-W/2)*PS;
 const swipe=()=>{const q=ease(swing*1.5),px=MX(W*.74-W*.42*q),py=H*.55+H*.33*q*q;
  x.strokeStyle=`rgba(255,255,255,${.45*(1-swing)})`;x.lineWidth=26*u;x.lineCap="round";x.beginPath();x.moveTo(MX(W*.74),H*.55);x.quadraticCurveTo(MX(W*.58),H*.6,px,py);x.stroke();
  paw(px,py,1.5*u,PS*(-.9-q*.5),false)};
 if(G.pkat&&swing>=0&&G.w!=="katana"&&G.w!=="shovel"){kslash(ease(Math.min(1,swing/.75)),G.sdir,u,t,sway);return}
 if(!G.hasGun){
  const i=G.step==="intro",a=i?Math.sin(G.t*3.4)*(G.t<3.2?1:0):0,lift=i&&G.t<3.6?0:(i?Math.min(1,(G.t-3.6)/.8):1)*130*u;
  paw(W/2-240*u+a*45*u+sway,H-190*u+lift+dip,1.25*u*(i?1.2:1),.3+a*.3,i&&G.t<3.6);
  if(swing<0)paw(W/2+240*u+a*45*u+sway,H-190*u+lift+dip,1.25*u*(i?1.2:1),-.3+a*.3,i&&G.t<3.6);else swipe();return}
 if(G.w==="fists"&&boxing()){
  /* two cat paws pushed into the gloves: L jab, R jab, L upper, R upper */
  const k=G.bxK||0,dr=G.drawT,c=dr<.8?Math.sin(Math.min(1,dr/.8)*Math.PI):0,q=swing>=0?Math.sin(swing*Math.PI):0,blue=f=>f();
  const KF=isKey("fists"),hand=side=>{const act=swing>=0&&side===(k%2===0?(KF?1:-1):(KF?-1:1)),jab=k<2;
   let px=W/2+side*(230-c*140)*u+sway,py=H-120*u+dip,s_=.8*u,lean=-side*.3+side*c*.4;
   if(act&&KF){px=W/2+side*(330-800*swing)*u;py=H-(160+90*Math.sin(swing*Math.PI))*u+dip;s_=1.05*u;lean=side*(-.9+1.8*swing)}
   else if(act){if(jab){px-=side*q*190*u;py-=q*H*.36;s_=(.8+q*.8)*u;lean=-side*.3*(1-q)}else{px-=side*q*60*u;py-=q*H*.42;s_=(.9+q*.6)*u;lean=side*.25*q}}
   paw(px,py+60*u,s_*1.5,lean,false);
   if(act&&!jab)gloveShape(x,px,py-30*u,s_*1.9,lean);else blue(()=>gloveShape(x,px,py-30*u,s_*1.9,lean))};
  hand(-1);hand(1);
  if(c>.9){x.fillStyle="rgba(255,255,255,.8)";x.beginPath();x.arc(W/2,H-175*u,30*u,0,7);x.fill()}
  return}
 if(G.w==="fists"){
  if(swing<0||PS===1)paw(W/2-270*u+sway,H-150*u+dip,1.35*u,.42,false);if(swing<0||PS===-1)paw(W/2+270*u-sway,H-150*u+dip,1.35*u,-.42,false);if(swing>=0)swipe();return}
 if(G.w==="shield"){
  const sk=G.shieldHit>0?Math.sin(t/16)*8*u:0;
  shieldShape(x,W/2+sway+sk,H-150*u+dip,380*u,G.shieldHp/100,t);
  paw(W/2-80*u+sway+sk,H-300*u+dip,1.25*u,.9,false);paw(W/2+80*u+sway+sk,H-300*u+dip,1.25*u,-.9,false);return}
 if(G.w==="katana"||G.w==="shovel"){
  const dr=G.drawT,sl=G.stab>0?1-G.stab/.5:-1,k=1.1*u,pk=Math.max(0,G.parryT||0),gs=(G.sc||0)%2?1:-1;
  if(sl>=0){const e_=ease(Math.min(1,sl/.75));kslash(e_,G.sdir,u,t,sway);if(isAlt("katana"))kslash(e_,-G.sdir,u,t,sway,1);return}
  const dual=isAlt("katana")&&G.w==="katana";
  const ix=W/2-210*u,iy=H-125*u,ia=1.42+Math.sin(t/500)*.012;
  if(dr<1.05&&G.w==="katana"){
   /* iai draw from the lower right: scabbard (held off-screen right) points up-right, the right paw rises from the bottom edge, grips the handle and pulls the blade out toward the lower left, then the blade swings up to the ready stance */
   const a0=1.1,Mx=1030*u,My=430*u,L=350*k,g=120*k,dx=Math.sin(a0),dy=-Math.cos(a0);
   const rise=ease(dr/.3),pull=ease((dr-.3)/.45),turn=ease((dr-.75)/.3),dn=(1-rise)*300*u;
   const hx=Mx-dx*(L*pull+g),hy=My-dy*(L*pull+g)+dn;
   if(dr<.75){
    x.globalAlpha=1;katana(x,Mx-dx*L*pull,My-dy*L*pull+dn,k,a0);katana(x,Mx,My+dn,k,a0,2);paw(hx,hy,.53*u,-.25,false);
    if(dr>.3)fog(Mx-dx*L*pull*.5,My-dy*L*pull*.5,110*u,t,.6*Math.sin(Math.min(1,(dr-.3)/.45)*Math.PI))}
   else{
    const gx=hx+(ix-hx)*turn,gy=hy+(iy-hy)*turn,a=a0+(ia-a0)*turn;
    x.globalAlpha=1-turn;katana(x,Mx+turn*260*u,My,k,a0,2);x.globalAlpha=1;kGrip(gx,gy,a,u,-.25*(1-turn))}
   return}
  let gx=ix,gy=iy,a=ia,lean=.05;
  if(G.gt>0){const q=ease(G.gt);gx+=(W/2-gx)*q;gy+=(H-120*u-gy)*q;a+=(gs*(.95-pk*.35)-a)*q;lean=a*.18}
  if(dual&&G.gt>0){const q=ease(G.gt),cx=W/2,cy=H-190*u-80*u*q;x.save();x.globalAlpha=q;for(let n=0;n<2;n++){const a_=t/65+n*Math.PI;paw(cx-Math.sin(a_)*40*u,cy+Math.cos(a_)*40*u+60*u,.55*u,a_*.5,false);katana(x,cx,cy,1.0*u,a_)}x.restore()}
  else{kGrip(gx,gy,a,u,lean);if(dual)kGrip(W-gx,gy,-a,u,-lean)}
  if(pk>0){const fx=W/2+gs*90*u,fy=H*.5,r=(1.1-pk)*260*u+40*u,gr=x.createRadialGradient(fx,fy,0,fx,fy,r);gr.addColorStop(0,`rgba(255,255,255,${pk*2.2})`);gr.addColorStop(.3,`rgba(95,232,255,${pk*1.6})`);gr.addColorStop(1,"rgba(60,120,255,0)");x.fillStyle=gr;x.beginPath();x.arc(fx,fy,r,0,7);x.fill();
   x.strokeStyle=`rgba(255,255,255,${pk*2})`;x.lineWidth=3*u;for(let n=0;n<10;n++){const an=n*.628+pk*3;x.beginPath();x.moveTo(fx+Math.cos(an)*r*.3,fy+Math.sin(an)*r*.3);x.lineTo(fx+Math.cos(an)*r*1.1,fy+Math.sin(an)*r*1.1);x.stroke()}}
  return}
 if(G.w==="claw"){
  if(swing>=0){swipe();return}
  const k=G.stab>0?Math.sin(ease(1-G.stab/.4)*Math.PI):0,px=W/2+(280-245*k)*u+sway,py=H-(65+235*k)*u+dip,hs=(1.3-.35*k)*u;
  for(let i=0;i<5;i++)flame(px-60*u-i*18*u,py-90*hs+Math.sin(t/120+i)*40*u,24*u,t,i*13,.5);
  paw(px,py,hs,-.45,false);
  karambit(x,px-18*u,py-62*hs,(1.25-.25*k)*u,G.stab>0?Math.PI-.75:-t/55);
  if(k>.6){x.strokeStyle=`rgba(255,255,255,${k-.5})`;x.lineWidth=5*u;x.beginPath();x.moveTo(px+120*u,py+110*u);x.lineTo(W/2+20*u,H/2+40*u);x.stroke()}
  return}
 if(G.w==="shuriken"){
  if(swing>=0){swipe();return}
  const flick=G.ammo.shuriken.mag===0&&G.reload<0?ease(G.cool/150):0,appear=G.reload>=0?ease(G.reload/(GUNS.shuriken.reload||.6)):G.ammo.shuriken.mag?1:0;
  for(const k of[-1,1]){const px=W/2+k*(300-170*flick)*u+sway*k,py=H-(125+130*flick)*u+dip,sx=px-k*30*u,sy=py-108*u;
   if(appear>0){x.globalAlpha=appear;for(let i=0;i<2;i++)flame(sx+(hash(i)-.5)*70*u,sy+20*u,24*u,t,i*9+k,.55);}
   if(!isKey("shuriken"))paw(px,py,1.25*u,-k*(.45+flick*.4),false);
   if(appear>0&&isKey("shuriken")){const kp=G.reload>=0?appear:G.eqT>0?1-G.eqT/.45:1,up=ease(Math.min(1,kp/.6)),dn=ease(Math.max(0,(kp-.6)/.4)),st_=[W/2,H*.55],pk=[sx+k*60*u,sy-230*u],mx=st_[0]+(pk[0]-st_[0])*up,my=st_[1]+(pk[1]-st_[1])*up,ox=mx+(sx-mx)*dn,oy=my+(sy-my)*dn;x.globalAlpha=1;const bb=dn>=1?Math.sin(t/380+k)*14*u:0;goldGlow(x,ox,oy-40*u+bb,120*u);starShape(x,ox,oy-40*u+bb,80*u,k*.25*(dn>0?1:0)*0+(1-dn)*k*.6)}
   else if(appear>0){x.globalAlpha=appear;starShape(x,sx,sy,105*u*(.4+.6*appear),k*.3+(1-appear)*7*k);
    if(G.reload>=0)for(let i=0;i<9;i++){const q=i*.7+t/90,r=(1-appear)*110*u+22*u;x.fillStyle="#bff4ff";x.fillRect(sx+Math.cos(q)*r,sy+Math.sin(q)*r,4*u,4*u)}}
   x.globalAlpha=1}
  return}
 const view_={cx:W/2,cy:H/2,f:Math.max(W*.56,H*.9)*(1+G.ads*.55)};
 if(G.w==="food"){foodView(t,u,sway,dip);return}
 if(G.w==="grenade"||G.w==="ice"){
  const left=G.w==="ice"?G.ice:G.nade;
  if(G.w==="ice"){
   /* thrust forward: the arm shoots up and away from the body, the cube leaves the paw, then the arm drops back */
   const p=G.throwT>0?1-G.throwT/.8:0,fw=ease(Math.min(1,p/.22)),rt=ease(Math.max(0,(p-.4)/.6)),f2=fw*(1-rt);
   const px=W*.7+sway-f2*W*.2,py=H-140*u+dip-f2*260*u+(1-fw)*0;
   if(!left&&G.throwT===0){paw(W*.68,H-110*u+dip,1.2*u,-.5,false);return}
   paw(px,py,1.2*u*(1-.3*f2),-.5+f2*.7,false);if(p<.12)iceItem(x,px-22*u,py-85*u,62*u*(1-fw*.5),.15+fw*3);
   for(let i=0;i<4&&p>0&&p<.4;i++){x.fillStyle=`rgba(190,240,255,${.5*(1-p/.4)})`;x.fillRect(W*.5+(hash(i)*200-100)*u+f2*40*u,H*.4+(hash(i+5)*160-80)*u,6*u,6*u)}
   if(swing>=0)swipe();return}
  if(!left&&G.throwT<=.45){if(swing>=0)swipe();else paw(W*.68,H-110*u+dip,1.2*u,-.5,false);return}
  const q=G.throwT>.45?ease((.8-G.throwT)/.35):0;
  if(G.throwT>.45||G.throwT===0){
   if(G.w==="ice"){/* handled above */}
   else{const pose={x:.27-q*.3,y:-.23+q*.14-dip/1800,z:.82+q*.2,yaw:-.5,pitch:-1.2,roll:q*2};
    if(q<.6){const ball=isKey("grenade")||isCrystal("grenade");let P,a;if(isKey("grenade")){const cx=W*.62,cy=H*.56+Math.sin(t/420)*14*u;withPack(x,"grenade",()=>{goldGlow(x,cx,cy,150*u);x.save();x.translate(cx,cy);x.scale(Math.max(.28,Math.abs(Math.cos(t/520))),1);keyGrenade(x,0,0,95*u,Math.sin(t/700)*.15);x.restore()})}
    else if(ball){P=gunProject(view_,pose);a=P.at([0,0,-.02]);const rr=view_.f*.085/P.cam([0,0,-.02])[2];paw(a[0]+25*u,a[1]+60*u,1.05*u,-.55,false);withPack(x,"grenade",()=>{galaxyBall(x,a[0],a[1],rr)})}else{P=drawGun(x,view_,pose,gskin("grenade"),{},"grenade");a=P.at([0,0,-.02]);paw(a[0]+25*u,a[1]+30*u,1.05*u,-.55,false)}}else paw(W*.55,H*.72,1.2*u,-.9,false)}}
  if(swing>=0)swipe();return}
 if(swing>=0){swipe();return}
 if(G.w==="hook"&&isKey("hook")){const fl=(G.hookCd||0)>0?ease(G.hookCd/.15):0,on=!!G.hook,fx=W*.68+sway,fy=H-230*u+dip,r=100*u;paw(fx,fy+130*u,1.2*u,-.3,false);
  if(on||fl>0){const L=on?Math.min(1,(G.hook.t||0)/.12+.2):fl,tx=W/2+(fx-W/2)*(1-L)*.2,ty=H*.42+(1-L)*(fy-H*.42)*.5,mx=fx,my=fy-r*.05;x.strokeStyle="#e8607a";x.lineWidth=18*u;x.lineCap="round";x.beginPath();x.moveTo(mx,my);x.quadraticCurveTo((mx+tx)/2+Math.sin(t/60)*12*u,(my+ty)/2,tx,ty);x.stroke();x.strokeStyle="#ff9cb0";x.lineWidth=7*u;x.stroke();keyDagger(x,tx,ty-30*u,60*u,0)}
  frogDraw(x,fx,fy,r,on||fl>0);return}
 const id=G.w,S_=GUNS[id],r=G.reload,ads=id==="sniper"||id==="super"?0:G.ads,mix=(a,b)=>a+(b-a)*ads;
 if((id==="sniper"||id==="super")&&G.ads>.97)return;
 const dur=S_.reload||1,tilt=r<0||id==="sniper"?0:Math.min(1,r/.25,(dur-r)/.25);
 const M=MODELS[gmodel(id)],[mx_,my_,mz_]=M.muzzle,hip=S_.hip,adsY=id==="rifle"?(isAlt("rifle")||wvar("rifle")==="key"?-.098:-.127):hip[1]+.05;
 const lift=Math.asin(Math.max(0,Math.min(.4,(-hip[1]-my_)/mz_)))*(id==="rpg"?.7:1);
 const pose={x:mix(hip[0],0)+(sway/1500)*(1-ads)-tilt*.05,y:mix(hip[1],adsY)-(dip/1800)*(1-ads)+tilt*(id==="rpg"?-.02:.05),z:mix(hip[2],.56)-G.recoil*.05,
  yaw:mix(S_.yaw,0),pitch:mix(lift,0)+G.recoil*.05*(1-ads*.8)+tilt*(id==="revolver"?.1:.18),roll:tilt*(id==="rpg"?.15:id==="revolver"?.25:.55)};
 const off={open:ease(G.drawT/.6)},rest={shotgun:[0,-.09,.42],hook:[0,-.07,.12],rifle:[-.01,-.075,.35],rpg:[0,-.14,.24],super:[0,-.09,.24],sniper:[0,-.07,.14],revolver:[-.045,-.2,-.06]},
  trig={shotgun:[0,-.075,-.02],hook:[0,-.06,-.03],rifle:[0,-.07,.01],rpg:[0,-.075,.03],super:[0,-.075,-.05],sniper:[0,-.085,-.07],revolver:[0,-.055,-.035]}[id];
 let hand=rest[id],bullet=null,showHand=!(id==="revolver"&&(G.spin>0||r<0));
 if(id==="rifle"&&r>=0){const grip=[0,-.19,.09];let mag=[0,0,0];
  if(r<.35)hand=lerp3(hand,grip,ease(r/.35));
  else if(r<.75){const q=ease((r-.35)/.4);mag=G.tossed?null:[0,-.16*q,.02*q];hand=lerp3(grip,[0,-.35,.11],q)}
  else if(r<1.15){const q=ease((r-.75)/.4);mag=G.tossed?null:[-.55*q,-.16-.1*q+.18*Math.sin(q*3.14),.02];hand=lerp3([0,-.35,.11],[-.14,-.25,.14],q)}
  else if(r<1.55){mag=null;hand=lerp3([-.14,-.25,.14],[-.2,-.62,.05],ease((r-1.15)/.4))}
  else if(r<2.3){const q=ease((r-1.55)/.6);mag=[-.1*(1-q),-.5*(1-q),0];hand=lerp3([-.2,-.62,.05],grip,q)}
  else{const pull=r>2.45?Math.sin(ease((r-2.45)/.35)*3.14):0;off.handle=[0,0,-.11*pull];hand=lerp3(grip,[.08,.02,-.09-.11*pull],ease((r-2.3)/.15))}
  off.mag=mag}
 if(id==="rpg"){if(G.ammo.rpg.mag===0)off.mag=null;
  if(r>=0){const top=[0,.02,.76],rn=Math.min(1,r/(S_.reload||1));
   if(rn<.3){off.mag=null;hand=lerp3(rest.rpg,[-.2,-.55,.3],ease(rn/.3))}
   else{const q=ease(Math.min(1,(rn-.3)/.45));off.mag=[0,.34*(1-q),.14*(1-q)];hand=rn<.8?lerp3([-.06,.42,.86],top,q):lerp3(top,rest.rpg,ease((rn-.8)/.2))}}}
 if(id==="shotgun"&&(G.pump||0)>0&&r<0){const pl=Math.sin(Math.min(1,(1-G.pump/.6)/.9)*Math.PI);off.mag=[0,0,-.2*pl];hand=[0,-.09,.42-.2*pl]}
 if(id==="shotgun"&&r>=0){const q=((G.sgT||0)/.5),op=ease(Math.min(1,r/.2));off.mag=[0,0,-.2*op];hand=lerp3([0,.34,.12],[0,.1,.12],Math.min(1,q));bullet=q<.9?"#d8452f":null}
 if(id==="sniper"&&r>=0){const pull=Math.sin(ease(r/.5)*3.14);off.handle=[0,0,-.14*pull];hand=[.09,.03,-.11-.14*pull]}
 if(id==="revolver"&&r>=0){
  /* cylinder swings out, six cases come off one at a time, six rounds go in one at a time */
  const out=ease(r/.25)*(1-ease((r-2.2)/.2));off.mag=isAlt("revolver")?null:[-.14*out,-.1*out,0];
  const cyl=isAlt("revolver")?[0,-.2,0]:[-.14,-.08,-.02],low=[-.17,-.3,-.06];
  if(r<.25)hand=lerp3(rest.revolver,cyl,ease(r/.25));
  else if(r<1.25){const q=((r-.25)/(1/6))%1;hand=lerp3(cyl,low,Math.sin(q*Math.PI)*.8);if(q<.5&&q>.08)bullet="#a9822f"}
  else if(r<2.2){const q=((r-1.25)/(.95/6))%1;hand=lerp3(low,cyl,Math.sin(q*Math.PI/2));if(q<.85)bullet="#f0c24a"}
  else hand=lerp3(cyl,rest.revolver,ease((r-2.2)/.2));
  if(isAlt("revolver")){ /* bottom base falls away, a fresh one is fetched and fitted */
   if(r<.5){const q=ease(r/.5);off.mag=[0,-.9*q*q,0];hand=lerp3(rest.revolver,[-.05,-.25,-.02],q)}
   else if(r<1.3){off.mag=null;hand=lerp3([-.05,-.25,-.02],[-.2,-.55,-.1],Math.sin(((r-.5)/.8)*Math.PI*.5))}
   else if(r<2.1){const q=ease((r-1.3)/.8);off.mag=[0,-.5*(1-q),0];hand=lerp3([-.2,-.55,-.1],[0,-.2,0],q)}
   else hand=lerp3([0,-.2,0],rest.revolver,ease((r-2.1)/.3))}}
 if((id==="revolver"||id==="shotgun"||id==="sniper")&&G.spin>0){ /* two full turns about the trigger guard */
  const q=1-G.spin/(G.spinD||.8),before=gunProject(view_,pose).cam(trig);pose.pitch+=Math.PI*(G.spinD?2:4)*(q*q*(3-2*q));const after=gunProject(view_,pose).cam(trig);
  pose.x+=before[0]-after[0];pose.y+=before[1]-after[1];pose.z+=before[2]-after[2]}
 if(G.inspect>0){const k_=3-G.inspect,e=ease(Math.min(1,k_/.5))*ease(Math.min(1,G.inspect/.4));pose.x+=(0-pose.x)*e;pose.y+=(-.03-pose.y)*e;pose.z+=(.5-pose.z)*e;pose.yaw=pose.yaw*(1-e)+e*Math.sin(k_*1.6)*1.15;pose.pitch+=e*.18*Math.sin(k_*2.2);pose.roll+=e*.35*Math.sin(k_*1.3)}
 if(id==="sniper"||id==="super"){const e=ease(G.ads);pose.x=hip[0]*(1-e);pose.y=hip[1]+(-.07-hip[1])*e;pose.z=hip[2]+(.1-hip[2])*e;pose.yaw=S_.yaw*(1-e);pose.pitch*=1-e;pose.roll*=1-e}
 aura(view_,pose,M,t,u);
 const P=drawGun(x,view_,pose,gskin(id),off,gmodel(id));
 if(isCrystal(id))mist(P,M,t,u);
 const size=p=>view_.f*.085/P.cam(p)[2]/62;
 const[tx,ty]=P.at(trig);triggerPaw(tx,ty,Math.min(size(trig),2.6*u)*.74,Math.max(Math.min(1,G.recoil*1.4),G.pull>0?Math.sin((1-G.pull/.45)*Math.PI):0));
 if(showHand){const b=P.at(hand),hs=Math.min(size(hand),2.4*u)*.8,lean=(id==="rifle"&&r>=2.3)||id==="sniper"&&r>=0?-.3:.62;paw(b[0],b[1],hs,lean,false);
  if(bullet){x.save();x.translate(b[0]+8*u,b[1]-46*hs);x.rotate(.5);x.fillStyle=bullet;x.fillRect(-8*u,-24*u,16*u,40*u);x.fillStyle="#8a641a";x.fillRect(-10*u,12*u,20*u,6*u);x.restore()}}
 if(id==="revolver")G.cylScr=P.at([-.075,.02,-.02]);
 if(id==="rifle"&&ads>0&&isCrystal("rifle")){const[rx,ry]=P.at([0,.127,.015]),rr=view_.f*.026/P.cam([0,.127,.015])[2];x.save();x.globalAlpha=ads;
  x.fillStyle="rgba(95,220,255,.07)";x.beginPath();x.arc(rx,ry,rr,0,7);x.fill();x.strokeStyle="rgba(255,70,90,.9)";x.lineWidth=1.5;x.beginPath();x.arc(rx,ry,rr*.45,0,7);
  for(const[p,q]of[[1,0],[-1,0],[0,1]]){x.moveTo(rx+p*rr*.45,ry+q*rr*.45);x.lineTo(rx+p*rr*.8,ry+q*rr*.8)}x.stroke();x.fillStyle="#ff2a44";x.beginPath();x.arc(rx,ry,2.5,0,7);x.fill();x.restore()}
 if(G.recoil>.05){const[fx,fy]=P.at(M.muzzle);for(let i=0;i<3;i++)flame(fx+(hash(i)-.5)*60*u,fy+(hash(i+9)-.3)*40*u,(id==="rpg"?60:40)*u*G.recoil,t,i*17,.8)}
 if(G.flash>0){const[fx,fy]=P.at(M.muzzle),rad=(id==="rpg"?190:id==="sniper"?160:110)*u*(1-ads*.65),gr=x.createRadialGradient(fx,fy,0,fx,fy,rad);
  const cr=isCrystal(id);gr.addColorStop(0,"#fff");gr.addColorStop(.3,cr?"#6fe8ff":"#ffc860");gr.addColorStop(1,cr?"rgba(40,90,255,0)":"rgba(255,120,20,0)");x.fillStyle=gr;x.fillRect(fx-rad,fy-rad,rad*2,rad*2);
  x.save();x.translate(fx,fy);x.fillStyle=cr?"#cdf6ff":"#ffe9b0";for(let i=0;i<8;i++){x.rotate(Math.PI/4+hash(t+i)*.3);x.beginPath();x.moveTo(-5*u,0);x.lineTo(0,-rad*(.45+hash(i+t)*.5));x.lineTo(5*u,0);x.fill()}x.restore();
  if(id==="rifle"&&cr){x.strokeStyle="rgba(160,240,255,.75)";x.lineWidth=3;x.beginPath();x.moveTo(fx,fy);x.lineTo(W/2,H/2);x.stroke()}
  if(cr){x.save();x.translate(fx,fy);x.strokeStyle="#e8fbff";x.lineWidth=2.2*u;x.shadowColor="#6fe8ff";x.shadowBlur=14;for(let i=0;i<5;i++){let px_=0,py_=0,an=hash(Math.floor(t/45)+i)*6.28;x.beginPath();x.moveTo(0,0);for(let k=1;k<=5;k++){an+=(hash(Math.floor(t/45)*3+i*7+k)-.5)*1.3;const Ln=rad*.2;px_+=Math.cos(an)*Ln;py_+=Math.sin(an)*Ln;x.lineTo(px_,py_)}x.stroke()}x.restore()}}
}
/* full-screen optic for the sniper */
function scope(){
 const a=Math.max(0,Math.min(1,(G.ads-.55)/.4));if(a<=.02||G.punch>0)return;
 if(G.w==="super"){const r=Math.min(W,H)*.4,cx=W/2,cy=H/2;x.save();x.globalAlpha=a;
  x.fillStyle="rgba(2,8,20,.92)";x.beginPath();x.rect(0,0,W,H);x.moveTo(cx+r,cy);x.arc(cx,cy,r,0,Math.PI*2,true);x.fill();
  x.strokeStyle="#eef3f8";x.lineWidth=12;x.beginPath();x.arc(cx,cy,r,0,7);x.stroke();x.strokeStyle="#58f4ff";x.lineWidth=3;x.beginPath();x.arc(cx,cy,r-9,0,7);x.stroke();
  for(let i=0;i<3;i++){x.beginPath();x.arc(cx,cy,r*.82,i*2.09+G.clock*1.4,i*2.09+G.clock*1.4+.8);x.stroke()}
  x.lineWidth=1.5;x.beginPath();for(let i=0;i<7;i++){const q=i/6*6.283;x.lineTo(cx+Math.cos(q)*r*.13,cy+Math.sin(q)*r*.13)}x.stroke();
  x.beginPath();for(const[p,q]of[[1,0],[-1,0],[0,1],[0,-1]]){x.moveTo(cx+p*r*.18,cy+q*r*.18);x.lineTo(cx+p*r*.62,cy+q*r*.62)}x.stroke();x.fillStyle="#8ffaff";x.beginPath();x.arc(cx,cy,3,0,7);x.fill();x.restore();return}
 if(G.w!=="sniper")return;const r=Math.min(W,H)*.43,cx=W/2,cy=H/2;x.save();x.globalAlpha=a;
 x.fillStyle="#000";x.beginPath();x.rect(0,0,W,H);x.moveTo(cx+r,cy);x.arc(cx,cy,r,0,Math.PI*2,true);x.fill();
 x.strokeStyle="#111a22";x.lineWidth=14;x.beginPath();x.arc(cx,cy,r,0,7);x.stroke();
 x.strokeStyle="#000";x.lineWidth=1.5;x.beginPath();x.moveTo(cx-r,cy);x.lineTo(cx+r,cy);x.moveTo(cx,cy-r);x.lineTo(cx,cy+r);x.stroke();
 x.strokeStyle="#cfefff";x.lineWidth=1;x.beginPath();x.moveTo(cx-r*.3,cy);x.lineTo(cx+r*.3,cy);x.moveTo(cx,cy-r*.3);x.lineTo(cx,cy+r*.3);for(let i=1;i<5;i++){x.moveTo(cx-5,cy+i*r*.07);x.lineTo(cx+5,cy+i*r*.07)}x.stroke();
 x.fillStyle="#ff2a44";x.beginPath();x.arc(cx,cy,2.5,0,7);x.fill();x.restore();
}

/* ---- drawing the world ---- */
const statusColor=hp=>`hsl(${hp*1.2},90%,55%)`;
function drawTargets(t){
 const LOOK={walker:"walker",normal:"walker",still:"biter",stone:"statue",king:"king"};
 for(const z of G.targets){
  if(z.duel||z.boss||z.fruit||z.dead>3)continue;if(z.type!=="king"&&fadeIn(z,culled(z.x,z.z,2),.016)<.02)continue;const d=z.dead,ph=(a,b)=>ease((d-a)/(b-a));
  const held=G.held&&G.held.z===z?G.held:null,a=z.atk;
  const grab=held?1:z.kind&&z.kind!=="swipe"&&z.kind!=="pound"?ease(a/.55)*(a>.7?ease((1.2-a)/.4):1):0,swipe=z.kind==="swipe"?Math.min(.999,a/.85)*(a<1?1:0):0;
  const bite=held&&held.kind==="grab"?ease((held.t-.45)/.3):0,shake=d>0&&d<1.2?Math.sin(d*55)*.07*(1-d/1.4):0,kneel=ph(1,1.7),fall=ph(1.8,2.4)**2;
  const big=z.type==="king"&&z.moving?1:0;
  if(z.frozen>0&&z.hp>0){const f=figure(z.x,z.z,z.head,{scale:z.sc,alpha:.38});f.box(0,.45,.1,.75,.9,.6,"#aee6ff");f.box(.05,1.3,.15,.85,.7,.75,"#c8f0ff");f.box(-.03,1.85,.12,.5,.45,.5,"#e2f8ff")}
  zombieModel(z.x+shake,z.z,z.head,LOOK[z.type],{big,pound:z.kind==="pound"?(a<.5?a/.5:1+Math.min(1,(a-.5)/.2)):0,y:(z.jy||0)+(z.ky||0)+big*Math.abs(Math.sin(z.walk))*.22,scale:z.sc,walk:z.walk,bite,swipe,grab,sleep:z.type==="normal"||z.type==="king"?1-z.wake:0,
   flail:d>0?Math.abs(Math.sin(d*14))*.45*(1-ph(1.6,2.2)):0,jaw:z.hp>0?(bite*.1||(grab*.05)):.08,shut:d>1.6,
   fall:-fall*1.5,drop:1-kneel*.22,alpha:1-ph(2.4,3),tint:z.hurt>0||(d>0&&Math.sin(d*25)>.3)?"#ff3a52":z.frozen>0?"#8fd8ff":undefined});
 }
}
function label(px,py,pz,lines,hp,max=100){
 const v=view(px,py,pz);if(v[2]<.4)return;const[sx,sy]=scr(v),w=Math.max(70,Math.min(130,F*.6/v[2]));
 x.font='800 15px Orbitron,"Noto Sans TC",sans-serif';x.textAlign="center";x.lineWidth=4;x.strokeStyle="rgba(0,0,0,.75)";
 const txt=hp===undefined?lines:lines+" "+hp;x.strokeText(txt,sx,sy-8);x.fillStyle=hp===undefined?"#eaffff":"#fff";x.fillText(txt,sx,sy-8);
 if(hp!==undefined){x.fillStyle="rgba(0,0,0,.6)";x.fillRect(sx-w/2,sy,w,6);x.fillStyle=statusColor(hp/max*100);x.fillRect(sx-w/2,sy,w*hp/max,6)}
}
function effects(){
 const L=T[cfg.lang];
 x.lineCap="round";x.lineJoin="round";
 for(const b of G.beams){for(const[w,col]of b.warm?[[3,"rgba(255,170,60,.5)"],[1.5,"#fff2c8"]]:b.thin?[[7,"rgba(30,130,255,.45)"],[2,"#cdf6ff"]]:[[14,"rgba(30,110,255,.3)"],[6,"rgba(40,160,255,.75)"],[2,"#dff6ff"]]){x.strokeStyle=col;x.globalAlpha=Math.min(1,b.life*(b.thin?11:5));x.lineWidth=w;x.beginPath();for(let i=1;i<b.pts.length;i++)line3(b.pts[i-1],b.pts[i]);x.stroke()}}
 x.globalAlpha=1;
 for(const r of G.rings){const rad=(1-r.life/.7)*6;x.strokeStyle=`rgba(120,220,255,${r.life/.7})`;x.lineWidth=7;x.beginPath();for(let i=0;i<24;i++){const a=i/24*6.283;line3([r.x+Math.cos(a)*rad,.05,r.z+Math.sin(a)*rad],[r.x+Math.cos(a+.24)*rad,.05,r.z+Math.sin(a+.24)*rad])}x.stroke()}
 /* predicted arc while a grenade is in the paw */
 if((G.w==="grenade"&&G.nade||G.w==="ice"&&G.ice)&&G.throwT===0&&!stuck()){const o=origin(),d=aimDir(),v=grenadeVelocity(false,d);if(G.w==="ice")v[1]+=3.4;let p=[o[0]+d[0]*.3,o[1]-.15,o[2]+d[2]*.3];
  for(let i=1;i<60;i++){v[1]-=12*.03;p=p.map((q,k)=>q+v[k]*.03);if(p[1]<.05)break;if(i%2)continue;const q=view(...p);if(q[2]<.3)continue;const[sx,sy]=scr(q);x.fillStyle="rgba(190,255,150,.85)";x.beginPath();x.arc(sx,sy,Math.max(1.5,F*.018/q[2]),0,7);x.fill()}}
 for(const p of G.parts){const v=view(p.x,p.y,p.z);if(v[2]<.3)continue;
  if(p.dig){const[sx,sy]=scr(v);x.font="800 "+Math.max(10,F*.32/v[2]|0)+"px monospace";x.textAlign="center";x.fillStyle=`rgba(70,255,140,${Math.min(1,p.life*1.5)})`;x.shadowColor="#2bff7a";x.shadowBlur=8;x.fillText(p.ch,sx,sy);x.shadowBlur=0;continue}
  if(p.sp){x.strokeStyle=`hsl(${p.h},100%,${55+p.life*100}%)`;x.lineWidth=2.5;x.beginPath();line3([p.x,p.y,p.z],[p.x-p.vx*.045,p.y-p.vy*.045,p.z-p.vz*.045]);x.stroke();continue}const[sx,sy]=scr(v);x.fillStyle=`hsla(${p.h},100%,60%,${Math.min(1,p.life*2)})`;x.beginPath();x.arc(sx,sy,Math.max(1.5,F*.05/v[2]),0,7);x.fill()}
 for(const b of G.booms){const v=view(b.x,b.y,b.z);if(v[2]<.3)continue;const[sx,sy]=scr(v),r=Math.min(Math.max(W,H),F*Math.max(.02,1-b.life*1.3)*4.2*(b.k||1)/v[2])+10,g=x.createRadialGradient(sx,sy,0,sx,sy,r);
  if(b.h!==undefined){g.addColorStop(0,`hsla(${b.h},100%,88%,${b.life*1.8})`);g.addColorStop(.4,`hsla(${b.h},100%,58%,${b.life*1.6})`);g.addColorStop(1,`hsla(${b.h},100%,40%,0)`)}
  else if(b.o){g.addColorStop(0,`rgba(255,250,220,${Math.min(1,b.life*1.8)})`);g.addColorStop(.35,`rgba(255,150,30,${Math.min(1,b.life*1.5)})`);g.addColorStop(.75,`rgba(200,40,0,${b.life*.8})`);g.addColorStop(1,"rgba(60,0,0,0)")}
  else{g.addColorStop(0,b.g?`rgba(220,255,230,${b.life*1.8})`:`rgba(235,253,255,${b.life*1.8})`);g.addColorStop(.4,b.g?`rgba(30,255,120,${b.life*1.6})`:`rgba(40,170,255,${b.life*1.6})`);g.addColorStop(1,b.g?"rgba(0,120,50,0)":"rgba(60,30,220,0)")}x.fillStyle=g;x.beginPath();x.arc(sx,sy,r,0,7);x.fill()}
 if(G.bflash&&G.bflash.t>0){const b=G.bflash,q=b.t/(b.o?.9:.5),gr=x.createRadialGradient(W/2,H/2,0,W/2,H/2,Math.max(W,H)*.75);gr.addColorStop(0,b.o?`rgba(255,245,210,${q*.9*b.k})`:b.g?`rgba(200,255,220,${q*.8*b.k})`:`rgba(220,245,255,${q*.8*b.k})`);gr.addColorStop(.5,b.o?`rgba(255,120,20,${q*.55*b.k})`:b.g?`rgba(30,255,120,${q*.4*b.k})`:`rgba(40,150,255,${q*.4*b.k})`);gr.addColorStop(1,"rgba(0,0,0,0)");x.fillStyle=gr;x.fillRect(0,0,W,H)}
 for(const z of G.targets)if(z.hp>0&&!z.boss&&!(z.duel&&G.duel)&&!(G.held&&G.held.z===z))label(z.x,(z.type==="king"?2.45:2.2)*z.sc,z.z,(z.frozen>0?"❄ ":"")+(z.duel?z.name:z.type==="walker"?L.zname:L[z.type]),z.hp,z.max);
 if(G.robot&&Math.hypot(G.robot.x-G.px,G.robot.z-G.pz)<12)label(G.robot.x,1.55,G.robot.z,Math.hypot(G.robot.x-G.px,G.robot.z-G.pz)<4?L.pressE:"🤖");
 x.textAlign="center";
 for(const p of G.bits){const v=view(p.x,p.y,p.z);if(v[2]<.4)continue;const[sx,sy]=scr(v);x.font="bold "+Math.max(8,F*.09/v[2]|0)+"px monospace";x.fillStyle=`rgba(90,255,170,${Math.min(1,p.life)})`;x.fillText(p.c,sx,sy)}
 for(const p of G.pops){const v=view(p.x,p.y,p.z);if(v[2]<.4)continue;const[sx,sy]=scr(v);x.globalAlpha=Math.min(1,p.life*2);x.font="800 "+(18+Math.min(22,p.n*.4))+'px Orbitron,sans-serif';
  x.lineWidth=4;x.strokeStyle="#000";x.strokeText("-"+p.n,sx,sy);x.fillStyle=p.n>=50?"#ff4a5e":p.n>=20?"#ffd54a":"#fff";x.fillText("-"+p.n,sx,sy)}
 x.globalAlpha=1;
}
 function fruits(){
 for(const p of [...G.fruits].sort((a,b)=>view(b.x,b.y,b.z)[2]-view(a.x,a.y,a.z)[2])){const v=view(p.x,p.y,p.z);if(v[2]<.35)continue;const[sx,sy]=scr(v),r=Math.min(120,F*p.size/v[2]);
  x.save();x.translate(sx,sy);x.rotate(p.r);x.globalAlpha=Math.min(1,p.life*1.5);const disc=(cx,cy,rr,col)=>{x.fillStyle=col;x.beginPath();x.arc(cx,cy,rr,0,7);x.fill()};
  if(p.kind==="melon"){x.fillStyle="#2e8b3d";x.beginPath();x.arc(0,0,r,0,Math.PI);x.fill();x.fillStyle="#d9f3c4";x.beginPath();x.arc(0,0,r*.86,0,Math.PI);x.fill();x.fillStyle="#ff4256";x.beginPath();x.arc(0,0,r*.74,0,Math.PI);x.fill();for(const a of[-.4,0,.4])disc(a*r,r*(.3+Math.abs(a)*.1),r*.07,"#2a1a14")}
  else if(p.kind==="orange"){disc(0,0,r*.8,"#ff9a1f");disc(0,0,r*.66,"#ffd27a");x.strokeStyle="#ff9a1f";x.lineWidth=r*.08;for(let i=0;i<6;i++){x.beginPath();x.moveTo(0,0);x.lineTo(Math.cos(i*1.047)*r*.66,Math.sin(i*1.047)*r*.66);x.stroke()}}
  else if(p.kind==="apple"){disc(-r*.24,0,r*.56,"#e5263a");disc(r*.24,0,r*.56,"#e5263a");disc(-r*.3,-r*.18,r*.13,"#ff9aa6");x.strokeStyle="#6b4a2b";x.lineWidth=r*.12;x.beginPath();x.moveTo(0,-r*.45);x.lineTo(r*.12,-r*.8);x.stroke();x.fillStyle="#4caf50";x.beginPath();x.ellipse(r*.33,-r*.68,r*.24,r*.11,-.5,0,7);x.fill()}
  else if(p.kind==="banana"){x.strokeStyle="#ffd93b";x.lineCap="round";x.lineWidth=r*.45;x.beginPath();x.arc(0,-r*.55,r,.6,2.55);x.stroke();disc(Math.cos(.6)*r,-r*.55+Math.sin(.6)*r,r*.12,"#5c4a1e")}
  else{for(const[a,b]of[[-.4,-.35],[.1,-.45],[.45,-.2],[-.2,.05],[.25,.12],[0,.5]]){disc(a*r,b*r,r*.3,"#7b3fb8");disc(a*r-r*.08,b*r-r*.08,r*.08,"#c9a2ee")}}
  x.restore()}
}
function hud(t){
 const L=T[cfg.lang];x.textBaseline="alphabetic";
 if(G.ghost>0){x.fillStyle="rgba(90,170,255,.2)";x.fillRect(0,0,W,H);x.textAlign="center";x.font='800 '+Math.min(30,W/16)+'px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=5;x.strokeStyle="rgba(0,10,40,.8)";
  for(const[txt,y]of[[L.ghost,H*.2],[Math.ceil(G.ghost)+" "+L.revive,H*.2+44]]){x.strokeText(txt,W/2,y);x.fillStyle="#d8f6ff";x.fillText(txt,W/2,y)}}
 if(G.power>0){const q=Math.min(1,G.power/5),pu=1+Math.sin(performance.now()/90)*.04;x.save();x.globalAlpha=Math.min(1,G.power);x.textAlign="center";x.translate(W/2,H*.32);x.scale(pu,pu);x.font='900 '+Math.min(70,W/10)+'px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=8;x.strokeStyle="#001a33";x.shadowColor="#5fe8ff";x.shadowBlur=30;x.strokeText(L.power,0,0);x.fillStyle=`hsl(${(performance.now()/6)%360},100%,70%)`;x.fillText(L.power,0,0);x.shadowBlur=0;x.font='700 '+Math.min(24,W/30)+'px "Noto Sans TC",sans-serif';x.lineWidth=5;x.strokeText(L.lockhint,0,46);x.fillStyle="#eaffff";x.fillText(L.lockhint,0,46);x.restore()}
 if(G.dance==="takel"||G.dance==="exercise"){x.textAlign="center";x.font='800 '+Math.min(26,W/20)+'px "Noto Sans TC",sans-serif';x.lineWidth=5;x.strokeStyle="#000";x.strokeText(L.nodance,W/2,H*.18);x.fillStyle="#ffe9a8";x.fillText(L.nodance,W/2,H*.18)}
 const msg=G.note>0?L.down:L[LINE[G.step]];
 if(msg){x.font='800 '+Math.min(20,W/22)+'px Orbitron,"Noto Sans TC",sans-serif';const w=Math.min(W-20,x.measureText(msg).width+56);
  x.fillStyle="rgba(3,22,55,.78)";x.fillRect(W/2-w/2,56,w,48);x.strokeStyle="#5fd8ff";x.lineWidth=1;x.strokeRect(W/2-w/2,56,w,48);x.fillStyle="#e6fbff";x.textAlign="center";x.fillText(msg,W/2,87,w-20)}
 x.textAlign="center";x.fillStyle="#9fdcf5";
 if(G.practice&&!G.duel&&!G.boss){x.font='13px "Noto Sans TC",sans-serif';x.fillText(G.map==="rail"?rt("keys"):L.keys,W/2,24,W-20)}
 if(!locked()&&!G.paused&&G.step!=="intro"&&G.step!=="done"){x.font='14px "Noto Sans TC",sans-serif';x.fillStyle="#9fdcf5";x.fillText(L.lock,W/2,(G.duel||G.boss)?118:G.practice?46:126,W-20)}
 const by=H-62;x.textAlign="left";
 x.fillStyle="rgba(2,14,38,.72)";x.fillRect(10,by-36,292,90);
 x.fillStyle="#dff6ff";x.font='800 14px Orbitron,"Noto Sans TC",sans-serif';x.fillText(nick,22,by-16);
 x.fillStyle="#ff3b55";x.beginPath();x.moveTo(32,by+16);x.bezierCurveTo(14,by+4,22,by-10,32,by);x.bezierCurveTo(42,by-10,50,by+4,32,by+16);x.fill();
 x.fillStyle="rgba(0,20,50,.8)";x.fillRect(58,by-1,180,12);x.fillStyle="#ff3b55";x.fillRect(58,by-1,180*G.hp/100,12);x.strokeStyle="#ffd0d6";x.lineWidth=1;x.strokeRect(58,by-1,180,12);
 x.fillStyle="#fff";x.font="800 12px Orbitron,sans-serif";x.fillText(Math.ceil(G.hp)+"/100",244,by+10);
 const sy=by+30;x.fillStyle="#8fe0ff";x.beginPath();x.moveTo(22,sy-6);x.lineTo(30,sy-6);x.quadraticCurveTo(32,sy+2,42,sy+4);x.quadraticCurveTo(47,sy+6,45,sy+11);x.lineTo(22,sy+11);x.fill();
 x.fillStyle="rgba(0,20,50,.8)";x.fillRect(58,sy-1,180,12);x.fillStyle=G.tired?"#4a6d99":"#1e90ff";x.fillRect(58,sy-1,180*G.stamina,12);x.strokeRect(58,sy-1,180,12);
 x.fillStyle="#dff6ff";x.font="500 11px Orbitron,sans-serif";x.fillText("(Shift)",244,sy+9);
 if(G.hasGun){
  x.fillStyle="rgba(2,14,38,.78)";x.fillRect(W-200,H-132,190,122);weaponIcon(x,W-105,H-90,160,G.w);
  x.textAlign="right";x.fillStyle="#dff6ff";x.font='800 14px Orbitron,"Noto Sans TC",sans-serif';x.fillText(wname(G.w),W-20,H-42);
  const a=G.ammo[G.w],txt=G.w==="shield"?"🛡 "+Math.ceil(G.shieldHp||0):G.w==="katana"?(G.raiseCd>0?"⟲ "+Math.ceil(G.raiseCd):""):G.w==="fists"||G.w==="hook"||KNIVES.includes(G.w)?"":G.w==="super"?"∞":G.w==="food"?"":G.w==="grenade"?G.nade+"/1":G.w==="ice"?G.ice+"/5":G.w==="shuriken"?a.mag+"/∞":a.mag+"/"+a.res;
  x.font="800 24px Orbitron,sans-serif";x.fillStyle=(G.w==="grenade"?G.nade:G.w==="ice"?G.ice:a.mag||!GUNS[G.w].mag)?"#7fe9ff":"#ff5a6e";x.fillText(txt,W-20,H-18);
 }
 if(G.ads<.5&&!G.dance){const two=false,offs=[0],sz=1;for(const ox of offs)drawXh(x,W/2+ox,H/2,sz)}
 if(matchMedia("(pointer:coarse)").matches){x.textAlign="center";x.font='14px "Noto Sans TC",sans-serif';x.fillStyle="#ffd36a";x.fillText(L.pc,W/2,148,W-20)}
}
function pickup(t){
 const p=G.pickup;if(!p)return;const v=view(p.x,.95+Math.sin(t/400)*.08,p.z);if(v[2]<.6)return;
 const[sx,sy]=scr(v),w=F*1.3/v[2];
 x.strokeStyle="#6ff3ff";x.lineWidth=2;x.beginPath();for(let i=0;i<24;i++){const a=i/24*6.283,b=(i+1)/24*6.283;line3([p.x+Math.cos(a)*.8,0,p.z+Math.sin(a)*.8],[p.x+Math.cos(b)*.8,0,p.z+Math.sin(b)*.8])}x.stroke();
 weaponIcon(x,sx,sy,w*1.1,"rifle");
}
function gameFrame(t,dt){
 if(!G)return;
 if(G.cine){if(!G.paused&&!busy)G.cine.t+=dt/1000;cineFrame(t);if(G.cine&&G.cine.t>G.cine.total)endCine();return}
 if((!G.paused||G.soft)&&!busy)update(dt);if(!G)return;
 const zoomTo=G.w==="sniper"?3.4:G.w==="super"?1.4:G.w==="rifle"?.4:.3;
 F=Math.max(W,H*1.2)*.62*(1+G.ads*zoomTo)*(G.slide>0?.94:1);
 if(G.dance&&G.ghost<=0){const back=2.7,p=Math.max(-.9,Math.min(.35,G.pitch-.16));setCamera(G.px-Math.sin(G.yaw)*back*Math.cos(p),Math.max(.4,.85+G.y-Math.sin(p)*back),G.pz-Math.cos(G.yaw)*back*Math.cos(p),G.yaw,p)}
 else if(G.duel&&G.hp<=0&&G.duel.phase!=="over"&&typeof specTarget==="function"&&specTarget()){const sp=specTarget();setCamera(sp.x,1.55+Math.abs(Math.sin(sp.walk||0))*.05*(sp.moving?1:0),sp.z,sp.head,0)}
 else setCamera(G.px,eye()+Math.sin(G.clock*70)*.04*G.shake,G.pz,G.yaw,G.pitch);
 if(G.map==="arena"){arenaMap(t);arenaProps(t)}else if(G.map==="rail"){railMap(t);railProps(t)}else if(G.map==="station"){stationMap(t)}else if(G.map==="white"){whiteMap(t)}else if(G.map==="desert"){desertMap(t)}else digitMap(t);
 if(G.duel||G.boss)duelBounds();
 drawTargets(t);duelDraw(t);
 if(G.clocks)for(const c of G.clocks){const R=2.2,a=c.k*3.2,a2=c.k*.6;x.strokeStyle=`rgba(247,197,42,${Math.min(1,c.t)})`;x.lineWidth=5;x.beginPath();circle3(c.x,c.z,R,.05);circle3(c.x,c.z,R*.92,.05);for(let i=0;i<12;i++){const t_=i/12*6.283;line3([c.x+Math.sin(t_)*R*.8,.06,c.z+Math.cos(t_)*R*.8],[c.x+Math.sin(t_)*R*.92,.06,c.z+Math.cos(t_)*R*.92])}x.stroke();x.strokeStyle=`rgba(255,255,255,${Math.min(1,c.t)})`;x.lineWidth=9;x.beginPath();line3([c.x,.07,c.z],[c.x+Math.sin(a2)*R*.55,.07,c.z+Math.cos(a2)*R*.55]);x.stroke();x.strokeStyle=`rgba(230,60,50,${Math.min(1,c.t)})`;x.lineWidth=5;x.beginPath();line3([c.x,.08,c.z],[c.x+Math.sin(a)*R*.85,.08,c.z+Math.cos(a)*R*.85]);x.stroke()}
 if(G.dance&&G.ghost<=0){const f=!!keys.KeyW-!!keys.KeyS,r=!!keys.KeyD-!!keys.KeyA,moving=!!(f||r);
  /* standing still the cat turns to the camera; on the move it faces where it is going */
  playerCat(G.px,G.pz,moving?Math.atan2(G.dx,G.dz):G.dance==="ninja"?G.yaw+2.1:G.yaw+Math.PI,G.dance,t,{moving,y:G.y})}
 if(G.robot)robotModel(G.robot.x,G.robot.z,Math.atan2(G.px-G.robot.x,G.pz-G.robot.z),t);
 for(const p of G.shots){if(p.kind==="star"||p.kind==="bub")continue;const f=figure(p.x,p.z,Math.atan2(p.vx,p.vz),{y:p.y,fall:p.r||0});
  if(p.kind==="mag"){f.box(0,0,0,.08,.26,.13,p.w==="rifle"?"#1f6fd0":"#2fb6e8");continue}
  if(p.kind==="ice"){if(p.clock){f.box(0,0,0,.34,.34,.14,"#f7c52a");f.box(0,0,.08,.27,.27,.02,"#fff9e6");f.box(-.13,.2,0,.12,.1,.1,"#d9a21b");f.box(.13,.2,0,.12,.1,.1,"#d9a21b");f.box(0,.03,.1,.02,.1,.01,"#222");f.box(.03,0,.1,.08,.02,.01,"#c0302a")}else if(p.alt){const wag=Math.sin(G.clock*30)*.06;f.box(0,0,0,.14,.17,.5,"#9fb4c6");f.box(0,-.05,.02,.13,.07,.46,"#e7eef5");f.box(0,.06,0,.04,.07,.3,"#5f7c93");f.box(wag,0,-.32,.03,.24,.1,"#7f9bb2");f.box(wag,0,-.38,.03,.3,.08,"#7f9bb2");f.box(.075,.04,.2,.02,.05,.05,"#111");f.box(-.075,.04,.2,.02,.05,.05,"#111");f.box(0,-.01,.26,.1,.06,.08,"#9fb4c6")}else f.box(0,0,0,.18,.18,.18,kSkin().ice,{alpha:.85});continue}
  if(p.kind==="rocket"){f.beam([0,0,-.3],[0,0,.1],.1,.12,"#5f7236");f.beam([0,0,.1],[0,0,.35],.16,.02,"#5f7236")}else{const rd=Math.sin(Math.PI*Math.max(0,Math.min(1,1-p.life))),col=mixHex(kSkin().nade,rd);f.box(0,0,0,.13,.15,.13,col);f.box(0,.1,0,.05,.05,.05,kSkin().fuse,{glow:true})}}
 if(G.ghost>0&&!(G.duel&&G.hp<=0)){const up=Math.min(1,(10-G.ghost)/1.2);let cx=G.px+Math.sin(G.yaw)*2.3,cz=G.pz+Math.cos(G.yaw)*2.3;
  catModel(cx,cz,Math.atan2(G.px-cx,G.pz-cz),3,t,1.5,{y:eye()-1.65+up*.2+Math.sin(t/350)*.08,alpha:.65})}
 flushFaces();
 if(G.map==="arena")arenaBeams();
 pickup(t);effects();
 for(const p of G.shots)if(p.kind==="bub"){const v=view(p.x,p.y,p.z);if(v[2]>.3){const[sx,sy]=scr(v);bubbleShape(x,sx,sy,Math.max(3,F*.16*p.r2/v[2]))}}
 for(const p of G.shots)if(p.kind==="star"){const v=view(p.x,p.y,p.z);if(v[2]>.3){const[sx,sy]=scr(v);if(p.shield)shieldShape(x,sx,sy,Math.max(6,F*.5/v[2]),1,0);else starShape(x,sx,sy,Math.max(5,F*.22/v[2]),p.alt?0:t/28)}}
 /* blue fire on everything that flies */
 for(const p of G.shots){const v=view(p.x,p.y,p.z);if(v[2]<.6||p.kind==="mag"||p.kind==="bub")continue;const[sx,sy]=scr(v);flame(sx,sy,Math.min(60,F*(p.kind==="rocket"?.16:.09)/v[2]),t,5,.5)}
 fruits();
 if(G.duel&&G.hp<=0&&typeof specTarget==="function"&&specTarget()){}else if(!G.dance||G.ghost>0){viewModel(t);scope()}
 if(G.drawT<.45&&!G.dance&&G.ghost<=0){const q=G.drawT/.45;x.save();x.strokeStyle=`rgba(160,240,255,${(1-q)*.7})`;x.lineWidth=5*(1-q);x.beginPath();x.arc(W*.62,H*.72,60+q*280,0,7);x.stroke();x.restore()}
 if(G.iced>0){const g=x.createRadialGradient(W/2,H/2,Math.min(W,H)*.25,W/2,H/2,Math.max(W,H)*.65);g.addColorStop(0,"rgba(170,225,255,.14)");g.addColorStop(1,"rgba(215,245,255,.85)");x.fillStyle=g;x.fillRect(0,0,W,H);
  for(let i=0;i<16;i++)iceCube(x,i%2?hash(i)*W*.16:W-hash(i)*W*.16,hash(i+30)*H,22+hash(i+60)*46,hash(i+90)*6);
  x.textAlign="center";x.font='800 26px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=5;x.strokeStyle="#0b3a66";const txt=T[cfg.lang].iced+" "+Math.ceil(G.iced);x.strokeText(txt,W/2,H*.2);x.fillStyle="#eafaff";x.fillText(txt,W/2,H*.2)}
 for(const c of G.casings){x.save();x.translate(c.x,c.y);x.rotate(c.r);x.fillStyle="#d9a63a";x.fillRect(-12,-5,24,10);x.fillStyle="#8a641a";x.fillRect(8,-5,4,10);x.restore()}
 if(G.ouch>0&&G.ghost<=0){const r=x.createRadialGradient(W/2,H/2,Math.min(W,H)*.2,W/2,H/2,Math.max(W,H)*.7);r.addColorStop(0,"rgba(255,0,30,0)");r.addColorStop(1,`rgba(220,0,35,${G.ouch})`);x.fillStyle=r;x.fillRect(0,0,W,H)}
 for(const p of G.fw){x.globalAlpha=Math.min(1,p.life);x.fillStyle=`hsl(${p.h},100%,65%)`;x.beginPath();x.arc(p.x,p.y,2.6,0,7);x.fill()}x.globalAlpha=1;
 hud(t);
 if(G.map==="rail")railHud(t);
 if(G.duel)duelHud(t);
 if(G.boss)bossHud(t);
}

addEventListener("click",e=>{if(e.target.closest&&e.target.closest("button"))SFX.ui()});
</script>
<script>/* ===== 蒸汽列車 (map "rail"): keep the boiler fed, ride 10000 m, shop at stations, fight what climbs aboard ===== */
const RAIL={goal:10000,vmax:12,spacing:1500,startZ:20,coalSec:30,count:7};
const RT={
zh:{shop:"商店",coal1:"煤炭 ×1",coal5:"煤炭 ×5",ammo:"補滿目前武器彈藥",heal:"醫療包 +50 血量",g3:"手榴彈 ×3",i2:"冰塊 ×2",own:"已擁有",money:"金錢",coalN:"煤炭",fuel:"爐火",speed:"車速",leave:"離開",
 none:"沒有這類武器",brakeOn:"煞車：開",brakeOff:"煞車：放開",stoke:"按 Q 添煤",stokeNone:"沒有煤炭！去商店買或搜刮",enter:"按 Q 進入商店",loot:"按 Q 搜刮",nopay:"錢不夠",bought:"已購買",
 keys:"1-4 武器・Q 互動(添煤/商店/搜刮)・B 煞車・G 投擲・F 快速攻擊・C 滑鏟・Esc 離開",next:"下一間商店",finish:"終點",win:"抵達終點！",winSub:"你把列車開了 10000 公尺",
 gotCoal:"煤炭",gotMoney:"金錢",gotAmmo:"彈藥補給",gotNade:"手榴彈 +1",empty:"空了",start:"按 B 放開煞車，開始出發",dist:"距離",off:"爐火熄了！列車停下"},
ja:{shop:"ショップ",coal1:"石炭 ×1",coal5:"石炭 ×5",ammo:"今の武器の弾を補充",heal:"救急キット +50",g3:"手榴弾 ×3",i2:"氷 ×2",own:"所持済み",money:"お金",coalN:"石炭",fuel:"火力",speed:"速度",leave:"出る",
 none:"その武器は持っていません",brakeOn:"ブレーキ：オン",brakeOff:"ブレーキ：解除",stoke:"Qで石炭をくべる",stokeNone:"石炭がない！",enter:"Qでショップへ",loot:"Qで探索",nopay:"お金が足りない",bought:"購入",
 keys:"1-4 武器・Q 操作・B ブレーキ・G 投擲・F 近接・C スライディング・Esc 退出",next:"次のショップ",finish:"ゴール",win:"ゴール到着！",winSub:"列車で10000m走破",
 gotCoal:"石炭",gotMoney:"お金",gotAmmo:"弾薬",gotNade:"手榴弾 +1",empty:"空っぽ",start:"Bでブレーキ解除して出発",dist:"距離",off:"火が消えた！停車"},
en:{shop:"Shop",coal1:"Coal ×1",coal5:"Coal ×5",ammo:"Refill current weapon ammo",heal:"Medkit +50 HP",g3:"Grenades ×3",i2:"Ice ×2",own:"Owned",money:"Money",coalN:"Coal",fuel:"Fire",speed:"Speed",leave:"Leave",
 none:"No weapon in this slot",brakeOn:"Brake: ON",brakeOff:"Brake: OFF",stoke:"Press Q to shovel coal",stokeNone:"No coal! Buy or loot some",enter:"Press Q to shop",loot:"Press Q to loot",nopay:"Not enough money",bought:"Bought",
 keys:"1-4 weapons · Q use (coal/shop/loot) · B brake · G throw · F punch · C slide · Esc leave",next:"Next shop",finish:"Finish",win:"You made it!",winSub:"10000 m by rail",
 gotCoal:"Coal",gotMoney:"Money",gotAmmo:"Ammo",gotNade:"Grenade +1",empty:"Empty",start:"Press B to release the brake",dist:"Distance",off:"Fire is out! The train stops"}};
const rt=k=>(RT[cfg.lang]||RT.zh)[k]||RT.zh[k]||k;
const SLOTS=[["rifle","shotgun","rpg","super","sniper"],["revolver","shuriken","hook"],["fists","katana"],["grenade","ice"]];
const stationZ=i=>10+RAIL.spacing*i,finishZ=()=>RAIL.startZ+RAIL.goal;
const crateAt=k=>({x:(k%2?1:-1)*(10+hash(k+7)*5),z:430+k*410+hash(k*3)*120});
const CRATES=24;
const railFlash=m=>{if(!G||!G.rail)return;G.rail.msg=m;G.rail.msgT=2.4};
const setVar=id=>{if(SLOTS[0].includes(id))loadout=id;else if(SLOTS[1].includes(id))side=id;else if(SLOTS[2].includes(id))meleeW=id;else nadeW=id};

function railInit(){
 G.rail={z:RAIL.startZ,v:0,fuel:25,coal:0,brake:true,smoke:[],smT:0,spawnT:7,msg:"",msgT:0,win:0,king:0,opened:{},furn:0,phase:0,saved:{loadout,side,meleeW,nadeW}};
 G.own={fists:true};G.money=200;G.px=0;G.pz=RAIL.startZ-12;G.yaw=0;G.pitch=0;G.hasGun=true;G.w="fists";G.robot=null;G.targets=[];
 for(const k in G.ammo)G.ammo[k]={mag:0,res:0};
 G.nade=0;G.ice=0;loadout="rifle";side="revolver";meleeW="fists";nadeW="grenade";
 setTimeout(()=>railFlash(rt("start")),600);
}
function railEnd(){if(G&&G.rail&&G.rail.saved){({loadout,side,meleeW,nadeW}=G.rail.saved)}}

function railSlot(slot){
 const have=slot.filter(id=>G.own[id]);if(!have.length){railFlash(rt("none"));return}
 const i=have.indexOf(G.w);if(i>=0&&have.length===1)return;
 const id=have[(i+1)%have.length];setVar(id);equip(id,true);
}
function railKey(e){
 const c=e.code;
 if(c==="KeyE"||c==="Digit5")return true;
 const n={Digit1:0,Digit2:1,Digit3:2,Digit4:3}[c];
 if(n!==undefined){if(!e.repeat)railSlot(SLOTS[n]);return true}
 if(c==="KeyQ"){if(!e.repeat)railUse();return true}
 if(c==="KeyB"){if(!e.repeat){const R=G.rail;R.brake=!R.brake;SFX.click();railFlash(R.brake?rt("brakeOn"):rt("brakeOff"))}return true}
 return false;
}
const nearFurnace=()=>Math.hypot(G.px,G.pz-(G.rail.z-6.7))<2.5;
const nearShop=()=>{for(let i=0;i<RAIL.count;i++)if(Math.hypot(G.px-7,G.pz-stationZ(i))<5.5)return true;return false};
const nearCrate=()=>{for(let k=0;k<CRATES;k++){if(G.rail.opened[k])continue;const c=crateAt(k);if(c.z<finishZ()&&Math.hypot(G.px-c.x,G.pz-c.z)<3)return k}return -1};
function railUse(){
 if(G.ghost>0||G.held||G.thrown||G.iced>0||G.dance||G.rail.win)return;const R=G.rail;
 if(nearFurnace()){if(R.coal>0){R.coal--;R.fuel=Math.min(120,R.fuel+RAIL.coalSec);R.furn=.6;noise(.25,500,90,.6);beep(180,90,.15,"square");SFX.chime()}else railFlash(rt("stokeNone"));return}
 if(nearShop()){openShop();return}
 const k=nearCrate();
 if(k>=0){R.opened[k]=true;const r=Math.random();SFX.chime();noise(.2,900,200,.5);
  if(r<.4){const n=2+(Math.random()*3|0);R.coal+=n;railFlash(rt("gotCoal")+" +"+n)}
  else if(r<.8){const n=25+(Math.random()*46|0);G.money+=n;railFlash(rt("gotMoney")+" +$"+n)}
  else{const a=G.ammo[G.w];if(a&&GUNS[G.w].mag&&G.own[G.w]){a.res=GUNS[G.w].res;railFlash(rt("gotAmmo"))}else{G.nade++;G.own.grenade=true;railFlash(rt("gotNade"))}}}
}

/* ---------- shop ---------- */
let shopBox=null;
(function(){shopBox=document.createElement("div");shopBox.id="shop";shopBox.className="modal";document.body.appendChild(shopBox);MODALS.push("shop");
 const st=document.createElement("style");st.textContent="#shop .panel{width:min(900px,96vw);max-width:none;max-height:92vh;overflow:auto;box-sizing:border-box}#shop .sg{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:8px;margin:10px 0}@media(max-width:720px){#shop .sg{grid-template-columns:repeat(2,minmax(0,1fr))}}#shop .sg button{display:flex;flex-direction:column;align-items:center;gap:4px;font-size:14px;padding:8px 6px}#shop .sg canvas{position:static;width:100%;height:auto;border-radius:6px;background:rgba(5,20,45,.55)}#shop .sg button:disabled{opacity:.5}#shop .sg b{font-size:15px;color:#ffe38a}";document.head.appendChild(st)})();
function paintIcon(g,icon){
 g.clearRect(0,0,200,96);
 if(icon==="coal"||icon==="coal5"){const n=icon==="coal"?2:6;g.fillStyle="#17171b";g.strokeStyle="#3a3a42";g.lineWidth=2;
  for(let i=0;i<n;i++){const cx=100+(i-(n-1)/2)*(n>2?20:34),cy=62-(i%2)*16-(n>2?(i%3)*5:0),r=n>2?20:26;g.beginPath();g.moveTo(cx-r,cy+r*.5);g.lineTo(cx-r*.5,cy-r*.8);g.lineTo(cx+r*.6,cy-r*.7);g.lineTo(cx+r,cy+r*.3);g.lineTo(cx+r*.2,cy+r*.8);g.closePath();g.fill();g.stroke();g.fillStyle="#ff7a2a";g.fillRect(cx-r*.2,cy-r*.2,4,4);g.fillStyle="#17171b"}return}
 if(icon==="heal"){g.fillStyle="#f4f4f4";g.strokeStyle="#9aa";g.lineWidth=3;g.beginPath();g.roundRect(55,18,90,62,10);g.fill();g.stroke();g.fillStyle="#e23b3b";g.fillRect(93,28,14,42);g.fillRect(79,42,42,14);return}
 if(icon==="ammo"){for(let i=0;i<4;i++){const cx=62+i*26;g.fillStyle="#c79a45";g.fillRect(cx-8,44,16,32);g.fillStyle="#8a641a";g.fillRect(cx-8,70,16,6);g.fillStyle="#b87333";g.beginPath();g.moveTo(cx-8,44);g.quadraticCurveTo(cx,16,cx+8,44);g.fill()}return}
 weaponIcon(g,100,48,170,icon);
}
const ITEMS=()=>{const L=T[cfg.lang]||T.zh,wn=id=>L["w_"+id]||id,R=G.rail,gun=(id,p)=>({icon:id,n:wn(id),p,own:!!G.own[id],buy(){G.own[id]=true;G.ammo[id]={mag:GUNS[id].mag,res:GUNS[id].res};setVar(id)}}),
  tool=(id,p)=>({icon:id,n:wn(id),p,own:!!G.own[id],buy(){G.own[id]=true;setVar(id)}});
 return[
  {icon:"coal",n:rt("coal1"),p:8,buy(){R.coal++}},{icon:"coal5",n:rt("coal5"),p:40,buy(){R.coal+=5}},
  gun("rifle",120),gun("shotgun",180),gun("revolver",80),gun("sniper",260),gun("rpg",350),gun("super",420),
  tool("katana",100),tool("hook",90),
  {icon:"shuriken",n:wn("shuriken"),p:60,own:!!G.own.shuriken,buy(){G.own.shuriken=true;G.ammo.shuriken={mag:GUNS.shuriken.mag,res:Infinity};setVar("shuriken")}},
  {icon:"grenade",n:rt("g3"),p:45,buy(){G.nade+=3;G.own.grenade=true}},{icon:"ice",n:rt("i2"),p:40,buy(){G.ice+=2;G.own.ice=true}},
  {icon:"ammo",n:rt("ammo"),p:25,off:!(GUNS[G.w].mag&&G.own[G.w]),buy(){G.ammo[G.w].res=GUNS[G.w].res;G.ammo[G.w].mag=GUNS[G.w].mag}},
  {icon:"heal",n:rt("heal"),p:30,off:G.hp>=100,buy(){G.hp=Math.min(100,G.hp+50)}}]};
function buildShop(){
 shopBox.innerHTML="";const p=document.createElement("div");p.className="panel";const h=document.createElement("h2");h.textContent=rt("shop")+"  $"+G.money;p.appendChild(h);
 const g=document.createElement("div");g.className="sg";
 for(const it of ITEMS()){const b=document.createElement("button"),c=document.createElement("canvas");c.width=200;c.height=96;paintIcon(c.getContext("2d"),it.icon);
  const nm=document.createElement("span"),pr=document.createElement("b");nm.textContent=it.n;pr.textContent=it.own?rt("own"):"$"+it.p;b.append(c,nm,pr);b.disabled=!!it.own||!!it.off||G.money<it.p;
  b.onclick=()=>{if(G.money<it.p){railFlash(rt("nopay"));return}G.money-=it.p;it.buy();SFX.chime();buildShop()};g.appendChild(b)}
 p.appendChild(g);const d=document.createElement("button");d.textContent=rt("leave");d.onclick=()=>{SFX.click();resume()};p.appendChild(d);shopBox.appendChild(p)}
function openShop(){buildShop();SFX.chime();pause("shop")}

/* ---------- solid parts of the train and the station huts ---------- */
function railSolids(){
 if(!G.rail)return[];
 const R=G.rail,z=R.z,S=[],A=(x0,x1,a,b,top,tall,ht)=>S.push({x0,x1,z0:z+a,z1:z+b,top,tall,rel:1,ht});
 A(-.95,.95,-6.3,-.1,3.1,1);A(-1.14,-.9,-4.9,-.3,1.25,1);A(.9,1.14,-4.9,-.3,1.25,1);A(-1,1,-.1,1.2,.8,0);
 for(const sx of[-1,1]){A(sx>0?1.08:-1.22,sx>0?1.22:-1.08,-9.15,-6.25,3.6,1);A(sx>0?1.05:-1.17,sx>0?1.17:-1.05,-12.6,-9.0,.95,0,2.2);A(sx>0?1.15:-1.27,sx>0?1.27:-1.15,-20,-13,.95,0,3)}
 for(let i=0;i<RAIL.count;i++){const zs=stationZ(i);if(Math.abs(zs-z)>80)continue;
  S.push({x0:11.3,x1:11.7,z0:zs-2.7,z1:zs+2.7,top:2.9,tall:1},{x0:6.3,x1:11.7,z0:zs-2.7,z1:zs-2.5,top:2.9,tall:1},{x0:6.3,x1:11.7,z0:zs+2.5,z1:zs+2.7,top:2.9,tall:1},{x0:7,x1:7.8,z0:zs-1.9,z1:zs+1.9,top:1.2,tall:0})}
 return S}
function solidPush(S,o,r,zomb,feetY){
 for(const b of S){if(zomb&&!b.tall)continue;if(!zomb&&feetY>=b.top-.15)continue;
  const L=b.x0-r,Rr=b.x1+r,F=b.z0-r,Bk=b.z1+r;if(o.x<=L||o.x>=Rr||o.z<=F||o.z>=Bk)continue;
  const dl=o.x-L,dr=Rr-o.x,df=o.z-F,db=Bk-o.z,m=Math.min(dl,dr,df,db);
  if(m===dl)o.x=L;else if(m===dr)o.x=Rr;else if(m===df)o.z=F;else o.z=Bk}}
function rayBox(o,d,b){let t0=0,t1=1e9,ax=-1,sg=0;
 for(const[p,v,lo,hi,i]of[[o[0],d[0],b.x0,b.x1,0],[o[1],d[1],0,b.top,1],[o[2],d[2],b.z0,b.z1,2]]){
  if(Math.abs(v)<1e-8){if(p<lo||p>hi)return null;continue}
  let a=(lo-p)/v,c=(hi-p)/v;if(a>c)[a,c]=[c,a];
  if(a>t0){t0=a;ax=i;sg=-Math.sign(v)}if(c<t1)t1=c;if(t0>t1)return null}
 return ax<0?null:{t:t0,axis:ax,sign:sg}}
/* grapple: zombies are yanked to you; train and hut walls pull you in, then you fly along the wall; ground and roofs give a dash */
function hookFire(){

 if(G.hook||(G.hookCd||0)>0||stuck()||G.dance)return;
 const o=origin(),d=aimDir(),S=railSolids();let best=null;
 const zh=nearestHit(o,d,45);if(zh)best={t:zh.dist,kind:"zombie",z:zh.z};
 for(const b of S){const h=rayBox(o,d,b.ht?{...b,top:b.ht}:b);if(h&&h.t<45&&(!best||h.t<best.t))best={t:h.t,kind:h.axis===1?"top":"wall",axis:h.axis,sign:h.sign,rel:b.rel}}
 if(d[1]<-.02){const t=-o[1]/d[1];if(t<45&&(!best||t<best.t))best={t,kind:"ground"}}
 G.recoil=1;G.flash=60;noise(.12,2500,500,.5);beep(900,300,.12,"square");
 if(!best){G.hookCd=.15;return}
 G.hookCd=.15;const ax=o[0]+d[0]*best.t,ay=o[1]+d[1]*best.t,az=o[2]+d[2]*best.t;
 G.hook={...best,ax,ay,az,t:0};
 if(best.kind==="wall"){G.hook.dir=best.axis===0?(Math.abs(d[2])<.2?1:Math.sign(d[2])):(Math.abs(d[0])<.2?1:Math.sign(d[0]))}
 if(best.kind==="ground"||best.kind==="top"){const dx=ax-G.px,dz=az-G.pz,l=Math.hypot(dx,dz)||1;G.vx+=dx/l*14;G.vz+=dz/l*14;G.vy=7;G.y=Math.max(G.y,.01);G.jumps=1}
}
function hookStep(s,dz){
 const H=G.hook;if(!H)return;H.t+=s;if(H.rel)H.az+=dz;
 if(H.kind==="zombie"){const z=H.z;if(z.hp>0){const dx=G.px-z.x,dd=G.pz-z.z,l=Math.hypot(dx,dd)||1;if(l>1.6){const st=Math.min(l-1.6,34*s);z.x+=dx/l*st;z.z+=dd/l*st}z.rest=Math.max(z.rest||0,1.4);z.kind=null;z.atk=0;z.kb=null}
  if(H.t>.45||z.hp<=0)G.hook=null;return}
 if(H.kind==="wall"){const nx=H.axis===0,k=Math.min(1,s*12),ty=Math.max(.9,Math.min(2.4,H.ay));
  G.vy=0;G.y+=(ty-G.y)*Math.min(1,s*8);G.vx=G.vz=0;
  if(H.t<.3){const tx=nx?H.ax+H.sign*.9:H.ax,tz=nx?H.az:H.az+H.sign*.9;G.px+=(tx-G.px)*Math.min(1,s*14);G.pz+=(tz-G.pz)*Math.min(1,s*14)}
  else{if(nx){G.px+=(H.ax+H.sign*.9-G.px)*k;G.pz+=H.dir*13*s+(H.rel?dz:0)}else{G.pz+=(H.az+H.sign*.9-G.pz)*k;G.px+=H.dir*13*s}}
  if(H.t>1.8){G.hook=null}return}
 if(H.t>.35)G.hook=null;
}

/* ---------- simulation ---------- */
function railUpdate(s){
 const R=G.rail,dist=R.z-RAIL.startZ;R.phase+=R.v*s;R.msgT=Math.max(0,R.msgT-s);R.furn=Math.max(0,R.furn-s);
 const hadFuel=R.fuel>0;
 if(!R.brake)R.fuel=Math.max(0,R.fuel-s);else R.fuel=Math.max(0,R.fuel-s*.15);
 if(hadFuel&&R.fuel<=0&&!R.win){railFlash(rt("off"));SFX.empty&&SFX.empty()}
 const tv=(!R.brake&&R.fuel>0)?RAIL.vmax:0,acc=tv>R.v?1.7:(R.brake?5:2.4);
 R.v+=Math.max(-acc*s,Math.min(acc*s,tv-R.v));
 const dz=R.v*s,on=Math.abs(G.px)<1.6&&G.pz<R.z&&G.pz>R.z-20.3;
 R.z+=dz;if(on)G.pz+=dz;
 for(const z of G.targets)if(z.hp>0)z.z+=dz*.94;
 G.hookCd=Math.max(0,(G.hookCd||0)-s);hookStep(s,dz);
 {const SO=railSolids(),pp={x:G.px,z:G.pz};solidPush(SO,pp,.3,false,G.y);G.px=pp.x;G.pz=pp.z;for(const z of G.targets)if(z.hp>0)solidPush(SO,z,.35,true,0)}
 /* smoke */
 R.smT-=s;if(R.fuel>0&&R.smT<=0){R.smT=.1;R.smoke.push({x:(Math.random()-.5)*.2,y:3.9,z:R.z-.9,vx:(Math.random()-.5)*.5,vy:1.1+Math.random()*.5,t:0})}
 for(const p of R.smoke){p.t+=s;p.y+=p.vy*s;p.x+=p.vx*s}R.smoke=R.smoke.filter(p=>p.t<2.6);
 /* zombies climb aboard from both sides */
 if(!R.win){R.spawnT-=s;
  if(R.spawnT<=0&&G.ghost<=0){R.spawnT=Math.max(5,13-dist/1000)*(.8+Math.random()*.5);
   if(alive().length<9+Math.floor(dist/2500)){const n=1+Math.floor(dist/2500)+(Math.random()<.4?1:0);
    for(let i=0;i<n;i++){const sd=Math.random()<.5?-1:1,ty=Math.random()<Math.min(.55,.15+dist/6000)?"normal":"walker";
     G.targets.push(target(ty,sd*(9+Math.random()*6),G.pz-4+Math.random()*30,{awake:true,wake:1}))}}}
  if(dist>5000&&!R.king){R.king=1;G.targets.push(target("king",11,G.pz+26,{awake:true,wake:1}))}}
 for(const z of G.targets){if(z.hp<=0&&!z.paid){z.paid=true;const v=z.type==="king"?250:z.type==="normal"?18:12;G.money+=v;railFlash("+$"+v)}}
 G.targets=G.targets.filter(z=>!(z.hp<=0&&z.dead>4.5)&&z.z>G.pz-80&&z.z<G.pz+110);
 if(!R.win&&dist>=RAIL.goal){R.win=.01;R.brake=true;SFX.chime();beep(500,1200,.6,"triangle")}
 else if(R.win){R.win+=s;if(R.win>10)go("menu")}
}

/* ---------- scenery and train ---------- */
function railMap(t){
 const cx=CAM.x,cz=CAM.z,g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,"#7f958f");g.addColorStop(.6,"#cfd0b8");g.addColorStop(1,"#d8cfa2");x.fillStyle=g;x.fillRect(0,0,W,H);
 poly3([[cx-500,0,cz-80],[cx+500,0,cz-80],[cx+500,0,cz+700],[cx-500,0,cz+700]],"#c4aa72");
 const hv=view(cx+Math.sin(G.yaw)*4000,0,cz+Math.cos(G.yaw)*4000);
 if(hv[2]>.5){const hy=scr(hv)[1],fg=x.createLinearGradient(0,hy-140,0,hy+110);fg.addColorStop(0,"rgba(207,208,184,0)");fg.addColorStop(.55,"rgba(207,208,184,.92)");fg.addColorStop(1,"rgba(207,208,184,0)");x.fillStyle=fg;x.fillRect(0,hy-140,W,250)}
 poly3([[-1.9,.01,cz-14],[1.9,.01,cz-14],[1.9,.01,cz+140],[-1.9,.01,cz+140]],"#a08c60");
 const z0=Math.floor((cz-14)/1.2)*1.2;
 for(let zz=z0;zz<cz+120;zz+=1.2)poly3([[-1.3,.03,zz],[1.3,.03,zz],[1.3,.03,zz+.34],[-1.3,.03,zz+.34]],"#5a452e");
 poly3([[-1.7,.04,G.rail.z-20.8],[1.7,.04,G.rail.z-20.8],[1.7,.04,G.rail.z+1.4],[-1.7,.04,G.rail.z+1.4]],"rgba(0,0,0,.28)");
 x.strokeStyle="#4a443d";x.lineWidth=3;x.beginPath();for(const sx of[-.72,.72])line3([sx,.15,cz-14],[sx,.15,cz+140]);x.stroke();
 x.strokeStyle="rgba(255,255,255,.35)";x.lineWidth=1;x.beginPath();for(const sx of[-.72,.72])line3([sx,.17,cz-14],[sx,.17,cz+140]);x.stroke();
}
function railProps(t){
 const R=G.rail,cz=CAM.z,fade=d=>Math.max(0,Math.min(1,(135-d)/60));
 /* desert dressing */
 for(let i=Math.floor((cz-15)/9);i<Math.floor((cz+130)/9);i++)for(const sd of[-1,1]){
  if(hash(i*3+sd)<.5)continue;const px=sd*(7+hash(i+sd*9)*34),pz=i*9+hash(i+sd*5)*9,al=fade(pz-cz);if(al<=0)continue;
  const f=figure(px,pz,hash(i)*6,{alpha:al>=1?undefined:al}),k=hash(i*5+sd*2)*3|0;
  if(k===0){f.box(0,1.2,0,.45,2.4,.45,"#4c7a45");f.box(-.5,1.45,0,.8,.28,.28,"#4c7a45");f.box(-.8,1.9,0,.28,.8,.28,"#4c7a45");f.box(.5,1.1,0,.8,.28,.28,"#4c7a45");f.box(.8,1.5,0,.28,.7,.28,"#4c7a45")}
  else if(k===1){f.box(0,.4,0,1.8,.8,1.3,"#8a8277");f.box(.6,.25,.35,1,.5,.9,"#7a7268");f.box(-.5,.9,0,.8,.5,.7,"#9a9288")}
  else{f.beam([0,0,0],[0,2.7,0],.32,.14,"#4b3f33");f.beam([0,1.7,0],[.9,2.5,0],.14,.06,"#4b3f33");f.beam([0,2.0,0],[-.8,2.7,.2],.12,.05,"#4b3f33")}}
 /* stations */
 for(let i=0;i<RAIL.count;i++){const zs=stationZ(i);if(Math.abs(zs-cz)>140)continue;const al=fade(Math.abs(zs-cz)),f=figure(9,zs,0,{alpha:al>=1?undefined:al});
  f.box(0,.1,0,5.4,.2,5.4,"#6b5a45");f.box(2.5,1.4,0,.2,2.6,5.2,"#7a5a3a");f.box(0,1.4,2.5,5.2,2.6,.2,"#7a5a3a");f.box(0,1.4,-2.5,5.2,2.6,.2,"#7a5a3a");
  f.box(0,2.85,0,6,.22,6,"#5a2f2a");f.box(-1.6,.75,0,.7,.9,3.8,"#4a3426");f.box(-2.3,2.55,0,.25,.35,.25,"#ffd37a",{glow:true});f.box(1,.45,-1.6,.9,.9,.9,"#8a6a3a");f.box(1.2,.35,1.5,.7,.7,.7,"#7b5e34");f.box(-2.7,3.3,0,.2,.9,3.2,"#e8e0c0");
  const pf=figure(0,zs,0,{alpha:al>=1?undefined:al});pf.box(-2.6,.12,0,2,.24,16,"#7d6c52")}
 /* finish arch */
 {const zf=finishZ();if(Math.abs(zf-cz)<150){const f=figure(0,zf,0,{});f.box(-3.2,2.8,0,.5,5.6,.5,"#2a6bff");f.box(3.2,2.8,0,.5,5.6,.5,"#2a6bff");f.box(0,5.6,0,7,.6,.6,"#2a6bff");f.box(0,5.6,0,6.4,.3,.62,"#9fe8ff",{glow:true})}}
 /* loot crates */
 for(let k=0;k<CRATES;k++){const c=crateAt(k);if(c.z>=finishZ()||Math.abs(c.z-cz)>120)continue;const f=figure(c.x,c.z,k,{alpha:fade(Math.abs(c.z-cz))>=1?undefined:fade(Math.abs(c.z-cz))}),op=R.opened[k];
  f.box(0,.45,0,1,.9,.8,op?"#6d675f":"#8a6a3a");f.box(0,.95,0,1.06,.12,.86,op?"#59544d":"#5e4524");if(!op)f.box(0,1.1,0,.3,.14,.3,"#ffd37a",{glow:true})}
 drawTrain(t);
 if(G.hook){const H=G.hook,o=origin(),f=figure(0,0,0,{}),e=H.kind==="zombie"?[H.z.x,1.2,H.z.z]:[H.ax,H.ay,H.az];const a0=[o[0]+Math.cos(G.yaw)*.3,o[1]-.35,o[2]-Math.sin(G.yaw)*.3];
  if(typeof isAlt==="function"&&isAlt("hook")){const dx=e[0]-a0[0],dy=e[1]-a0[1],dz=e[2]-a0[2],L=Math.hypot(dx,dz,dy)||1,N=14,bow=Math.min(1.2,L*.22);
   /* one long curved banana: thick in the middle, brown stalk at the near end, black tip at the far end */
   const P=i=>{const t_=i/N,b_=Math.sin(Math.PI*t_)*bow;return[a0[0]+dx*t_,a0[1]+dy*t_+b_,a0[2]+dz*t_]};
   for(let i=0;i<N;i++){const t_=(i+.5)/N,w=.05+.15*Math.sin(Math.PI*t_),col=i<1?"#6a8a2a":i>=N-1?"#2a2216":i%4===1?"#e8c52e":"#ffe14a";f.beam(P(i),P(i+1),w,w,col);f.beam(P(i),P(i+1),w*.35,w*.35,"#f6e98a")}}
  else if(typeof isKey==="function"&&isKey("hook")){const ff=[a0[0],a0[1]-.02,a0[2]];f.box(ff[0],ff[1],ff[2],.34,.22,.34,"#3fae45");f.box(ff[0]+.1,ff[1]+.15,ff[2]+.05,.1,.1,.1,"#fff");f.box(ff[0]-.1,ff[1]+.15,ff[2]+.05,.1,.1,.1,"#fff");f.box(ff[0],ff[1]-.06,ff[2],.26,.06,.26,"#9fe38a");
   const dx=e[0]-ff[0],dy=e[1]-ff[1],dz=e[2]-ff[2],N=10,tt=performance.now()/120;let pp=ff;for(let i=1;i<=N;i++){const q=i/N,w=Math.sin(q*Math.PI)*.12*Math.sin(tt+i),pn=[ff[0]+dx*q+w,ff[1]+dy*q+w*.5,ff[2]+dz*q];f.beam(pp,pn,.07,.07,i%2?"#e8607a":"#ff9cb0");pp=pn}
   f.box(e[0],e[1],e[2],.12,.12,.5,"#f7c52a");f.box(e[0],e[1],e[2]-.3,.34,.34,.08,"#ffd84a");f.box(e[0],e[1]+.1,e[2]+.28,.1,.2,.1,"#f7c52a");f.box(e[0],e[1]-.1,e[2]+.2,.1,.12,.1,"#f7c52a")}
  else{f.beam(a0,e,.03,.03,"#e8e8e8");f.box(e[0],e[1],e[2],.16,.16,.16,"#c79a45")}}
}
function drawTrain(t,R0){
 const R=R0||G.rail,f=figure(R.x0||0,R.z,0,{scale:R.k||1}),ph=R.phase*1.7,DK="#23252b",ST="#42454e",BR="#c79a45",WD="#6a4a30",RED="#8a2d2d",on=R.fuel>0;
 const wheel=(sx,zw,r,spokes,cy)=>{const px=sx*1.02,n=10;for(let i=0;i<n;i++){const a=(spokes?ph:0)+i/n*6.283,b=a+6.283/n;f.beam([px,cy+r*Math.cos(a),zw+r*Math.sin(a)],[px,cy+r*Math.cos(b),zw+r*Math.sin(b)],.1,.1,"#1d1e22")}
  if(spokes)for(let k=0;k<4;k++){const a=ph+k*1.5708;f.beam([px,cy,zw],[px,cy+r*Math.cos(a),zw+r*Math.sin(a)],.07,.05,"#2c2d33")}f.box(px+sx*.05,cy,zw,.08,.22,.22,BR)};
 /* frame, cowcatcher, boiler */
 f.box(0,.62,-3.2,1.5,.3,6.4,DK);f.beam([0,.3,1.35],[0,.74,-.1],.1,1.6,"#3a3c44");for(let i=-2;i<=2;i++)f.beam([i*.28,.3,1.3],[i*.3,.72,-.05],.05,.05,"#8f8f96");
 f.box(0,1.75,-3.15,1.7,1.3,6.1,"#464a55");f.box(0,1.75,-3.15,1.3,1.7,6.1,"#3f434c");
 for(const zb of[-1.6,-3.4,-5.2]){f.box(0,1.75,zb,1.76,1.32,.16,BR);f.box(0,1.75,zb,1.32,1.76,.16,BR)}
 f.box(0,1.75,.04,1.3,1.3,.1,"#2a2c32");f.box(0,1.75,.1,.9,.9,.05,BR);f.box(0,1.75,.15,.2,.2,.06,"#ddd");
 f.box(0,2.62,0,.5,.5,.4,DK);f.box(0,2.62,.22,.34,.34,.05,"#fff1b0",{glow:true});
 f.beam([0,2.5,-.95],[0,3.55,-.95],.34,.46,"#1d1d20");f.beam([0,3.55,-.95],[0,3.85,-.95],.46,.78,"#1d1d20");f.box(0,3.9,-.95,.84,.08,.84,"#2a2a2e");
 f.box(0,2.65,-3.3,.7,.55,.7,BR);f.box(0,3.0,-3.3,.48,.28,.48,BR);f.box(0,2.55,-1.9,.5,.4,.5,"#6b6f78");f.beam([.3,2.5,-4.6],[.3,3.0,-4.6],.1,.07,BR);
 for(const sx of[-1,1]){f.beam([sx*.98,2.35,-.5],[sx*.98,2.35,-6.0],.04,.04,BR);for(const zp of[-1,-3,-5])f.beam([sx*.98,2.0,zp],[sx*.98,2.35,zp],.04,.04,BR);
  f.box(sx*1.12,.8,-.8,.4,.4,1.5,"#2d2f35");f.box(sx*1.12,.8,.15,.08,.08,.7,"#aab");
  for(const zw of[-1.3,-3.0,-4.7])wheel(sx,zw,.62,true,.62);
  const pin=zw=>[sx*1.14,.62+.28*Math.cos(ph),zw+.28*Math.sin(ph)];f.beam(pin(-1.3),pin(-4.7),.07,.07,"#9aa0a8");f.beam(pin(-3.0),[sx*1.14,.8,-.15],.08,.08,"#aab")}
 /* cab */
 f.box(0,.8,-7.7,2.4,.14,2.9,"#3a2e24");
 for(const sx of[-1,1]){f.box(sx*1.15,.95,-7.7,.1,.7,2.9,"#4a3426");f.box(sx*1.15,2.5,-7.7,.1,.5,2.9,"#4a3426");for(const zp of[-6.32,-9.08])f.box(sx*1.15,1.8,zp,.12,1.0,.16,"#3a281c");f.box(sx*1.22,1.2,-7.7,.03,.28,.7,"#e8d9a8")}
 f.box(0,2.85,-7.7,2.9,.12,3.5,"#2e2a28");f.box(0,2.95,-7.7,2.5,.1,3.2,"#3a3532");f.box(0,2.6,-7.7,.2,.15,.2,"#ffd37a",{glow:true});
 f.box(0,1.35,-6.35,1.2,1.2,.14,"#1a1b1f");f.box(0,1.15,-6.44,.6,.45,.05,on?(R.furn>0?"#ffd24a":"#ff8a2a"):"#3a1a10",{glow:on});f.box(-.4,2.0,-6.4,.22,.22,.05,"#eee");f.box(.4,2.0,-6.4,.2,.2,.05,"#ffe38a",{glow:true});f.beam([.5,1.5,-6.4],[.65,2.1,-6.6],.05,.05,"#c8c8c8");
 /* tender */
 f.box(0,.62,-10.8,2.3,.3,3.6,"#2d2f35");for(const sx of[-1,1]){f.box(sx*1.11,1.15,-10.8,.12,.9,3.6,"#3a2f28");f.box(sx*1.12,1.65,-10.8,.03,.05,3.6,BR)}
 for(const[a,b,c,w,h,d]of[[0,1.5,-10.8,1.8,.5,2.9],[.3,1.85,-10.6,1.1,.3,1.6],[-.4,1.75,-11.4,.8,.3,.9],[.5,1.75,-9.8,.7,.25,.8]])f.box(a,b,c,w,h,d,"#26262b");f.box(-.2,1.95,-10.5,.2,.1,.2,"#55555c");
 f.box(0,.55,-12.8,.2,.2,.5,"#555");
 /* passenger car */
 f.box(0,.62,-16.5,2.5,.2,7.4,"#3a2e24");
 for(const sx of[-1,1]){f.box(sx*1.2,.95,-16.5,.1,.7,7.4,"#4b3427");f.box(sx*1.2,2.78,-16.5,.1,.14,7.4,WD);f.box(sx*1.2,1.65,-16.5,.1,.06,7.4,WD);for(const zp of[-13.3,-15.0,-16.7,-18.4,-19.9])f.box(sx*1.2,1.9,zp,.12,2.1,.12,WD)}
 f.box(0,3.0,-16.5,2.9,.12,7.9,"#5a3e2a");f.box(0,3.12,-16.5,2.4,.12,7.6,"#4e3524");f.box(0,3.22,-16.5,1.6,.1,7.2,"#43301f");f.box(0,3.38,-15.5,.5,.18,.5,"#2a2a2e");f.box(0,3.38,-18,.5,.18,.5,"#2a2a2e");
 for(const zb of[-14.5,-16.5,-18.5]){for(const sx of[-1,1]){f.box(sx*.75,1.05,zb,.5,.12,1.5,RED);f.box(sx*1.0,1.4,zb,.1,.55,1.5,"#6a1f1f");f.box(sx*.75,.82,zb,.4,.4,1.3,"#3a2018")}f.box(0,2.75,zb,.18,.2,.18,"#ffd37a",{glow:true})}
 f.beam([-1.1,1.15,-20.1],[1.1,1.15,-20.1],.05,.05,BR);f.beam([-1.1,1.6,-20.1],[1.1,1.6,-20.1],.05,.05,BR);f.box(.9,1.45,-20.2,.2,.3,.2,"#ff3b3b",{glow:true});
 for(const sx of[-1,1]){for(const zw of[-10.4,-11.8])wheel(sx,zw,.4,false,.4);for(const zw of[-14.2,-15.2,-18.0,-19.0])wheel(sx,zw,.4,false,.4)}
 f.box(0,.55,-13.0,.2,.2,.5,"#555");
}

/* ---------- HUD ---------- */
function railHud(t){
 const R=G.rail,u=Math.min(W/1280,H/720),dist=Math.max(0,R.z-RAIL.startZ),p=Math.min(1,dist/RAIL.goal);
 x.save();x.textAlign="center";x.font='700 '+Math.round(15*Math.max(.8,u))+'px "Noto Sans TC",sans-serif';x.lineWidth=4;x.strokeStyle="#000";
 const lab=(s,px,py,c="#eaffff")=>{x.strokeText(s,px,py);x.fillStyle=c;x.fillText(s,px,py)};
 /* station markers in the world */
 const mark=(zw,xw,txt,col)=>{const v=view(xw,4,zw);if(v[2]<2||v[2]>320)return;const[sx,sy]=scr(v);lab(txt+" "+Math.round(v[2])+"m",sx,sy,col)};
 for(let i=0;i<RAIL.count;i++)mark(stationZ(i),9,rt("shop"),"#ffe38a");mark(finishZ(),0,rt("finish"),"#9fe8ff");
 for(const q of R.smoke){const v=view(q.x,q.y,q.z);if(v[2]<.8)continue;const[sx,sy]=scr(v),r=Math.min(140,F*(.5+q.t*.7)/v[2]);x.globalAlpha=Math.max(0,.55*(1-q.t/2.6));x.fillStyle="#4a4640";x.beginPath();x.arc(sx,sy,r,0,7);x.fill()}x.globalAlpha=1;
 /* progress bar */
 const bw=Math.min(560,W-40),bx=W/2-bw/2,by=62;x.fillStyle="rgba(0,0,0,.5)";x.fillRect(bx,by,bw,12);x.fillStyle="#ffcf5a";x.fillRect(bx,by,bw*p,12);x.fillStyle="#fff";for(let i=0;i<RAIL.count;i++){const q=(stationZ(i)-RAIL.startZ)/RAIL.goal;if(q>0&&q<1)x.fillRect(bx+bw*q-1,by-3,2,18)}
 lab(rt("dist")+" "+Math.floor(dist)+" / "+RAIL.goal+" m",W/2,by+32);
 let nx=null;for(let i=0;i<RAIL.count;i++)if(stationZ(i)>R.z-3){nx=stationZ(i)-R.z;break}if(nx!==null)lab(rt("next")+" "+Math.max(0,Math.round(nx))+" m",W/2,by+52,"#ffe38a");
 /* gauges */
 x.textAlign="left";const gx=16,gy=Math.round(96*Math.max(.85,u));
 lab("$ "+G.money,gx,gy,"#ffe38a");lab(rt("coalN")+" ×"+R.coal,gx,gy+22,"#d9d9d9");lab(rt("speed")+" "+R.v.toFixed(1)+" m/s"+(R.brake?"  ["+rt("brakeOn")+"]":""),gx,gy+44);
 x.fillStyle="rgba(0,0,0,.5)";x.fillRect(gx,gy+54,150,10);x.fillStyle=R.fuel>10?"#ff9a3a":"#ff4d4d";x.fillRect(gx,gy+54,150*Math.min(1,R.fuel/60),10);lab(rt("fuel"),gx+160,gy+64);
 x.textAlign="center";
 /* prompts */
 let pr="";if(G.ghost<=0){if(nearFurnace())pr=R.coal>0?rt("stoke"):rt("stokeNone");else if(nearShop())pr=rt("enter");else if(nearCrate()>=0)pr=rt("loot")}
 if(pr){x.font='800 '+Math.round(20*Math.max(.85,u))+'px "Noto Sans TC",sans-serif';lab(pr,W/2,H*.68,"#ffffff")}
 if(R.msgT>0){x.globalAlpha=Math.min(1,R.msgT);x.font='800 '+Math.round(22*Math.max(.85,u))+'px "Noto Sans TC",sans-serif';lab(R.msg,W/2,H*.3,"#ffe38a");x.globalAlpha=1}
 if(R.win){x.globalAlpha=Math.min(1,R.win);x.font='900 '+Math.min(70,Math.round(W/12))+'px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=8;lab(rt("win"),W/2,H*.4,"#9fe8ff");x.font='700 '+Math.round(26*Math.max(.8,u))+'px "Noto Sans TC",sans-serif';lab(rt("winSub"),W/2,H*.4+48);x.globalAlpha=1}
 x.restore();
}
</script>
<script>"use strict";
/* 對戰模式：配對選單、1V1 回合制決鬥、車站地圖、狩魔委託（魔物）、練習場 AI 對手 */
const DT={
 zh:{keys:"1-4 武器・E 選武器・G 投擲・F 快速攻擊・C 滑鏟・Esc 離開",ready:"準備",swap:"按 E 更換武器，或按 1-4 切換",fight:"開戰！",oob:"超出界外",win:"勝利",lose:"敗北",dmg:"傷害",again:"再來一局",
  pickMap:"選擇地圖",pickMode:"選擇模式",pickOpp:"選擇對手",station:"車站",white:"白色空間",desert:"沙漠",special:"特殊模式",quit:"已退出遊戲",start2:"開始配對",soon:"尚未開放",gotPt:"我方得分！",lostPt:"對手得分",timeUp:"時間到",timeMe:"我方血量較低，扣 1 分",timeOp:"對手血量較低，扣 1 分",timeEq:"血量相同，不扣分",
  avatar:"頭像",back:"返回",round:"第 {n} 局",ai:"AI 對手",hunt:"狩魔委託",bossName:"號角巨像",kingName:"殭屍王",kingInfo:"擊敗 SSR 級魔物，獲得：盾牌",doneTxt:"討伐完成！",shieldCard:"盾牌",shieldTxt:"獲得盾牌！到近戰欄裝備吧",huntInfo:"擊敗 SSR 級魔物，解鎖：包裝",huntGo:"開始討伐",lockSkin:"???",lockCat:"玩一局再來換貓咪",
  dropTxt:"去主畫面設定解鎖吧！",dropHome:"回主畫面",dropStay:"留在場上",skinCard:"包裝",autoOn:"自動瞄準：開",autoOff:"自動瞄準：關",
  pre:["漆黑","蒼藍","終焉","虛空","深淵","血月","滅世","闇影","星爆","絕界","冥王","零式","烈風","霜牙","赤焰","夜鴉"],post:["獵手","遊俠","守衛","行者","刺客","射手","破曉","旅人","幽影","鋒刃"]},
 en:{keys:"1-4 weapons · E armory · G grenade · F punch · C slide · Esc leave",ready:"GET READY",swap:"Press E to change weapons, or 1-4 to switch",fight:"FIGHT!",oob:"OUT OF BOUNDS",win:"VICTORY",lose:"DEFEAT",dmg:"Damage",again:"PLAY AGAIN",
  pickMap:"CHOOSE A MAP",pickMode:"CHOOSE A MODE",pickOpp:"CHOOSE YOUR OPPONENT",station:"Station",white:"White space",desert:"Desert",special:"Special modes",quit:"left the match",start2:"Start match",soon:"Coming soon",gotPt:"Point for you!",lostPt:"Point for the opponent",timeUp:"TIME UP",timeMe:"Your HP is lower: -1 point",timeOp:"Opponent's HP is lower: -1 point",timeEq:"Equal HP: no change",
  avatar:"AVATAR",back:"BACK",round:"Round {n}",ai:"AI opponent",hunt:"Demon hunt",bossName:"Horn Colossus",kingName:"Zombie King",kingInfo:"Defeat the SSR monster · Reward: shield",doneTxt:"Hunt complete!",shieldCard:"Shield",shieldTxt:"You got the shield! Equip it in the melee slot",huntInfo:"Defeat the SSR monster to unlock: Skins",huntGo:"START THE HUNT",lockSkin:"???",lockCat:"Play one match to unlock cats",
  dropTxt:"Go to the main screen and unlock it!",dropHome:"MAIN SCREEN",dropStay:"STAY",skinCard:"Skins",autoOn:"Auto aim: ON",autoOff:"Auto aim: OFF",
  pre:["Void","Doom","Dark","Zero","Abyss","Blood","Night","Hex","Storm","Frost","Ember","Raven"],post:["Hunter","Ranger","Guard","Walker","Shade","Archer","Dawn","Drifter","Fang","Blade"]}};
const dt=k=>(DT[cfg.lang]||DT.zh)[k]||DT.zh[k]||k;
const DUEL={half:50,win:5,time:60,prep:5,dmg:6,hp:100,spawn:30};
const ACCS=[.5,.75,.9];

/* ---------- avatars: 6 cats, 4 zombies, 7 robots ---------- */
const CATV=[0,1,2,3,4,7],ZLOOKS=["walker","biter","doctor","jersey"];
const AV_LIST=[...CATV.map((_,i)=>"cat:"+i),...ZLOOKS.map((_,i)=>"zombie:"+i),...ROBOT_COLS.map((_,i)=>"robot:"+i)];
const avSplit=s=>{const[k,v]=(AV_LIST.includes(s)?s:"cat:0").split(":");return{kind:k,v:+v||0}};
function drawAvatar(c,kind,v,cx,cy,r,fr){
 c.save();c.translate(cx,cy);c.scale(r/50,r/50);c.lineWidth=3;
 c.fillStyle="rgba(8,24,52,.92)";c.beginPath();c.arc(0,0,50,0,7);c.fill();
 c.save();c.beginPath();c.arc(0,0,47,0,7);c.clip();
 if(kind==="zombie"){
  const L=LOOKS[ZLOOKS[v%4]],bone="#e2d7aa";
  c.fillStyle=L.cloth;c.fillRect(-40,28,80,30);c.fillStyle=L.skin;c.beginPath();c.ellipse(0,0,31,36,0,0,7);c.fill();c.fillStyle=L.dark;c.fillRect(-31,-26,62,12);
  c.fillStyle="#252a20";for(let i=0;i<5;i++)c.fillRect(-26+i*11,-38,6,10+(i%2)*7);
  for(const s of[-1,1]){c.fillStyle="#1a0505";c.beginPath();c.arc(s*13,-6,8,0,7);c.fill();c.fillStyle="#ff2a2a";c.beginPath();c.arc(s*13,-6,4,0,7);c.fill()}
  c.fillStyle="#2a0a10";c.fillRect(-15,14,30,13);c.fillStyle=bone;for(let i=0;i<5;i++){c.fillRect(-14+i*6,14,4,5);c.fillRect(-14+i*6,22,4,5)}
  c.strokeStyle=L.dark;c.lineWidth=2.5;
  if(v===1){c.fillStyle="#1a1a1e";c.fillRect(-22,-15,18,14);c.beginPath();c.moveTo(-26,-18);c.lineTo(28,-4);c.stroke()}
  else if(v===2){c.beginPath();c.moveTo(6,-30);c.lineTo(12,-18);c.lineTo(4,-12);c.lineTo(14,-2);c.stroke();c.strokeStyle=bone;c.beginPath();c.moveTo(-12,-24);c.lineTo(-4,-18);c.moveTo(-8,-26);c.lineTo(-8,-16);c.stroke()}
  else if(v===3){c.fillStyle=L.dark;c.beginPath();c.arc(-13,-6,9,0,7);c.fill();c.strokeStyle="#7a1010";c.beginPath();c.moveTo(18,-14);c.lineTo(26,6);c.moveTo(14,-14);c.lineTo(20,-8);c.stroke()}
 }else if(kind==="robot"){
  const[w,g]=ROBOT_COLS[v%7];
  c.fillStyle=g;c.fillRect(-36,-30,72,64);c.fillStyle=w;c.fillRect(-36,-30,72,26);
  c.fillStyle="#0c0e12";c.fillRect(-28,-14,56,30);for(const s of[-1,1]){c.fillStyle="#5ff4ff";c.fillRect(s*13-5,-6,10,12)}
  c.fillStyle=g;c.fillRect(-10,22,20,5);c.fillRect(-2,-42,4,12);c.fillStyle="#5ff4ff";c.fillRect(-4,-47,8,8);
 }else{ /* cat: round, big shiny eyes, blush, tiny w mouth */
  const B=BREEDS[CATV[v%6]],fur=B.fur,belly=B.belly,pt=B.point||fur;
  c.fillStyle=fur;for(const s of[-1,1]){c.beginPath();c.moveTo(s*36,-6);c.lineTo(s*31,-46);c.lineTo(s*8,-30);c.fill()}
  c.fillStyle="#ffb3c4";for(const s of[-1,1]){c.beginPath();c.moveTo(s*30,-14);c.lineTo(s*28,-36);c.lineTo(s*14,-27);c.fill()}
  c.fillStyle=fur;c.beginPath();c.ellipse(0,6,40,34,0,0,7);c.fill();
  if(B.mark){c.fillStyle=B.mark;for(const q of[-1,0,1])c.fillRect(q*9-2,-27,4,12)}
  if(B.point){c.fillStyle=B.point;c.beginPath();c.ellipse(0,10,22,19,0,0,7);c.fill()}
  c.fillStyle=belly;c.beginPath();c.ellipse(0,19,19,13,0,0,7);c.fill();
  for(const s of[-1,1]){c.fillStyle="#1d1418";c.beginPath();c.ellipse(s*16,2,9.5,11,0,0,7);c.fill();c.fillStyle=B.eye||"#5a3a1a";c.beginPath();c.ellipse(s*16,4,6,7,0,0,7);c.fill();c.fillStyle="#1d1418";c.beginPath();c.ellipse(s*16,4,3.4,4.6,0,0,7);c.fill();
   c.fillStyle="#fff";c.beginPath();c.arc(s*16-3,-1,3.2,0,7);c.fill();c.beginPath();c.arc(s*16+3,8,1.7,0,7);c.fill();
   c.fillStyle="rgba(255,120,150,.5)";c.beginPath();c.ellipse(s*29,15,7,4.5,0,0,7);c.fill()}
  c.fillStyle="#ff8fa3";c.beginPath();c.moveTo(-3.5,13);c.lineTo(3.5,13);c.lineTo(0,17);c.fill();
  c.strokeStyle="#6b4a40";c.lineWidth=1.8;c.beginPath();c.moveTo(0,17);c.lineTo(0,19);c.moveTo(-8,20);c.quadraticCurveTo(-4,24,0,19);c.quadraticCurveTo(4,24,8,20);c.stroke();
  c.strokeStyle="rgba(90,70,60,.6)";c.lineWidth=1.4;for(const s of[-1,1])for(const q of[-3,3]){c.beginPath();c.moveTo(s*30,16+q);c.lineTo(s*47,13+q*2);c.stroke()}
 }
 c.restore();if(fr&&fr!=="none"&&typeof drawFrame==="function")drawFrame(c,fr);else{c.strokeStyle="#6fdcff";c.lineWidth=3;c.beginPath();c.arc(0,0,48,0,7);c.stroke()}c.restore();
}

/* ---------- opponent models and weapons ---------- */
const WP=[{id:"rifle",cd:[.35,.65],len:.56,col:"#1a1d24",acc:"#7fe8ff",h:.16},{id:"shotgun",cd:[1.1,1.5],len:.5,col:"#5a3a22",acc:"#d8452f",h:.2},{id:"sniper",cd:[1.7,2.3],len:.95,col:"#22303f",acc:"#9a4dff",h:.14},{id:"pistol",cd:[.5,.8],len:.26,col:"#2b2b33",acc:"#ffd54a",h:.18}];
function gunParts(f,w,mode,p){
 const id={rifle:"rifle",shotgun:"shotgun",sniper:"sniper",pistol:"revolver"}[w.id]||"rifle",M=MODELS[id],pal=M.pal,sc=w.id==="pistol"?2:w.id==="sniper"?.8:.95,ox=.24,oy=.95,oz=w.id==="pistol"?.5:.55;
 const blocks=[];for(const part of["body","mag","handle"])for(const bl of M.parts[part])blocks.push(bl);
 blocks.forEach((bl,i)=>{const P=bl.p;let c=pal[bl.m]||"#444";if(mode==="out"){const q=p*blocks.length-i;if(q>1.15)return;if(q>0)c="#d5dbe6"}
  const z0=P[0][2],z1=P[4][2],w0=(P[1][0]-P[0][0])/2,w1=(P[5][0]-P[4][0])/2,xc=(P[0][0]+P[1][0]+P[4][0]+P[5][0])/4,ya=(P[0][1]+P[4][1])/2,yb=(P[2][1]+P[6][1])/2;
  f.box(ox+xc*sc,oy+(ya+yb)/2*sc,oz+(z0+z1)/2*sc,Math.max(.012,(w0+w1)*sc),Math.max(.012,(yb-ya)*sc),Math.max(.01,(z1-z0)*sc),c,bl.m===3&&mode!=="out"?{glow:true}:undefined)})
}
function duelModel(op,st,t,o={}){
 const fall=o.fall||0,al=o.alpha,tint=o.tint,base={fall,alpha:al,tint,y:o.y};
 let hand="#cdb183";
 if(op.look==="cat"){catModel(st.x,st.z,st.head,op.breed,t,2.2,{...base,walk:!!o.moving,y:(o.y||0)+(o.moving?Math.abs(Math.sin(o.walk||0))*.12:0)});hand=BREEDS[op.breed%BREEDS.length].fur}
 else if(op.look==="robot"){robotModel(st.x,st.z,st.head,t,{...base,scale:1.9,rc:op.rc,walk:o.moving?o.walk:0});hand=ROBOT_COLS[op.rc||0][1]}
 else{zombieModel(st.x,st.z,st.head,op.zlook,{...base,walk:o.walk||0,jaw:.05});hand=LOOKS[op.zlook].skin}
 if(o.noGun)return;
 const f=figure(st.x,st.z,st.head,{fall,alpha:al,tint,y:(op.ky||0)+(o.y||0)}),W0=WP[op.wp||0];
 f.box(.24,1.12,.3,.14,.14,.14,hand);
 if(op.swT>0){const p=1-op.swT/.9;if(p<.5)gunParts(f,WP[op.swFrom||0],"out",p*2);else{const g2=figure(st.x,st.z,st.head,{fall,alpha:Math.min(1,(p-.5)*2),tint});gunParts(g2,W0,"in",0)}}
 else gunParts(f,W0,"in",0);
 if(o.flash>0)f.box(.24,1.14,.44+W0.len+.2,.22,.22,.2,"#fff3b0",{glow:true});
 if(op.aim>0&&W0.id==="sniper"&&!(op.swT>0)){const p=.5+.5*Math.sin(op.aim*45);f.box(.24,1.25,.7,.16+.12*p,.16+.12*p,.16+.12*p,"#d9b8ff",{glow:true});f.box(.24,1.25,.96,.1,.1,.1,"#fff",{glow:true});f.beam([.24,1.2,.44+W0.len+.1],[.24,1.2,.44+W0.len+40],.02,.02,"#ff3a3a",{glow:true})}
}
const HIT={zombie:{hy:1.74,hr:.23,bh:1.42},cat:{hy:1.36,hr:.36,bh:1.05},robot:{hy:1.15,hr:.4,bh:1.35}};
function bodyIcon(c,op){
 const g=c.getContext("2d"),oldF=F;g.clearRect(0,0,c.width,c.height);F=c.height*2.3;setCamera(0,1.0,4.9,Math.PI,0);
 duelModel(op,{x:0,z:0,head:0},0,{});
 flushFaces(g,v=>[c.width/2+F*v[0]/v[2],c.height*.52-F*v[1]/v[2]]);F=oldF;
}

/* ---------- opponent candidates ---------- */
function randName(){const P=dt("pre"),Q=dt("post"),pick=l=>l[Math.random()*l.length|0];return cfg.lang==="en"?pick(P)+" "+pick(Q):pick(P)+(cfg.lang==="ja"?"の":"之")+pick(Q)}
function makeCandidates(){
 const acc=[...ACCS].sort(()=>Math.random()-.5),names=new Set(),nm=()=>{let n;do n=randName();while(names.has(n));names.add(n);return n},ri=n=>Math.random()*n|0;
 const zv=ri(4),cv=ri(6),rv=ri(7);
 return[
  {look:"zombie",zlook:ZLOOKS[zv],avK:"zombie",avV:zv,name:nm(),acc:acc[0]},
  {look:"cat",breed:CATV[cv],avK:"cat",avV:cv,name:nm(),acc:acc[1]},
  {look:"robot",rc:rv,avK:"robot",avV:rv,name:nm(),acc:acc[2]}];
}

/* ---------- setup screens (map → mode → opponent) ---------- */
const DS={step:0,mode:"1v1",map:"arena",cands:[],huntMap:"arena",huntBoss:"siren"};
const MAPS=["digit","arena","station","white","desert"];
function huntRoll(){const pool=["siren","zking"].filter(k=>!(cfg.hunted&&cfg.hunted[k]));DS.huntBoss=pool.length?pool[Math.random()*pool.length|0]:null;DS.huntMap=DS.huntBoss==="zking"?"arena":DS.huntBoss?"white":""}
function mapThumb(c,id){
 const g=c.getContext("2d"),w=c.width,h=c.height;
 if(id==="digit"){g.fillStyle="#04132c";g.fillRect(0,0,w,h);g.strokeStyle="#2b8fe0";g.beginPath();for(let i=-6;i<=6;i++){g.moveTo(w/2+i*6,h*.42);g.lineTo(w/2+i*w*.22,h)}for(let j=1;j<6;j++){g.moveTo(0,h*.42+j*j*h*.023);g.lineTo(w,h*.42+j*j*h*.023)}g.stroke();
  g.fillStyle="#3fc8ff";g.font="13px monospace";for(const px of[20,44,100,w*.65,w*.82,w-24])for(let i=0;i<8;i++)g.fillText((i*7+px|0)%3?"0":"1",px,14+i*15)}
 else if(id==="arena"){g.fillStyle="#141019";g.fillRect(0,0,w,h);for(const lx of[w*.28,w*.72]){const gr=g.createLinearGradient(0,10,0,h*.85);gr.addColorStop(0,"rgba(255,244,200,.55)");gr.addColorStop(1,"rgba(255,244,200,.05)");g.fillStyle=gr;g.beginPath();g.moveTo(lx-8,14);g.lineTo(lx+8,14);g.lineTo(lx+46,h*.85);g.lineTo(lx-46,h*.85);g.fill()}
  g.fillStyle="#8d2f36";g.beginPath();g.moveTo(w*.06,h*.95);g.lineTo(w*.25,h*.55);g.lineTo(w*.75,h*.55);g.lineTo(w*.94,h*.95);g.fill();g.fillStyle="#d9d3c3";g.beginPath();g.moveTo(w*.15,h*.9);g.lineTo(w*.29,h*.6);g.lineTo(w*.71,h*.6);g.lineTo(w*.85,h*.9);g.fill()}
 else if(id==="desert"){const gr=g.createLinearGradient(0,0,0,h);gr.addColorStop(0,"#69a6d8");gr.addColorStop(.5,"#f0d9a0");g.fillStyle=gr;g.fillRect(0,0,w,h);g.fillStyle="#d9b56d";g.beginPath();g.moveTo(0,h*.55);g.quadraticCurveTo(w*.25,h*.4,w*.5,h*.55);g.quadraticCurveTo(w*.75,h*.7,w,h*.5);g.lineTo(w,h);g.lineTo(0,h);g.fill();g.fillStyle="#c9a35c";g.beginPath();g.moveTo(0,h*.8);g.quadraticCurveTo(w*.4,h*.6,w,h*.85);g.lineTo(w,h);g.lineTo(0,h);g.fill();g.fillStyle="#4c8a45";for(const[cx,cy]of[[w*.3,h*.62],[w*.7,h*.7]]){g.fillRect(cx-4,cy-26,8,30);g.fillRect(cx-16,cy-16,12,5);g.fillRect(cx-16,cy-26,5,14);g.fillRect(cx+4,cy-10,12,5);g.fillRect(cx+11,cy-20,5,14)}}
 else if(id==="white"){const gr=g.createLinearGradient(0,0,0,h);gr.addColorStop(0,"#ffffff");gr.addColorStop(.5,"#f1f3f8");gr.addColorStop(1,"#dfe4ee");g.fillStyle=gr;g.fillRect(0,0,w,h);g.strokeStyle="rgba(120,130,160,.45)";g.beginPath();for(let i=-6;i<=6;i++){g.moveTo(w/2+i*8,h*.48);g.lineTo(w/2+i*w*.2,h)}for(let j=1;j<6;j++){g.moveTo(0,h*.48+j*j*h*.02);g.lineTo(w,h*.48+j*j*h*.02)}g.stroke();g.setLineDash([8,6]);g.strokeStyle="#9aa3bd";g.beginPath();g.moveTo(0,h*.48);g.lineTo(w,h*.48);g.stroke();g.setLineDash([])}
 else{const gr=g.createLinearGradient(0,0,0,h);gr.addColorStop(0,"#7f958f");gr.addColorStop(.5,"#cfd0b8");gr.addColorStop(1,"#d8cfa2");g.fillStyle=gr;g.fillRect(0,0,w,h);g.fillStyle="#c4aa72";g.fillRect(0,h*.5,w,h*.5);
  g.fillStyle="#2d2f35";g.fillRect(w*.04,h*.42,w*.4,h*.13);g.fillStyle="#464a55";g.fillRect(w*.2,h*.3,w*.22,h*.15);g.fillStyle="#1d1d20";g.fillRect(w*.08,h*.2,w*.05,h*.22);g.fillStyle="#c79a45";g.fillRect(w*.04,h*.54,w*.4,3);
  g.fillStyle="#7a5a3a";g.fillRect(w*.55,h*.47,w*.18,h*.16);g.fillStyle="#5a2f2a";g.fillRect(w*.53,h*.4,w*.22,h*.07)}
}
function scopeIcon(c,cx,cy,r,col){c.save();c.strokeStyle=col;c.lineWidth=Math.max(3,r/5);c.beginPath();c.arc(cx,cy,r,0,7);c.stroke();c.beginPath();c.moveTo(cx-r*2.2,cy);c.lineTo(cx+r*2.2,cy);c.moveTo(cx,cy-r*2.2);c.lineTo(cx,cy+r*2.2);c.stroke();c.fillStyle=col;c.beginPath();c.arc(cx,cy,Math.max(2.5,r/6),0,7);c.fill();c.restore()}
function duelOpen(){DS.step=0;huntRoll();dselRender()}
function startDuel(){
 const cs=makeCandidates();
 if(DS.mode==="2v2")enterGame({mode:"practice",map:DS.map,duel:{v2:true,mate:cs[0],ops:[cs[1],makeCandidates()[0]]}});
 else enterGame({mode:"practice",map:DS.map,duel:{...DS.cands[0]}})}
function huntBtn(row){const b=document.createElement("button");b.className="dcard dmode dhunt";const c=document.createElement("canvas");c.width=140;c.height=140;c.style.width="96px";c.style.height="96px";{const q=c.getContext("2d");q.lineWidth=5;scopeIcon(q,70,70,26,"#ff3b4a")}
 const s=document.createElement("b");s.textContent=dt("hunt");b.append(c,s);b.onclick=()=>{beep(300,900,.3,"sawtooth");bcardOpen()};row.appendChild(b)}
function dselRender(){
 const box=$("dbody");box.innerHTML="";
 $("dtitle").textContent=[dt("pickMode"),dt("pickMap"),DS.mode==="2v2"?dt("start2"):dt("pickOpp")][DS.step];$("dback").textContent=dt("back");
 const row=document.createElement("div");row.className="drow";box.appendChild(row);
 if(DS.step===0){
  for(const[id,name]of[["1v1","1V1"],["2v2","2V2"]]){
   const b=document.createElement("button");b.className="dcard dmode";const s=document.createElement("b");s.textContent=name;b.append(s);
   b.onclick=()=>{DS.mode=id;DS.step=1;beep(900,1400,.12);dselRender()};row.appendChild(b)}
  const r2=document.createElement("div");r2.className="drow";box.appendChild(r2);
  const sp=document.createElement("button");sp.className="dcard dmode";sp.disabled=true;const sb=document.createElement("b");sb.textContent=dt("special");const sq=document.createElement("small");sq.textContent=dt("soon");sp.append(sb,sq);r2.appendChild(sp)}
 else if(DS.step===1){
  for(const[id,name]of[["digit","∞"],["arena",T[cfg.lang].arena],["station",dt("station")],["white",dt("white")],["desert",dt("desert")]]){
   const b=document.createElement("button");b.className="dcard";const c=document.createElement("canvas");c.width=240;c.height=140;mapThumb(c,id);const s=document.createElement("b");s.textContent=name;
   b.append(c,s);b.onclick=()=>{DS.map=id;beep(900,1400,.12);
    if(DS.mode==="2v2"&&id!==DS.huntMap){startDuel();return}
    DS.cands=makeCandidates();DS.step=2;dselRender()};row.appendChild(b)}}
 else if(DS.mode==="2v2"){
  if(DS.huntBoss&&DS.map===DS.huntMap)huntBtn(row);
  const b=document.createElement("button");b.className="dcard dmode";const s=document.createElement("b");s.textContent=dt("start2");b.append(s);b.onclick=()=>{beep(900,1400,.12);startDuel()};row.appendChild(b)}
 else{
  if(DS.huntBoss&&DS.map===DS.huntMap)huntBtn(row);
  for(const op of DS.cands){
   const b=document.createElement("button");b.className="dcard dopp";const c=document.createElement("canvas");c.width=150;c.height=240;bodyIcon(c,op);const s=document.createElement("b");s.textContent=op.name;
   b.append(c,s);b.onclick=()=>{beep(900,1400,.12);DS.cands=[op];startDuel()};row.appendChild(b)}}
}
function duelBack(){if(busy)return;if(scene==="bcard"){scene="dsel";show();return}if(DS.step>0){DS.step--;dselRender();beep(600,900,.1)}else go("mode")}
function duelAgain(){if(busy)return;huntRoll();$("rematch").style.display="none";fade(()=>{endGame();scene="dsel";cam=from=to=0;DS.step=0;dselRender()})}

/* ---------- the hunt card (red) ---------- */
function cardFrame(c){
 const g=c.getContext("2d"),w=c.width,h=c.height,gr=g.createLinearGradient(0,0,w,h);gr.addColorStop(0,"#ff4a4a");gr.addColorStop(.5,"#a80f1e");gr.addColorStop(1,"#4a0610");g.fillStyle=gr;g.fillRect(0,0,w,h);
}
function cardTop(c){
 const g=c.getContext("2d"),w=c.width,h=c.height;g.strokeStyle="#ffd54a";g.lineWidth=6;g.strokeRect(5,5,w-10,h-10);g.lineWidth=2;g.strokeRect(14,14,w-28,h-28);
 g.fillStyle="#ffd54a";g.font='900 34px Orbitron,sans-serif';g.textAlign="left";g.fillText("SSR",24,56);g.textAlign="center";
}
function bossPortrait(c,kind){
 const g=c.getContext("2d"),oldF=F;
 if(kind==="zking"){F=c.height*1.45;setCamera(0,2.5,10,Math.PI,0);zombieModel(0,0,0,"king",{scale:2.5,jaw:.08});flushFaces(g,v=>[c.width/2+F*v[0]/v[2],c.height*.64-F*v[1]/v[2]])}
 else{F=c.height*2.2;setCamera(0,2.0,11,Math.PI,0);bossModel(0,0,0,{scale:1.5,walk:0});flushFaces(g,v=>[c.width/2+F*v[0]/v[2],c.height*.6-F*v[1]/v[2]])}
 F=oldF;
}
function bcardOpen(){
 scene="bcard";show();const row=$("brow");row.innerHTML="";$("btitle").textContent=dt("hunt");$("bback").textContent=dt("back");
 for(const kind of[DS.huntBoss]){
  const b=document.createElement("button");b.className="dcard hcardb";const c=document.createElement("canvas");c.width=300;c.height=420;cardFrame(c);bossPortrait(c,kind);cardTop(c);
  const g=c.getContext("2d");g.fillStyle="#fff";g.font='800 26px "Noto Sans TC",Orbitron,sans-serif';g.textAlign="center";g.fillText(dt(kind==="siren"?"bossName":"kingName"),150,392);
  scopeIcon(g,c.width-44,40,12,"#ffd54a");
  const s=document.createElement("small");s.textContent=kind==="siren"?dt("huntInfo")+(cfg.skinUnlocked?"（✓）":""):dt("kingInfo");
  b.append(c,s);b.onclick=()=>{if(scene==="bcard"){beep(300,900,.3,"sawtooth");enterGame({mode:"practice",map:kind==="siren"?DS.map:"arena",boss:kind})}};row.appendChild(b)}
}

/* ---------- AI duelist (used in matches and in the practice range) ---------- */
function makeAI(px,pz){
 const c=makeCandidates()[Math.random()*3|0],h=HIT[c.look];
 return target("duel",px,pz,{duel:true,ai:true,awake:true,wake:1,...c,hy:h.hy,hr:h.hr,bh:h.bh,mt:0,dir:1,want:10,cd:1.5,flash:0,walk:0,moving:false,wp:0,swN:4+Math.random()*4,swT:0,swFrom:0,hx:px,hz:pz,head:Math.atan2(G.px-px,G.pz-pz)});
}
const SPW_A={me:[[-30,-30],[-24,-34]],op:[[30,30],[24,34]],yaw:Math.PI/4},SPW_D={me:[[0,-12.5],[-5,-14]],op:[[0,12.5],[5,14]],yaw:0};let SPW=SPW_A;
function hitAI(o,n){if(o.hp<=0)return;o.hp=Math.max(0,o.hp-n);o.hurt=260;if(o.hp<=0){o.dead=.001;beep(300,60,.4,"sawtooth")}}
function opFire(op,d,T0){
 T0=T0||{x:G.px,z:G.pz,me:true};const ty=T0.me?eye()-.3:1.1;
 const sh=Math.sin(op.head),ch=Math.cos(op.head),W0=WP[op.wp||0],muz=[op.x+sh*(.5+W0.len)+ch*.24,1.2,op.z+ch*(.5+W0.len)-sh*.24],tgt=[T0.x,ty,T0.z];
 op.flash=.07;noise(W0.id==="sniper"?.12:.1,W0.id==="sniper"?1500:2200,400,W0.id==="sniper"?.18:.3);
 let hit=Math.random()<op.acc;const n=W0.id==="shotgun"?3:1;
 if(G.solids){const o=[op.x,1.2,op.z],dv=[T0.x-op.x,ty-1.2,T0.z-op.z],L=Math.hypot(...dv),dn=dv.map(v=>v/L);for(const b of G.solids){const r=boxRay(o,dn,b);if(r&&r.t<L){hit=false;break}}}
 for(let i=0;i<n;i++){const m=hit?0:1+Math.random()*2.2,a=Math.random()*6.28,off=i&&hit?(i%2?.5:-.5):0;
  G.beams.push({thin:true,pts:[muz,[tgt[0]+Math.cos(a)*m+off,tgt[1]+Math.sin(a)*m*.5,tgt[2]+Math.sin(a)*m]],life:.1})}
 if(hit){const dm=W0.id==="sniper"?10:DUEL.dmg;if(T0.me)damage(dm,op);else hitAI(T0.o,dm)}
}
function aiStep(op,s,pa,T0){
 const D=G.duel;T0=T0||{x:G.px,z:G.pz,me:true};op.flash=Math.max(0,op.flash-s);
 if(op.hp<=0){if(op.dead>0&&!D&&op.ai)op.dead+=s;if(!D&&op.dead>4){op.hp=100;op.dead=0;op.fruit=false;op.x=op.hx;op.z=op.hz;op.frozen=0;op.swT=0}return}
 if(op.kv!==undefined){op.kv-=22*s;op.ky=(op.ky||0)+op.kv*s;if(op.ky<=0){op.ky=0;op.kv=undefined}}
 if(op.kb){op.x+=op.kb[0]*s;op.z+=op.kb[1]*s;const dc=Math.exp(-s/.12);op.kb[0]*=dc;op.kb[1]*=dc;if(Math.hypot(op.kb[0],op.kb[1])<.8)op.kb=null}
 if(op.frozen>0){op.frozen-=s;op.moving=false;return}
 const dx=T0.x-op.x,dz=T0.z-op.z,d=Math.hypot(dx,dz)||1,th=Math.atan2(dx,dz),diff=Math.atan2(Math.sin(th-op.head),Math.cos(th-op.head));
 op.head+=diff*Math.min(1,s*7);
 if(op.swT>0)op.swT-=s;else{op.swN-=s;if(op.swN<=0){op.swFrom=op.wp;op.wp=(op.wp+1+(Math.random()*3|0))%WP.length;op.swT=.9;op.swN=6+Math.random()*4;SFX.shing()}}
 op.mt-=s;if(op.mt<=0){op.dir=Math.random()<.5?-1:1;op.mt=.7+Math.random()*1.3;op.want=8+Math.random()*12}
 op.rest=Math.max(0,op.rest-s);
 const fwd=d>op.want+1.5?1:d<op.want-1.5?-1:0,sp=pa?(op.rest>0||op.aim>0?0:4.2):0;
 let vx=(dx/d*fwd-dz/d*op.dir*.9)*sp,vz=(dz/d*fwd+dx/d*op.dir*.9)*sp;
 if(op.slN===undefined)op.slN=3+Math.random()*3;
 if(op.slide>0){op.slide-=s;const q=.4+.6*Math.max(0,op.slide)/.7;vx=op.sv[0]*q;vz=op.sv[1]*q;if(op.slide<=0){const h=HIT[op.look];op.hy=h.hy;op.bh=h.bh;op.hr=h.hr}}
 else if(pa&&!(op.aim>0)&&op.swT<=0&&op.rest<=0&&(op.slN-=s)<=0){op.slN=4+Math.random()*5;if(d>5){const sg=Math.random()<.5?1:-1,k=Math.random()<.5?1:.25,ux=dx/d*k-dz/d*sg*.8,uz=dz/d*k+dx/d*sg*.8,l=Math.hypot(ux,uz);op.sv=[ux/l*11,uz/l*11];op.slide=.7;const h=HIT[op.look];op.hy=h.hy*.5;op.bh=h.bh*.45;op.hr=h.hr;noise(.3,2500,500,.35)}}
 op.x+=vx*s;op.z+=vz*s;if(G.solids)blockPush(op,.7);
 if(D){const L=DUEL.half-1;if(Math.abs(op.x)>L||Math.abs(op.z)>L){op.dir*=-1;op.x=Math.max(-L,Math.min(L,op.x));op.z=Math.max(-L,Math.min(L,op.z))}}
 op.moving=Math.hypot(vx,vz)>.3&&!(op.slide>0);if(op.moving)op.walk+=s*9;
 op.cd-=s;{const W0=WP[op.wp||0],can=pa&&op.rest<=0&&op.swT<=0&&d<90&&(!D||D.live),nx=()=>W0.cd[0]+Math.random()*(W0.cd[1]-W0.cd[0]);
  if(!can)op.aim=0;
  else if(op.aim>0){op.aim-=s;if(op.aim<=0){op.aim=0;op.cd=nx();opFire(op,d,T0)}}
  else if(op.cd<=0){if(W0.id==="sniper"){op.aim=.9;beep(1800,2600,.12,"sine")}else{op.cd=nx();opFire(op,d,T0)}}}
}

/* ---------- a match (1V1 or 2V2) ---------- */
function mkFighter(c,x0,z0,mate){const h=HIT[c.look];return target("duel",x0,z0,{duel:true,mate:!!mate,awake:true,wake:1,...c,hy:h.hy,hr:h.hr,bh:h.bh,mt:0,dir:1,want:10,cd:1,flash:0,walk:0,moving:false,wp:0,swN:4+Math.random()*4,swT:0,swFrom:0})}
function duelInit(o){
 const v2=!!o.v2;let ops,mates=[];
 if(v2){ops=o.ops.map((c,i)=>mkFighter(c,...SPW.op[i]));mates=[mkFighter(o.mate,...SPW.me[1],true)]}
 else ops=[mkFighter(o,...SPW.op[0])];
 G.targets=[...ops];G.robot=null;G.step="practice";G.hasGun=true;G.w=loadout;
 SPW=G.map==="desert"?SPW_D:SPW_A;G.solids=G.map==="station"?STSOL:null;G.duel={mateQuits:v2&&Math.random()<.5,quitRound:1+(Math.random()*2|0),quitT:8+Math.random()*30,mateGone:false,op:ops[0],ops,mates,v2,ps:0,os:0,round:0,phase:"prep",t:DUEL.prep,time:DUEL.time,dP:0,dO:0,oob:-1,live:false,lock:false,over:false,msg:"",msgT:0,sub:"",fightFlash:0,lastSec:-1};
 G.px=SPW.me[0][0];G.pz=SPW.me[0][1];G.yaw=SPW.yaw;
 duelRound();
 openArmory();
}
function duelReset(z,sp,toward){z.hp=DUEL.hp;z.dead=0;z.fruit=false;z.frozen=0;z.kb=null;z.rest=0;z.hurt=0;z.x=sp[0];z.z=sp[1];z.flash=0;z.kind=null;z.swT=0;z.slide=0;z.aim=0;{const h=HIT[z.look];z.hy=h.hy;z.bh=h.bh;z.hr=h.hr}z.head=Math.atan2(toward[0]-z.x,toward[1]-z.z);z.cd=1.5}
function duelRound(){
 const D=G.duel;D.round++;D.phase="prep";D.t=DUEL.prep;D.time=DUEL.time;D.live=false;D.lock=false;D.oob=-1;D.sub="";D.lastSec=-1;
 D.ops.forEach((z,i)=>duelReset(z,SPW.op[i],SPW.me[0]));D.mates.forEach((z,i)=>{if(!D.mateGone)duelReset(z,SPW.me[i+1],SPW.op[0])});
 G.hp=DUEL.hp;G.ghost=0;G.ammo=fresh();G.nade=1;G.ice=2;G.held=G.thrown=null;G.iced=0;G.dance=null;G.reload=-1;G.burst=0;G.stab=0;G.punch=0;G.pump=0;G.raise=0;G.raiseCd=0;
 G.shots=[];G.beams=[];G.booms=[];G.parts=[];G.fruits=[];G.hook=null;
}
function duelStart(){
 const D=G.duel;D.phase="fight";D.live=true;D.t=0;D.fightFlash=1.1;
 G.px=SPW.me[0][0];G.pz=SPW.me[0][1];G.yaw=SPW.yaw;G.pitch=0;G.y=0;G.vy=G.vx=G.vz=0;G.slide=0;G.cool=0;
 D.ops.forEach(z=>{z.cd=1.5});
 SFX.chime();beep(500,1200,.3,"triangle");
}
function duelEnd(who,why){
 const D=G.duel;if(D.phase!=="fight")return;D.live=false;D.lock=true;D.phase="end";D.t=2.8;mouseDown=aimDown=false;G.burst=0;G.ads=0;G.reload=-1;
 const mine=Math.max(0,G.hp)+D.mates.reduce((a,m)=>a+Math.max(0,m.hp),0),theirs=D.ops.reduce((a,m)=>a+Math.max(0,m.hp),0);
 if(who==="me"){D.ps++;D.msg=dt("gotPt");SFX.chime()}
 else if(who==="op"){D.os++;D.msg=dt("lostPt");beep(300,90,.5,"sawtooth")}
 else{D.msg=dt("timeUp");
  if(mine<theirs){D.ps=Math.max(0,D.ps-1);D.sub=dt("timeMe")}else if(mine>theirs){D.os=Math.max(0,D.os-1);D.sub=dt("timeOp")}else D.sub=dt("timeEq");beep(600,300,.4,"triangle")}
 if(D.ps>=DUEL.win||D.os>=DUEL.win){D.over=true;D.won=D.ps>D.os;D.t=2.2;cfg.matchPlayed=true;save()}
 /* back to the spawn point, frozen until the next round */
 G.px=SPW.me[0][0];G.pz=SPW.me[0][1];G.yaw=SPW.yaw;G.pitch=0;G.y=0;G.vy=G.vx=G.vz=0;G.slide=0;G.ghost=0;if(G.hp<=0)G.hp=1;keys={};
}
function nearestOf(a,list){let b=null,bd=1e9;for(const t of list){const d=Math.hypot(t.x-a.x,t.z-a.z);if(d<bd){bd=d;b=t}}return b}
function duelUpdate(s){
 const D=G.duel,ops=D.ops,mates=D.mates,all=[...ops,...mates];D.msgT=Math.max(0,D.msgT-s);D.fightFlash=Math.max(0,D.fightFlash-s);
 for(const z of all){z.flash=Math.max(0,z.flash-s);if(z.hp<=0&&z.dead>0)z.dead+=s;z.hurt=Math.max(0,z.hurt-s*1000)}
 if(D.phase==="prep"){D.t-=s;const sec=Math.ceil(D.t);if(sec!==D.lastSec&&sec>0){D.lastSec=sec;beep(700,700,.06,"sine")}if(D.t<=0)duelStart();return}
 if(D.phase==="end"){keys={};G.vx=G.vz=0;D.t-=s;if(D.t<=0){if(D.over){D.phase="over";G.paused=false;if(document.pointerLockElement)document.exitPointerLock();cv.style.cursor="default";$("rematch").textContent=dt("again");$("rematch").style.display="block"}else duelRound()}return}
 if(D.phase==="over")return;
 D.time-=s;
 const out=Math.abs(G.px)>DUEL.half||Math.abs(G.pz)>DUEL.half;
 if(out){if(D.oob<0)D.oob=3;const was=Math.ceil(D.oob);D.oob-=s;if(Math.ceil(D.oob)!==was&&D.oob>0)beep(900,900,.12,"square");if(D.oob<=0){G.hp=0;D.oob=0}}else D.oob=-1;
 if(D.mateQuits&&!D.mateGone&&D.round>=D.quitRound&&DUEL.time-D.time>D.quitT){D.mateGone=true;for(const m of mates){m.hp=0;m.dead=1.7;m.quit=true;toast(m.name+" "+dt("quit"));beep(500,200,.4,"sawtooth")}}
 const meDead=G.hp<=0,mateAlive=mates.filter(m=>m.hp>0),opAlive=ops.filter(o=>o.hp>0);
 if(!opAlive.length){duelEnd("me","hp");return}
 if(meDead&&!mateAlive.length){duelEnd("op","hp");return}
 if(meDead&&G.ghost>0)G.ghost=Math.max(G.ghost,6);
 if(D.time<=0){D.time=0;duelEnd(null,"time");return}
 for(const o of ops){const cands=[...(meDead?[]:[{x:G.px,z:G.pz,me:true}]),...mateAlive.map(m=>({x:m.x,z:m.z,o:m}))];
  aiStep(o,s,cands.length>0,nearestOf(o,cands)||undefined)}
 for(const m of mates){const cands=opAlive.map(o=>({x:o.x,z:o.z,o}));aiStep(m,s,cands.length>0,nearestOf(m,cands)||undefined)}
}
/* after you die you watch through a living fighter's eyes: a teammate if there is one, otherwise the opponent */
function specTarget(){const D=G.duel;if(!D||G.hp>0)return null;const a=D.mates.filter(m=>m.hp>0&&!m.quit),b=D.ops.filter(o=>o.hp>0);const list=a.length?a:b;if(!list.length)return null;
 if(!D.spec||!list.includes(D.spec)||D.spec.hp<=0)D.spec=list.sort((p,q)=>Math.hypot(p.x-G.px,p.z-G.pz)-Math.hypot(q.x-G.px,q.z-G.pz))[0];return D.spec}
function specHud(){const sp=specTarget();if(!sp)return;const D=G.duel,w=Math.min(300,W*.7),bx=W/2-w/2,by=H-110;
 x.fillStyle="rgba(2,14,38,.8)";x.fillRect(bx,by,w,84);x.strokeStyle="#ffd54a";x.lineWidth=2;x.strokeRect(bx,by,w,84);
 x.textAlign="left";x.fillStyle="#ffd54a";x.font='800 12px Orbitron,"Noto Sans TC",sans-serif';x.fillText("👁 "+sp.name,bx+10,by+18);
 x.fillStyle="rgba(0,20,50,.8)";x.fillRect(bx+10,by+26,w-20,12);x.fillStyle="#ff3b55";x.fillRect(bx+10,by+26,(w-20)*Math.max(0,sp.hp)/DUEL.hp,12);
 x.fillStyle="#fff";x.font='700 12px Orbitron,sans-serif';x.textAlign="right";x.fillText(Math.ceil(Math.max(0,sp.hp))+"/"+DUEL.hp,bx+w-10,by+22);
 const wp=WP[sp.wp||0],id={rifle:"rifle",shotgun:"shotgun",sniper:"sniper",pistol:"revolver"}[wp.id];
 const c=specIcon||(specIcon=document.createElement("canvas"));c.width=200;c.height=70;const g=c.getContext("2d");g.clearRect(0,0,200,70);weaponIcon(g,100,35,180,id);x.drawImage(c,bx+w-110,by+42,100,35);
 x.textAlign="left";x.fillStyle="#9fdcf5";x.font='700 13px "Noto Sans TC",sans-serif';x.fillText(wname(id),bx+10,by+62);x.fillText("("+(sp.look==="cat"?"🐱":sp.look==="robot"?"🤖":"🧟")+")",bx+10,by+78)}
let specIcon=null;
function duelBounds(){
 if(G.boss&&G.boss.kind==="zking")return;const h=50;x.strokeStyle=G.boss?"rgba(90,110,140,.9)":"rgba(255,225,90,.95)";x.lineWidth=3;x.beginPath();
 for(let v=-h;v<h;v+=3.2){line3([v,.03,-h],[v+2,.03,-h]);line3([v,.03,h],[v+2,.03,h]);line3([-h,.03,v],[-h,.03,v+2]);line3([h,.03,v],[h,.03,v+2])}
 x.stroke();
}
function duelDraw(t){
 const list=[...G.targets];if(G.duel)list.push(...G.duel.mates);
 for(const z of list){
  if(z.fruit)continue;
  if(z.boss){bossDraw(z,t);continue}
  if(!z.duel)continue;
  if(G.hp<=0&&G.duel&&z===G.duel.spec)continue;
  if(fadeIn(z,culled(z.x,z.z,2),.016)<.02)continue;
  const d=z.dead,fall=z.hp<=0?-ease(d/.7)*1.5:(z.slide>0?-1.0:0),al=z.hp<=0?1-ease((d-1.6)/1):1;if(al<=0)continue;
  duelModel(z,z,t,{y:terr(z.x,z.z),fall,alpha:al<1?al:undefined,tint:z.hurt>0?"#ff3a52":z.frozen>0?"#8fd8ff":undefined,moving:z.moving,walk:z.walk,flash:z.flash});
 }
}
const secText=n=>Math.floor(n/60)+":"+String(Math.floor(n%60)).padStart(2,"0");
function duelHud(t){
 specHud();
 const D=G.duel,L=T[cfg.lang],fnt=(w,s)=>'800 '+w+'px Orbitron,"Noto Sans TC",sans-serif';
 x.textBaseline="alphabetic";
 const nL=1+D.mates.length,nR=D.ops.length,pw=Math.min(190+(Math.max(nL,nR)-1)*44,W*.36),top=10;
 for(const side of[-1,1]){
  const lx=side<0?10:W-10-pw,score=side<0?D.ps:D.os,avs=side<0?[avSplit(cfg.avatar),...D.mates.map(m=>({kind:m.avK,v:m.avV}))]:D.ops.map(o=>({kind:o.avK,v:o.avV}));
  x.fillStyle="rgba(2,14,38,.78)";x.fillRect(lx,top,pw,60);x.strokeStyle=side<0?"#5fd8ff":"#ff8a7a";x.lineWidth=1.5;x.strokeRect(lx,top,pw,60);
  avs.forEach((a,i)=>{const ax=side<0?lx+30+i*44:lx+pw-30-i*44;drawAvatar(x,a.kind,a.v,ax,top+30,i?19:24,side<0&&i===0?cfg.frame:undefined)});
  x.textAlign="center";x.fillStyle="#fff";x.font=fnt(38);const sx=side<0?lx+pw-(pw-30-(avs.length-1)*44-24)/2-24:lx+(pw-30-(avs.length-1)*44-24)/2+24;x.fillText(score,sx,top+44);
  x.font='700 11px "Noto Sans TC",sans-serif';x.fillStyle="#9fdcf5";const nm=side<0?nick:D.ops.map(o=>o.name).join(" · ");x.fillText(nm,lx+pw/2,top+72,pw-6)}
 /* teammate card: name and health */
 D.mates.forEach((m,i)=>{const bx=10,by=top+84+i*40,bw=Math.min(190,W*.3);
  x.fillStyle="rgba(2,14,38,.78)";x.fillRect(bx,by,bw,34);x.strokeStyle="#5fd8ff";x.lineWidth=1;x.strokeRect(bx,by,bw,34);
  drawAvatar(x,m.avK,m.avV,bx+18,by+17,13);x.textAlign="left";x.font='700 11px "Noto Sans TC",sans-serif';x.fillStyle="#dff6ff";x.fillText(m.name,bx+38,by+13,bw-46);
  x.fillStyle="rgba(255,255,255,.15)";x.fillRect(bx+38,by+19,bw-48,8);if(m.quit){x.fillStyle="#ffb04a";x.font='700 10px "Noto Sans TC",sans-serif';x.textAlign="left";x.fillText(dt("quit"),bx+38,by+30)}x.fillStyle=m.hp>0?(m.hp>35?"#4cf06a":"#ff7a2a"):"#555";x.fillRect(bx+38,by+19,(bw-48)*Math.max(0,m.hp)/DUEL.hp,8);
  x.textAlign="right";x.fillStyle="#fff";x.font='700 10px Orbitron,sans-serif';x.fillText(Math.max(0,Math.ceil(m.hp)),bx+bw-6,by+13)});
 for(const m of D.mates)if(m.hp>0)label(m.x,2.1,m.z,m.name,m.hp,DUEL.hp);
 const low=D.time<=10&&D.phase==="fight";
 x.fillStyle="rgba(2,14,38,.78)";x.fillRect(W/2-52,top,104,44);x.strokeStyle=low?"#ff5a6e":"#5fd8ff";x.strokeRect(W/2-52,top,104,44);
 x.textAlign="center";x.font=fnt(28);x.fillStyle=low&&Math.floor(t/300)%2?"#ff5a6e":"#fff";x.fillText(secText(Math.max(0,Math.ceil(D.time))),W/2,top+33);
 x.font='700 11px "Noto Sans TC",sans-serif';x.fillStyle="#9fdcf5";x.fillText(dt("round").replace("{n}",D.round),W/2,top+60);
 x.fillStyle="rgba(159,220,245,.7)";x.font='12px "Noto Sans TC",sans-serif';x.fillText(dt("keys"),W/2,H-8,W-20);
 const big=(txt,y,col,sz=Math.min(64,W/9))=>{x.textAlign="center";x.font=fnt(sz);x.lineWidth=7;x.strokeStyle="rgba(0,10,30,.85)";x.strokeText(txt,W/2,y);x.fillStyle=col;x.fillText(txt,W/2,y)};
 if(D.phase==="prep"){big(dt("ready")+" "+Math.max(1,Math.ceil(D.t)),H*.3,"#ffe9a8");x.font='800 '+Math.min(18,W/26)+'px "Noto Sans TC",sans-serif';x.lineWidth=4;x.strokeStyle="rgba(0,10,30,.85)";x.strokeText(dt("swap"),W/2,H*.3+34);x.fillStyle="#dff6ff";x.fillText(dt("swap"),W/2,H*.3+34)}
 if(D.fightFlash>0){x.globalAlpha=Math.min(1,D.fightFlash*2);big(dt("fight"),H*.3,"#7fffd4");x.globalAlpha=1}
 if(D.oob>=0&&D.phase==="fight"){x.fillStyle="rgba(255,0,30,.12)";x.fillRect(0,0,W,H);big(dt("oob"),H*.3,"#ff5a6e");big(String(Math.max(1,Math.ceil(D.oob))),H*.3+Math.min(90,W/7),"#fff",Math.min(80,W/8))}
 if(D.phase==="end"){x.fillStyle="rgba(0,0,0,.35)";x.fillRect(0,0,W,H);big(D.msg,H*.4,D.msg===dt("gotPt")?"#ffd54a":D.msg===dt("lostPt")?"#ff8a7a":"#dff6ff");
  if(D.sub){x.font='800 '+Math.min(20,W/24)+'px "Noto Sans TC",sans-serif';x.lineWidth=4;x.strokeStyle="rgba(0,10,30,.85)";x.strokeText(D.sub,W/2,H*.4+42);x.fillStyle="#dff6ff";x.fillText(D.sub,W/2,H*.4+42)}
  big(D.ps+" : "+D.os,H*.4+(D.sub?100:80),"#fff",Math.min(48,W/12))}
 if(D.phase==="over")duelResult(t);
}
function duelResult(t){
 const D=G.duel,won=D.won,u=Math.min(W/900,H/600,1.3);
 x.fillStyle=won?"rgba(40,28,0,.72)":"rgba(0,6,30,.82)";x.fillRect(0,0,W,H);
 x.textAlign="center";x.font='900 '+(120*u)+'px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=14*u;x.lineJoin="round";
 const txt=won?dt("win"):dt("lose"),y=H*.3;
 x.strokeStyle=won?"#7a4a00":"#050a2a";x.shadowColor=won?"#ffcc33":"#2a46d8";x.shadowBlur=won?40*u:24*u;x.strokeText(txt,W/2,y);x.shadowBlur=0;
 const g=x.createLinearGradient(0,y-100*u,0,y+10*u);if(won){g.addColorStop(0,"#fff6b0");g.addColorStop(.5,"#ffd21f");g.addColorStop(1,"#e08a00")}else{g.addColorStop(0,"#3a58c8");g.addColorStop(1,"#14226e")}
 x.fillStyle=g;x.fillText(txt,W/2,y);
 x.font='800 '+(34*u)+'px Orbitron,sans-serif';x.fillStyle="#fff";x.lineWidth=5;x.strokeStyle="rgba(0,0,0,.7)";const sc=D.ps+" : "+D.os;x.strokeText(sc,W/2,y+62*u);x.fillText(sc,W/2,y+62*u);
 x.font='800 '+(28*u)+'px "Noto Sans TC",Orbitron,sans-serif';
 const mine=[nick,...D.mates.map(m=>m.name)].join(" & "),theirs=D.ops.map(o=>o.name).join(" & ");
 const lines=[mine+"　"+dt("dmg")+" "+D.dP,"",theirs+"　"+dt("dmg")+" "+D.dO];let ly=y+130*u;
 for(const l of lines){if(l){x.strokeText(l,W/2,ly,W-40);x.fillStyle=l===lines[0]?"#bfeaff":"#ffc2b8";x.fillText(l,W/2,ly,W-40)}ly+=40*u}
}


/* ---------- 狩魔委託: the horn colossus and the zombie king (both SSR) ---------- */
function bossInit(kind){
 kind=kind==="zking"?"zking":"siren";let b;
 if(kind==="zking")b=target("king",0,2,{hp:1500,max:1500,sc:3.4,awake:true,wake:1,head:Math.PI,lift:2.6,gdmg:30,tr:6});
 else b=target("ssr",0,18,{boss:true,hp:1500,max:1500,sc:2.3,hy:4.7,hr:1.4,bh:4.0,awake:true,wake:1,head:Math.PI,dead:0,lift:3.4,gdmg:40,tr:14,hd:4.6});
 G.targets=[b];G.robot=null;G.step="practice";G.px=0;G.pz=kind==="zking"?-10:-25;G.yaw=0;G.pitch=0;
 G.boss={kind,b,st:"walk",t:0,cd:2.5,walk:0,stompV:0,noiseV:0,nz:0,tick:0,hit:false,drop:false,rings:[],minT:5,dir:[0,1],rec:0};
 G.cine={t:0,total:kind==="zking"?9.8:13,s:0,seg:-1,boss:true};$("skip").classList.add("on");cv.style.cursor="default";
}
function bossAfterCine(){if(G.boss.kind==="zking"){G.px=0;G.pz=-10;G.yaw=0;G.pitch=0;G.y=0;G.vy=0;G.held=G.thrown=null}}
function bossNoise(){const B=G.boss;B.st="noise";B.jy=0;B.nz=0;B.tick=.25;B.rings.push({t:0,life:.9});
 if(ac){const t0=ac.currentTime;tone(420,t0,3.6,"sawtooth",.2,sg,700);tone(428,t0,3.6,"square",.1,sg,710);tone(210,t0,3.6,"sawtooth",.12,sg,350)}}
function cheerCrowd(){for(const p of SPECTATORS)p.cheer=1.8;noise(1.4,1500,300,.5);noise(.9,3000,800,.3);if(ac){const t0=ac.currentTime;tone(520,t0,.5,"triangle",.08,sg,780);tone(660,t0+.1,.5,"triangle",.07,sg,990)}}
function kingUpdate(s){
 const B=G.boss,b=B.b;
 G.targets=G.targets.filter(z=>!(z.minion&&z.dead>4));
 if(b.kind&&b.kind!==B.lk)cheerCrowd();B.lk=b.kind||null;
 if(b.hp<=0){if(!B.over){B.over=true;for(const z of G.targets)if(z.minion&&z.hp>0){z.hp=0;z.dead=.001}}if(b.dead>3&&!B.drop){B.drop=true;bossDrop()}return}
 if(b.hp<b.max){B.minT-=s;if(B.minT<=0){B.minT=5;const n=G.targets.filter(z=>z.minion&&z.hp>0).length;
  if(n<8){const a=Math.random()*6.283,r=RING*.75,m=target("walker",Math.cos(a)*r,Math.sin(a)*r,{minion:true,awake:true,wake:1});G.targets.push(m);G.rings.push({x:m.x,z:m.z,life:.7});SFX.growl();noise(.3,800,100,.6)}}}
}
function bossUpdate(s){
 const B=G.boss,b=B.b;if(G.cine)return;
 if(B.kind==="zking"){kingUpdate(s);return}
 G.px=Math.max(-49.5,Math.min(49.5,G.px));G.pz=Math.max(-49.5,Math.min(49.5,G.pz));
 B.rings=B.rings.filter(r=>(r.t+=s)<r.life);
 if(b.hp<=0){b.dead+=s;if(b.dead>3&&!B.drop){B.drop=true;bossDrop()}return}
 if(b.frozen>0){b.frozen-=s;return}
 if(G.held&&G.held.z===b){B.st="held";B.walk+=s*2;return}
 if(B.st==="held"){B.st="walk";B.cd=2.4;B.rec=.8}
 const dx=G.px-b.x,dz=G.pz-b.z,d=Math.hypot(dx,dz)||1,th=Math.atan2(dx,dz),df=Math.atan2(Math.sin(th-b.head),Math.cos(th-b.head));
 B.t+=s;B.mv=false;
 if(B.st==="walk"){B.cd-=s;B.stompV=Math.max(0,B.stompV-s*3);B.noiseV=Math.max(0,B.noiseV-s*3);
  if(B.rec>0)B.rec-=s;else{b.head+=df*Math.min(1,s*3);if(d>5.5){b.x+=dx/d*3.8*s;b.z+=dz/d*3.8*s;B.walk+=s*6;B.mv=true}}
  if(B.cd<=0&&B.rec<=0){const r=Math.random();
   if(d<7){if(r<.55){B.st="stomp";B.t=0;B.hit=false;SFX.growl()}else bossNoise()}
   else if(r<.36){B.st="leap";B.t=0;B.jx=b.x;B.jz=b.z}
   else if(r<.7){B.st="charge";B.t=0;B.dir=[dx/d,dz/d]}
   else if(d<12)bossNoise();else B.cd=.6}}
 else if(B.st==="stomp"){b.head+=df*Math.min(1,s*1.5);B.stompV=B.t<.8?ease(B.t/.8):Math.max(0,1-(B.t-.8)/.35);
  if(B.t>=.8&&!B.hit){B.hit=true;G.rings.push({x:b.x+Math.sin(b.head)*2.4,z:b.z+Math.cos(b.head)*2.4,life:.7});noise(.7,300,40,1);if(ac)tone(50,ac.currentTime,.6,"sine",1,sg,25);G.shake=1;
   if(d<8&&G.y<.7&&G.ghost<=0)damage(30,b)}
  if(B.t>1.3){B.st="walk";B.cd=1.6+Math.random()*1}}
 else if(B.st==="leap"){ /* a standing long jump in a straight line, then the wail */
  if(B.t<.8){b.head+=df*Math.min(1,s*4);B.stompV=Math.min(.7,B.t);B.dir=[Math.sin(b.head),Math.cos(b.head)];B.L=Math.max(6,Math.min(26,d-2));B.jx=b.x;B.jz=b.z;if(B.t<s*1.5){SFX.growl();noise(.4,500,80,.6)}}
  else{const q=Math.min(1,(B.t-.8)/1.1);B.stompV=Math.max(0,B.stompV-s*4);b.x=B.jx+B.dir[0]*B.L*q;b.z=B.jz+B.dir[1]*B.L*q;B.jy=Math.sin(q*Math.PI)*6;
   if(q>=1){B.jy=0;G.rings.push({x:b.x,z:b.z,life:.7});noise(.8,250,40,1);if(ac)tone(45,ac.currentTime,.6,"sine",1,sg,22);G.shake=1;if(Math.hypot(G.px-b.x,G.pz-b.z)<5.5&&G.y<.7&&G.ghost<=0)damage(25,b);bossNoise()}}}
 else if(B.st==="charge"){
  if(B.t<.9){b.head+=df*Math.min(1,s*2.5);B.noiseV=Math.min(1,B.t*1.4);B.dir=[Math.sin(b.head),Math.cos(b.head)];if(B.t<s*1.5){SFX.growl();noise(.5,500,80,.7)}}
  else{B.noiseV=0;b.x+=B.dir[0]*16*s;b.z+=B.dir[1]*16*s;B.walk+=s*16;B.mv=true;G.shake=Math.max(G.shake,.25);
   if(Math.hypot(G.px-b.x,G.pz-b.z)<4.4&&!G.held&&!G.thrown&&G.y<2&&G.ghost<=0){
    if(G.guard){parry(b);B.st="walk";B.cd=1.5;B.rec=1.6}
    else{G.held={z:b,t:0,kind:"throw"};G.dance=null;G.iced=0;G.slide=0;G.burst=0;G.reload=-1;G.punch=0;G.ads=0;B.st="held"}}
   else if(B.t>2.6||Math.abs(b.x)>48||Math.abs(b.z)>48){B.st="walk";B.cd=1.4;B.rec=1.4}}}
 else{ /* noise: stands still, every 0.25 s anyone inside 10 m loses 5 HP */
  b.head+=df*Math.min(1,s*1.2);B.noiseV=1;B.tick-=s;B.nz+=s;
  if(B.tick<=0){B.tick=.25;if(Math.hypot(dx,dz)<10&&G.ghost<=0&&G.hp>0){G.hp=Math.max(0,G.hp-5);G.ouch=.35;G.shake=Math.max(G.shake,.25)}}
  if(Math.floor(B.nz/.7)!==Math.floor((B.nz-s)/.7))B.rings.push({t:0,life:.9});
  if(B.nz>3.6){B.st="walk";B.cd=2+Math.random()*1.5;B.noiseV=0}}
 b.x=Math.max(-49,Math.min(49,b.x));b.z=Math.max(-49,Math.min(49,b.z));
}
function circle3(cx,cz,r,y){x.beginPath();for(let i=0;i<40;i++){const a=i/40*6.2832,b=(i+1)/40*6.2832;line3([cx+Math.cos(a)*r,y,cz+Math.sin(a)*r],[cx+Math.cos(b)*r,y,cz+Math.sin(b)*r])}x.stroke()}
function bossDraw(z,t){
 const B=G.boss,d=z.dead||0,fall=z.hp<=0?-ease(d/1.3)*2:0,al=z.hp<=0?1-ease((d-3)/1.5):1;if(al<=0)return;
 if(z.hp>0){x.lineWidth=2;if(B.st==="noise"){x.strokeStyle="rgba(230,50,70,.7)";circle3(z.x,z.z,10,.04)}
  if((B.st==="charge"&&B.t<.9)||(B.st==="leap"&&B.t<.8)){x.strokeStyle="rgba(255,40,40,.6)";x.lineWidth=4;x.beginPath();line3([z.x,.05,z.z],[z.x+B.dir[0]*(B.st==="leap"?B.L:40),.05,z.z+B.dir[1]*(B.st==="leap"?B.L:40)]);x.stroke()}
  for(const r of B.rings){x.strokeStyle=`rgba(60,130,230,${1-r.t/r.life})`;x.lineWidth=3;circle3(z.x,z.z,10*r.t/r.life+.5,.05)}}
 bossModel(z.x,z.z,z.head,{scale:2.3,walk:B.walk,y:B.jy||0,moving:B.mv,stomp:B.stompV,noise:z.hp>0?Math.max(B.noiseV,B.st==="charge"?.6:0):0,fall,alpha:al<1?al:undefined,tint:z.hurt>0?"#ff3a52":z.frozen>0?"#8fd8ff":undefined});
}
function bossHud(t){
 const B=G.boss,b=B.b;if(G.cine)return;const w=Math.min(W*.6,640),x0=W/2-w/2,mx=b.max,nm=dt(B.kind==="zking"?"kingName":"bossName");
 x.textAlign="center";x.font='900 '+Math.min(40,W/18)+'px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=6;x.strokeStyle="rgba(255,255,255,.9)";x.strokeText(nm,W/2,44);x.fillStyle="#b0102a";x.fillText(nm,W/2,44);
 x.font='900 16px Orbitron,sans-serif';x.fillStyle="#ff3b4a";x.textAlign="right";x.fillText("SSR",x0-8,66);
 x.fillStyle="rgba(20,20,30,.75)";x.fillRect(x0,52,w,20);x.fillStyle=b.hp>mx/3?"#e0243a":"#ff7a2a";x.fillRect(x0,52,w*Math.max(0,b.hp)/mx,20);x.strokeStyle="#111";x.lineWidth=2;x.strokeRect(x0,52,w,20);
 x.textAlign="center";x.fillStyle="#fff";x.font='800 14px Orbitron,sans-serif';x.fillText(Math.ceil(Math.max(0,b.hp))+" / "+mx,W/2,67);
 if(b.hp<=0){const k=Math.min(1,b.dead*3),sz=Math.min(W/5,130)*(1.6-.6*k);x.save();x.globalAlpha=k;x.translate(W/2,H*.3);x.rotate(-.08);x.font='900 '+sz+'px "Noto Sans TC",sans-serif';x.lineWidth=sz*.1;x.strokeStyle="#fff";x.fillStyle="#d0102a";x.strokeText("已討伐",0,0);x.fillText("已討伐",0,0);x.restore()}
 if(B.st==="noise"){x.font='800 20px "Noto Sans TC",sans-serif';x.fillStyle="#b0102a";x.lineWidth=4;x.strokeStyle="#fff";x.strokeText("♪ 10 m",W/2,100);x.fillText("♪ 10 m",W/2,100)}
}
function bossDrop(){
 const sir=G.boss.kind==="siren";
 cfg.hunted=cfg.hunted||{};cfg.hunted[G.boss.kind]=true;
 if(sir){cfg.skinUnlocked=true;save();lockMark()}else{cfg.shield=true;save()}
 SFX.chime();
 const c=$("dropCv"),g=c.getContext("2d");cardFrame(c);
 if(sir){g.fillStyle="rgba(0,0,0,.25)";g.fillRect(24,70,c.width-48,c.height-170);drawShowcase(g,c.width/2,c.height/2-10,c.width*.78,"rainbow",performance.now())}
 else{g.fillStyle="rgba(0,0,0,.25)";g.fillRect(24,70,c.width-48,c.height-170);shieldShape(g,c.width/2,c.height/2-10,c.width*.34,1,0)}
 cardTop(c);g.fillStyle="#fff";g.font='800 30px "Noto Sans TC",Orbitron,sans-serif';g.textAlign="center";g.fillText(sir?dt("skinCard"):dt("shieldCard"),c.width/2,c.height-36);
 $("dropTxt").textContent=sir?dt("dropTxt"):dt("shieldTxt");$("dropHome").textContent=dt("dropHome");$("dropStay").textContent=dt("dropStay");
 pause("dropc");
}
function bossCine(t,k,c,look){if(G.boss.kind==="zking")kingCine(t,k,c,look);else sirenCine(t,k,c,look)}
function pawnOp(){const a=avSplit(cfg.avatar);return a.kind==="cat"?{look:"cat",breed:cfg.breed!==undefined?cfg.breed:CATV[a.v],wp:0}:a.kind==="robot"?{look:"robot",rc:a.v,wp:0}:{look:"zombie",zlook:ZLOOKS[a.v],wp:0}}
/* the zombie king grabs the player and flings them across the arena */
function kingCine(t,k,c,look){
 const ez=(a,m,q)=>Math.max(0,Math.min(1,(q-a)/(m-a)));
 const kz=k<2?9:k<3.5?9-7.6*ease(ez(2,3.5,k)):1.4,walk=k>2&&k<3.5?k*9:0;
 const grab=k<3.3?0:k<5.2?ease(ez(3.3,3.7,k)):1-ease(ez(5.2,5.7,k)),jaw=k<2?.07+.05*Math.sin(k*14):k>6.6?.07+.04*Math.sin(k*10):.02;
 const q=ez(5.3,6.3,k);let pz=-.15,py=0,ph=0;
 if(k>=3.5&&k<5.3){py=ease(ez(3.5,4.1,k))*3.6+Math.sin(k*40)*.06}
 else if(k>=5.3){pz=-.15-9.85*q;py=Math.max(0,3.6*(1-q)+Math.sin(q*Math.PI)*3.4);ph=q<1?q*14:0}
 const lz=k<6.3?0:Math.max(0,Math.sin(ez(6.3,6.8,k)*Math.PI))*.9;
 const sh=k>6.3&&k<6.9?Math.sin(k*90)*.18*(1-ez(6.3,6.9,k)):0;
 if(k<3.4)look(7,3.6+sh,-9,0,2.6,3);else if(k<5.3)look(-7,2.4,-6,0,3.2,0);else if(k<6.6)look(6,3.4+sh,-4,0,2.2,pz);else look(3,2.4,-13,0,2.4,0);
 arenaMap(t);arenaProps(t);
 if(k>6.3&&k<7.4){x.lineWidth=3;x.strokeStyle=`rgba(230,220,200,${1-ez(6.3,7.4,k)})`;circle3(0,-10,(k-6.3)*5+.4,.05)}
 zombieModel(0,kz,Math.PI,"king",{scale:3.4,walk,grab,jaw});
 duelModel(pawnOp(),{x:0,z:pz,head:ph},t,{noGun:true,y:py});
 if(k>.3&&!c.a){c.a=1;SFX.growl();noise(.6,600,100,.8)}
 if(k>3.5&&!c.b){c.b=1;noise(.25,1500,200,.8);SFX.thud()}
 if(k>5.3&&!c.c){c.c=1;noise(.5,3500,200,.7)}
 if(k>6.3&&!c.d){c.d=1;SFX.thud();noise(.5,300,40,1)}
 if(k>6.8&&!c.e){c.e=1;SFX.growl()}
 flushFaces();arenaBeams();
}
function sirenCine(t,k,c,look){
 const B=G.boss,bx=0,bz=18,ez=(a,m,q)=>Math.max(0,Math.min(1,(q-a)/(m-a)));
 const noisy=k>2&&k<4.6,shake=noisy?Math.sin(k*70)*.06:0;
 if(k<4)look(-14+shake,4.2,8,0,4.5,18);else if(k<8)look(10,3.4+shake,0,1.5,3.8,15);else look(3-ease(ez(10,13,k))*1.5,4+ease(ez(10,13,k))*.8,3+ease(ez(10,13,k))*8,0,4.8,18);
 whiteMap(t);
 const cat={x:16,z:9};
 if(k>=4){const q=ease(ez(4,6,k));cat.x=16-14*q;cat.z=9+5*q}
 if(k>=6.6)cat.x+=ease(ez(6.6,7.6,k))*2;
 if(k>=9){const q=ease(ez(9,11,k));cat.x=18+q*14;cat.z=14-4*q}
 const turn=k<8?0:-1.2*ease(ez(8,9.2,k))*(1-ease(ez(11,12.5,k)));
 const nz=noisy?1:0;
 if(noisy){x.lineWidth=3;for(let i=0;i<3;i++){const q=((k-2)*1.1+i/3)%1;x.strokeStyle=`rgba(60,130,230,${1-q})`;circle3(bx,bz,12*q+.5,.05)}}
 bossModel(bx,bz,Math.PI,{scale:2.3,noise:nz,turn,walk:0});
 const cp=Math.atan2(bx-cat.x,bz-cat.z),shk=k<4?Math.sin(k*40)*.03:0,runAway=k>=9;
 const ch=runAway?Math.atan2(30-cat.x,10-cat.z):cp,jump=k>=5.4&&k<6.4?Math.sin((k-5.4)*Math.PI)*1.6:0;
 catModel(cat.x+shk,cat.z,ch,1,t,1.6,{walk:(k>=4&&k<6)||runAway,y:jump,tint:k<4&&noisy?"#ffb3b3":undefined});
 {const f=figure(cat.x+shk,cat.z,ch,{scale:1.6,y:jump});f.box(.28,.5,.15,.1,.1,.1,"#ffe9cf");f.beam([.28,.52,.2],[.28,1.15,.55],.05,.03,"#e8f0ff");f.beam([.28,.5,.18],[.28,.6,.24],.07,.07,"#3a2a1a")}
 if(k>6&&k<6.5){const q=(k-6)/.5;x.strokeStyle=`rgba(255,255,255,${1-q})`;x.lineWidth=5;x.beginPath();line3([3.6,6.6,bz-2],[-3.4,1.8,bz-2]);line3([3.2,6.9,bz-2.2],[-3.8,2.2,bz-2.2]);x.stroke()}
 if(k>6&&!c.hitSnd){c.hitSnd=1;SFX.shing()}
 if(k>2&&!c.wail){c.wail=1;bossNoiseSound()}
 flushFaces();
 if(k>6&&k<9){const v=view(bx,7+(k-6)*.5,bz);if(v[2]>.5){const[sx,sy]=scr(v);x.globalAlpha=Math.min(1,(9-k)/1.2);x.textAlign="center";x.font='900 '+Math.min(120,W/7)+'px Orbitron,sans-serif';x.lineWidth=8;x.strokeStyle="#fff";x.strokeText("0",sx,sy);x.fillStyle="#b0102a";x.fillText("0",sx,sy);x.globalAlpha=1}}
}
function bossNoiseSound(){if(ac){const t0=ac.currentTime;tone(420,t0,2.6,"sawtooth",.2,sg,700);tone(428,t0,2.6,"square",.1,sg,710)}}

function stationMap(t,noTrain){
 const g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,"#7f958f");g.addColorStop(.6,"#cfd0b8");g.addColorStop(1,"#d8cfa2");x.fillStyle=g;x.fillRect(0,0,W,H);
 poly3([[-200,0,-200],[200,0,-200],[200,0,200],[-200,0,200]],"#c4aa72");
 const hv=view(CAM.x+Math.sin(G.yaw)*600,0,CAM.z+Math.cos(G.yaw)*600);
 if(hv[2]>.5){const hy=scr(hv)[1],fg=x.createLinearGradient(0,hy-120,0,hy+90);fg.addColorStop(0,"rgba(207,208,184,0)");fg.addColorStop(.55,"rgba(207,208,184,.9)");fg.addColorStop(1,"rgba(207,208,184,0)");x.fillStyle=fg;x.fillRect(0,hy-120,W,210)}
 /* play field: packed gravel */
 poly3([[-50,.005,-50],[50,.005,-50],[50,.005,50],[-50,.005,50]],"#b79d66");
 for(let i=-48;i<50;i+=6)poly3([[i,.008,-50],[i+.12,.008,-50],[i+.12,.008,50],[i,.008,50]],"rgba(90,70,40,.13)");
 /* the line of track with the train, and its platform */
 poly3([[-41.9,.01,-120],[-38.1,.01,-120],[-38.1,.01,120],[-41.9,.01,120]],"#a08c60");
 for(let zz=-120;zz<120;zz+=1.2)poly3([[-41.3,.03,zz],[-38.7,.03,zz],[-38.7,.03,zz+.34],[-41.3,.03,zz+.34]],"#5a452e");
 x.strokeStyle="#4a443d";x.lineWidth=3;x.beginPath();for(const sx of[-40.72,-39.28])line3([sx,.15,-120],[sx,.15,120]);x.stroke();
 poly3([[-40.8,.04,-15.8],[-39.2,.04,-15.8],[-39.2,.04,7.4],[-40.8,.04,7.4]],"rgba(0,0,0,.28)");
 const f=figure(0,0,0,{});
 f.box(-36.2,.12,0,2.4,.24,26,"#7d6c52");f.box(-35.1,.14,0,.12,.04,26,"#e8e0c0");
 for(let i=-10;i<=10;i+=5){f.box(-35.4,1.4,i,.16,2.6,.16,"#4a3426");f.box(-35.4,2.75,i,.9,.12,.9,"#5a2f2a");f.box(-35.4,2.5,i,.28,.3,.28,"#ffd37a",{glow:true})}
 f.box(-36.4,1.5,-5,.5,.8,.5,"#8a6a3a");f.box(-36.2,1.2,6,.5,.6,.5,"#7b5e34");f.box(-34.8,.62,0,.5,.7,5,"#4a3426");
 /* a station hut on the far side, and dressing */
 const h=figure(4.5,0,0,{});h.box(0,.1,0,5.4,.2,5.4,"#6b5a45");h.box(2.5,1.4,0,.2,2.6,5.2,"#7a5a3a");h.box(0,1.4,2.5,5.2,2.6,.2,"#7a5a3a");h.box(0,1.4,-2.5,5.2,2.6,.2,"#7a5a3a");h.box(0,2.85,0,6,.22,6,"#5a2f2a");h.box(-2.3,2.55,0,.25,.35,.25,"#ffd37a",{glow:true});h.box(-2.7,3.3,0,.2,.9,3.2,"#e8e0c0");
 for(const[px,pz,k]of[[-30,-70,0],[28,-60,1],[-26,70,2],[62,26,0],[72,6,2],[-34,80,1],[8,-73,0],[-66,34,1],[60,-40,2],[30,70,0]]){const c=figure(px,pz,k,{});
  if(k===0){c.box(0,1.2,0,.45,2.4,.45,"#4c7a45");c.box(-.5,1.45,0,.8,.28,.28,"#4c7a45");c.box(-.8,1.9,0,.28,.8,.28,"#4c7a45");c.box(.5,1.1,0,.8,.28,.28,"#4c7a45");c.box(.8,1.5,0,.28,.7,.28,"#4c7a45")}
  else if(k===1){c.box(0,.4,0,1.8,.8,1.3,"#8a8277");c.box(.6,.25,.35,1,.5,.9,"#7a7268");c.box(-.5,.9,0,.8,.5,.7,"#9a9288")}
  else{c.beam([0,0,0],[0,2.7,0],.32,.14,"#4b3f33");c.beam([0,1.7,0],[.9,2.5,0],.14,.06,"#4b3f33");c.beam([0,2.0,0],[-.8,2.7,.2],.12,.05,"#4b3f33")}}
 if(!noTrain){drawTrain(t,STN);carsDraw(STN.x0,STN.z,STN.k)}
 shopDraw();
 for(const[px,pz,r]of[[-15,-30,.4],[20,-25,1.2],[-20,25,2.1],[28,20,.8],[10,-40,2.6],[-8,38,1.7],[35,-8,.2],[-25,-5,1.4],[14,14,3]]){if(!culled(px,pz,3))cactusAt(px,pz,r,1+(px+pz)%3*.08)}
 if(0){const f=figure(STN.x0,STN.z,0,{scale:STN.k});for(let i=0;i<3;i++){const z0=-10.2-i*7.2,cl=i%2?"#6b3a2a":"#7a4430";f.box(0,1.6,z0,1.9,2.2,6.6,cl);f.box(0,2.78,z0,1.7,.18,6.6,"#3a2a22");f.box(0,.55,z0,1.7,.3,6.6,"#23252b");for(let j=-2;j<=2;j++){f.box(.96,1.9,z0+j*1.2,.04,.7,.7,"#f3d98a",{glow:true});f.box(-.96,1.9,z0+j*1.2,.04,.7,.7,"#f3d98a",{glow:true})}}}
}
/* solid things bullets and players cannot pass: train, carriages and the hut walls */
const STSOL=[[-41.6,-38.4,-39.5,7.8,5.3],[1.75,2.0,-2.6,-.9,2.7],[1.75,2.0,.9,2.6,2.7],[7.1,7.3,-2.6,2.6,2.7],[1.9,7.1,2.4,2.6,2.7],[1.9,7.1,-2.6,-2.4,2.7]];
const STN={k:1.6,z:5.6,x0:-40,v:0,fuel:0,phase:0,furn:0,smoke:[]};

try{lockMark()}catch(e){}
</script>
<script>"use strict";
/* ---------- the western set: desert map, cacti, station fittings, opening cutscene ---------- */
function terr(px,pz){
 if(!G||G.map!=="desert")return 0;
 return (Math.sin(px*.11+1)*Math.cos(pz*.09)*.55+Math.sin(px*.05+pz*.07)*.45+Math.sin(px*.21-pz*.17)*.12)*1.35+.3}
const CACT=(()=>{const a=[];for(let i=0;i<22;i++){const r=hash(i*3+1),q=hash(i*3+2);a.push([(r-.5)*92,(q-.5)*92,hash(i+40)*3.14,.8+hash(i+60)*.6])}return a})();
function cactusAt(px,pz,rot,sc,gy){
 const f=figure(px,pz,rot,{scale:sc,y:gy||0}),G1="#4c8a45",G2="#3f7a3a";
 f.box(0,1.3,0,.5,2.6,.5,G1);f.box(0,2.62,0,.4,.1,.4,G2);
 f.box(-.55,1.35,0,.7,.26,.26,G1);f.box(-.8,1.85,0,.26,.9,.26,G1);f.box(-.8,2.32,0,.2,.1,.2,G2);
 f.box(.55,1.0,0,.7,.26,.26,G1);f.box(.8,1.5,0,.26,.7,.26,G1);f.box(.8,1.86,0,.2,.1,.2,G2);
 f.box(0,.05,0,.7,.1,.7,"#b99a5e");
 if(sc>1.1)f.box(0,2.72,.1,.12,.1,.12,"#ff7ab2")}
function desertMap(t){
 const g=x.createLinearGradient(0,0,0,H);g.addColorStop(0,"#69a6d8");g.addColorStop(.55,"#cfe3e8");g.addColorStop(1,"#f0d9a0");x.fillStyle=g;x.fillRect(0,0,W,H);
 /* sun */
 {const v=view(CAM.x+Math.sin(.6)*500,260,CAM.z+Math.cos(.6)*500);if(v[2]>.5){const[sx,sy]=scr(v);const gr=x.createRadialGradient(sx,sy,4,sx,sy,90);gr.addColorStop(0,"rgba(255,250,220,1)");gr.addColorStop(1,"rgba(255,240,180,0)");x.fillStyle=gr;x.fillRect(sx-90,sy-90,180,180)}}
 poly3([[-400,-1.4,-400],[400,-1.4,-400],[400,-1.4,400],[-400,-1.4,400]],"#d9b56d");
 /* the dunes: a grid of quads, drawn back to front */
 const S=5,cx=Math.round(CAM.x/S),cz=Math.round(CAM.z/S),R=13,cells=[];
 for(let i=-R;i<=R;i++)for(let j=-R;j<=R;j++){const a=(cx+i)*S,b=(cz+j)*S,v=view(a+S/2,0,b+S/2);if(v[2]<-S)continue;
  const d=(a-CAM.x)**2+(b-CAM.z)**2;if(Math.abs(v[0])>(v[2]+S*2)*(W/(2*F))*1.2+S*2)continue;cells.push([d,a,b])}
 cells.sort((p,q)=>q[0]-p[0]);
 for(const[d,a,b]of cells){const h00=terr(a,b),h10=terr(a+S,b),h11=terr(a+S,b+S),h01=terr(a,b+S),sl=(h10+h11-h00-h01)*.25;
  const k=Math.max(.82,Math.min(1.12,1+sl*.55+((a/S+b/S)&1)*.012)),r=(222*k)|0,gc=(184*k)|0,bl=(112*k)|0;
  const fog=Math.min(1,Math.max(0,(Math.sqrt(d)-45)/50));
  const col=fog>0?`rgb(${r+(240-r)*fog|0},${gc+(220-gc)*fog|0},${bl+(170-bl)*fog|0})`:`rgb(${r},${gc},${bl})`;
  poly3([[a,h00,b],[a+S,h10,b],[a+S,h11,b+S],[a,h01,b+S]],col)}
 /* cacti */
 for(const[px,pz,r,sc]of CACT){if(culled(px,pz,3))continue;cactusAt(px,pz,r,sc,terr(px,pz))}
 /* a couple of rocks and a bleached skull */
 for(const[px,pz]of[[-14,8],[18,-12],[6,26],[-28,-20]]){if(culled(px,pz,2))continue;const f=figure(px,pz,px,{y:terr(px,pz)});f.box(0,.3,0,1.4,.6,1.0,"#9a8a72");f.box(.4,.2,.3,.8,.4,.7,"#8a7a64")}
 flushFaces()}
/* wheels for the plain carriages, same style as the engine's */
function carWheel(f,sx,zw,r,cy){const px=sx*1.02,n=10;for(let i=0;i<n;i++){const a=i/n*6.283,b=a+6.283/n;f.beam([px,cy+r*Math.cos(a),zw+r*Math.sin(a)],[px,cy+r*Math.cos(b),zw+r*Math.sin(b)],.1,.1,"#1d1e22")}
 for(let k=0;k<4;k++){const a=k*1.5708;f.beam([px,cy,zw],[px,cy+r*Math.cos(a),zw+r*Math.sin(a)],.06,.05,"#2c2d33")}f.box(px+sx*.05,cy,zw,.08,.2,.2,"#c79a45")}
function carsDraw(x0,zp,k){
 const f=figure(x0,zp,0,{scale:k});
 for(let i=0;i<3;i++){const z0=-10.2-i*7.2,cl=i%2?"#6b3a2a":"#7a4430";
  f.box(0,1.6,z0,1.9,2.2,6.6,cl);f.box(0,2.78,z0,1.7,.18,6.6,"#3a2a22");f.box(0,.55,z0,1.7,.3,6.6,"#23252b");
  for(let j=-2;j<=2;j++){f.box(.96,1.9,z0+j*1.2,.04,.7,.7,"#f3d98a",{glow:true});f.box(-.96,1.9,z0+j*1.2,.04,.7,.7,"#f3d98a",{glow:true})}
  for(const sx of[-1,1])for(const dz of[-2.3,2.3])carWheel(f,sx,z0+dz,.4,.4)}
 /* doors: the carriage at the very back has its door on the rear wall */
 const zr=-10.2-2*7.2-3.3;
 f.box(0,1.35,zr-.05,1.1,1.9,.1,"#3a2418");f.box(0,1.35,zr-.1,.9,1.7,.04,"#5a3a26");f.box(.3,1.3,zr-.14,.08,.08,.05,"#e8c25a");f.box(0,2.0,zr-.12,.5,.4,.03,"#f3d98a",{glow:true});
 f.box(0,.3,zr-.45,1.3,.12,.7,"#4a3426");
 /* side doors on every carriage */
 for(let i=0;i<3;i++){const z0=-10.2-i*7.2;for(const sx of[-1,1]){f.box(sx*.97,1.3,z0+3.0,.05,1.7,.8,"#3a2418");f.box(sx*1.0,1.3,z0+2.76,.06,.1,.08,"#e8c25a")}}
}
/* the station shop: west wall with a door, a sign, guns on the racks and the counter */
function shopDraw(){
 if(culled(4.5,0,7))return;
 const h=figure(4.5,0,0,{});
 h.box(-2.5,1.4,-1.7,.2,2.6,1.8,"#7a5a3a");h.box(-2.5,1.4,1.7,.2,2.6,1.8,"#7a5a3a");h.box(-2.5,2.4,0,.2,.8,1.6,"#7a5a3a");
 h.box(-2.6,1.2,0,.08,2.1,1.5,"#5a3c22");h.box(-2.66,1.2,.5,.1,.1,.1,"#e8c25a");
 h.box(-2.75,3.1,0,.1,.55,2.6,"#2f1f14");h.box(-2.82,3.1,0,.04,.4,2.4,"#ffd37a",{glow:true});
 h.box(-2.82,3.1,-.9,.04,.2,.2,"#b3261e");h.box(-2.82,3.1,.9,.04,.2,.2,"#b3261e");
 h.box(-3.4,.6,-1.3,.8,1.2,.9,"#6b4a2a");h.box(-3.4,1.3,-1.3,.9,.12,1,"#8a6a3a");
 /* racks along the back wall */
 h.box(2.3,1.0,0,.12,.1,4.6,"#4a3426");h.box(2.3,1.8,0,.12,.1,4.6,"#4a3426");
 /* counter */
 h.box(-.4,.55,1.2,.9,1.1,3.4,"#5a3d22");h.box(-.4,1.12,1.2,1.1,.1,3.6,"#8a6a3a");
 const ids=["rifle","shotgun","sniper","rpg","revolver"];
 ids.forEach((id,i)=>{const M=MODELS[id];if(!M)return;const gf=figure(6.55,-1.8+i*.9,-1.5708,{});shopGun(gf,M,i<3?1.0:1.8,i<3?.55:0,i<3?.5:0,i);});
 ids.slice(0,3).forEach((id,i)=>{const M=MODELS[id];if(!M)return;const gf=figure(6.55,-1.4+i*1.4,-1.5708,{});shopGun(gf,M,.6,0,0,i+7)});
 const M=MODELS.revolver;if(M){const gf=figure(4.0,2.0+.4,0,{});shopGun(gf,M,1.5,1.2,0,3)}
 const M2=MODELS.rifle;if(M2){const gf=figure(4.3,1.0,.5,{});shopGun(gf,M2,.9,1.22,0,5)}
 flushFaces()}
function shopGun(f,M,sc,oy,ox,seed){
 const pal=M.pal;for(const part of["body","mag","handle"])for(const bl of M.parts[part]){const P=bl.p,c=pal[bl.m]||"#444";
  const z0=P[0][2],z1=P[4][2],w0=(P[1][0]-P[0][0])/2,w1=(P[5][0]-P[4][0])/2,xc=(P[0][0]+P[1][0]+P[4][0]+P[5][0])/4,ya=(P[0][1]+P[4][1])/2,yb=(P[2][1]+P[6][1])/2;
  f.box(ox+xc*sc*.5,(oy||1.2)+(ya+yb)/2*sc*.5,(z0+z1)/2*sc*.5,Math.max(.012,(w0+w1)*sc*.5),Math.max(.012,(yb-ya)*sc*.5),Math.max(.01,(z1-z0)*sc*.5),c)}}
/* ---------- opening cutscene: a train goes by, two cowboys charge each other ---------- */
function cowboy(px,pz,head,breed,t,sc,o){
 catModel(px,pz,head,breed,t,sc,{walk:o.walk,y:o.y||0});
 const f=figure(px,pz,head,{scale:sc,y:(o.y||0)+(o.walk?Math.abs(Math.sin(t/110))*.03:0)});
 f.box(0,.64,.06,.54,.03,.5,"#5a3a22");f.box(0,.73,.06,.28,.14,.27,"#7a5232");f.box(0,.69,.06,.3,.03,.28,"#b3261e");
 f.box(0,.46,.14,.3,.09,.12,"#c0302a");f.box(0,.3,.13,.3,.26,.14,"#3a6cb0");f.box(0,.3,.2,.04,.04,.02,"#ffd84a",{glow:true});
 f.box(0,.2,.12,.31,.04,.15,"#222");
 if(o.gun==="rev"){f.box(.22,.34,.22,.05,.07,.2,"#444");f.box(.22,.4,.33,.045,.05,.1,"#999");f.box(.22,.36,.14,.05,.1,.06,"#6a4a30")}
 if(o.gun==="kat"){const a=o.swing||0;f.beam([.2,.3,.16],[.2+.1*Math.sin(a),.3+.55*Math.cos(a),.16+.34],.035,.02,"#e8eef8");f.box(.2,.3,.16,.1,.03,.05,"#c79a45")}}
function westCine(t,k,c,look){
 const desert=G.map==="desert",kk=desert?k+4.6:k,ez=(a,b,q)=>Math.max(0,Math.min(1,(q-a)/(b-a)));
 const mapF=desert?desertMap:q=>stationMap(q,true);
 if(kk<4.6){
  look(-26,2.1,0,-40,2.6,0);mapF(t);
  const zh=-20+24*kk;STN.phase=zh*.6;const R={x0:-40,z:zh,k:1.6,phase:STN.phase,fuel:1,furn:1};
  drawTrain(t,R);carsDraw(-40,zh,1.6);flushFaces();
  if(!c.w){c.w=1;if(ac){const t0=ac.currentTime;tone(520,t0,.9,"sawtooth",.18,sg,500);tone(655,t0,.9,"sawtooth",.14,sg,640);noise(4.4,260,60,.55)}}
 }else{
  const u=kk-4.6,tot=8.2;
  const stand=ez(0,2.6,u),run=ez(2.6,5.4,u),clash=u>5.4;
  const ax=-10+ease(run)*8.3,bx=10-ease(run)*8.3;
  const cam=[0,1.3+(run>0?.3:0),-23.5+run*3];
  look(cam[0],cam[1],cam[2],0,1.3,-16);mapF(t);
  const gy=terr(ax,-16),gb=terr(bx,-16);
  const wk=run>0&&!clash,fx=clash?-.2:1;
  cowboy(ax,-16,1.5708,1,t,2.6,{walk:wk,gun:"rev",y:gy});
  cowboy(bx,-16,-1.5708,3,t,2.6,{walk:wk,gun:"kat",swing:clash?0:t/90,y:gb});
  if(!c.s1&&u>.2){c.s1=1;noise(.3,900,300,.4)}
  if(run>0&&!c.s2){c.s2=1;noise(1.2,400,80,.4)}
  if(run>0&&run<1){const n=Math.floor(t/130);if(c.fs!==n){c.fs=n;SFX.step&&SFX.step()}}
  if(clash&&!c.s3){c.s3=1;SFX.shing&&SFX.shing();noise(.4,3500,300,.9);beep(1400,700,.2,"square")}
  flushFaces();
  if(clash){const q=u-5.4;x.strokeStyle=`rgba(255,240,180,${Math.max(0,1-q/.6)})`;x.lineWidth=5;x.beginPath();for(let i=0;i<10;i++){const a=i*.63;line3([0,1.5,-16],[Math.cos(a)*(q*7+.4),1.5+Math.sin(a)*(q*7+.4),-16+Math.sin(a*1.7)*.4])}x.stroke();
   flash(Math.max(0,.9-q*1.4))}
  if(u<1.6){x.globalAlpha=Math.min(1,u/.5)*Math.min(1,(1.6-u)/.4);x.fillStyle="#fff";x.textAlign="center";x.font='900 '+Math.min(60,W/16)+'px Orbitron,"Noto Sans TC",sans-serif';x.lineWidth=6;x.strokeStyle="#3a2210";x.strokeText("蒼藍終焉",W/2,H*.2);x.fillText("蒼藍終焉",W/2,H*.2);x.globalAlpha=1}
 }
}
</script>
<script>addEventListener("load",()=>{try{mapThumb($("mapStation"),"station");mapThumb($("mapWhite"),"white");mapThumb($("mapDesert"),"desert");$("nDesert").textContent=dt("desert");$("nStation").textContent=dt("station");$("nWhite").textContent=dt("white")}
 catch(e){console.error(e)}});
</script>
</body>
</html>
