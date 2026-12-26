# [Uploading index.html…]()<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Merry Christmas 2026</title>
<meta name="claude:search" content="An animated Christmas greeting card. A cute spotted fawn in a Santa hat opens it, then glittering dust builds a Christmas tree under an aurora Tap the star or tree for effects, with music and replay buttons.">
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#04050c;--ink:#e8ecf6;--dim:#7d849a}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%;overflow:hidden;background:var(--bg);color:var(--ink);touch-action:manipulation;user-select:none;-webkit-user-select:none}
canvas{position:fixed;inset:0;width:100%;height:100%;display:block}
nav{position:fixed;top:calc(env(safe-area-inset-top,0px) + 12px);right:calc(env(safe-area-inset-right,0px) + 14px);display:flex;gap:6px;z-index:2}
nav button{background:none;border:0;color:#c3c8d6;font-size:12px;padding:10px 6px}
#days{position:fixed;left:0;right:0;bottom:calc(env(safe-area-inset-bottom,0px) + 14px);text-align:center;opacity:0;transition:opacity 1.5s;pointer-events:none;letter-spacing:3px;font-size:12px;color:#c9cfe0}
#days b{font-size:28px;color:#ffe3a3;text-shadow:0 0 14px #ffb84d;font-weight:500}
@media (orientation:landscape) and (max-height:500px){#days{left:auto;right:40px}}
#open{position:fixed;inset:0;z-index:5;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;padding:20px;text-align:center;background:radial-gradient(circle at 50% 45%,#1c2b55,#070a18 70%);clip-path:circle(150% at 50% 45%);transition:clip-path 1.3s ease-in-out,visibility 0s 1.3s}
#open.gone{clip-path:circle(0 at 50% 45%);visibility:hidden}
#open h2{font:400 clamp(40px,12vw,68px)/1.1 "Great Vibes","Snell Roundhand",cursive;color:#fff;text-shadow:0 0 18px #ff8f8f;animation:up 1s 1.9s both}
#open .y{letter-spacing:8px;color:#ffd98a;animation:up 1s 2.4s both}
#open p{font:italic 18px Georgia,serif;animation:up 1s 3s both}
#open button{margin-top:14px;border:0;border-radius:40px;padding:14px 30px;font-size:16px;color:#fff;background:linear-gradient(#e5484d,#b4232c);box-shadow:0 0 22px #e5484d99;animation:up 1s 3.6s both,pulse 1.6s 4.6s infinite}
#deer{width:min(84vw,340px,44vh);overflow:visible}
#fawn{animation:hop 1.6s cubic-bezier(.3,1.4,.5,1) both}
#hat{animation:drop .9s 1.2s cubic-bezier(.3,1.6,.5,1) both}
.eye{transform-box:fill-box;transform-origin:center;animation:blink 3.2s 2s infinite}
.ear{transform-box:fill-box;transform-origin:50% 90%;animation:wig 2.4s 2s infinite}
#nose{animation:glow 1.4s infinite alternate}
.flake{position:absolute;top:-10px;border-radius:50%;background:#fff;animation:fall linear infinite;pointer-events:none}
@keyframes hop{0%{transform:translate(-110vw,0) rotate(-20deg)}35%{transform:translate(-45vw,-60px)}55%{transform:translate(-20vw,0)}75%{transform:translate(-8vw,-35px) rotate(8deg)}100%{transform:none}}
@keyframes drop{from{transform:translateY(-300px) rotate(-60deg);opacity:0}to{transform:none;opacity:1}}
@keyframes blink{0%,92%,100%{transform:scaleY(1)}95%{transform:scaleY(.08)}}
@keyframes wig{0%,85%,100%{transform:rotate(0)}90%{transform:rotate(12deg)}95%{transform:rotate(-6deg)}}
@keyframes glow{from{filter:drop-shadow(0 0 3px #f44)}to{filter:drop-shadow(0 0 16px #f66)}}
@keyframes up{from{opacity:0;transform:translateY(20px)}}
@keyframes pulse{50%{transform:scale(1.07)}}
@keyframes fall{to{transform:translate(30px,105vh)}}
</style>
</head>
<body>
<canvas id="c"></canvas>
<nav><button id="music">开启音乐</button><button id="replay">重播动画</button></nav>
<div id="days"><b id="n">0</b><b>天</b><br>with you ♥</div>

<div id="open">
<svg id="deer" viewBox="0 0 320 300" aria-label="Spotted fawn with a Santa hat lying on a sofa">
<rect x="6" y="180" width="308" height="100" rx="18" fill="#33353c"/><rect x="0" y="262" width="320" height="34" rx="14" fill="#474a52"/>
<g id="fawn">
<path d="M46 214Q28 206 30 232Q42 240 56 230Z" fill="#f7e6d0"/>
<path d="M42 240Q36 180 110 176Q170 176 200 194L250 190Q262 262 210 268H90Q46 268 42 240Z" fill="#c4783f"/>
<path d="M66 256Q130 228 200 236Q244 226 248 206Q258 264 208 268H92Z" fill="#e8c29a"/>
<g fill="#fff4e4"><ellipse cx="52" cy="214" rx="5" ry="3.75"/><ellipse cx="68" cy="198" rx="4" ry="3.0"/><ellipse cx="84" cy="210" rx="5.5" ry="4.125"/><ellipse cx="96" cy="190" rx="4" ry="3.0"/><ellipse cx="112" cy="202" rx="5" ry="3.75"/><ellipse cx="130" cy="188" rx="4" ry="3.0"/><ellipse cx="146" cy="200" rx="5" ry="3.75"/><ellipse cx="162" cy="190" rx="3.5" ry="2.625"/><ellipse cx="76" cy="228" rx="4" ry="3.0"/><ellipse cx="104" cy="222" rx="3.5" ry="2.625"/><ellipse cx="126" cy="214" rx="5" ry="3.75"/><ellipse cx="150" cy="220" rx="4" ry="3.0"/><ellipse cx="170" cy="208" rx="4" ry="3.0"/><ellipse cx="60" cy="242" rx="3.5" ry="2.625"/><ellipse cx="140" cy="236" rx="3" ry="2.25"/><ellipse cx="118" cy="182" rx="3" ry="2.25"/><ellipse cx="184" cy="224" rx="3" ry="2.25"/><ellipse cx="94" cy="240" rx="3" ry="2.25"/></g>
<path d="M186 200Q198 172 196 148H254Q250 196 258 226Q232 256 200 232Z" fill="#d49a66"/><ellipse cx="226" cy="186" rx="20" ry="24" fill="#f6e3cc"/>
<g stroke="#d8a672" stroke-width="17" stroke-linecap="round" stroke-linejoin="round" fill="none"><path d="M76 244Q60 270 104 270L148 274"/><path d="M236 232Q252 270 214 272L170 276"/></g>
<g fill="#35221a"><ellipse cx="156" cy="275" rx="11" ry="8"/><ellipse cx="166" cy="277" rx="9" ry="7"/></g>
<g transform="translate(25 0)"><path d="M183 86Q180 56 154 30M176 58Q184 44 180 30M160 38Q158 28 162 20" fill="none" stroke="#c99a72" stroke-width="10" stroke-linecap="round" stroke-linejoin="round"/><path d="M217 86Q220 56 246 30M224 58Q216 44 220 30M240 38Q242 28 238 20" fill="none" stroke="#c99a72" stroke-width="10" stroke-linecap="round" stroke-linejoin="round"/>
<g class="ear"><path d="M194 108Q150 96 130 58Q180 54 208 90Z" fill="#c4874f"/><path d="M190 102Q158 90 143 66Q178 66 198 90Z" fill="#f0c4bc"/></g><g transform="translate(400 0) scale(-1 1)"><g class="ear"><path d="M194 108Q150 96 130 58Q180 54 208 90Z" fill="#c4874f"/><path d="M190 102Q158 90 143 66Q178 66 198 90Z" fill="#f0c4bc"/></g></g>
<path d="M166 122Q164 78 200 78Q236 78 234 122Q230 160 216 184Q200 196 184 184Q170 160 166 122Z" fill="#cd8c54"/>
<path d="M184 160Q200 142 216 160Q220 188 200 190Q180 188 184 160Z" fill="#f4dfc6"/>
<g fill="#f7e3c8"><ellipse cx="180" cy="127" rx="13" ry="15"/><ellipse cx="220" cy="127" rx="13" ry="15"/></g>
<g class="eye"><ellipse cx="181" cy="128" rx="9" ry="11" fill="#24130c"/><circle cx="184" cy="123" r="3.5" fill="#fff"/></g><g class="eye"><ellipse cx="219" cy="128" rx="9" ry="11" fill="#24130c"/><circle cx="222" cy="123" r="3.5" fill="#fff"/></g>
<g fill="#ff8d8d" opacity=".4"><ellipse cx="175" cy="150" rx="8" ry="5"/><ellipse cx="225" cy="150" rx="8" ry="5"/></g>
<ellipse id="nose" cx="200" cy="168" rx="11" ry="8" fill="#3a2019"/><circle cx="196" cy="165" r="2.5" fill="#fff" opacity=".7"/>
<path d="M192 181Q200 186 208 181" fill="none" stroke="#5a3820" stroke-width="2.5" stroke-linecap="round"/>
<g id="hat"><path d="M180 84Q188 38 220 46Q244 52 250 82Q230 66 222 84Z" fill="#d92b35"/><rect x="174" y="76" width="52" height="15" rx="7.5" fill="#fff"/><circle cx="250" cy="84" r="9" fill="#fff"/></g></g>
</g></svg>
<h2>Merry Christmas</h2><div class="y">2026</div><p>With you, my pleasure.</p>
<button id="go">Tap to open 🎄</button>
</div>

<script>
const DAYS=312;
const $=id=>document.getElementById(id), cv=$('c'), g=cv.getContext('2d');
const R=Math.random, TAU=Math.PI*2, clamp=v=>v<0?0:v>1?1:v, ease=v=>v*v*(3-2*v);
let W,H,TH,TX,TY,P=[],words=[],stars=[],t0=null,fx=null;

/* ---------- tree particles ---------- */
function add(x,y,z,c,at,s){P.push({x,y,z,c,at:at+R()*1.2,s,a:R()*TAU,d:R(),r:R()})}
function build(){
  P=[];
  for(let i=0;i<210;i++){ // silver branches
    const h=.04+.86*Math.sqrt((i+R())/210), a=i*2.4+R()*.5, len=(.025+.33*h)*(.75+R()*.3);
    for(let j=0;j<24;j++){
      const s=Math.pow(R(),.7), r=len*s, side=(R()-.5)*.045*(1-s*.5);
      add(Math.cos(a)*r-Math.sin(a)*side, h+s*.055-s*s*s*.04+(R()-.5)*.016, Math.sin(a)*r+Math.cos(a)*side,
          ['#ffffff','#cfdcff','#9fb2dc','#76869f'][R()*4|0], 3+(1-h)*1.6, R()<.05?2.1:1.1);
    }
  }
  for(let i=0;i<520;i++){const u=i/520,h=.1+u*.76,a=u*TAU*5,r=(.04+.31*h);
    add(Math.cos(a)*r,h+Math.sin(u*90)*.01,Math.sin(a)*r,R()<.5?'#ffd27a':'#d9a441',5,i%14?1.2:3)}
  for(let i=0;i<90;i++){const h=.08+R()*.8,a=R()*TAU,r=(.03+.32*h)*(.8+R()*.25);
    add(Math.cos(a)*r,h,Math.sin(a)*r,i%3?'#8fbaff':'#ffffff',7,3)}
  for(let i=0;i<26;i++){const h=.18+R()*.68,a=i*2.4,r=(.03+.31*h),cx=Math.cos(a)*r,cz=Math.sin(a)*r;
    for(let j=0;j<55;j++){const u=R()*2-1,q=R()*TAU,m=.022*Math.sqrt(1-u*u);
      add(cx+m*Math.cos(q),h+u*.022,cz+m*Math.sin(q),j%9?'#c23a63':'#ff9db8',8,1.4)}}
  for(let i=0;i<420;i++){const a=R()*TAU;add(Math.cos(a)*.027,.88+R()*.14,Math.sin(a)*.027,R()<.5?'#b5653f':'#7d4030',9,1.3)}
  for(let i=0;i<440;i++){ // topper star
    const k=i%10, u=R(), pt=n=>{const a=n*Math.PI/5-Math.PI/2,r=(n%2?.022:.055)*(i<300?1:.55);return[Math.cos(a)*r,Math.sin(a)*r]};
    const A=pt(k),B=pt(k+1);
    add(A[0]+(B[0]-A[0])*u,-.035+A[1]+(B[1]-A[1])*u,0,R()<.7?'#ffffff':'#ffe9b0',10,1.3);
    P[P.length-1].flat=true;
  }
}
/* ---------- layout + "Merry Christmas" dust ---------- */
function resize(){
  const d=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;
  cv.width=W*d;cv.height=H*d;g.setTransform(d,0,0,d,0,0);
  const tall=H>W;
  TH=tall?Math.min(H*.52,W*1.3):H*.78; TX=W/2; TY=tall?H*.26:H*.13;
  stars=Array.from({length:160},()=>[R()*W,R()*H*.8,R()*TAU]);
  greeting();
}
function greeting(){
  const tall=H>W, fs=tall?W*.15:Math.min(W*.065,H*.14), o=document.createElement('canvas');
  o.width=Math.ceil(fs*7.5);o.height=Math.ceil(fs*1.7);
  const q=o.getContext('2d');q.font=`${fs}px "Great Vibes","Snell Roundhand",cursive`;
  q.textAlign='center';q.textBaseline='middle';q.fillStyle='#fff';q.fillText('Merry Christmas',o.width/2,o.height/2);
  const px=q.getImageData(0,0,o.width,o.height).data, ox=(tall?W/2:W*.82)-o.width/2, oy=(tall?Math.min(TY+TH*1.11,H-92):H*.43)-o.height/2;
  words=[];
  for(let y=0;y<o.height;y+=1.0|0)for(let x=0;x<o.width;x++)
    if(px[(y*o.width+x)*4+3]>130&&R()<.45)words.push([ox+x,oy+y,x/o.width,R()*TAU]);
}
/* ---------- scenery ---------- */
function sky(t){
  const k=ease(clamp((t-11)/3)), base=TY+TH*.27;
  const bg=g.createLinearGradient(0,0,0,H);bg.addColorStop(0,'#070b1c');bg.addColorStop(.45,'#050713');bg.addColorStop(1,'#030307');
  g.fillStyle=bg;g.fillRect(0,0,W,H);
  g.fillStyle='#cdd6ff';
  for(const s of stars){g.globalAlpha=.25+.25*Math.sin(t*1.5+s[2]);g.fillRect(s[0],s[1],1,1)}
  if(k){ // aurora curtains
    g.globalCompositeOperation='lighter';
    for(let x=0;x<W;x+=5){
      const y=base+Math.sin(x*.012+t*.35)*18+Math.sin(x*.031-t*.2)*9, h=H*.17*(.7+.3*Math.sin(x*.05+t*.6));
      const gr=g.createLinearGradient(0,y-h,0,y+8);
      gr.addColorStop(0,'rgba(70,90,200,0)');gr.addColorStop(.75,`rgba(40,190,150,${.13+.1*Math.sin(x*.09+t)})`);gr.addColorStop(1,'rgba(40,200,160,0)');
      g.globalAlpha=k;g.fillStyle=gr;g.fillRect(x,y-h,4,h+8);
    }
    g.globalCompositeOperation='source-over';
  }
  g.globalAlpha=1;
  for(const [off,col,f] of [[0,'#070c1a',1],[30,'#040509',1.7]]){
    g.fillStyle=col;g.beginPath();g.moveTo(0,H);
    for(let x=0;x<=W+8;x+=8)g.lineTo(x,base+off+Math.sin(x*.011*f+f*3)*14+Math.sin(x*.027*f)*7);
    g.lineTo(W,H);g.fill();
  }
}
/* ---------- main loop ---------- */
function frame(now){
  requestAnimationFrame(frame);
  const t=t0===null?0:(now-t0)/1000;
  sky(t);
  if(t0===null)return;
  g.globalCompositeOperation='lighter';
  const rot=t*.22, cs=Math.cos(rot), sn=Math.sin(rot);
  let b=0,mode='';
  if(fx){const e=(now-fx.t)/1000;mode=fx.mode;b=ease(clamp(e/1.1))*(1-ease(clamp((e-2.2)/1.6)));if(e>3.8)fx=null}
  const cx=TX+Math.sin(t*1.3)*W*.14, cy=TY+TH*(.8-.3*clamp(t/3.5));
  for(let i=0;i<P.length;i++){
    const p=P[i];
    let x=p.flat?p.x:p.x*cs-p.z*sn, z=p.flat?0:p.x*sn+p.z*cs;
    const pr=1+z*.25;
    let X=TX+x*TH*pr, Y=TY+p.y*TH+z*TH*.035;
    const k=ease(clamp((t-p.at)/2.2));
    if(k<1){ // drifting dust cloud, then swirl into place
      const sp=p.d*p.d*TH*.3, a=p.a+t*1.6;
      const sx=cx+Math.cos(a)*sp+p.d*TH*.12, sy=cy+Math.sin(a)*sp*.55-p.d*TH*.14;
      const w=Math.sin(k*Math.PI)*TH*.12;
      X=sx+(X-sx)*k+Math.cos(a*2)*w; Y=sy+(Y-sy)*k+Math.sin(a*2)*w*.4;
    }
    if(b){
      let bx,by;
      if(mode==='spiral'){const u=i/P.length,a=u*TAU*4+now/600,r=TH*(.08+.36*u)+p.r*8;
        bx=TX+Math.cos(a)*r;by=TY+u*TH+Math.sin(a)*r*.22+p.d*14}
      else{bx=TX+(X-TX)*.3;by=TY+TH*.72+(Y-TY-TH*.72)*.3}
      X+=(bx-X)*b;Y+=(by-Y)*b;
    }
    g.fillStyle=p.c;
    const tw=.75+.25*Math.sin(t*3+p.a*7);
    g.globalAlpha=(k<1&&t<p.at?(p.r<.45?.5*clamp(t):0):tw)*(z<-.1?.55:1);
    if(!g.globalAlpha)continue;
    g.fillRect(X,Y,p.s,p.s);
    if(p.s>2.5){g.globalAlpha*=.16;g.beginPath();g.arc(X+1.5,Y+1.5,6,0,TAU);g.fill()}
  }
  // arrow pointing at the star
  const ar=clamp((t-12)/1.2);
  g.fillStyle='#fff';
  for(let i=0;i<60*ar;i++){const u=i/60;g.globalAlpha=.8;
    g.fillRect(TX+TH*(.19-.12*u),TY+TH*(.035-.02*u)+Math.sin(u*Math.PI)*TH*.022,1.3,1.3)}
  if(ar===1){g.strokeStyle='#fff';g.lineWidth=1.2;g.beginPath();const ax=TX+TH*.07,ay=TY+TH*.015;
    g.moveTo(ax+9,ay-1);g.lineTo(ax,ay);g.lineTo(ax+4,ay+8);g.stroke()}
  // greeting written left to right
  const wp=(t-13)/3.5;
  if(wp>0)for(const w of words){
    if(w[2]>wp)continue;
    g.globalAlpha=.55+.45*Math.sin(t*2.5+w[3]);g.fillRect(w[0],w[1],1.1,1.1);
  }
  g.globalAlpha=1;g.globalCompositeOperation='source-over';
}
/* ---------- replay + day counter ---------- */
let timers=[];
function play(){
  timers.forEach(clearTimeout);timers=[];fx=null;t0=performance.now();
  $('days').style.opacity=0;$('n').textContent=0;
  timers.push(setTimeout(()=>{
    $('days').style.opacity=1;const s=performance.now();
    (function count(){const k=clamp((performance.now()-s)/2000);$('n').textContent=Math.round(DAYS*ease(k));if(k<1)requestAnimationFrame(count)})();
  },16000));
}
/* ---------- music: Jingle Bells (public domain) music box ---------- */
let ac,playing=false,loop;
const N={C:523,D:587,E:659,F:698,G:784};
function song(){
  const tune='E1 E1 E2 E1 E1 E2 E1 G1 C1.5 D.5 E4 F1 F1 F1.5 F.5 F1 E1 E1 E.5 E.5 E1 D1 D1 E1 D2 G2';
  let at=ac.currentTime+.05;
  for(const s of tune.split(' ')){
    const len=parseFloat(s.slice(1))*.3;
    for(const [m,v] of [[1,.09],[2,.025]]){
      const o=ac.createOscillator(),a=ac.createGain();o.frequency.value=N[s[0]]*m;
      a.gain.setValueAtTime(v,at);a.gain.exponentialRampToValueAtTime(.001,at+len+.4);
      o.connect(a).connect(ac.destination);o.start(at);o.stop(at+len+.45);
    }
    at+=len;
  }
  loop=setTimeout(song,(at-ac.currentTime+.6)*1000);
}
function music(on){
  playing=on;clearTimeout(loop);$('music').textContent=on?'关闭音乐':'开启音乐';
  if(ac){ac.close();ac=null}
  if(on){const A=window.AudioContext||window.webkitAudioContext;if(A){ac=new A();ac.resume();song()}}
}
/* ---------- controls ---------- */
$('go').onclick=()=>{$('open').classList.add('gone');music(true);play()};
$('music').onclick=()=>music(!playing);
$('replay').onclick=play;
cv.addEventListener('pointerdown',e=>{
  if(t0===null||fx)return;
  const x=e.clientX-TX,y=e.clientY-TY;
  if(Math.hypot(x,y+TH*.035)<Math.max(36,TH*.08))fx={mode:'spiral',t:performance.now()};
  else if(y>0&&y<TH&&Math.abs(x)<TH*.4*y/TH+20)fx={mode:'gather',t:performance.now()};
});
for(let i=0;i<50;i++){const f=document.createElement('span'),s=2+R()*4;f.className='flake';
  f.style.cssText=`left:${R()*100}%;width:${s}px;height:${s}px;opacity:${.3+R()*.6};animation-duration:${5+R()*7}s;animation-delay:${-R()*12}s`;$('open').appendChild(f)}
addEventListener('resize',resize);
build();resize();requestAnimationFrame(frame);
if(document.fonts)document.fonts.load('40px "Great Vibes"').then(greeting).catch(()=>{});
</script>
</body>
</html>
