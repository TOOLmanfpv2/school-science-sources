<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Casino Hub —- Roulette</title>
<style>
  :root{
    --bg:#0b0b0d;
    --panel:#0f1113;
    --accent:#e6b800;
    --muted:#9aa0a6;
    --green:#2ecc71;
    --red:#e74c3c;
    --glass: rgba(255,255,255,0.03);
  }
  html,body{height:100%;margin:0;background:linear-gradient(180deg,#050506 0%, #0b0b0d 100%);color:#fff;font-family:Inter,Segoe UI,Arial,sans-serif}
  .container{max-width:1100px;margin:28px auto;padding:20px}
  h1{margin:6px 0 12px;font-weight:600}
  p{color:var(--muted);margin:0 0 18px}

  /* Pages */
  .page{display:none;opacity:0;transform:translateY(6px);transition:opacity .35s ease,transform .35s ease}
  .page.show{display:block;opacity:1;transform:none}

  /* Main menu */
  .menu-grid{display:flex;flex-wrap:wrap;gap:20px;justify-content:center;margin-top:18px}
  .game-card{width:260px;height:260px;border-radius:14px;overflow:hidden;cursor:pointer;border:2px solid rgba(255,255,255,0.06);background:var(--glass);box-shadow:0 6px 18px rgba(0,0,0,0.6);transition:transform .18s ease,box-shadow .18s ease}
  .game-card:hover{transform:translateY(-6px) scale(1.02);box-shadow:0 12px 30px rgba(0,0,0,0.7)}
  .game-card img{width:100%;height:100%;object-fit:cover;display:block}
  .game-card .label{position:absolute;margin-top:-48px;margin-left:12px;background:linear-gradient(90deg,rgba(0,0,0,0.45),rgba(0,0,0,0.15));padding:8px 12px;border-radius:8px;font-weight:600;color:#fff}

  /* Roulette layout */
  .roulette-wrap{display:flex;gap:24px;flex-wrap:wrap;align-items:flex-start;justify-content:center;margin-top:18px}
  .wheel-panel{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:18px;border-radius:12px;border:1px solid rgba(255,255,255,0.04);box-shadow:0 8px 30px rgba(0,0,0,0.6)}
  .wheel-stage{width:420px;height:420px;display:flex;align-items:center;justify-content:center;position:relative}
  .wheel-svg{width:380px;height:380px;transform-origin:center center;transition:transform 4s cubic-bezier(.2,.9,.2,1)}
  .ball{position:absolute;width:18px;height:18px;border-radius:50%;background:#fff;border:3px solid #ddd;box-shadow:0 4px 10px rgba(0,0,0,0.6);transform-origin:center center;transition:transform 4s cubic-bezier(.2,.9,.2,1)}
  .wheel-pointer{position:absolute;top:12px;left:50%;transform:translateX(-50%);width:6px;height:36px;background:linear-gradient(180deg,#fff,#ddd);border-radius:3px;box-shadow:0 2px 6px rgba(0,0,0,0.6)}
  .wheel-center{position:absolute;width:48px;height:48px;border-radius:50%;background:linear-gradient(180deg,#222,#111);border:3px solid rgba(255,255,255,0.06);display:flex;align-items:center;justify-content:center;font-weight:700}

  /* Controls */
  .controls{width:360px;padding:18px;border-radius:12px}
  .balance{font-size:20px;font-weight:700;margin-bottom:8px}
  .result{min-height:36px;color:var(--muted);margin-bottom:12px}
  .chips{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:12px}
  .chip{width:56px;height:36px;border-radius:8px;background:linear-gradient(180deg,#fff,#ddd);color:#111;display:flex;align-items:center;justify-content:center;font-weight:700;cursor:pointer;border:2px solid rgba(0,0,0,0.12)} 
  .chip.active{outline:3px solid rgba(230,184,0,0.18);transform:translateY(-4px)}
  .bets{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;margin-bottom:12px}
  .bet{padding:10px;border-radius:8px;background:rgba(255,255,255,0.03);cursor:pointer;border:1px solid rgba(255,255,255,0.04);text-align:center}
  .bet.active{background:linear-gradient(90deg, rgba(230,184,0,0.12), rgba(230,184,0,0.06));border-color:rgba(230,184,0,0.18)}
  .btn-row{display:flex;gap:10px;align-items:center}
  button.primary{background:linear-gradient(90deg,var(--accent),#ffcc33);border:none;padding:10px 16px;border-radius:8px;font-weight:700;cursor:pointer}
  button.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:10px 12px;border-radius:8px;color:var(--muted);cursor:pointer}

  /* Responsive */
  @media (max-width:980px){
    .wheel-stage{width:320px;height:320px}
    .wheel-svg{width:300px;height:300px}
    .wheel-panel,.controls{width:100%}
    .roulette-wrap{flex-direction:column;align-items:center}
  }
</style>
</head>
<body>
  <div id="loginScreen" style="
    position:fixed;
    top:0;
    left:0;
    width:100%;
    height:100%;
    background:#111;
    color:white;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    z-index:99999;
    font-family:Arial,sans-serif;
">
    <h1>🔒 Casino Login</h1>
    <p>Enter Password</p>

    <input
        type="password"
        id="passwordInput"
        placeholder="Password"
        style="
            padding:10px;
            font-size:18px;
            border-radius:8px;
            border:none;
            margin:10px;
        "
    >

    <button
        onclick="checkPassword()"
        style="
            padding:10px 20px;
            font-size:18px;
            cursor:pointer;
            border:none;
            border-radius:8px;
            background:gold;
        "
    >
        Enter
    </button>

    <p id="errorMessage" style="color:red;"></p>
</div>

<script>
function checkPassword() {
    const password = document.getElementById("passwordInput").value;

    if (password === "Bill 876") {
        document.getElementById("loginScreen").style.display = "none";
    } else {
        document.getElementById("errorMessage").textContent =
            "Incorrect Password";
    }
}
</script>
<div class="container">

  <!-- MAIN MENU -->
<div id="main" class="page show">
    <h1>Casino Hub</h1>
    <p>Choose a game by clicking its image.</p>

    <br><br>

    <div class="menu-grid" role="navigation" aria-label="Game selectors">

        <!-- Roulette -->
        <div class="game-card" onclick="goTo('roulette')" title="Roulette">
            <img id="img-roulette" alt="Roulette wheel">
        </div>

        <br><br>

        <!-- Poker -->
        <div class="game-card" onclick="goTo('poker')" title="Poker">
            <img id="img-poker" alt="Poker table">
        </div>

        <br><br>

        <!-- Mining Empire -->
        <!-- Mining Empire -->
<div class="game-card" onclick="goTo('mining')" title="Mining Empire">
    <img
        src="https://cdn-icons-png.flaticon.com/512/3022/3022800.png"
        alt="Mining Empire">
</div>

    </div>
</div>

  <!-- ROULETTE PAGE -->
  <div id="roulette" class="page" aria-live="polite">
    <h1>Roulette</h1>
    <p>High-fidelity roulette wheel with smooth physics and realistic ball animation.</p>

    <div class="roulette-wrap">
      <!-- Wheel panel -->
      <div class="wheel-panel" aria-hidden="false">
        <div class="wheel-stage" id="wheelStage">
          <!-- pointer -->
          <div class="wheel-pointer" aria-hidden="true"></div>

          <!-- SVG wheel (generated by JS) -->
          <svg id="wheelSvg" class="wheel-svg" viewBox="0 0 400 400" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Roulette wheel"></svg>

          <!-- ball -->
          <div id="ball" class="ball" style="transform:translate(-9px,-190px)"></div>

          <!-- center -->
          <div class="wheel-center">R</div>
        </div>
      </div>

      <!-- Controls -->
      <div class="controls wheel-panel" style="min-width:320px">
        <div class="balance">Balance: $<span id="balance">500</span></div>
        <div class="result" id="resultText">Pick a chip and a bet, then spin.</div>

        <div style="margin-bottom:8px;font-weight:700;color:var(--muted)">Chips</div>
        <div class="chips" id="chips">
          <div class="chip" data-value="5">$5</div>
          <div class="chip" data-value="10">$10</div>
          <div class="chip" data-value="25">$25</div>
          <div class="chip" data-value="50">$50</div>
          <div class="chip" data-value="100">$100</div>
        </div>

        <div style="margin-bottom:8px;font-weight:700;color:var(--muted)">Bets</div>
        <div class="bets" id="bets">
          <div class="bet" data-bet="red">Red</div>
          <div class="bet" data-bet="black">Black</div>
          <div class="bet" data-bet="even">Even</div>
          <div class="bet" data-bet="odd">Odd</div>
          <div class="bet" data-bet="low">1-18</div>
          <div class="bet" data-bet="high">19-36</div>
          <div class="bet" data-bet="dozen1">1-12</div>
          <div class="bet" data-bet="dozen2">13-24</div>
          <div class="bet" data-bet="dozen3">25-36</div>
          <div class="bet" data-bet="zero">Zero</div>
        </div>

        <div class="btn-row" style="margin-top:12px">
          <button id="spinBtn" class="primary">Spin</button>
          <button id="resetBtn" class="ghost">Reset</button>
          <button onclick="goTo('main')" class="ghost" style="margin-left:auto">Return to Menu</button>
        </div>
      </div>
    </div>
  </div>

  <!-- POKER PAGE (placeholder) -->
  <div id="poker" class="page">
    <h1>Poker</h1>
    <p>Placeholder for Poker. No game added yet.</p>
    <button onclick="goTo('main')" class="ghost">Return to Menu</button>
  </div>


</div>
 
<!-- MINING PAGE -->
<div id="mining" class="page">

<div id="difficultyMenu">

<h2>Select Difficulty</h2>

<button onclick="setDifficulty('easy')">
Easy
</button>

<button onclick="setDifficulty('normal')">
Normal
</button>

<button onclick="setDifficulty('hard')">
Hard
</button>

</div>

<h1>⛏️ Mining Empire</h1>
 
<h2>Money: $<span id="money">0</span></h2>
 
<h2>Ore: <span id="ore">0</span></h2>

<div class="stat-card">

<h2>📈 Market Price</h2>

<div id="marketPrice">
1.00x
</div>

<div id="marketStatus">
Stable
</div>

</div>
 
<h2>Level: <span id="level">1</span></h2>
 
<h3 id="pickaxeName">Wood Pickaxe</h3>
 
<button onclick="mineOre()">⛏️ Mine Ore</button>
function mineOre(){

totalClicks++;
 
<button onclick="sellOre()">💰 Sell Ore</button>
 
<button onclick="upgradePickaxe()">⬆ Upgrade Pickaxe</button>
 
<button onclick="buyAutoMiner()">🤖 Auto Miner</button>
 
<br><br>
 
<div>
Auto Miners:
<span id="autoMiners">0</span>
</div>
 
<div>
Mining Power:
<span id="power">1</span>
</div>
 
<div id="status">
Start Mining!
</div>
<br>

<div>
Total Ore Mined:
<span id="totalOre">0</span>
</div>

<div>
Total Clicks:
<span id="totalClicks">0</span>
</div>
 
<br><br>
 
<button onclick="goTo('main')">
Return to Menu
</button>
 
</div>
</div>
 
<script> 
/* -------------------------
   Page navigationm
   ------------------------- */
function goTo(pageId){
  const pages = [
    "main",
    "roulette",
    "poker",
    "mining"
];
  pages.forEach(id=>{
    const el = document.getElementById(id);
    el.classList.remove('show');
  });
  // small delay to allow CSS transitions
  setTimeout(()=> document.getElementById(pageId).classList.add('show'), 10);
}

/* -------------------------
   Insert fetched images into main menu
   (Image RefIds were fetched earlier; the runtime returned two image refs.
    We'll map them into data URLs or direct URLs provided by the image service.
    If the image service provides direct URLs, replace the src below accordingly.)
   ------------------------- */

/* The assistant fetched two images. The platform returned image references.
   We'll attempt to use the platform-provided imageRef URLs if available via
   the global `__templateImageRefs` object. If not present, fall back to safe
   Wikimedia images. */

(function setMenuImages(){
  const rouletteImg = document.getElementById('img-roulette');
  const pokerImg = document.getElementById('img-poker');

  // Try to use platform-provided refs (these variables are injected by the environment that returned images).
  // If not available, use fallback public images.
  const refs = window.__templateImageRefs || null;

  if(refs && refs.length >= 2){
    rouletteImg.src = refs[0].url || refs[0].thumb || refs[0].ref || '';
    pokerImg.src = refs[1].url || refs[1].thumb || refs[1].ref || '';
  } else {
    // Fallback images (public domain / Wikimedia)
    rouletteImg.src = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRaMHizBM3qYvqhMb16evkSxN0cooFfZbmHmNkNR0ivbA&s=10";
    pokerImg.src = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTKPKGyAZwKQLbmuvEkcWGyRPI51NtJ7RW4UJiKbUmg5w&s=10";
  }
})();

/* -------------------------
   Full Roulette Implementation
   - European wheel (single zero)
   - Smooth spin with easing
   - Ball animation around rim
   - Betting logic for common bets
   ------------------------- */

(function(){
  // Wheel numbers in European order (clockwise)
  const numbers = [0,32,15,19,4,21,2,25,17,34,6,27,13,36,11,30,8,23,10,5,24,16,33,1,20,14,31,9,22,18,29,7,28,12,35,3,26];
  const redSet = new Set([32,19,21,25,34,27,36,30,23,5,16,1,14,9,18,7,12,3]);

  // DOM
  const wheelSvg = document.getElementById('wheelSvg');
  const ballEl = document.getElementById('ball');
  const spinBtn = document.getElementById('spinBtn');
  const resetBtn = document.getElementById('resetBtn');
  const resultText = document.getElementById('resultText');
  const chips = Array.from(document.querySelectorAll('.chip'));
  const bets = Array.from(document.querySelectorAll('.bet'));
  const balanceEl = document.getElementById('balance');

  // State
  let balance = 500;
  let selectedChip = null;
  let selectedBet = null;
  let wheelRotation = 0; // degrees
  let ballRotation = 0; // degrees (around center)
  let spinning = false;

  balanceEl.textContent = balance;

  // Build wheel SVG slices and labels
  function buildWheel(){
    const cx = 200, cy = 200, rOuter = 180, rInner = 60;
    const sliceAngle = 360 / numbers.length;
    wheelSvg.innerHTML = ''; // clear

    // Outer circle background
    const bg = document.createElementNS('http://www.w3.org/2000/svg','circle');
    bg.setAttribute('cx',cx); bg.setAttribute('cy',cy); bg.setAttribute('r',rOuter);
    bg.setAttribute('fill','#0b0b0d');
    wheelSvg.appendChild(bg);

    // Slices
    numbers.forEach((num,i)=>{
      const startAngle = (i * sliceAngle) - (sliceAngle/2);
      const endAngle = startAngle + sliceAngle;
      const large = sliceAngle > 180 ? 1 : 0;

      const x1 = cx + rOuter * Math.cos(startAngle * Math.PI/180);
      const y1 = cy + rOuter * Math.sin(startAngle * Math.PI/180);
      const x2 = cx + rOuter * Math.cos(endAngle * Math.PI/180);
      const y2 = cy + rOuter * Math.sin(endAngle * Math.PI/180);

      const path = document.createElementNS('http://www.w3.org/2000/svg','path');
      const color = (num === 0) ? '#0b7a4a' : (redSet.has(num) ? '#b71c1c' : '#111111');
      const d = `M ${cx} ${cy} L ${x1} ${y1} A ${rOuter} ${rOuter} 0 ${large} 1 ${x2} ${y2} Z`;
      path.setAttribute('d',d);
      path.setAttribute('fill',color);
      path.setAttribute('stroke','rgba(255,255,255,0.03)');
      path.setAttribute('data-num',String(num));
      wheelSvg.appendChild(path);

      // Label
      const labelAngle = (startAngle + endAngle) / 2;
      const lx = cx + (rOuter - 36) * Math.cos(labelAngle * Math.PI/180);
      const ly = cy + (rOuter - 36) * Math.sin(labelAngle * Math.PI/180);

      const text = document.createElementNS('http://www.w3.org/2000/svg','text');
      text.setAttribute('x', lx);
      text.setAttribute('y', ly);
      text.setAttribute('fill', (num===0)?'#e6ffea':(redSet.has(num)?'#ffe6e6':'#fff'));
      text.setAttribute('font-size','14');
      text.setAttribute('font-weight','700');
      text.setAttribute('text-anchor','middle');
      text.setAttribute('dominant-baseline','middle');
      text.setAttribute('transform', `rotate(${labelAngle} ${lx} ${ly})`);
      text.textContent = String(num);
      wheelSvg.appendChild(text);
    });

    // Inner circle
    const inner = document.createElementNS('http://www.w3.org/2000/svg','circle');
    inner.setAttribute('cx',cx); inner.setAttribute('cy',cy); inner.setAttribute('r',rInner);
    inner.setAttribute('fill','#0f1113');
    inner.setAttribute('stroke','rgba(255,255,255,0.03)');
    wheelSvg.appendChild(inner);
  }

  buildWheel();

  // Utility: normalize degrees to [0,360)
  function normDeg(d){ return ((d % 360) + 360) % 360; }

  // Place ball at angle (degrees) around rim
  function setBallAngle(deg, instant=false){
    ballRotation = deg;
    const radius = 190;
    const rad = deg * Math.PI/180;
    const x = Math.round(200 + radius * Math.cos(rad));
    const y = Math.round(200 + radius * Math.sin(rad));
    // position relative to wheelStage center; ball element is absolutely positioned
    const stage = document.getElementById('wheelStage');
    const rect = stage.getBoundingClientRect();
    // Use transform to animate
    if(instant){
      ballEl.style.transition = 'none';
    } else {
      ballEl.style.transition = 'transform 4s cubic-bezier(.2,.9,.2,1)';
    }
    // translate to center offset
    const cx = rect.width/2;
    const cy = rect.height/2;
    const tx = x - 9 - 200; // -9 to center the 18px ball
    const ty = y - 9 - 200;
    ballEl.style.transform = `translate(${tx}px, ${ty}px)`;
    if(instant) void ballEl.offsetWidth;
    if(instant) ballEl.style.transition = '';
  }

  // Rotate wheel to a given rotation (deg)
  function setWheelRotation(deg, duration=4000){
    wheelRotation = deg;
    wheelSvg.style.transition = `transform ${duration}ms cubic-bezier(.2,.9,.2,1)`;
    wheelSvg.style.transform = `rotate(${deg}deg)`;
  }

  // Map a wheel angle to the landed number (taking into account wheel orientation)
  function angleToNumber(angle){
    // angle is wheel rotation degrees (positive clockwise)
    // We need to find which slice is at the pointer (top)
    // The pointer is at 0 degrees (top). The wheel rotation rotates the wheel.
    // Compute the absolute angle at pointer: pointerAngle = -angle (because wheel rotated)
    const pointerAngle = normDeg(-angle + 90); // +90 to align our slice math (we used center at 0 deg at 3 o'clock)
    const sliceAngle = 360 / numbers.length;
    // Determine index by mapping pointerAngle to slice index
    // Our slices were placed with center at 0 deg at 0 index offset; we used startAngle = i*sliceAngle - sliceAngle/2
    // Simpler: compute index = Math.floor((pointerAngle + sliceAngle/2) / sliceAngle) mod length
    const idx = Math.floor((pointerAngle + sliceAngle/2) / sliceAngle) % numbers.length;
    return numbers[(idx + numbers.length) % numbers.length];
  }

  // Chip selection
  chips.forEach(c=>{
    c.addEventListener('click', ()=>{
      chips.forEach(x=>x.classList.remove('active'));
      c.classList.add('active');
      selectedChip = Number(c.dataset.value);
    });
  });

  // Bet selection
  bets.forEach(b=>{
    b.addEventListener('click', ()=>{
      bets.forEach(x=>x.classList.remove('active'));
      b.classList.add('active');
      selectedBet = b.dataset.bet;
    });
  });

  // Spin logic
  spinBtn.addEventListener('click', ()=>{
    if(spinning) return;
    if(!selectedChip || !selectedBet){
      resultText.textContent = 'Select a chip and a bet first.';
      return;
    }
    if(selectedChip > balance){
      resultText.textContent = 'Not enough balance.';
      return;
    }

    spinning = true;
    spinBtn.disabled = true;
    resultText.textContent = 'Spinning...';

    // Choose random target number
    const targetIndex = Math.floor(Math.random() * numbers.length);
    const targetNumber = numbers[targetIndex];

    // Compute angles
    const sliceAngle = 360 / numbers.length;
    // We want the wheel to stop so that targetNumber aligns under the pointer.
    // Determine the angle of the slice center for targetIndex (in our SVG coordinate system)
    // Our labels were placed at angle = (startAngle+endAngle)/2 where startAngle = i*sliceAngle - sliceAngle/2
    // So center angle for index i is i*sliceAngle
    const targetSliceAngle = targetIndex * sliceAngle;

    // Add randomness to ball final offset so ball lands near the number but not perfectly deterministic
    const extraWheelTurns = Math.floor(Math.random()*3) + 5; // 5-7 turns
    const extraBallTurns = Math.floor(Math.random()*6) + 8; // 8-13 turns

    // Wheel final rotation (we rotate wheel so that targetSliceAngle ends at pointer)
    // Because wheel rotation is applied to the wheel element, to bring slice center to pointer (top),
    // we rotate wheel by -(targetSliceAngle) plus extra full turns.
    const wheelFinal = wheelRotation + (extraWheelTurns * 360) - targetSliceAngle + (Math.random()*8 - 4); // small jitter

    // Ball final rotation: ball goes around rim; we want it to end slightly offset from the slice center
    const ballFinal = ballRotation + (extraBallTurns * 360) + targetSliceAngle + (Math.random()*sliceAngle - sliceAngle/2);

    // Duration
    const duration = 4200 + Math.floor(Math.random()*800); // 4.2s - 5.0s

    // Animate wheel and ball
    setWheelRotation(wheelFinal, duration);
    // For ball, we animate by stepping its angle over time using requestAnimationFrame for a more natural feel
    animateBallTo(ballFinal, duration);

    // After animation ends, compute result
    setTimeout(()=>{
      // Normalize final wheel rotation
      wheelRotation = normDeg(wheelFinal);
      ballRotation = normDeg(ballFinal);

      const landedNumber = targetNumber; // we selected targetNumber earlier
      const color = (landedNumber === 0) ? 'green' : (redSet.has(landedNumber) ? 'red' : 'black');

      // Determine win
      const win = (()=>{
        if(selectedBet === 'zero') return landedNumber === 0;
        if(selectedBet === 'red') return redSet.has(landedNumber);
        if(selectedBet === 'black') return landedNumber !== 0 && !redSet.has(landedNumber);
        if(selectedBet === 'even') return landedNumber !== 0 && landedNumber % 2 === 0;
        if(selectedBet === 'odd') return landedNumber % 2 === 1;
        if(selectedBet === 'low') return landedNumber >=1 && landedNumber <=18;
        if(selectedBet === 'high') return landedNumber >=19 && landedNumber <=36;
        if(selectedBet === 'dozen1') return landedNumber >=1 && landedNumber <=12;
        if(selectedBet === 'dozen2') return landedNumber >=13 && landedNumber <=24;
        if(selectedBet === 'dozen3') return landedNumber >=25 && landedNumber <=36;
        return false;
      })();

      const multiplier = (selectedBet === 'zero') ? 36 :
                         (['red','black','even','odd','low','high'].includes(selectedBet)) ? 2 :
                         (selectedBet && selectedBet.startsWith('dozen')) ? 3 : 0;

      let payout = 0;
      if(win){
        payout = selectedChip * multiplier;
        balance += (payout - selectedChip);
      } else {
        balance -= selectedChip;
      }
      balanceEl.textContent = balance;
      resultText.textContent = `Result: ${landedNumber} (${color}) — You ${win ? 'WIN' : 'LOSE'} ${win ? '$'+payout : '$'+selectedChip}`;

      // Reset UI
      spinning = false;
      spinBtn.disabled = false;
    }, duration + 60);
  });

  // Reset
  resetBtn.addEventListener('click', ()=>{
    balance = 500;
    balanceEl.textContent = balance;
    resultText.textContent = 'Pick a chip and a bet, then spin.';
    selectedChip = null;
    selectedBet = null;
    chips.forEach(c=>c.classList.remove('active'));
    bets.forEach(b=>b.classList.remove('active'));
    // Reset wheel and ball instantly
    setWheelRotation(0, 600);
    setBallAngle(-90, true); // place ball at top-left initial
  });

  // Ball animation helper: animate ball angle smoothly to target over duration
  function animateBallTo(targetDeg, duration){
    const start = performance.now();
    const from = ballRotation;
    const delta = targetDeg - from;
    // Use easing that slows down near the end
    function easeOutCubic(t){ return 1 - Math.pow(1 - t, 3); }
    function frame(now){
      const t = Math.min(1, (now - start) / duration);
      const eased = easeOutCubic(t);
      const current = from + delta * eased;
      setBallAngle(current, true); // use instant=false but we manage transitions via transform directly
      if(t < 1) requestAnimationFrame(frame);
    }
    requestAnimationFrame(frame);
  }

  // Initial placement
  setWheelRotation(0, 0);
  setBallAngle(-90, true); // ball at top-left

  // Accessibility: keyboard shortcuts
  document.addEventListener('keydown', (e)=>{
    if(e.key === ' '){ // space to spin
      e.preventDefault();
      spinBtn.click();
    }
    if(e.key === 'r'){ resetBtn.click(); }
  });

})();
</script>
<script>

let money = 100;
let ore = 0;
let level = 1;

let power = 0;

let autoMiners = 0;

let pickaxeLevel = 0;

let marketMultiplier = 1.;
let marketTrend = "Stable";
let billMultiplier = 1;

let totalOre = 0;
let totalClicks = 0;

const pickaxes = [
"Wood Pickaxe",
"Stone Pickaxe",
"Copper Pickaxe",
"Iron Pickaxe",
"Steel Pickaxe",
"Gold Pickaxe",
"Diamond Pickaxe",
"Emerald Pickaxe",
"Netherite Pickaxe",
"Titanium Pickaxe",
"Mythic Pickaxe"
];

const pickaxeCosts = [
25,
100,
300,
750,
1500,
5000,
15000,
50000,
150000,
500000
];

function updateMiningUI(){

document.getElementById("money").textContent =
money.toLocaleString();

document.getElementById("ore").textContent =
ore.toLocaleString();

document.getElementById("level").textContent =
level;

document.getElementById("autoMiners").textContent =
autoMiners;

document.getElementById("totalOre").textContent =
totalOre;

document.getElementById("totalClicks").textContent =
totalClicks;

document.getElementById("pickaxeName").textContent =
pickaxes[pickaxeLevel];
if(money < 0){

document.getElementById("status")
.textContent =
"💀 BANKRUPT!";

money = 0;

power = 0;

autoMiners = 0;
}
saveGame();

}

function setDifficulty(mode){

if(mode === "easy"){

money = 250;
billMultiplier = 0.5;

}

if(mode === "normal"){

money = 100;
billMultiplier = 1;

}

if(mode === "hard"){

money = 25;
billMultiplier = 2;

}

updateMiningUI();

document.getElementById("difficultyMenu")
.style.display =
"none";
}


function mineOre(){

let gained = power;

if(Math.random() < 0.10){

gained *= 3;

document.getElementById("status").textContent =
"💥 CRITICAL HIT x3!";
}
else{

document.getElementById("status").textContent =
"+" + gained + " Ore";
}

ore += gained;
totalOre += gained;

let neededXP =
Math.floor(500 * Math.pow(level,1.7));

if(ore >= neededXP){

level++;

power++;

document.getElementById("status").textContent =
"LEVEL UP!";
}

updateMiningUI();
}

function sellOre(){

money += Math.floor(
ore * marketMultiplier
);


ore = 0;

document.getElementById("status").textContent =
"Sold Ore";

updateMiningUI();
}

function upgradePickaxe(){

if(pickaxeLevel >= pickaxeCosts.length){

document.getElementById("status").textContent =
"MAX PICKAXE";

return;
}

let cost =
pickaxeCosts[pickaxeLevel];

if(money >= cost){

money -= cost;

pickaxeLevel++;

power += 2;

document.getElementById("status").textContent =
"Pickaxe Upgraded!";
}
else{

document.getElementById("status").textContent =
"Need $" + cost;
}

updateMiningUI();
}

function buyAutoMiner(){

let cost =
Math.floor(100 * Math.pow(1.8, autoMiners));

if(money >= cost){

money -= cost;

autoMiners++;

document.getElementById("status").textContent =
"Auto Miner Purchased";
}
else{

document.getElementById("status").textContent =
"Need $" + cost;
}

updateMiningUI();
}

setInterval(function(){

ore += autoMiners;

updateMiningUI();

},1000);

function saveGame(){

localStorage.setItem("money",money);

localStorage.setItem("ore",ore);

localStorage.setItem("level",level);

localStorage.setItem("power",power);

localStorage.setItem("autoMiners",autoMiners);

localStorage.setItem("pickaxeLevel",pickaxeLevel);
localStorage.setItem("totalOre",totalOre);
localStorage.setItem("totalClicks",totalClicks);

}

function loadGame(){

money =
parseInt(localStorage.getItem("money")) || 0;

ore =
parseInt(localStorage.getItem("ore")) || 0;

level =
parseInt(localStorage.getItem("level")) || 1;

power =
parseInt(localStorage.getItem("power")) || 1;

autoMiners =
parseInt(localStorage.getItem("autoMiners")) || 0;

pickaxeLevel =
parseInt(localStorage.getItem("pickaxeLevel")) || 0;

totalOre =
parseInt(localStorage.getItem("totalOre")) || 0;

totalClicks =
parseInt(localStorage.getItem("totalClicks")) || 0;
updateMiningUI();

}
// MARKET + BILL SYSTEM

setInterval(() => {

    marketMultiplier =
    parseFloat((0.5 + Math.random() * 2).toFixed(2));

    if (marketMultiplier < 0.8){
        marketTrend = "📉 Terrible Time To Sell";
    }
    else if (marketMultiplier < 1){
        marketTrend = "⬇ Low";
    }
    else if (marketMultiplier < 1.5){
        marketTrend = "➡ Stable";
    }
    else{
        marketTrend = "📈 GREAT TIME TO SELL";
    }

    document.getElementById("marketPrice").textContent =
    marketMultiplier + "x";

    document.getElementById("marketStatus").textContent =
    marketTrend;

},15000);

setInterval(() => {

    let bill =
    Math.floor(
    (25 + level * 10)
    * billMultiplier
    );

    money -= bill;

    document.getElementById("status").textContent =
    "💸 Bills Paid: $" + bill;

    if(money < 0){

        money = 0;

        power = 0;

        autoMiners = 0;

        document.getElementById("status").textContent =
        "💀 YOU WENT BANKRUPT!";
    }

    updateMiningUI();

},60000);
loadGame();

</script>
</body>