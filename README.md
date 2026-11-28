

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Jhalak's Little Universe 💗</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,600;1,500&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

:root{

--pink:#ff7096;

--rose:#db527c;

--light:#fff0f5;

--cream:#fffaf8;

--text:#704457;

}

*{box-sizing:border-box;margin:0;padding:0}

html{scroll-behavior:smooth}

body{

background:var(--cream);color:var(--text);

font-family:Poppins,sans-serif;overflow-x:hidden;

}

button{font-family:inherit;cursor:pointer;border:0}

#loader{

position:fixed;inset:0;z-index:9999;

background:#fff0f5;display:flex;

align-items:center;justify-content:center;

flex-direction:column;transition:1s;

}

#loader span{font-size:80px;animation:beat 1s infinite}

#loader p{margin-top:15px;font-size:13px}

@keyframes beat{50%{transform:scale(1.25)}}

#topbar{

position:fixed;top:0;left:0;width:100%;

z-index:500;display:flex;justify-content:space-between;

align-items:center;padding:12px 15px;

background:#fff8f5dd;backdrop-filter:blur(12px);

}

.brand{font-family:'Playfair Display';color:#c64c74;font-size:17px}

.music{

background:#ffe3ec;color:#ae456b;

padding:10px 14px;border-radius:30px;font-size:12px;

}

#progress{position:fixed;top:0;left:0;height:3px;background:#ec6c91;z-index:1000;width:0}

#particles{position:fixed;inset:0;pointer-events:none;z-index:300;overflow:hidden}

.particle{position:absolute;bottom:-40px;animation:rise linear forwards}

@keyframes rise{to{transform:translateY(-110vh) rotate(360deg);opacity:0}}

.hero{

min-height:100svh;padding:100px 20px 50px;

display:flex;align-items:center;justify-content:center;

text-align:center;position:relative;overflow:hidden;

background:radial-gradient(circle at 50% 40%,#fff 0%,transparent 50%),linear-gradient(145deg,#ffe0e9,#fff1eb,#f9dce9);

}

.hero-content{max-width:600px;position:relative;z-index:2}

.hero h1{

font-family:'Playfair Display';font-size:clamp(46px,11vw,85px);

color:#ce5278;line-height:1.12;margin:20px 0;

}

.hero h1 i{font-weight:500}

.hero p{font-size:13px;line-height:2;color:#936477}

.hero-heart{font-size:85px;animation:beat 1.2s infinite;filter:drop-shadow(0 8px 15px #f17a9c55)}

.hero-deco{position:absolute;font-size:35px;animation:bob 4s infinite ease-in-out}

@keyframes bob{50%{transform:translateY(-22px) rotate(12deg)}}

.btn{

padding:14px 23px;border-radius:30px;

background:linear-gradient(135deg,#ff84a4,#d94d79);

color:white;font-weight:600;font-size:12px;

box-shadow:0 7px 20px #e45c8133;margin:12px 4px;

transition:.3s;

}

.btn:active{transform:scale(.93)}

.white-btn{background:white;color:#b94b70}

section{padding:75px 18px;text-align:center;scroll-margin-top:60px}

.label{letter-spacing:4px;font-size:9px;color:#bf6180;font-weight:600}

h2{font-family:'Playfair Display';font-size:clamp(31px,7vw,45px);color:#bd4f75;margin:13px 0}

.intro{font-size:12px;line-height:2;color:#987080;max-width:450px;margin:auto}

.card{

background:white;border:1px solid #ffe1e9;

border-radius:25px;padding:25px 20px;

max-width:480px;margin:23px auto;

box-shadow:0 10px 35px #bc527514;

}

.card p{font-size:13px;line-height:2}

.letter{font-size:85px;cursor:pointer;display:inline-block;animation:bob 3s infinite}

.letter-content{

display:none;background:#fff1f5;padding:20px;

border-radius:18px;margin-top:20px;

font-size:13px;line-height:2.2;animation:pop .6s;

}

@keyframes pop{from{opacity:0;transform:scale(.7)}to{opacity:1;transform:scale(1)}}

.grid{

display:grid;grid-template-columns:repeat(2,minmax(0,1fr));

gap:12px;max-width:850px;margin:28px auto;

}

.gift{

background:white;border:1px solid #ffe0e9;

border-radius:22px;padding:19px 7px;

min-height:145px;box-shadow:0 7px 22px #c85d7910;

transition:.35s;position:relative;overflow:hidden;

}

.gift:active{transform:scale(.92)}

.gift:hover{transform:translateY(-6px) rotate(-2deg)}

.gift span{display:block;font-size:40px;margin-bottom:10px}

.gift strong{font-size:11px;color:#ad4b70}

.gift small{display:block;font-size:9px;color:#aa8493;margin-top:6px}

.modal{

display:none;position:fixed;inset:0;background:#32101f99;

z-index:2000;align-items:center;justify-content:center;

padding:18px;backdrop-filter:blur(9px);

}

.modal-box{

background:#fff7f6;border-radius:27px;padding:32px 22px;

max-width:390px;width:100%;text-align:center;

position:relative;animation:pop .5s;

}

.modal-icon{font-size:75px;animation:bob 2s infinite}

.modal-box h2{font-size:30px}

.modal-box p{font-size:13px;line-height:2}

.close{

position:absolute;right:15px;top:12px;

border-radius:50%;width:32px;height:32px;

background:#ffe1eb;color:#a94c6d;font-size:19px;

}

.option{

display:block;width:100%;padding:13px;margin:9px 0;

border-radius:15px;background:#fff0f5;color:#a54c6b;font-size:12px;

}

.option:active{background:#fbd0df}

input{

width:100%;padding:13px;border:1px solid #f0c2d2;

border-radius:14px;font-family:inherit;outline:none;margin:12px 0;

}

.result{font-size:12px;color:#bc4d74;margin:12px 0;min-height:25px}

.reason{

background:#fff0f5;border-radius:18px;

padding:22px;margin:12px auto;max-width:450px;

font-family:'Playfair Display';font-size:18px;color:#a64c70;

animation:pop .5s;

}

.flower{display:inline-block;font-size:40px;margin:8px;animation:bob 3s infinite}

.timeline{max-width:460px;margin:25px auto;text-align:left;border-left:2px solid #efb1c6;padding-left:22px}

.timeline div{background:white;padding:17px;margin:15px 0;border-radius:15px;font-size:12px;line-height:2}

.final{

min-height:80vh;background:linear-gradient(140deg,#ffe0e9,#fff2ec);

display:flex;align-items:center;justify-content:center;

}

footer{background:#fce5eb;padding:35px 15px;text-align:center;font-size:11px}

#confetti{position:fixed;inset:0;pointer-events:none;z-index:2500}

@media(min-width:600px){.grid{grid-template-columns:repeat(4,1fr)}section{padding:95px 25px}}

</style>

</head>

<body>

<div id="loader">

<span>💗</span>

<p>Jhalak ji ke liye kuch special ban raha hai...</p>

</div>

<div id="progress"></div>

<div id="particles"></div>

<canvas id="confetti"></canvas>

<div id="topbar">

<div class="brand">♡ Jhalak's World</div>

<button class="music" id="musicBtn" onclick="toggleMusic()">🎵 Play Music</button>

</div>

<!-- HOME -->

<header class="hero">

<div class="hero-deco" style="top:18%;left:9%">🧸</div>

<div class="hero-deco" style="top:25%;right:8%">🌷</div>

<div class="hero-deco" style="bottom:15%;left:12%">🦋</div>

<div class="hero-deco" style="bottom:15%;right:10%">💌</div>

<div class="hero-content">

<div class="hero-heart">💗</div>

<div class="label">A WORLD MADE JUST FOR YOU</div>

<h1>Hey <i>Madam Ji!</i></h1>

<p>

Aapke liye kuch banaya hai...

Nahi nahi koi normal gift nahi hai 😂

Thoda sa effort lagaya hai

toh poora explore zaroor karna. 🥹

</p>

<button class="btn" onclick="start()">Chalo andar chalte hain 💗</button>

<p style="font-size:10px;margin-top:18px">Made by Yash · Especially for Jhalak ♡</p>

</div>

</header>

<!-- LETTER -->

<section id="letter">

<div class="label">01 · EK CHHOTI SI BAAT</div>

<h2>Jhalak ke naam 💌</h2>

<p class="intro">Pehle ye letter kholna madam ji. Bina padhe aage nahi jaana 😂</p>

<div class="card">

<div class="letter" onclick="openLetter()">💌</div>

<p>Yahan tap karo meri Devi Ji ♡</p>

<div class="letter-content" id="letterContent">

<b>Dear Madam Ji ❤️</b>

<br><br>

Pata hai aapke liye ye website banate time

kitna kuch socha maine 😂

<br><br>

Kabhi laga teddy add kar deta hoon

kabhi laga flowers

kabhi laga riddles bhi honi chahiye.

<br><br>

Bas ek hi thought tha ki jab aap ise open karo

toh aapke face par ek cute si smile aa jaye. 🥹

<br><br>

Aap meri life ka ek bahut special part ho

aur ye website bas ek chhota sa tareeka hai

aapko ye feel karwane ka.

<br><br>

Ab zyada emotional mat hona madam ji 😂❤️

<br><br>

<b>— Aapka Yash ♡</b>

</div>

</div>

</section>

<!-- GIFTS -->

<section style="background:#fff0f5" id="gifts">

<div class="label">02 · SURPRISE FACTORY</div>

<h2>30 Gifts For You 🎁</h2>

<p class="intro">Har box mein alag surprise hai. Ek bhi skip nahi karna, samjhi? 😂</p>

<div class="grid" id="giftGrid"></div>

</section>

<!-- NICKNAMES -->

<section>

<div class="label">03 · NICKNAME FACTORY</div>

<h2>Aaj aapka naam kya hai? 😂</h2>

<div class="card">

<div style="font-size:65px">👑</div>

<p id="nickname" style="font-family:'Playfair Display';font-size:25px;color:#c45179;margin:15px 0">Madam Ji ❤️</p>

<p>Har click par ek naya nickname!</p>

<button class="btn" onclick="changeNick()">Next Nickname ✨</button>

</div>

</section>

<!-- REASONS -->

<section style="background:#fff0f5">

<div class="label">04 · DIL SE</div>

<h2>Aap Special Kyun Ho? 🌷</h2>

<div id="reasons"></div>

<button class="btn" onclick="newReason()">Aur batao 😂</button>

</section>

<!-- RIDDLES -->

<section>

<div class="label">05 · DIMAG KI EXERCISE</div>

<h2>Madam Ji Challenge 🧩</h2>

<p class="intro">Dekhte hain kitni intelligent hain aap. No cheating 😂</p>

<div class="card">

<p id="riddleNo">Riddle 1 / 15</p>

<h3 id="riddle" style="font-family:'Playfair Display';font-size:22px;margin:20px 0">What belongs to you but others use it more?</h3>

<input id="riddleInput" placeholder="Answer likho madam ji...">

<button class="btn" onclick="checkRiddle()">Answer Check Karo</button>

<button class="btn white-btn" onclick="nextRiddle()">Next Riddle →</button>

<div class="result" id="riddleResult"></div>

</div>

</section>

<!-- QUIZ -->

<section style="background:#fff0f5">

<div class="label">06 · EK CUTE QUIZ</div>

<h2>Yash Ko Kitna Jaanti Ho? 💗</h2>

<div class="card">

<p id="quizNo">Question 1 / 5</p>

<h3 id="quizQuestion" style="font-family:'Playfair Display';margin:18px 0">Yash ko sabse zyada kya pasand hai?</h3>

<div id="quizOptions"></div>

<div class="result" id="quizResult"></div>

</div>

</section>

<!-- GARDEN -->

<section>

<div class="label">07 · VIRTUAL GARDEN</div>

<h2>Jhalak Ki Flower Garden 🌸</h2>

<p class="intro">Chalo apna garden banate hain. Jitne flowers chaho laga sakti ho!</p>

<div class="card">

<div id="garden" style="min-height:130px"></div>

<button class="btn" onclick="growFlower()">Ek Flower Lagao 🌷</button>

</div>

</section>

<!-- MEMORY -->

<section style="background:#fff0f5">

<div class="label">08 · LITTLE MEMORIES</div>

<h2>Apni Si Yaadein 🥹</h2>

<div class="timeline">

<div><b>🌷 The Beginning</b><br>Jab ek nayi kahani shuru hui.</div>

<div><b>💬 Late Night Talks</b><br>Jab chhoti chhoti baatein bhi special lagne lagi.</div>

<div><b>😂 Cute Fights</b><br>Thodi nok-jhok aur phir wahi pyaari si baatein.</div>

<div><b>❤️ Today</b><br>Ek special person ke liye ek special website.</div>

<div><b>✨ Future</b><br>Abhi toh aur bhi bahut saari memories banani hain.</div>

</div>

</section>

<!-- SCRATCH -->

<section>

<div class="label">09 · SECRET SURPRISE</div>

<h2>Secret Message 🔐</h2>

<div class="card">

<p>Madam ji isko tap karo, ek secret hai 😂</p>

<div id="secret" onclick="revealSecret()" style="background:linear-gradient(135deg,#ffd3e0,#fff0f5);padding:40px 12px;border-radius:20px;font-size:20px;margin-top:20px;cursor:pointer">

🎀 TAP TO REVEAL 🎀

</div>

</div>

</section>

<!-- LOVE METER -->

<section style="background:#fff0f5">

<div class="label">10 · FUN ZONE</div>

<h2>Special Person Meter 💞</h2>

<div class="card">

<div style="font-size:65px">💗</div>

<div style="font-size:55px;font-family:'Playfair Display';color:#c54c76">∞%</div>

<p>Jhalak ki specialness measure karne ke liye calculator bhi kam pad gaya 😂</p>

</div>

</section>

<!-- FINAL -->

<section class="final" id="final">

<div style="max-width:550px;padding:20px">

<div class="label">THE LAST SURPRISE</div>

<div style="font-size:95px;animation:beat 1.3s infinite">💝</div>

<h2>Ek Last Baat Madam Ji...</h2>

<p style="font-size:13px;line-height:2.2">

Ab tak aapne itne saare gifts open kar liye

aur meri itni saari bakwaas bhi padh li 😂

<br><br>

Bas itna yaad rakhna ki aap bahut special ho.

Aapki smile, aapki happiness aur aapke little moments

hamesha important hain.

<br><br>

Ye website shayad duniya ka sabse expensive gift nahi

hai but isme mera time aur effort dono lage hain. 🥹

<br><br>

<b>Thank you meri Jhalak. ❤️</b>

<br><br>

— Yash

</p>

<button class="btn" onclick="finalGift()">FINAL GIFT KHOLIYE 🎁</button>

</div>

</section>

<footer>

Made with lots of love and little coding 💗

<br><br>

Yash × Jhalak

<br><br>

<b>Madam Ji, aap bahut special ho. 🌷</b>

</footer>

<!-- MODAL -->

<div class="modal" id="modal" onclick="closeModal(event)">

<div class="modal-box">

<button class="close" onclick="hideModal()">×</button>

<div class="modal-icon" id="modalIcon">🎁</div>

<h2 id="modalTitle">Surprise!</h2>

<p id="modalText"></p>

<button class="btn" onclick="hideModal()">Awww ❤️</button>

</div>

</div>

<script>

// LOADER

window.addEventListener('load',()=>{

setTimeout(()=>{

document.getElementById('loader').style.opacity='0';

setTimeout(()=>document.getElementById('loader').remove(),1000);

},1300);

});

// MUSIC: ORIGINAL GENERATED MELODY

let audioCtx=null;

let musicOn=false;

let musicTimer=null;

let noteIndex=0;

const melody=[523.25,659.25,783.99,659.25,587.33,698.46,783.99,698.46,523.25,587.33,659.25,783.99];

function playNote(){

if(!musicOn||!audioCtx)return;

let osc=audioCtx.createOscillator();

let gain=audioCtx.createGain();

osc.type='sine';

osc.frequency.value=melody[noteIndex%melody.length];

gain.gain.setValueAtTime(.0001,audioCtx.currentTime);

gain.gain.exponentialRampToValueAtTime(.065,audioCtx.currentTime+.12);

gain.gain.exponentialRampToValueAtTime(.0001,audioCtx.currentTime+.65);

osc.connect(gain);gain.connect(audioCtx.destination);

osc.start();osc.stop(audioCtx.currentTime+.7);

noteIndex++;

}

async function toggleMusic(){

if(!audioCtx){

audioCtx=new (window.AudioContext||window.webkitAudioContext)();

}

if(audioCtx.state==='suspended')await audioCtx.resume();

musicOn=!musicOn;

let btn=document.getElementById('musicBtn');

if(musicOn){

btn.innerText='🎵 Music ON';

playNote();

musicTimer=setInterval(playNote,650);

}else{

clearInterval(musicTimer);

btn.innerText='🎵 Play Music';

}

}

// PROGRESS

window.addEventListener('scroll',()=>{

let h=document.documentElement.scrollHeight-innerHeight;

document.getElementById('progress').style.width=(scrollY/h*100)+'%';

});

// FLOATING PARTICLES

function particle(){

let p=document.createElement('span');

p.className='particle';

p.innerText=['💗','💕','🌸','✨','🦋','🎀'][Math.floor(Math.random()*6)];

p.style.left=Math.random()*100+'%';

p.style.fontSize=(15+Math.random()*22)+'px';

p.style.animationDuration=(5+Math.random()*5)+'s';

document.getElementById('particles').appendChild(p);

setTimeout(()=>p.remove(),11000);

}

setInterval(particle,450);

// CONFETTI

const canvas=document.getElementById('confetti');

const ctx=canvas.getContext('2d');

let confetti=[];

function resize(){

canvas.width=innerWidth;canvas.height=innerHeight;

}

resize();window.addEventListener('resize',resize);

function burst(){

for(let i=0;i<100;i++){

confetti.push({

x:canvas.width/2,y:canvas.height*.35,

vx:(Math.random()-.5)*12,vy:(Math.random()-.5)*12,

life:100,size:Math.random()*7+3,

emoji:['💗','✨','🌸','💕'][Math.floor(Math.random()*4)]

});

}

}

function animate(){

ctx.clearRect(0,0,canvas.width,canvas.height);

confetti.forEach(p=>{

p.x+=p.vx;p.y+=p.vy;p.vy+=.06;p.life--;

ctx.font=p.size*2+'px serif';

ctx.fillText(p.emoji,p.x,p.y);

});

confetti=confetti.filter(p=>p.life>0);

requestAnimationFrame(animate);

}

animate();

// START

function start(){

document.getElementById('letter').scrollIntoView({behavior:'smooth'});

burst();

}

// LETTER

function openLetter(){

let l=document.getElementById('letterContent');

l.style.display=l.style.display==='block'?'none':'block';

burst();

}

// 30 GIFTS

const gifts=[

['🧸','Virtual Teddy','Ye teddy aapke liye hai. Isko dekh kar ek cute si smile kar dena. 🥹'],

['🌹','A Virtual Rose','Aapke liye ek pyaara sa virtual rose.'],

['💌','Secret Letter','Madam ji, aapki importance words mein explain karna mushkil hai.'],

['👑','Princess Crown','Aaj ki queen toh aap hi hain meri Devi Ji. 👑'],

['🍫','Chocolate Box','Virtual chocolate! Calories ki tension bhi nahi 😂'],

['🦋','Butterfly Gift','Hamesha apne dreams ki taraf udte rehna.'],

['⭐','My Star','Aapki life hamesha chamakti rahe.'],

['🌈','Rainbow','Har din mein thodi si happiness ho.'],

['🎀','Pretty Bow','For my cutest Gudiya.'],

['🐼','Panda Hug','Ek virtual panda hug! 🐼'],

['🌻','Sunflower','Aap hamesha khush raho.'],

['🌙','Moon Gift','Aapke liye ek peaceful night.'],

['💎','Precious Gem','Aap priceless ho madam ji.'],

['🧁','Sweet Cupcake','Sweetness ke naam ek cupcake.'],

['🐻','Teddy Bear','Ek aur teddy! Kyunki ek se kya hoga 😂'],

['🎧','Music Gift','Aapke liye ek imaginary playlist.'],

['🫶','A Little Care','Apna khayal rakhna, ye bhi important hai.'],

['🌷','Flower Basket','Aapke liye phool hi phool.'],

['🪄','Magic Wand','May your wishes come true. ✨'],

['🎨','Colourful Life','Aapki life hamesha colourful rahe.'],

['🧸','Teddy Family','Ab teddy family bhi aa gayi!'],

['🍓','Strawberry Treat','Ek sweet si strawberry.'],

['💖','Heart Collection','Saare hearts aapke naam.'],

['🦢','Swan Gift','Graceful and beautiful, just like a fairytale.'],

['🪷','Lotus Flower','Hamesha bloom karte rehna.'],

['🎁','Mystery Box','Surprise! Aapke liye ek aur cute surprise.'],

['🐰','Bunny Gift','Hello meri Cutie! 🐰'],

['☁️','Dream Cloud','Aapke saare dreams beautiful hon.'],

['💐','Flower Bouquet','Ek bada sa bouquet meri Madam Ji ke liye.'],

['💝','The Biggest Gift','Sabse special gift: meri taraf se bahut saari appreciation aur care.']

];

let giftGrid=document.getElementById('giftGrid');

gifts.forEach((g,i)=>{

let b=document.createElement('button');

b.className='gift';

b.innerHTML=`<span>${g[0]}</span><strong>${g[1]}</strong><small>Tap to open ✨</small>`;

b.onclick=()=>giftOpen(i);

giftGrid.appendChild(b);

});

function giftOpen(i){

document.getElementById('modalIcon').innerText=gifts[i][0];

document.getElementById('modalTitle').innerText=gifts[i][1];

document.getElementById('modalText').innerText=gifts[i][2];

document.getElementById('modal').style.display='flex';

burst();

}

// NICKNAMES

const names=[

'Madam Ji ❤️','Meri Jhalak 🥹','Devi Ji 👑',

'Princess 🎀','Cutie Patootie 🧸','Meri Gudiya 🌸',

'Miss Sunshine ☀️','Meri Favourite Person 💗',

'Queen Jhalak 👑','Chhoti Si Pari 🦋',

'Meri Sweetheart 💝','Madam Boss 😂',

'Pyaari Si Jaan 🌷','Miss Drama Queen 😂'

];

let ni=0;

function changeNick(){

ni=(ni+1)%names.length;

let n=document.getElementById('nickname');

n.style.animation='none';void n.offsetWidth;

n.style.animation='pop .5s';

n.innerText=names[ni];

burst();

}

// REASONS

const reasons=[

'Aapki smile sach mein bahut pyaari hai. 🥹',

'Aapki chhoti chhoti baatein bhi yaad reh jaati hain.',

'Aapki presence se normal moments bhi special lagte hain.',

'Aap apne aap mein ek alag personality ho.',

'Aapke dreams aur happiness important hain.',

'Aapke saath banne wali memories special hain.',

'Aapki random baatein bhi interesting lagti hain 😂',

'Aapko appreciate karne ke liye koi special occasion zaroori nahi.',

'Aap jaisi ho waise hi special ho.',

'Bas kyunki aap Jhalak ho. ❤️'

];

let ri=0;

function newReason(){

document.getElementById('reasons').innerHTML='<div class="reason">'+reasons[ri]+'</div>';

ri=(ri+1)%reasons.length;

}

newReason();

// RIDDLES

const riddles=[

['What belongs to you but others use it more?','name'],

['What has hands but cannot clap?','clock'],

['What gets wetter as it dries?','towel'],

['What has keys but no locks?','piano'],

['What goes up but never comes down?','age'],

['What has many teeth but cannot bite?','comb'],

['What has one eye but cannot see?','needle'],

['What has words but never speaks?','book'],

['What has a neck but no head?','bottle'],

['What can travel the world while staying in a corner?','stamp'],

['What has legs but cannot walk?','table'],

['What is full of holes but holds water?','sponge'],

['What has a face but no eyes?','clock'],

['What has a ring but no finger?','telephone'],

['What has cities but no houses?','map']

];

let r=0;

function loadRiddle(){

document.getElementById('riddle').innerText=riddles[r][0];

document.getElementById('riddleNo').innerText=`Riddle ${r+1} / 15`;

document.getElementById('riddleInput').value='';

document.getElementById('riddleResult').innerText='';

}

function checkRiddle(){

let v=document.getElementById('riddleInput').value.toLowerCase().trim();

let res=document.getElementById('riddleResult');

if(v===riddles[r][1]){

res.innerText='AREYYY WAHH! Sahi jawab! 🥳';

burst();

}else{

res.innerText='Nahi madam ji 😂 Ek baar aur try karo!';

}

}

function nextRiddle(){r=(r+1)%riddles.length;loadRiddle()}

loadRiddle();

// QUIZ

const questions=[

['Yash ko sabse zyada kya pasand hai?',['Content creation','Sleeping','Travelling'],0],

['Best gift kya hota hai?',['Thoughtful gift','Expensive gift','Kuch bhi'],0],

['Best memories kis se banti hain?',['Places','People','Shopping'],1],

['Ek perfect day mein kya zaroori hai?',['Happiness','Peace','Dono'],2],

['Yash ki favourite website kaun si hai?',['Instagram','Jhalak World','Google'],1]

];

let qi=0;

function loadQuiz(){

let q=questions[qi];

document.getElementById('quizNo').innerText=`Question ${qi+1} / 5`;

document.getElementById('quizQuestion').innerText=q[0];

document.getElementById('quizResult').innerText='';

let box=document.getElementById('quizOptions');

box.innerHTML='';

q[1].forEach((a,i)=>{

let b=document.createElement('button');

b.className='option';b.innerText=a;

b.onclick=()=>{

document.getElementById('quizResult').innerText=i===q[2]?'YAYYY! Aap mujhe jaanti ho! 🥹❤️':'Hahaha nice try madam ji 😂';

setTimeout(()=>{qi=(qi+1)%questions.length;loadQuiz()},1800);

};

box.appendChild(b);

});

}

loadQuiz();

// FLOWERS

function growFlower(){

let f=document.createElement('span');

f.className='flower';

f.innerText=['🌷','🌸','🌻','🌺','💐','🌼'][Math.floor(Math.random()*6)];

document.getElementById('garden').appendChild(f);

burst();

}

// SECRET

function revealSecret(){

let s=document.getElementById('secret');

s.innerHTML='Jhalak, aap bahut special ho. Aur haan, smile karna mat bhoolna! 🥹❤️';

s.style.background='#ffe0e9';

s.style.animation='pop .5s';

burst();

}

// MODAL

function hideModal(){document.getElementById('modal').style.display='none'}

function closeModal(e){if(e.target.id==='modal')hideModal()}

// FINAL

function finalGift(){

document.getElementById('modalIcon').innerText='💝';

document.getElementById('modalTitle').innerText='For My Jhalak ❤️';

document.getElementById('modalText').innerText='Madam ji, ye website aapke liye banayi hai. Isme meri chhoti si creativity, mera time aur bahut saara effort hai. Aap ise jab bhi dekho, bas yaad rakhna ki aapki happiness matter karti hai. Hamesha khush raho, meri favourite person. — Yash 🥹';

document.getElementById('modal').style.display='flex';

burst();

}

</script>

</body>

</html>
