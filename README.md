<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>💝 A Gift For You</title>
<link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --pink: #ff85b3;
    --pink-light: #ffd6e8;
    --pink-deep: #e8427a;
    --lavender: #c9a8e8;
    --cream: #fff5f9;
    --gold: #ffd700;
    --white: #ffffff;
  }

  body {
    font-family: 'Nunito', sans-serif;
    background: var(--cream);
    overflow: hidden;
    height: 100vh;
    width: 100vw;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  /* ===== BACKGROUND ===== */
  .bg {
    position: fixed;
    inset: 0;
    background: linear-gradient(135deg, #ffe0f0 0%, #f8d7f0 40%, #dce8ff 100%);
    z-index: 0;
  }
  .bg::before {
    content: '';
    position: absolute;
    inset: 0;
    background-image:
      radial-gradient(circle at 20% 20%, rgba(255,133,179,0.25) 0%, transparent 40%),
      radial-gradient(circle at 80% 80%, rgba(201,168,232,0.3) 0%, transparent 40%),
      radial-gradient(circle at 60% 10%, rgba(255,215,0,0.15) 0%, transparent 30%);
  }

  /* floating stars */
  .stars {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 1;
    overflow: hidden;
  }
  .star {
    position: absolute;
    font-size: 1.2rem;
    animation: floatStar linear infinite;
    opacity: 0.7;
  }
  @keyframes floatStar {
    0%   { transform: translateY(110vh) rotate(0deg); opacity: 0; }
    10%  { opacity: 0.7; }
    90%  { opacity: 0.7; }
    100% { transform: translateY(-10vh) rotate(720deg); opacity: 0; }
  }

  /* ===== SLIDE CONTAINER ===== */
  .slide-container {
    position: relative;
    z-index: 10;
    width: min(480px, 95vw);
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .slide {
    display: none;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    animation: slideIn 0.7s cubic-bezier(0.34, 1.56, 0.64, 1) forwards;
    width: 100%;
  }
  .slide.active { display: flex; }

  @keyframes slideIn {
    from { opacity: 0; transform: scale(0.7) translateY(40px); }
    to   { opacity: 1; transform: scale(1) translateY(0); }
  }
  @keyframes slideOut {
    from { opacity: 1; transform: scale(1); }
    to   { opacity: 0; transform: scale(0.8) translateY(-30px); }
  }

  /* ===== CARD ===== */
  .card {
    background: rgba(255,255,255,0.85);
    backdrop-filter: blur(18px);
    border-radius: 32px;
    padding: 40px 36px;
    box-shadow:
      0 8px 40px rgba(232,66,122,0.18),
      0 2px 12px rgba(201,168,232,0.25),
      inset 0 1px 0 rgba(255,255,255,0.9);
    border: 2.5px solid rgba(255,133,179,0.35);
    text-align: center;
    width: 100%;
    position: relative;
    overflow: hidden;
  }
  .card::before {
    content: '';
    position: absolute;
    top: -60px; right: -60px;
    width: 180px; height: 180px;
    background: radial-gradient(circle, rgba(255,133,179,0.2), transparent 70%);
    border-radius: 50%;
    pointer-events: none;
  }

  /* ===== SLIDE 1 – RABBIT ===== */
  .rabbit-wrap {
    position: relative;
    margin-bottom: 18px;
  }
  .rabbit {
    font-size: 7rem;
    display: block;
    animation: rabbitBounce 1.4s ease-in-out infinite;
    filter: drop-shadow(0 6px 18px rgba(255,133,179,0.4));
    line-height: 1;
  }
  @keyframes rabbitBounce {
    0%,100% { transform: translateY(0) rotate(-4deg); }
    50%      { transform: translateY(-18px) rotate(4deg); }
  }
  .bow {
    position: absolute;
    top: -12px; right: -8px;
    font-size: 2.2rem;
    animation: spin 3s ease-in-out infinite;
  }
  @keyframes spin {
    0%,100% { transform: rotate(-15deg) scale(1); }
    50%      { transform: rotate(15deg) scale(1.15); }
  }

  .hello-text {
    font-family: 'Pacifico', cursive;
    font-size: 2.4rem;
    background: linear-gradient(135deg, #e8427a, #c9a8e8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 10px;
    text-shadow: none;
  }
  .sub-text {
    font-size: 1rem;
    color: #c06090;
    font-weight: 600;
    letter-spacing: 1px;
  }
  .hearts-row {
    font-size: 1.6rem;
    margin-top: 14px;
    animation: heartPulse 1s ease-in-out infinite alternate;
  }
  @keyframes heartPulse {
    from { transform: scale(1); }
    to   { transform: scale(1.15); }
  }

  /* ===== SLIDE 2/3 – LOVE MESSAGES ===== */
  .love-icon {
    font-size: 5rem;
    margin-bottom: 16px;
    display: block;
    animation: lovePulse 1.2s ease-in-out infinite;
  }
  @keyframes lovePulse {
    0%,100% { transform: scale(1); filter: drop-shadow(0 0 0px rgba(232,66,122,0)); }
    50%      { transform: scale(1.18); filter: drop-shadow(0 0 20px rgba(232,66,122,0.6)); }
  }

  .love-title {
    font-family: 'Pacifico', cursive;
    font-size: 1.9rem;
    background: linear-gradient(135deg, #e8427a, #ff85b3, #c9a8e8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 14px;
  }
  .love-body {
    font-size: 1.05rem;
    color: #a0527a;
    font-weight: 600;
    line-height: 1.75;
    padding: 0 8px;
  }
  .deco-line {
    width: 70px; height: 4px;
    background: linear-gradient(90deg, #ff85b3, #c9a8e8);
    border-radius: 8px;
    margin: 16px auto;
  }

  /* ===== SLIDE 4 – PROGRESS BAR ===== */
  .progress-title {
    font-family: 'Pacifico', cursive;
    font-size: 1.5rem;
    background: linear-gradient(135deg, #e8427a, #c9a8e8);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 8px;
  }
  .progress-sub {
    font-size: 0.88rem;
    color: #c06090;
    margin-bottom: 22px;
    font-weight: 700;
  }
  .progress-outer {
    width: 100%;
    height: 36px;
    background: rgba(255,133,179,0.15);
    border-radius: 50px;
    border: 2.5px solid rgba(255,133,179,0.4);
    overflow: hidden;
    cursor: pointer;
    position: relative;
    user-select: none;
    touch-action: none;
  }
  .progress-fill {
    height: 100%;
    width: 0%;
    background: linear-gradient(90deg, #ff85b3, #e8427a, #c9a8e8);
    border-radius: 50px;
    transition: width 0.1s ease;
    position: relative;
    display: flex;
    align-items: center;
    justify-content: flex-end;
  }
  .progress-fill::after {
    content: '✨';
    position: absolute;
    right: -4px;
    font-size: 1.4rem;
  }
  .progress-pct {
    font-size: 1.3rem;
    font-weight: 800;
    color: #e8427a;
    margin-top: 12px;
  }
  .progress-msg {
    min-height: 36px;
    font-size: 1rem;
    font-weight: 700;
    color: #a0527a;
    margin-top: 10px;
    animation: msgPop 0.4s cubic-bezier(0.34,1.56,0.64,1);
  }
  @keyframes msgPop {
    from { transform: scale(0.7); opacity: 0; }
    to   { transform: scale(1); opacity: 1; }
  }
  .kitty-row {
    font-size: 2rem;
    margin-top: 14px;
    letter-spacing: 6px;
  }

  /* ===== SLIDE 5 – FINAL ===== */
  .final-emoji {
    font-size: 5.5rem;
    display: block;
    animation: finalSpin 2.5s ease-in-out infinite;
  }
  @keyframes finalSpin {
    0%,100% { transform: rotate(-8deg) scale(1); }
    50%      { transform: rotate(8deg) scale(1.1); }
  }
  .final-title {
    font-family: 'Pacifico', cursive;
    font-size: 2rem;
    background: linear-gradient(135deg, #e8427a, #c9a8e8, #ffd700);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin: 18px 0 12px;
  }
  .final-msg {
    font-size: 1rem;
    color: #a0527a;
    font-weight: 700;
    line-height: 1.8;
  }
  .confetti-row {
    font-size: 2rem;
    margin-top: 18px;
    animation: confettiDance 1s ease-in-out infinite alternate;
    letter-spacing: 4px;
  }
  @keyframes confettiDance {
    from { transform: translateY(0); }
    to   { transform: translateY(-10px); }
  }

  /* ===== BUTTON ===== */
  .btn {
    margin-top: 28px;
    padding: 14px 44px;
    background: linear-gradient(135deg, #ff85b3, #e8427a);
    color: white;
    font-family: 'Nunito', sans-serif;
    font-size: 1.05rem;
    font-weight: 800;
    border: none;
    border-radius: 50px;
    cursor: pointer;
    box-shadow: 0 6px 24px rgba(232,66,122,0.4);
    transition: transform 0.2s, box-shadow 0.2s;
    letter-spacing: 0.5px;
  }
  .btn:hover { transform: translateY(-3px); box-shadow: 0 10px 30px rgba(232,66,122,0.5); }
  .btn:active { transform: scale(0.96); }

  /* ===== STEP DOTS ===== */
  .dots {
    display: flex;
    gap: 10px;
    margin-top: 24px;
  }
  .dot {
    width: 10px; height: 10px;
    border-radius: 50%;
    background: rgba(255,133,179,0.35);
    transition: all 0.3s;
  }
  .dot.on {
    background: linear-gradient(135deg, #ff85b3, #e8427a);
    transform: scale(1.3);
    box-shadow: 0 0 8px rgba(232,66,122,0.5);
  }

  /* ===== SPARKLE BURST on progress complete ===== */
  .burst {
    position: fixed;
    pointer-events: none;
    z-index: 999;
    font-size: 2rem;
    animation: burstFly 1.2s ease-out forwards;
  }
  @keyframes burstFly {
    0%   { opacity: 1; transform: translate(0,0) scale(0.5); }
    100% { opacity: 0; transform: translate(var(--tx), var(--ty)) scale(1.5); }
  }
</style>
</head>
<body>

<div class="bg"></div>
<div class="stars" id="stars"></div>

<div class="slide-container">

  <!-- SLIDE 1: RABBIT WELCOME -->
  <div class="slide active" id="s1">
    <div class="card">
      <div class="rabbit-wrap">
        <span class="rabbit">🐰</span>
        <span class="bow">🎀</span>
      </div>
      <div class="hello-text">Hello Sweetie!</div>
      <div class="sub-text">✨ I have something special for you ✨</div>
      <div class="hearts-row">💗 💕 💗</div>
      <button class="btn" onclick="goTo(2)">Open your gift 🎁</button>
    </div>
    <div class="dots">
      <div class="dot on"></div>
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot"></div>
    </div>
  </div>

  <!-- SLIDE 2: LOVE MESSAGE 1 -->
  <div class="slide" id="s2">
    <div class="card">
      <span class="love-icon">💖</span>
      <div class="love-title">You are my everything</div>
      <div class="deco-line"></div>
      <div class="love-body">
        أحبكِ لأنكِ الشيء الجميل الذي يحدث لقلبي كل يوم،<br>
        وجودكِ يجعل أيامي أخف وأجمل دون أن تشعري،<br><br>
        <em>ولو خيّروني بين العالم كله وبينكِ،<br>لاخترتكِ أنتِ دائمًا 💝</em>
      </div>
      <div style="font-size:1.8rem; margin-top:16px;">🌸 👑 🌸</div>
      <button class="btn" onclick="goTo(3)">Next 💕</button>
    </div>
    <div class="dots">
      <div class="dot"></div>
      <div class="dot on"></div>
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot"></div>
    </div>
  </div>

  <!-- SLIDE 3: LOVE MESSAGE 2 -->
  <div class="slide" id="s3">
    <div class="card">
      <span class="love-icon">🌙</span>
      <div class="love-title">My Princess 👑</div>
      <div class="deco-line"></div>
      <div class="love-body">
        جمالكِ ليس فقط في ملامحكِ،<br>
        بل في تلك التفاصيل الصغيرة؛<br>
        في ضحكتكِ، وأسلوبكِ،<br><br>
        <em>وهدوء كلامكِ الذي يسرق القلب<br>دون استئذان 🎀</em>
      </div>
      <div style="font-size:1.8rem; margin-top:16px;">🎀 🐱 🎀</div>
      <button class="btn" onclick="goTo(4)">There's more… 💌</button>
    </div>
    <div class="dots">
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot on"></div>
      <div class="dot"></div>
      <div class="dot"></div>
      <div class="dot"></div>
    </div>
  </div>

  <!-- SLIDE 4: LOVE MESSAGE 3 -->
  <div class="slide" id="s4">
    <div class="card">
      <span class="love-icon">🌺</span>
      <div class="love-title">أخلاقكِ تاج 👑</div>
      <div class="deco-line"></div>
      <div class="love-body">
        أما أخلاقكِ وتصرفاتكِ الراقية<br>
        فهي الشيء الذي يجعلني كل يوم<br><br>
        <em>أراكِ أجمل من اليوم الذي قبله 🌸💝</em>
      </div>
      <div style="font-size:1.8rem; margin-top:16px;">💖 🌺 💖</div>
      <button class="btn" onclick="goTo(5)">وفي الأخير… 💌</button>
    </div>
    <div class="dots">
      <div class="dot"></div><div class="dot"></div><div class="dot"></div>
      <div class="dot on"></div><div class="dot"></div><div class="dot"></div>
    </div>
  </div>

  <!-- SLIDE 5: PROGRESS BAR -->
  <div class="slide" id="s5">
    <div class="card">
      <div class="progress-title">How much do I love you? 💗</div>
      <div class="progress-sub">حرّكي يدكِ لتكتشفي 👇</div>

      <div class="progress-outer" id="progressBar"
           onmousedown="startDrag(event)"
           ontouchstart="startDrag(event)">
        <div class="progress-fill" id="progressFill"></div>
      </div>

      <div class="progress-pct" id="progressPct">0%</div>
      <div class="progress-msg" id="progressMsg">اسحبي لتكتشفي 🌸</div>
      <div class="kitty-row">🐱 🎀 🐰 👑 💕</div>
    </div>
    <div class="dots">
      <div class="dot"></div><div class="dot"></div><div class="dot"></div>
      <div class="dot"></div><div class="dot on"></div><div class="dot"></div>
    </div>
  </div>

  <!-- SLIDE 6: FINAL -->
  <div class="slide" id="s6">
    <div class="card">
      <span class="final-emoji">👑</span>
      <div class="final-title">100% — بكل قلبي 💝</div>
      <div class="love-body">
        هذه الهدية الصغيرة<br>
        لا توفي بعشر ما أشعر به تجاهكِ 🌙<br><br>
        أنتِ أميرتي وحبيبتي للأبد 🎀🐰💕
      </div>
      <div class="confetti-row">🎉 🎀 💖 🎉</div>
      <button class="btn" onclick="restart()">💌 Play Again</button>
    </div>
    <div class="dots">
      <div class="dot"></div><div class="dot"></div><div class="dot"></div>
      <div class="dot"></div><div class="dot"></div><div class="dot on"></div>
    </div>
  </div>

</div>

<script>
  /* ===== FLOATING STARS ===== */
  const emojis = ['⭐','✨','💫','🌸','🎀','💕','🌙','💗'];
  const starsEl = document.getElementById('stars');
  for(let i=0;i<22;i++){
    const s = document.createElement('div');
    s.className='star';
    s.textContent = emojis[Math.floor(Math.random()*emojis.length)];
    s.style.left = Math.random()*100+'vw';
    s.style.animationDuration = (6+Math.random()*10)+'s';
    s.style.animationDelay = (Math.random()*10)+'s';
    s.style.fontSize = (0.8+Math.random()*1.2)+'rem';
    starsEl.appendChild(s);
  }

  /* ===== SLIDE NAVIGATION ===== */
  let current = 1;
  function goTo(n){
    const prev = document.getElementById('s'+current);
    prev.style.animation='slideOut 0.4s ease forwards';
    setTimeout(()=>{
      prev.classList.remove('active');
      prev.style.animation='';
      current = n;
      const next = document.getElementById('s'+n);
      next.classList.add('active');
      // update dots – each slide has its own dot row, already set in HTML
    },380);
  }
  function restart(){ goTo(1); pct=0; update(0); }

  /* ===== PROGRESS BAR ===== */
  let pct = 0, dragging = false;
  const bar = document.getElementById('progressBar');
  const fill= document.getElementById('progressFill');
  const pctEl= document.getElementById('progressPct');
  const msgEl= document.getElementById('progressMsg');

  const msgs = [
    {at:0,  text:'اسحبي لتكتشفي 🌸'},
    {at:1,  text:'zidi 7arkiha 💀'},
    {at:30, text:'thwsi n9tlk? ⚔️'},
    {at:50, text:'mazal ni nesna 😶'},
    {at:70, text:'aya omriiii mab9acv 💗'},
    {at:90, text:'nhbbbbk chfti rajlk ki ykhilk tkhyri 👑💝'},
  ];

  function update(p){
    pct = Math.max(0, Math.min(100, p));
    fill.style.width = pct+'%';
    pctEl.textContent = Math.round(pct)+'%';
    // find right message
    let m = msgs[0].text;
    for(const msg of msgs){ if(pct >= msg.at) m = msg.text; }
    if(msgEl.textContent !== m){
      msgEl.style.animation='none';
      msgEl.offsetHeight;
      msgEl.style.animation='msgPop 0.4s cubic-bezier(0.34,1.56,0.64,1)';
      msgEl.textContent = m;
    }
    if(pct >= 100){ setTimeout(()=>{ burst(); goTo(6); }, 700); }
  }

  function getPct(e){
    const rect = bar.getBoundingClientRect();
    const x = e.touches ? e.touches[0].clientX : e.clientX;
    return ((x - rect.left) / rect.width) * 100;
  }

  function startDrag(e){ dragging=true; update(getPct(e)); e.preventDefault(); }
  document.addEventListener('mousemove', e=>{ if(dragging) update(getPct(e)); });
  document.addEventListener('touchmove', e=>{ if(dragging) update(getPct(e)); }, {passive:false});
  document.addEventListener('mouseup',  ()=>dragging=false);
  document.addEventListener('touchend', ()=>dragging=false);

  /* ===== CONFETTI BURST ===== */
  function burst(){
    const cx = window.innerWidth/2, cy = window.innerHeight/2;
    ['🎉','💖','🎀','✨','👑','🌸','💕','🐱'].forEach((em,i)=>{
      const el = document.createElement('div');
      el.className='burst';
      el.textContent=em;
      el.style.left=cx+'px'; el.style.top=cy+'px';
      const angle=(i/8)*Math.PI*2;
      el.style.setProperty('--tx', Math.cos(angle)*180+'px');
      el.style.setProperty('--ty', Math.sin(angle)*180+'px');
      document.body.appendChild(el);
      setTimeout(()=>el.remove(),1300);
    });
  }
</script>
</body>
</html>
