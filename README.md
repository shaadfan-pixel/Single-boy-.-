
<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>I Love You — Yes or No</title>
<style>
  :root{
    --bg1: #0f1724;
    --bg2: #071022;
    --accent: #ff6b8a;
    --accent-2: #7c3aed;
    --muted:#9aa4b2;
  }

  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%;width:100%;overflow:hidden;font-family:"Poppins",sans-serif;background:linear-gradient(160deg,var(--bg1),var(--bg2));color:#fff;display:flex;align-items:center;justify-content:center;}

  .card{
    width:90%;
    max-width:420px;
    background:rgba(255,255,255,0.05);
    border:1px solid rgba(255,255,255,0.08);
    border-radius:18px;
    padding:28px;
    text-align:center;
    box-shadow:0 8px 30px rgba(2,6,23,0.6);
    backdrop-filter:blur(8px) saturate(120%);
  }

  .title{font-size:24px;font-weight:700;margin-bottom:8px;}
  .subtitle{font-size:14px;color:var(--muted);margin-bottom:22px;}

  .btn{
    padding:12px 22px;
    min-width:110px;
    font-size:16px;
    font-weight:650;
    border-radius:12px;
    background:transparent;
    border:2px solid rgba(255,255,255,0.1);
    color:inherit;
    cursor:pointer;
    transition:transform .16s ease, box-shadow .16s ease;
    box-shadow: 0 6px 18px rgba(12,20,30,0.45);
    margin:0 8px;
  }
  .btn.yes{
    border-image: linear-gradient(90deg,var(--accent),var(--accent-2)) 1;
  }
  .btn.no{
    border:2px dashed rgba(255,255,255,0.05);
    color:rgba(255,255,255,0.6);
    opacity:0.7;
    cursor:not-allowed;
  }
  .btn.yes:hover{transform:translateY(-6px);box-shadow:0 14px 28px rgba(2,8,20,0.5);}
  .btn:active{transform:scale(0.97);}

  .hint{font-size:13px;color:var(--muted);margin-top:14px;}

  /* Fullscreen Love Message */
  .fullscreen{
    position:fixed;
    inset:0;
    background:radial-gradient(circle at center,rgba(255,107,138,0.25),rgba(7,10,20,0.95));
    display:flex;
    align-items:center;
    justify-content:center;
    flex-direction:column;
    opacity:0;
    pointer-events:none;
    transition:opacity .6s ease;
    overflow:hidden;
  }
  .fullscreen.show{
    opacity:1;
    pointer-events:auto;
  }
  .love-text{
    font-size:2em;
    text-align:center;
    animation:fadeInUp 1.2s ease forwards;
  }
  @keyframes fadeInUp{
    0%{opacity:0;transform:translateY(40px);}
    100%{opacity:1;transform:translateY(0);}
  }

  canvas{
    position:absolute;
    inset:0;
    width:100%;
    height:100%;
    z-index:-1;
  }

  @media(max-width:480px){
    .love-text{font-size:1.5em;}
  }
</style>
</head>
<body>
  <div class="card">
    <h1 class="title">I love you</h1>
    <p class="subtitle">Such bolna  — choose wisely 💖</p>
    <div>
      <button class="btn yes" id="yesBtn">Yes</button>
      <button class="btn no" disabled>No</button>
    </div>
    <p class="hint">*For education purpose — “No” disabled</p>
  </div>

  <div class="fullscreen" id="fullscreen">
    <canvas id="fireworks"></canvas>
    <div class="love-text">💖 I love you too baby 😘😘😘 💖</div>
  </div>

<script>
const yesBtn=document.getElementById('yesBtn');
const fullscreen=document.getElementById('fullscreen');
const canvas=document.getElementById('fireworks');
const ctx=canvas.getContext('2d');
let particles=[];

function resize(){
  canvas.width=window.innerWidth;
  canvas.height=window.innerHeight;
}
window.addEventListener('resize',resize);
resize();

function random(min,max){return Math.random()*(max-min)+min;}

function createFirework(x,y,color){
  for(let i=0;i<60;i++){
    particles.push({
      x:x,
      y:y,
      color:color,
      radius:random(2,4),
      angle:Math.random()*2*Math.PI,
      speed:random(2,6),
      alpha:1
    });
  }
}

function animate(){
  ctx.fillStyle="rgba(0,0,0,0.2)";
  ctx.fillRect(0,0,canvas.width,canvas.height);
  particles.forEach((p,i)=>{
    p.x+=Math.cos(p.angle)*p.speed;
    p.y+=Math.sin(p.angle)*p.speed;
    p.alpha-=0.015;
    ctx.globalAlpha=p.alpha;
    ctx.fillStyle=p.color;
    ctx.beginPath();
    ctx.arc(p.x,p.y,p.radius,0,2*Math.PI);
    ctx.fill();
    if(p.alpha<=0) particles.splice(i,1);
  });
  requestAnimationFrame(animate);
}

yesBtn.addEventListener('click',()=>{
  fullscreen.classList.add('show');

  // Fireworks from 4 directions
  createFirework(canvas.width/2,canvas.height/2,'#ff6b8a');
  createFirework(canvas.width/2,canvas.height,'#7c3aed');
  createFirework(0,canvas.height/2,'#ff3f81');
  createFirework(canvas.width,canvas.height/2,'#ffb347');
  createFirework(canvas.width/2,0,'#8a2be2');

  animate();
});
</script>
</body>
</html>
