// صقور الجو
(function(){
const st=document.createElement('style');st.textContent="\n:root{color-scheme:light;--bg:#dfe8ec;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}\n@media (prefers-color-scheme:dark){:root:not([data-theme=\"light\"]){color-scheme:dark;--bg:#0f1a20}}\n:root[data-theme=\"dark\"]{color-scheme:dark;--bg:#0f1a20}\nhtml,body{height:100%;margin:0}\nbody{background:var(--bg);font-family:system-ui,sans-serif;display:flex;justify-content:center;color:#fff}\n#wrap{position:relative;height:100%;width:100%;max-width:min(480px,56.25vh);overflow:hidden;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none}\n#shoot{position:absolute;right:18px;bottom:22px;width:92px;height:92px;padding:0;border-radius:50%;background:#d9442fd9;color:#fff;border:3px solid #fff9;touch-action:none}\n#shoot:active{transform:scale(.92)}\n#msl{position:absolute;right:24px;bottom:128px;width:80px;height:80px;padding:0;border-radius:50%;background:#2f7ac9d9;color:#fff;border:3px solid #fff9;font-size:1rem;touch-action:none}\n#shop{display:flex;flex-direction:column;gap:6px;width:100%;max-width:300px}#shop button{font-size:.95rem;padding:9px;background:#fff2;color:#fff}#shop button.on{background:#2e8b57}\ncanvas{display:block;touch-action:none}\n#hud{position:absolute;top:10px;left:14px;right:14px;display:flex;justify-content:space-between;font-weight:700;font-size:1.1rem;text-shadow:0 1px 3px #000;pointer-events:none}\n#menu{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:safe center;overflow:auto;gap:10px;text-align:center;background:#10252fb0;padding:20px}\n#menu[hidden]{display:none}\nh1{margin:0;font-size:2.4rem}p{margin:0;line-height:1.6}\nbutton{font:700 1.2rem system-ui,sans-serif;padding:12px 40px;border:0;border-radius:8px;background:#f2b134;color:#14232b;cursor:pointer}\n";document.head.appendChild(st);
document.documentElement.dir='rtl';
document.body.innerHTML="\n<div id=\"wrap\">\n<div id=\"hud\"><span id=\"sc\"></span><button id=\"view\" style=\"pointer-events:auto;font-size:.9rem;padding:6px 14px\">تغيير الكاميرا</button><span id=\"hp\" style=\"color:#ff7b6b\"></span></div>\n<button id=\"shoot\">إطلاق</button>\n<button id=\"msl\">صاروخ</button>\n<div id=\"menu\">\n<h1 id=\"t\">صقور الجو</h1>\n<p id=\"m\">اسحب إصبعك لتحريك الطائرة، واضغط زر الإطلاق للرمي.<br>التقط الكرة الخضراء لسلاح أقوى.</p>\n<p id=\"bank\"></p><div id=\"shop\"></div>\n<div id=\"adm\" style=\"display:none;gap:6px;flex-wrap:wrap;justify-content:center\"><span style=\"width:100%\">وضع الأدمن</span><button id=\"a1\" style=\"font-size:.85rem;padding:8px 12px\">افتح كل الطيارات</button><button id=\"a2\" style=\"font-size:.85rem;padding:8px 12px\">+16000 نقطة</button><button id=\"a3\" style=\"font-size:.85rem;padding:8px 12px\">الحماية: مطفية</button></div>\n<button id=\"go\">ابدأ اللعب</button>\n</div>\n</div>\n";
const libs=["https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js", "https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/CopyShader.js", "https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/shaders/LuminosityHighPassShader.js", "https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/EffectComposer.js", "https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/RenderPass.js", "https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/ShaderPass.js", "https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/postprocessing/UnrealBloomPass.js"];
(function load(i){if(i==libs.length)return start_game();const el=document.createElement('script');el.src=libs[i];el.onload=()=>load(i+1);el.onerror=()=>document.body.textContent='تعذر تحميل المكتبات';document.head.appendChild(el)})(0);
function start_game(){

const $=id=>document.getElementById(id),wrap=$('wrap'),menu=$('menu');
let R;
try{R=new THREE.WebGLRenderer({antialias:true})}catch(e){$('m').textContent='تعذر تشغيل الرسومات ثلاثية الأبعاد على هذا الجهاز.';$('go').hidden=true}
if(R){
R.setPixelRatio(Math.min(devicePixelRatio||1,2));R.outputEncoding=THREE.sRGBEncoding;R.toneMapping=THREE.ACESFilmicToneMapping;
R.shadowMap.enabled=true;R.shadowMap.type=THREE.PCFSoftShadowMap;wrap.prepend(R.domElement);
const S=new THREE.Scene();S.background=new THREE.Color(0xe89a62).convertSRGBToLinear();S.fog=new THREE.Fog(S.background,45,95);
const cam=new THREE.PerspectiveCamera(50,1,1,200);cam.position.set(0,26,18);cam.lookAt(0,0,-2);
const pscale={value:600};let bx=6,fx=null,grade=null;
if(THREE.EffectComposer&&THREE.UnrealBloomPass){fx=new THREE.EffectComposer(R);fx.addPass(new THREE.RenderPass(S,cam));
fx.addPass(new THREE.UnrealBloomPass(new THREE.Vector2(256,256),.8,.4,.65));
grade=new THREE.ShaderPass({uniforms:{tDiffuse:{value:null},hit:{value:0}},
vertexShader:'varying vec2 v;void main(){v=uv;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
fragmentShader:'uniform sampler2D tDiffuse;uniform float hit;varying vec2 v;void main(){vec2 d=v-.5;vec2 o=d*(.004+hit*.02);vec3 c=vec3(texture2D(tDiffuse,v+o).r,texture2D(tDiffuse,v).g,texture2D(tDiffuse,v-o).b);c=pow(max(c,0.),vec3(1./2.2));c=mix(vec3(dot(c,vec3(.299,.587,.114))),c,1.15);c=(c-.5)*1.08+.5;c*=1.-dot(d,d)*.7;c=mix(c,vec3(.8,.1,.05),hit*dot(d,d)*2.);gl_FragColor=vec4(c,1.);}'});
fx.addPass(grade)}
function size(){const w=wrap.clientWidth,h=wrap.clientHeight;R.setSize(w,h);pscale.value=h*R.getPixelRatio()*1.07;if(fx){fx.setPixelRatio(R.getPixelRatio());fx.setSize(w,h)}cam.aspect=w/h;cam.updateProjectionMatrix();bx=Math.min(16,Math.max(4,28*.466*cam.aspect-1.3))}
addEventListener('resize',size);size();
// environment map for reflections
const sky=new THREE.Scene(),sg=new THREE.SphereGeometry(50,32,16),sc=[];
for(let i=0;i<sg.attributes.position.count;i++){const y=sg.attributes.position.getY(i)/50,c=new THREE.Color(y>0?0xffb066:0x4a3525);if(y>0)c.lerp(new THREE.Color(0x45518f),Math.sqrt(y));sc.push(c.r,c.g,c.b)}
sg.setAttribute('color',new THREE.Float32BufferAttribute(sc,3));
sky.add(new THREE.Mesh(sg,new THREE.MeshBasicMaterial({vertexColors:true,side:THREE.BackSide})));
const glow=new THREE.Mesh(new THREE.SphereGeometry(5),new THREE.MeshBasicMaterial({color:new THREE.Color(9,4.5,1.5)}));glow.position.set(-40,12,10);sky.add(glow);
S.environment=new THREE.PMREMGenerator(R).fromScene(sky).texture;
const sun=new THREE.DirectionalLight(0xffa24a,2.6);sun.position.set(-30,13,8);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);
Object.assign(sun.shadow.camera,{left:-32,right:32,top:32,bottom:-32});sun.shadow.bias=-.002;S.add(sun);
const std=o=>new THREE.MeshStandardMaterial(o),col=h=>new THREE.Color(h).convertSRGBToLinear();
// panel lines and wear
const cv=document.createElement('canvas');cv.width=cv.height=128;const g=cv.getContext('2d');
g.fillStyle='#ccc';g.fillRect(0,0,128,128);
for(let i=0;i<500;i++){g.fillStyle=Math.random()<.5?'#aaa':'#eee';g.fillRect(Math.random()*128,Math.random()*128,2,2)}
g.strokeStyle='#555';for(let i=0;i<128;i+=32){g.strokeRect(i,-1,32,130);g.strokeRect(-1,i,130,32)}
const tex=new THREE.CanvasTexture(cv);tex.wrapS=tex.wrapT=THREE.RepeatWrapping;
const paint=(c,m,r)=>std({color:col(c),metalness:m,roughness:r,roughnessMap:tex,bumpMap:tex,bumpScale:.02});
const glass=std({color:col(0x223a55),metalness:.9,roughness:.05});
const flat=pts=>{const s=new THREE.Shape(pts.map(a=>new THREE.Vector2(...a)));return new THREE.ExtrudeGeometry(s,{depth:.08,bevelThickness:.04,bevelSize:.04,bevelSegments:2}).rotateX(-Math.PI/2)};
const wing=flat([[0,.6],[2,-.3],[2,-.7],[0,-.3],[-2,-.7],[-2,-.3]]),tail=flat([[0,-1.1],[.8,-1.6],[.8,-1.8],[-.8,-1.8],[-.8,-1.6]]);
const body=new THREE.CylinderGeometry(.32,.18,2.8,16).rotateX(-Math.PI/2),nose=new THREE.ConeGeometry(.32,.7,16).rotateX(-Math.PI/2),fin=new THREE.BoxGeometry(.07,.7,.5),dome=new THREE.SphereGeometry(.25,16,12);
function plane(mat){const p=new THREE.Group(),add=(q,m,x,y,z)=>{const o=new THREE.Mesh(q,m);o.position.set(x,y,z);o.castShadow=true;p.add(o);return o};
add(body,mat,0,0,0);add(nose,mat,0,0,-1.75);add(wing,mat,0,-.05,0);add(tail,mat,0,0,0);add(fin,mat,0,.4,1.45);add(dome,glass,0,.25,-.6).scale.set(1,.8,2);return p}
const mine=paint(0xaab4ba,.9,.45),red=paint(0x8a2f25,.5,.5),dark=paint(0x2e2f33,.85,.5);
// procedural terrain
let seed=1,scroll=0;
const hash=(i,j)=>{const n=Math.sin(i*127.1+j*311.7+seed)*43758.5453;return n-Math.floor(n)};
function noise(a,b){const i=Math.floor(a),j=Math.floor(b),u=a-i,v=b-j,s=u*u*(3-2*u),t=v*v*(3-2*v),l=hash(i,j),r=hash(i,j+1);
return (l+(hash(i+1,j)-l)*s)*(1-t)+(r+(hash(i+1,j+1)-r)*s)*t}
const land=std({vertexColors:true,roughness:.95,metalness:0});
const bands=[[.47,col(0xc2ad74)],[.56,col(0x4f7a3a)],[.66,col(0x355a2e)],[.76,col(0x6e665c)],[9,col(0xe8edf0)]];
const chunks=[0,1].map(k=>{const geo=new THREE.PlaneGeometry(80,80,90,90).rotateX(-Math.PI/2);geo.setAttribute('color',new THREE.BufferAttribute(new Float32Array(geo.attributes.position.count*3),3));
const m=new THREE.Mesh(geo,land);m.receiveShadow=true;m.userData.k=k;S.add(m);return m});
function build(m){const P=m.geometry.attributes.position,C=m.geometry.attributes.color;
for(let i=0;i<P.count;i++){const a=P.getX(i),b=P.getZ(i)-m.userData.k*80,h=noise(a/14,b/14)*.65+noise(a/6,b/6)*.25+noise(a/2,b/2)*.1;
P.setY(i,-6+(h-.45)*11);const c=bands.find(q=>h<q[0])[1];C.setXYZ(i,c.r,c.g,c.b)}
P.needsUpdate=C.needsUpdate=true;m.geometry.computeVertexNormals();m.geometry.computeBoundingSphere()}
const water=new THREE.Mesh(new THREE.PlaneGeometry(80,200).rotateX(-Math.PI/2),std({color:col(0x2a4f6e),metalness:.55,roughness:.1,transparent:true,opacity:.88,bumpMap:tex,bumpScale:.05}));
water.position.y=-5.9;water.receiveShadow=true;S.add(water);
function newMap(){seed=Math.random()*1e3;scroll=0;chunks.forEach((m,i)=>{m.userData.k=i;build(m)})}
// game
const ball=new THREE.SphereGeometry(1,8,6),basic=c=>new THREE.MeshBasicMaterial({color:c});
const mShot=basic(0xffe27a),mBad=basic(0xff5a3c),mFire=basic(0xffa53c),mDrop=std({color:col(0x3fe06a),emissive:col(0x1a8a35),metalness:.3,roughness:.2});
const me=plane(mine);S.add(me);
function rocket(){const r=new THREE.Group(),b=new THREE.Mesh(new THREE.CylinderGeometry(.11,.11,.9,8).rotateX(-Math.PI/2),dark),n=new THREE.Mesh(new THREE.ConeGeometry(.11,.3,8).rotateX(-Math.PI/2),mBadTip);n.position.z=-.6;r.add(b,n);return r}
const mBadTip=std({color:col(0xd9d9d9),metalness:.8,roughness:.3});
function f16(){const p=new THREE.Group(),m=paint(0x7f8b95,.8,.4),add=(q,mt,x,y,z)=>{const o=new THREE.Mesh(q,mt);o.position.set(x,y,z);o.castShadow=true;p.add(o);return o};
add(body,m,0,0,0).scale.set(1.05,1,1.15);add(nose,m,0,0,-1.95).scale.set(1,1,1.3);
add(flat([[0,.9],[.35,.4],[1.7,-.5],[1.7,-.95],[.3,-.8],[-.3,-.8],[-1.7,-.95],[-1.7,-.5],[-.35,.4]]),m,0,-.05,0);
add(flat([[0,-1.1],[.95,-1.75],[.95,-1.95],[-.95,-1.95],[-.95,-1.75]]),m,0,0,0);
const s=new THREE.Shape([[.5,0],[1.6,1.15],[1.95,1.15],[1.8,0]].map(a=>new THREE.Vector2(...a)));
add(new THREE.ExtrudeGeometry(s,{depth:.07,bevelEnabled:false}).rotateY(-Math.PI/2),m,.035,.2,0);
add(new THREE.BoxGeometry(.42,.26,1.1),dark,0,-.32,-.15);add(dome,glass,0,.27,-.85).scale.set(.95,.95,2.3);
add(new THREE.CylinderGeometry(.22,.27,.35,16).rotateX(Math.PI/2),dark,0,0,1.75);
[-1.75,1.75].forEach(x=>{const r=rocket();r.position.set(x,0,.65);p.add(r)});return p}
const PL=[{n:'الصقر',c:0,hp:5,rate:10,cd:300},{n:'النسر',c:4000,hp:6,rate:9,cd:240},{n:'F-16',c:16000,hp:8,rate:6,cd:180}];
let save={bank:0,own:[0],sel:0};try{Object.assign(save,JSON.parse(localStorage.getItem('sqr')))}catch(e){}
let sel=save.sel;
const keep=()=>{try{localStorage.setItem('sqr',JSON.stringify(save))}catch(e){}};
function dress(){const m=sel==2?f16():plane(sel==1?paint(0x56734a,.8,.4):mine);me.clear();[...m.children].forEach(o=>me.add(o));me.scale.setScalar(sel==1?1.12:1)}
function renderShop(){$('bank').textContent='رصيدك: '+save.bank+' نقطة';$('shop').textContent='';PL.forEach((q,i)=>{const b=document.createElement('button'),have=save.own.includes(i);
b.textContent=q.n+' — '+(i==sel?'مختارة':have?'اختر':'شراء بـ '+q.c);b.className=i==sel?'on':'';
b.onclick=()=>{if(!have){if(save.bank<q.c){$('bank').textContent='تحتاج '+(q.c-save.bank)+' نقطة بعد';return}save.bank-=q.c;save.own.push(i)}sel=save.sel=i;keep();dress();renderShop()};$('shop').append(b)})}
dress();renderShop();
let god=false;
(async()=>{try{const u=await window.claude?.use('user');if(u&&await u.isOwner())$('adm').style.display='flex'}catch(e){}})();
$('a1').onclick=()=>{save.own=[0,1,2];keep();renderShop()};
$('a2').onclick=()=>{save.bank+=16000;keep();renderShop()};
$('a3').onclick=()=>{god=!god;$('a3').textContent='الحماية: '+(god?'شغالة':'مطفية')};
let list=[],score=0,hp=5,pow=0,safe=0,frame=0,on=false,best=0,keys={},drag=null;
try{best=+localStorage.getItem('best')||0}catch(e){}
function spawn(type,obj,x,z,o){obj.position.set(x,0,z);S.add(obj);const e=Object.assign({type,obj,vx:0,vz:0,hp:1,life:1e9},o);list.push(e);return e}
function orb(m,s){const o=new THREE.Mesh(ball,m);o.scale.setScalar(s);return o}
function particles(n,blend){const geo=new THREE.BufferGeometry(),at=(name,k)=>{const a=new THREE.BufferAttribute(new Float32Array(n*k),k);geo.setAttribute(name,a);return a};
const P=at('position',3),C=at('tint',3),Z=at('psize',1),A=at('alpha',1),list=Array.from({length:n},()=>({l:0}));let next=0;
const pts=new THREE.Points(geo,new THREE.ShaderMaterial({uniforms:{scale:pscale},transparent:true,depthWrite:false,blending:blend,
vertexShader:'attribute vec3 tint;attribute float psize,alpha;uniform float scale;varying vec3 c;varying float a;void main(){c=tint;a=alpha;vec4 m=modelViewMatrix*vec4(position,1.);gl_PointSize=psize*scale/-m.z;gl_Position=projectionMatrix*m;}',
fragmentShader:'varying vec3 c;varying float a;void main(){float d=length(gl_PointCoord-.5)*2.;if(d>1.)discard;gl_FragColor=vec4(c,a*(1.-d*d));}'}));
pts.frustumCulled=false;S.add(pts);
return{emit(x,y,z,speed,life,size,color,grow){const a=Math.random()*6.28,v=Math.random()*speed;list[next]={x,y,z,vx:Math.cos(a)*v,vy:(Math.random()-.4)*speed,vz:Math.sin(a)*v,l:life,m:life,s:size,g:grow,c:new THREE.Color(color)};next=(next+1)%n},
clear(){list.forEach(q=>q.l=0)},
update(){list.forEach((q,i)=>{if(q.l<=0){A.array[i]=0;return}q.l--;q.x+=q.vx;q.y+=q.vy;q.z+=q.vz+.06;q.vx*=.95;q.vy*=.95;q.vz*=.95;const t=q.l/q.m;
P.setXYZ(i,q.x,q.y,q.z);C.setXYZ(i,q.c.r,q.c.g*(.3+.7*t),q.c.b*t);Z.array[i]=q.s*(1+q.g*(1-t));A.array[i]=t});P.needsUpdate=C.needsUpdate=Z.needsUpdate=A.needsUpdate=true}}}
const fire=particles(700,THREE.AdditiveBlending),smoke=particles(300,THREE.NormalBlending);
function boom(p,n){sfx(n>20?600:1100,n>20?1.6:.8,n>20?1:.6);const {x,y,z}=p;fire.emit(x,y,z,0,8,n*.25,0xffd9a0,1);
for(let i=0;i<n*2;i++)fire.emit(x,y,z,.22,20+Math.random()*20,.5+Math.random()*.7,0xff8a22,.6);
for(let i=0;i<n;i++)fire.emit(x,y,z,.55,30,.2,0xffe27a,0);
for(let i=0;i<n;i++)smoke.emit(x,y,z,.1,50+Math.random()*30,.9,0x222222,2.5)}
function hud(){$('sc').textContent='رصيدك '+save.bank;$('hp').textContent='♥'.repeat(Math.max(0,hp))}
let ac=null,out,nbuf,eg=null;
function audio(){if(eg)return;out=ac.createDynamicsCompressor();out.connect(ac.destination);
nbuf=ac.createBuffer(1,ac.sampleRate*2,ac.sampleRate);const d=nbuf.getChannelData(0);for(let i=0;i<d.length;i++)d[i]=Math.random()*2-1;
eg=ac.createGain();eg.gain.value=0;eg.connect(out);const f=ac.createBiquadFilter();f.frequency.value=320;f.connect(eg);
[58,61,117].forEach(h=>{const o=ac.createOscillator();o.type='sawtooth';o.frequency.value=h;o.connect(f);o.start()});
const s=ac.createBufferSource();s.buffer=nbuf;s.loop=true;s.connect(f);s.start();
const l=ac.createOscillator(),lg=ac.createGain();l.frequency.value=27;lg.gain.value=90;l.connect(lg);lg.connect(f.frequency);l.start()}
function sfx(freq,dur,vol,type){if(!eg)return;const t=ac.currentTime,s=ac.createBufferSource(),f=ac.createBiquadFilter(),v=ac.createGain();s.buffer=nbuf;f.type=type||'lowpass';f.frequency.setValueAtTime(freq,t);f.frequency.exponentialRampToValueAtTime(freq/6,t+dur);v.gain.setValueAtTime(vol,t);v.gain.exponentialRampToValueAtTime(.001,t+dur);s.connect(f);f.connect(v);v.connect(out);s.start(t,Math.random()*.3,dur)}
function chime(){if(!eg)return;[523,659,784].forEach((h,i)=>{const t=ac.currentTime+i*.08,o=ac.createOscillator(),v=ac.createGain();o.frequency.value=h;v.gain.setValueAtTime(.2,t);v.gain.exponentialRampToValueAtTime(.001,t+.25);o.connect(v);v.connect(out);o.start(t);o.stop(t+.26)})}
document.addEventListener('visibilitychange',()=>{if(ac)document.hidden?ac.suspend():ac.resume()});
function beep(){if(!ac)return;const t=ac.currentTime;[0,.18].forEach((d,i)=>{const o=ac.createOscillator(),v=ac.createGain();o.type='square';o.frequency.value=i?660:880;v.gain.setValueAtTime(.12,t+d);v.gain.exponentialRampToValueAtTime(.001,t+d+.15);o.connect(v);v.connect(ac.destination);o.start(t+d);o.stop(t+d+.16)})}
function start(){try{ac=ac||new (window.AudioContext||window.webkitAudioContext)();ac.resume();audio()}catch(e){}fire.clear();smoke.clear();list.forEach(e=>S.remove(e.obj));list=[];score=0;hp=PL[sel].hp;mcool=0;mtrig=false;pow=safe=frame=0;keys={};newMap();me.position.set(0,0,8);me.visible=true;on=true;menu.hidden=true;hud()}
$('go').onclick=start;
let trig=false,cool=0;const sh=$('shoot');
sh.onpointerdown=e=>{e.preventDefault();sh.setPointerCapture(e.pointerId);trig=true};
sh.onpointerup=sh.onpointercancel=sh.onlostpointercapture=()=>trig=false;sh.oncontextmenu=e=>e.preventDefault();
let mtrig=false,mcool=0;const ms=$('msl');
ms.onpointerdown=e=>{e.preventDefault();ms.setPointerCapture(e.pointerId);mtrig=true};
ms.onpointerup=ms.onpointercancel=ms.onlostpointercapture=()=>mtrig=false;ms.oncontextmenu=e=>e.preventDefault();
const el=R.domElement;
el.onpointerdown=e=>{drag={id:e.pointerId,x:e.clientX,y:e.clientY};el.setPointerCapture(e.pointerId)};
el.onpointermove=e=>{if(drag&&drag.id==e.pointerId&&on){const k=2*bx/wrap.clientWidth*1.1;me.position.x+=(e.clientX-drag.x)*k;me.position.z+=(e.clientY-drag.y)*k;drag={id:e.pointerId,x:e.clientX,y:e.clientY}}};
el.onpointerup=el.onpointercancel=()=>drag=null;
onkeydown=e=>{if(e.key.startsWith('Arrow')||(e.key==' '&&on)||e.key=='x'){keys[e.key]=1;e.preventDefault()}};onkeyup=e=>delete keys[e.key];
function hurt(){if(god||safe>0||!on)return;hp--;safe=60;sfx(3800,.18,.7,'bandpass');pow=0;boom(me.position,14);hud();
if(hp<=0){on=false;me.visible=false;best=Math.max(best,score);try{localStorage.setItem('best',best)}catch(e){}
renderShop();$('t').textContent='سقطت طائرتك';$('m').textContent='نقاطك '+score+'، وأفضل نتيجة '+best;$('go').textContent='العب مرة ثانية';menu.hidden=false}}
function step(){frame++;scroll+=.08;safe--;pow--;
chunks.forEach(m=>{m.position.z=-m.userData.k*80+scroll;if(m.position.z>80){m.userData.k+=2;build(m);m.position.z-=160}});
tex.offset.y=(frame*.002)%1;
const p=me.position;
p.x+=((keys.ArrowRight||0)-(keys.ArrowLeft||0))*.18;p.z+=((keys.ArrowDown||0)-(keys.ArrowUp||0))*.18;
p.x=Math.max(-bx,Math.min(bx,p.x));p.z=Math.max(-6,Math.min(11,p.z));
me.rotation.z+=((me.userData.x-p.x||0)*1.5-me.rotation.z)*.15;me.userData.x=p.x;
fire.update();smoke.update();
if(eg&&frame%8==0)eg.gain.setTargetAtTime(on?.13:0,ac.currentTime,.15);
if(on){me.visible=!(safe>0&&safe%10<5);
fire.emit(p.x,0,p.z+1.5,.02,14,.45,0xff9a3c,-.5);if(hp==1){for(let i=0;i<3;i++)fire.emit(p.x+Math.random()*.3-.15,.15,p.z+.9+Math.random()*.5,.05,18+Math.random()*12,.9,i?0xff5a0a:0xffc23a,.8);if(frame%45==0)beep()}
if(hp<3&&frame%3==0)smoke.emit(p.x,0,p.z+.8,.04,45,.7,0x333333,2);
if(--cool<=0&&(trig||keys[' ']))cool=PL[sel].rate,sfx(3200,.08,.16),(pow>0?[-.08,0,.08]:[0]).forEach(vx=>(sel?[-.45,.45]:[0]).forEach(dx=>spawn('shot',orb(mShot,.14),p.x+dx,p.z-1.8,{vx,vz:-.6})));
if(--mcool<=0&&(mtrig||keys.x)){mcool=PL[sel].cd;(sel==2?[-1.2,1.2]:[0]).forEach(dx=>spawn('msl',rocket(),p.x+dx,p.z-1,{vx:dx*.08,vz:-.25,life:150}));sfx(900,.7,.6)}
$('msl').style.opacity=mcool>0?.4:1;
const lvl=1+Math.floor(score/300);
if(frame%Math.max(20,60-lvl*5)==0){const big=Math.random()<.12,o=plane(big?dark:red);o.rotation.y=Math.PI;if(big)o.scale.setScalar(1.8);
spawn('foe',o,(Math.random()*2-1)*bx,-22,{big,hp:big?8:1,vz:big?.05:.09+lvl*.012})}}
for(const e of list){const q=e.obj.position;q.x+=e.vx;q.z+=e.vz;e.life--;
if(e.type=='msl'){let t=null,d=1e9;for(const f of list)if(f.type=='foe'&&f.life>0&&f.hp>0){const k=f.obj.position.distanceTo(q);if(k<d){d=k;t=f}}
if(t){const a=t.obj.position;e.vx+=((a.x-q.x)/d*.45-e.vx)*.12;e.vz+=((a.z-q.z)/d*.45-e.vz)*.12}
e.obj.rotation.y=Math.atan2(-e.vx,-e.vz);fire.emit(q.x,0,q.z+.6,.02,12,.35,0xff9a3c,0);smoke.emit(q.x,0,q.z+.7,.01,30,.35,0x999999,2)}
if(e.type=='foe'){if(on&&q.z<p.z-4&&Math.random()<(e.big?.02:.004)){const a=Math.atan2(p.z-q.z,p.x-q.x);spawn('bad',orb(mBad,.22),q.x,q.z,{vx:Math.cos(a)*.18,vz:Math.sin(a)*.18})}
for(const s of list)if((s.type=='shot'||s.type=='msl')&&s.life>0&&e.hp>0&&s.obj.position.distanceTo(q)<(e.big?2.4:1.3)){s.life=0;if((e.hp-=s.type=='msl'?8:1)<=0){e.life=0;const g=e.big?50:10;score+=g;save.bank+=g;keep();hud();boom(q,e.big?30:12);if(e.big||Math.random()<.05)spawn('drop',orb(mDrop,.6),q.x,q.z,{vz:.08})}}
if(on&&e.life>0&&q.distanceTo(p)<(e.big?3:2)){e.life=0;boom(q,14);hurt()}}
else if(on&&e.type=='bad'&&q.distanceTo(p)<.9){e.life=0;hurt()}
else if(on&&e.type=='drop'&&q.distanceTo(p)<1.8){e.life=0;pow=600;chime();hp=Math.min(PL[sel].hp,hp+1);hud()}}
list=list.filter(e=>{const q=e.obj.position,keep=e.life>0&&q.z<18&&q.z>-30&&Math.abs(q.x)<22;if(!keep)S.remove(e.obj);return keep})}
newMap();me.position.set(0,0,8);
let chase=true;const eye=new THREE.Vector3(0,5,18),aim=new THREE.Vector3(0,0,-2),goal=new THREE.Vector3(),look=new THREE.Vector3();
$('view').onclick=()=>chase=!chase;
function follow(){const p=me.position;if(chase){goal.set(p.x,5,p.z+10);look.set(p.x,0,p.z-9)}else{goal.set(0,26,18);look.set(0,0,-2)}
eye.lerp(goal,.1);aim.lerp(look,.1);cam.position.copy(eye);cam.lookAt(aim);if(chase)cam.rotateZ(me.rotation.z*.25)}
let last=0,acc=0;
function loop(t){acc+=Math.min(100,t-last);last=t;while(acc>16.6){acc-=16.6;if(!document.hidden){step();follow()}}if(fx){grade.uniforms.hit.value=Math.max(0,(safe-30)/30);fx.render()}else R.render(S,cam);requestAnimationFrame(loop)}
requestAnimationFrame(loop)}

}
})();
# sqour