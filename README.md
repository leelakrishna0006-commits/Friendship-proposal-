# Friendship-proposal
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Best Friend?</title>
  <style>
    :root { --bg:#070b16; --card:#0f1831; --text:#e9eefc; --muted:#a8b3d6; }
    * { box-sizing: border-box; }
    body{
      margin:0; height:100vh; overflow:hidden;
      display:grid; place-items:center;
      background:
        radial-gradient(1200px 600px at 20% 10%, #1b2a52 0%, var(--bg) 55%),
        radial-gradient(900px 500px at 80% 80%, #3a145a 0%, transparent 60%);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      color:var(--text);
      position:relative;
    }

    /* floating hearts */
    .heart {
      position:absolute;
      width:16px; height:16px;
      transform: rotate(45deg);
      opacity: 0.75;
      pointer-events:none;
      animation: floatUp linear forwards;
      filter: drop-shadow(0 6px 10px rgba(0,0,0,.35));
    }
    .heart::before, .heart::after{
      content:"";
      position:absolute;
      width:16px; height:16px;
      background: currentColor;
      border-radius: 50%;
    }
    .heart::before { left:-8px; top:0; }
    .heart::after  { left:0; top:-8px; }
    .heart { background: currentColor; }

    @keyframes floatUp {
      from { transform: translateY(0) rotate(45deg) scale(1); }
      to   { transform: translateY(-120vh) rotate(45deg) scale(1.4); opacity: 0; }
    }

    .card{
      width:min(560px, 92vw);
      background: color-mix(in srgb, var(--card) 92%, transparent);
      border:1px solid rgba(255,255,255,0.10);
      border-radius: 22px;
      padding: 28px 22px;
      box-shadow: 0 18px 60px rgba(0,0,0,0.50);
      text-align:center;
      position:relative;
      z-index: 2;
      backdrop-filter: blur(8px);
    }

    h1{ margin:0 0 10px; font-size: 28px; }
    p{ margin:0 0 18px; color:var(--muted); line-height:1.4; }

    .buttons{
      position:relative;
      height: 95px;
      margin-top: 8px;
      user-select:none;
    }

    button{
      border:0;
      padding: 12px 18px;
      border-radius: 14px;
      font-size: 16px;
      cursor:pointer;
      transition: transform 120ms ease, filter 120ms ease;
    }
    button:active{ transform: scale(.98); }

    #yesBtn{
      background: linear-gradient(135deg, #6ee7ff, #7c3aed);
      color:white;
      font-weight: 800;
      margin-right: 10px;
      box-shadow: 0 10px 24px rgba(124,58,237,.28);
    }
    #yesBtn:hover { filter: brightness(1.05); }

    #noBtn{
      background: rgba(255,255,255,0.10);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.16);
      position:absolute;
      left: 260px; top: 18px;
    }

    .msg{
      margin-top: 18px;
      font-size: 18px;
      min-height: 26px;
    }
    .email {
      margin-top: 10px;
      display:none;
      font-size: 14px;
      color: var(--muted);
    }
    .email a{
      color:#9ae6ff;
      text-decoration:none;
      border-bottom:1px dashed rgba(154,230,255,.55);
    }
    .hint{ font-size: 13px; margin-top: 8px; opacity: .88; }

    /* confetti */
    .confetti{
      position:absolute;
      width:10px; height:14px;
      top:-20px;
      opacity: .95;
      pointer-events:none;
      animation: confettiFall linear forwards;
      z-index: 3;
    }
    @keyframes confettiFall{
      to { transform: translateY(120vh) rotate(720deg); opacity: 1; }
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>Will you be my best friend 😍</h1>
    <p>Choose wisely… (or try to 😅)</p>

    <div class="buttons" id="arena">
      <button id="yesBtn">Yes ✅</button>
      <button id="noBtn" aria-label="No">No ❌</button>
    </div>

    <div class="msg" id="msg"></div>
    <div class="email" id="email">
      Official best-friend contact 💌:
      <a href="mailto:leelakrishna0006@gmail.com">leelakrishna0006@gmail.com</a>
    </div>
    <div class="hint" id="hint">Try clicking “No”… if you can 😈</div>
  </div>

  <script>
    const arena = document.getElementById("arena");
    const noBtn = document.getElementById("noBtn");
    const yesBtn = document.getElementById("yesBtn");
    const msg = document.getElementById("msg");
    const hint = document.getElementById("hint");
    const email = document.getElementById("email");

    function rand(min, max){ return Math.floor(Math.random()*(max-min+1))+min; }

    function moveNoButton(avoidX=null, avoidY=null){
      const a = arena.getBoundingClientRect();
      const b = noBtn.getBoundingClientRect();

      const maxX = Math.max(0, a.width - b.width);
      const maxY = Math.max(0, a.height - b.height);

      let x=0, y=0;
      for(let i=0;i<18;i++){
        x = rand(0, maxX);
        y = rand(0, maxY);

        if(avoidX==null || avoidY==null) break;

        const dx = (a.left + x + b.width/2) - avoidX;
        const dy = (a.top + y + b.height/2) - avoidY;

        // make it extra hard: keep it far from the pointer
        if(Math.hypot(dx,dy) > 160) break;
      }
      noBtn.style.left = x + "px";
      noBtn.style.top  = y + "px";
    }

    // Escape on approach / click attempts
    ["mouseenter","pointerenter","touchstart","mousedown","click"].forEach(evt=>{
      noBtn.addEventListener(evt, (e)=>{
        const px = e.clientX ?? (e.touches && e.touches[0]?.clientX);
        const py = e.clientY ?? (e.touches && e.touches[0]?.clientY);
        moveNoButton(px, py);
      }, { passive:true });
    });

    // Escape when near inside arena
    arena.addEventListener("pointermove", (e)=>{
      const b = noBtn.getBoundingClientRect();
      const dist = Math.hypot((b.left+b.width/2)-e.clientX, (b.top+b.height/2)-e.clientY);
      if(dist < 150) moveNoButton(e.clientX, e.clientY);
    });

    // Hearts generator (background)
    function spawnHeart(){
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.style.left = rand(0, window.innerWidth) + "px";
      heart.style.bottom = "-30px";
      heart.style.color = ["#ff6bd6","#9ae6ff","#b794ff","#ff7aa2"][rand(0,3)];
      heart.style.animationDuration = rand(6, 12) + "s";
      heart.style.opacity = (Math.random()*0.4 + 0.45).toFixed(2);
      const size = rand(10, 18);
      heart.style.width = size+"px";
      heart.style.height = size+"px";
      document.body.appendChild(heart);
      setTimeout(()=>heart.remove(), 13000);
    }
    setInterval(spawnHeart, 450);

    // Confetti burst
    function confettiBurst(){
      const colors = ["#ff6bd6","#9ae6ff","#b794ff","#ffd166","#06d6a0","#ff7aa2"];
      for(let i=0;i<120;i++){
        const c = document.createElement("div");
        c.className = "confetti";
        c.style.left = rand(0, window.innerWidth) + "px";
        c.style.background = colors[rand(0, colors.length-1)];
        c.style.width = rand(6, 12) + "px";
        c.style.height = rand(10, 18) + "px";
        c.style.animationDuration = (Math.random()*1.2 + 1.6).toFixed(2) + "s";
        c.style.transform = `translateY(0) rotate(${rand(0,360)}deg)`;
        document.body.appendChild(c);
        setTimeout(()=>c.remove(), 3500);
      }
    }

    // Yes click
    yesBtn.addEventListener("click", ()=>{
      confettiBurst();
      msg.textContent = "Thank you 😄 You have no other choice tho 😌✨";
      hint.textContent = "Best friends mode: ACTIVATED ✅";
      email.style.display = "block";
      noBtn.style.display = "none";
      yesBtn.disabled = true;
      yesBtn.textContent = "Yay! 🥳";
    });

    // initial playful placement
    moveNoButton();
  </script>
</body>
</html>
