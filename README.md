<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Giving Directions in English</title>
<style>
  :root {
    --bg: #f6f7fb;
    --card: #ffffff;
    --ink: #1f2937;
    --muted: #6b7280;
    --accent: #4f46e5;
    --accent-soft: #eef2ff;
    --green: #16a34a;
    --green-soft: #dcfce7;
    --red: #dc2626;
    --red-soft: #fee2e2;
    --amber: #d97706;
    --amber-soft: #fef3c7;
    --radius: 14px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: Inter, system-ui, -apple-system, sans-serif;
    background: var(--bg);
    color: var(--ink);
    line-height: 1.55;
    padding-bottom: 60px;
  }
  header {
    background: linear-gradient(135deg, #4f46e5, #7c3aed);
    color: #fff;
    padding: 28px 20px 22px;
    text-align: center;
  }
  header h1 { font-size: 1.6rem; margin-bottom: 4px; }
  header p { opacity: .9; font-size: .95rem; }
  .wrap { max-width: 860px; margin: 0 auto; padding: 0 16px; }

  /* Stepper */
  .stepper {
    display: flex; gap: 6px; overflow-x: auto;
    padding: 16px 4px;
    position: sticky; top: 0; background: var(--bg);
    z-index: 10;
    border-bottom: 1px solid #e5e7eb;
  }
  .step-btn {
    flex: 0 0 auto;
    border: 1.5px solid #d1d5db;
    background: #fff;
    border-radius: 999px;
    padding: 6px 14px;
    font-size: .82rem;
    cursor: pointer;
    color: var(--muted);
    font-family: inherit;
    white-space: nowrap;
  }
  .step-btn.active { background: var(--accent); color: #fff; border-color: var(--accent); font-weight: 600; }
  .step-btn.done { border-color: var(--green); color: var(--green); }
  .step-btn .num {
    display: inline-block; width: 18px; height: 18px; line-height: 18px;
    border-radius: 50%; background: var(--accent-soft); color: var(--accent);
    font-size: .7rem; margin-right: 5px; text-align: center;
  }
  .step-btn.active .num { background: rgba(255,255,255,.25); color: #fff; }
  .step-btn.done .num { background: var(--green-soft); }

  section.panel { display: none; animation: fade .25s ease; }
  section.panel.active { display: block; }
  @keyframes fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }

  .card {
    background: var(--card);
    border-radius: var(--radius);
    padding: 22px;
    margin: 18px 0;
    box-shadow: 0 1px 3px rgba(0,0,0,.07);
  }
  h2 { font-size: 1.25rem; margin-bottom: 4px; }
  .sub { color: var(--muted); font-size: .9rem; margin-bottom: 16px; }
  .badge {
    display: inline-block; font-size: .72rem; font-weight: 600;
    padding: 3px 10px; border-radius: 999px; margin-bottom: 10px;
    text-transform: uppercase; letter-spacing: .04em;
  }
  .badge.passive { background: var(--accent-soft); color: var(--accent); }
  .badge.active { background: var(--amber-soft); color: var(--amber); }
  .badge.open { background: var(--green-soft); color: var(--green); }

  /* Vocabulary cards */
  .vocab {
    border: 1.5px solid #e5e7eb; border-radius: 12px;
    padding: 16px; margin-bottom: 12px; cursor: pointer;
    transition: border-color .15s;
  }
  .vocab:hover { border-color: var(--accent); }
  .vocab .en { font-weight: 700; font-size: 1.05rem; }
  .vocab .it { color: var(--accent); font-size: .92rem; margin-top: 2px; }
  .vocab .ex {
    display: none; margin-top: 10px; padding-top: 10px;
    border-top: 1px dashed #e5e7eb;
  }
  .vocab.open .ex { display: block; }
  .vocab .ex p { font-size: .92rem; margin: 4px 0; }
  .vocab .ex .itline { color: var(--muted); font-style: italic; font-size: .85rem; }
  .hint-tap { text-align: center; color: var(--muted); font-size: .8rem; margin-bottom: 10px; }

  table.phrases { width: 100%; border-collapse: collapse; font-size: .92rem; }
  table.phrases th, table.phrases td { text-align: left; padding: 8px 10px; border-bottom: 1px solid #eef0f4; }
  table.phrases th { font-size: .78rem; text-transform: uppercase; color: var(--muted); }

  /* Matching */
  .match-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .match-item {
    padding: 12px; border: 1.5px solid #d1d5db; border-radius: 10px;
    background: #fff; cursor: pointer; font-size: .92rem; text-align: center;
    font-family: inherit;
  }
  .match-item.sel { border-color: var(--accent); background: var(--accent-soft); }
  .match-item.ok { border-color: var(--green); background: var(--green-soft); cursor: default; }
  .match-item.err { border-color: var(--red); background: var(--red-soft); }

  /* Fill gap */
  .gap-sent { margin-bottom: 18px; font-size: 1rem; }
  .gap-sent select, .gap-sent input {
    font-family: inherit; font-size: .95rem;
    border: 1.5px solid #d1d5db; border-radius: 8px; padding: 4px 8px;
    background: #fff; color: var(--ink);
  }
  .gap-sent.right select, .gap-sent.right input { border-color: var(--green); background: var(--green-soft); }
  .gap-sent.wrong select, .gap-sent.wrong input { border-color: var(--red); background: var(--red-soft); }
  .gap-feedback { font-size: .82rem; margin-top: 3px; min-height: 18px; }
  .gap-feedback.ok { color: var(--green); }
  .gap-feedback.no { color: var(--red); }

  /* Ordering */
  .order-words { display: flex; flex-wrap: wrap; gap: 8px; margin: 10px 0; }
  .word-chip {
    padding: 8px 14px; border: 1.5px solid var(--accent); color: var(--accent);
    border-radius: 999px; background: #fff; cursor: pointer; font-size: .92rem; font-family: inherit;
  }
  .word-chip.used { opacity: .3; pointer-events: none; }
  .order-line {
    min-height: 46px; border: 2px dashed #c7d2fe; border-radius: 10px;
    padding: 6px; display: flex; flex-wrap: wrap; gap: 8px; align-items: center;
    background: var(--accent-soft);
  }
  .order-line .word-chip { background: var(--accent); color: #fff; }
  .order-check { font-size: .85rem; margin-top: 6px; }

  /* Map exercise */
  .map-flex { display: flex; gap: 20px; flex-wrap: wrap; align-items: flex-start; }
  .map-svg { flex: 0 0 300px; }
  .map-tasks { flex: 1; min-width: 260px; }
  .map-task { margin-bottom: 16px; }
  .map-task label { font-weight: 600; font-size: .92rem; display: block; margin-bottom: 6px; }
  .map-task textarea {
    width: 100%; min-height: 64px; font-family: inherit; font-size: .95rem;
    border: 1.5px solid #d1d5db; border-radius: 10px; padding: 10px; resize: vertical;
  }
  .model-answer {
    display: none; margin-top: 8px; padding: 10px 12px;
    background: var(--green-soft); border-left: 3px solid var(--green);
    border-radius: 6px; font-size: .9rem;
  }
  .model-answer.show { display: block; }

  /* Roleplay */
  .role-card {
    border: 1.5px solid #e5e7eb; border-radius: 12px; padding: 16px; margin-bottom: 12px;
  }
  .role-card h3 { font-size: 1rem; margin-bottom: 6px; }
  .role-card .situation { font-size: .92rem; color: var(--muted); margin-bottom: 8px; }
  .role-card .useful { font-size: .85rem; background: var(--accent-soft); border-radius: 8px; padding: 8px 10px; }
  .dialogue-example { display: none; margin-top: 8px; font-size: .88rem; background: #f9fafb; border-radius: 8px; padding: 10px 12px; }
  .dialogue-example.show { display: block; }
  .dialogue-example p { margin: 4px 0; }
  .dialogue-example .b { font-weight: 700; color: var(--accent); }

  button.primary {
    background: var(--accent); color: #fff; border: none; border-radius: 10px;
    padding: 10px 18px; font-size: .92rem; font-weight: 600; cursor: pointer; font-family: inherit;
  }
  button.primary:hover { background: #4338ca; }
  button.ghost {
    background: #fff; color: var(--accent); border: 1.5px solid var(--accent);
    border-radius: 10px; padding: 8px 16px; font-size: .88rem; cursor: pointer; font-family: inherit;
  }
  .score-line { font-weight: 600; margin-top: 12px; }
  .nav-btns { display: flex; justify-content: space-between; margin-top: 8px; }
  .celebrate { text-align: center; font-size: 1.1rem; padding: 30px 10px; }
</style>
</head>
<body>

<header>
  <h1>🧭 Giving Directions in English</h1>
  <p>6 key phrases + 6 exercises, from easy to free conversation · Livello A1/A2</p>
</header>

<div class="wrap">
  <div class="stepper" id="stepper"></div>

  <!-- 0. VOCABULARY -->
  <section class="panel active" id="panel-0">
    <div class="card">
      <span class="badge passive">Step 1 · Vocabulary</span>
      <h2>The 6 phrases you need</h2>
      <p class="sub">Click each card to see the example sentences. Learn these first!</p>
      <div class="hint-tap">👆 Tap a card to open it</div>
      <div id="vocab-list"></div>
    </div>
    <div class="card">
      <h2>Quick reference table</h2>
      <table class="phrases">
        <tr><th>English</th><th>Italiano</th></tr>
        <tr><td>Turn left / Turn right</td><td>Gira a sinistra / a destra</td></tr>
        <tr><td>Go straight on</td><td>Vai sempre dritto</td></tr>
        <tr><td>Take the first street on the right</td><td>Prendi la prima strada a destra</td></tr>
        <tr><td>Cross the road</td><td>Attraversa la strada</td></tr>
        <tr><td>Go past the bank</td><td>Passa davanti alla banca</td></tr>
        <tr><td>It's on your left / right</td><td>È sulla tua sinistra / destra</td></tr>
      </table>
    </div>
    <div class="nav-btns"><span></span><button class="primary" onclick="go(1)">Start exercises →</button></div>
  </section>

  <!-- 1. MATCHING -->
  <section class="panel" id="panel-1">
    <div class="card">
      <span class="badge passive">Exercise 1 · Passive</span>
      <h2>Match English and Italian</h2>
      <p class="sub">Click one English phrase and then its Italian translation.</p>
      <div class="match-grid" id="match-grid"></div>
      <p class="score-line" id="match-score"></p>
    </div>
    <div class="nav-btns">
      <button class="ghost" onclick="go(0)">← Back</button>
      <button class="primary" id="btn-next-1" onclick="go(2)" style="visibility:hidden">Next →</button>
    </div>
  </section>

  <!-- 2. FILL THE GAP -->
  <section class="panel" id="panel-2">
    <div class="card">
      <span class="badge passive">Exercise 2 · Guided</span>
      <h2>Choose the right word</h2>
      <p class="sub">Select the correct word from the dropdown.</p>
      <div id="gap-list"></div>
      <p class="score-line" id="gap-score"></p>
    </div>
    <div class="nav-btns">
      <button class="ghost" onclick="go(1)">← Back</button>
      <button class="primary" id="btn-next-2" onclick="go(3)" style="visibility:hidden">Next →</button>
    </div>
  </section>

  <!-- 3. WORD ORDER -->
  <section class="panel" id="panel-3">
    <div class="card">
      <span class="badge active">Exercise 3 · Active</span>
      <h2>Put the words in order</h2>
      <p class="sub">Click the words to build a correct direction. Click a word in the line to remove it.</p>
      <div id="order-area"></div>
    </div>
    <div class="nav-btns">
      <button class="ghost" onclick="go(2)">← Back</button>
      <button class="primary" id="btn-next-3" onclick="go(4)" style="visibility:hidden">Next →</button>
    </div>
  </section>

  <!-- 4. MAP -->
  <section class="panel" id="panel-4">
    <div class="card">
      <span class="badge active">Exercise 4 · Active</span>
      <h2>Give directions on the map</h2>
      <p class="sub">You are at the <strong>star 🌟</strong> (You are here). Write directions from the star to the places. Use the phrases from Step 1. Then compare with the model answer.</p>
      <div class="map-flex">
        <div class="map-svg">
          <svg viewBox="0 0 300 300" width="300" height="300" xmlns="http://www.w3.org/2000/svg">
            <rect width="300" height="300" fill="#f0fdf4" rx="10"/>
            <!-- roads -->
            <rect x="140" y="0" width="24" height="300" fill="#e5e7eb"/>
            <rect x="0" y="140" width="300" height="24" fill="#e5e7eb"/>
            <rect x="0" y="240" width="300" height="14" fill="#e5e7eb"/>
            <rect x="230" y="0" width="14" height="300" fill="#e5e7eb"/>
            <!-- buildings -->
            <rect x="20" y="20" width="90" height="70" rx="6" fill="#bfdbfe"/>
            <text x="65" y="60" text-anchor="middle" font-size="13" fill="#1e3a8a">🏦 Bank</text>
            <rect x="185" y="20" width="30" height="90" rx="6" fill="#fecaca"/>
            <text x="200" y="70" text-anchor="middle" font-size="12" fill="#7f1d1d" transform="rotate(90 200 70)">🚉 Station</text>
            <rect x="20" y="185" width="90" height="40" rx="6" fill="#bbf7d0"/>
            <text x="65" y="210" text-anchor="middle" font-size="13" fill="#14532d">🛒 Supermarket</text>
            <rect x="185" y="185" width="90" height="40" rx="6" fill="#fde68a"/>
            <text x="230" y="210" text-anchor="middle" font-size="13" fill="#78350f">☕ Café</text>
            <!-- star = you -->
            <circle cx="165" cy="165" r="16" fill="#4f46e5"/>
            <text x="165" y="171" text-anchor="middle" font-size="16">🌟</text>
            <text x="165" y="195" text-anchor="middle" font-size="11" fill="#4f46e5" font-weight="bold">You are here</text>
          </svg>
        </div>
        <div class="map-tasks">
          <div class="map-task">
            <label>1. The bank 🏦</label>
            <textarea id="map-a" placeholder="Write your directions here..."></textarea>
            <button class="ghost" onclick="toggleModel('model-a')">Show model answer</button>
            <div class="model-answer" id="model-a">Go straight on and turn left at the crossroads. The bank is on your right, next to the supermarket.</div>
          </div>
          <div class="map-task">
            <label>2. The café ☕</label>
            <textarea id="map-b" placeholder="Write your directions here..."></textarea>
            <button class="ghost" onclick="toggleModel('model-b')">Show model answer</button>
            <div class="model-answer" id="model-b">Go straight on, cross the road and turn right. Go past the station and the café is on your left.</div>
          </div>
          <div class="map-task">
            <label>3. The station 🚉</label>
            <textarea id="map-c" placeholder="Write your directions here..."></textarea>
            <button class="ghost" onclick="toggleModel('model-c')">Show model answer</button>
            <div class="model-answer" id="model-c">Go straight on and cross the road. Take the second street on the right and go past the café. The station is on your left.</div>
          </div>
        </div>
      </div>
    </div>
    <div class="nav-btns">
      <button class="ghost" onclick="go(3)">← Back</button>
      <button class="primary" onclick="go(5)">Next →</button>
    </div>
  </section>

  <!-- 5. ROLEPLAY / OPEN -->
  <section class="panel" id="panel-5">
    <div class="card">
      <span class="badge open">Exercise 5 · Open conversation</span>
      <h2>Roleplay with your teacher</h2>
      <p class="sub">Speak! No right or wrong answers. Your teacher is the tourist 🧳, you are the local 🗣️.</p>
      <div class="role-card">
        <h3>🗺️ Situation 1: Lost tourist</h3>
        <p class="situation">A tourist stops you in the street: "Excuse me, how do I get to the train station?" Give him clear directions.</p>
        <div class="useful">Useful: <em>Go straight on · Turn left/right · It's on your left · It's about five minutes</em></div>
        <button class="ghost" onclick="toggleModel('dlg-1')">Show example dialogue</button>
        <div class="dialogue-example" id="dlg-1">
          <p><span class="b">Tourist:</span> Excuse me, how do I get to the train station?</p>
          <p><span class="b">You:</span> Sure! Go straight on and take the second street on the right.</p>
          <p><span class="b">Tourist:</span> Second street on the right, OK. Is it far?</p>
          <p><span class="b">You:</span> No, it's about five minutes. Go past the café and the station is on your left.</p>
          <p><span class="b">Tourist:</span> Thank you very much!</p>
          <p><span class="b">You:</span> You're welcome!</p>
        </div>
      </div>
      <div class="role-card">
        <h3>🍕 Situation 2: Where is a good pizzeria?</h3>
        <p class="situation">A tourist asks: "Is there a good pizzeria near here?" Recommend one and explain how to get there.</p>
        <div class="useful">Useful: <em>There's a... near here · Cross the road · It's opposite... · You can't miss it</em></div>
        <button class="ghost" onclick="toggleModel('dlg-2')">Show example dialogue</button>
        <div class="dialogue-example" id="dlg-2">
          <p><span class="b">Tourist:</span> Excuse me, is there a good pizzeria near here?</p>
          <p><span class="b">You:</span> Yes! Pizzeria Napoli is very good. It's near the church.</p>
          <p><span class="b">Tourist:</span> Great, how do I get there?</p>
          <p><span class="b">You:</span> Turn right, go straight on for about 100 metres and cross the road. It's opposite the church, on your right. You can't miss it!</p>
        </div>
      </div>
      <div class="role-card">
        <h3>🎁 Situation 3: Your turn to ask</h3>
        <p class="situation">Now you are the tourist. Ask your teacher for directions to a place in your town. Then follow the directions and repeat them back: "So, I go straight on and..."</p>
        <div class="useful">Useful questions: <em>Excuse me, how do I get to...? · Is it far? · Can you repeat that, please?</em></div>
      </div>
      <div class="celebrate">🎉 <strong>Fantastico!</strong> You finished all the exercises. Now you can give directions in English!</div>
    </div>
    <div class="nav-btns">
      <button class="ghost" onclick="go(4)">← Back</button>
      <button class="primary" onclick="go(0)">🔁 Start again</button>
    </div>
  </section>
</div>

<script>
/* ---------- Stepper ---------- */
const stepNames = ["1 · Vocabulary", "2 · Matching", "3 · Choose word", "4 · Word order", "5 · Map", "6 · Speak"];
const doneSteps = new Set([0]);
function renderStepper() {
  const s = document.getElementById("stepper");
  s.innerHTML = "";
  stepNames.forEach((n, i) => {
    const b = document.createElement("button");
    b.className = "step-btn" + (i === current ? " active" : "") + (doneSteps.has(i) ? " done" : "");
    b.innerHTML = '<span class="num">' + (doneSteps.has(i) && i !== current ? "✓" : i + 1) + "</span>" + n;
    b.onclick = () => go(i);
    s.appendChild(b);
  });
}
let current = 0;
function go(i) {
  current = i;
  doneSteps.add(i);
  document.querySelectorAll("section.panel").forEach(p => p.classList.remove("active"));
  document.getElementById("panel-" + i).classList.add("active");
  window.scrollTo({ top: 0, behavior: "smooth" });
  renderStepper();
}

/* ---------- Vocabulary ---------- */
const vocab = [
  {
    en: "1. Turn left / Turn right",
    it: "Gira a sinistra / Gira a destra",
    ex: [
      ["Turn left at the traffic lights.", "Gira a sinistra al semaforo."],
      ["Turn right after the church.", "Gira a destra dopo la chiesa."]
    ]
  },
  {
    en: "2. Go straight on",
    it: "Vai sempre dritto",
    ex: [
      ["Go straight on for about 200 metres.", "Vai sempre dritto per circa 200 metri."],
      ["Go straight on until you see the bank.", "Vai sempre dritto finché non vedi la banca."]
    ]
  },
  {
    en: "3. Take the first street on the right",
    it: "Prendi la prima strada a destra",
    ex: [
      ["Take the first street on the right.", "Prendi la prima strada a destra."],
      ["Take the second street on the left, then go straight on.", "Prendi la seconda strada a sinistra, poi vai dritto."]
    ]
  },
  {
    en: "4. Cross the road",
    it: "Attraversa la strada",
    ex: [
      ["Cross the road and you are there.", "Attraversa la strada e sei arrivato."],
      ["Cross the road at the zebra crossing.", "Attraversa la strada alle strisce pedonali."]
    ]
  },
  {
    en: "5. Go past the bank",
    it: "Passa davanti alla banca",
    ex: [
      ["Go past the bank and turn left.", "Passa davanti alla banca e gira a sinistra."],
      ["Go past the supermarket; the café is after it.", "Passa davanti al supermercato; il caffè è dopo."]
    ]
  },
  {
    en: "6. It's on your left / right",
    it: "È sulla tua sinistra / destra",
    ex: [
      ["The station is on your left.", "La stazione è sulla tua sinistra."],
      ["You will see the pharmacy on your right.", "Vedrai la farmacia sulla tua destra."]
    ]
  }
];
const vl = document.getElementById("vocab-list");
vocab.forEach(v => {
  const d = document.createElement("div");
  d.className = "vocab";
  d.innerHTML = '<div class="en">' + v.en + '</div><div class="it">' + v.it + '</div>' +
    '<div class="ex">' + v.ex.map(e => '<p>🇬🇧 ' + e[0] + '</p><p class="itline">🇮🇹 ' + e[1] + '</p>').join("") + "</div>";
  d.onclick = () => d.classList.toggle("open");
  vl.appendChild(d);
});

/* ---------- Exercise 1: Matching ---------- */
const pairs = [
  ["Turn left", "Gira a sinistra"],
  ["Go straight on", "Vai sempre dritto"],
  ["Take the second street on the right", "Prendi la seconda strada a destra"],
  ["Cross the road", "Attraversa la strada"],
  ["Go past the bank", "Passa davanti alla banca"],
  ["It's on your left", "È sulla tua sinistra"]
];
let eng = pairs.map((p, i) => ({ t: p[0], id: i }));
let ita = pairs.map((p, i) => ({ t: p[1], id: i })).sort(() => Math.random() - 0.5);
let selEng = null, matchDone = 0;
const mg = document.getElementById("match-grid");
function buildMatch() {
  mg.innerHTML = "";
  const colE = document.createElement("div");
  const colI = document.createElement("div");
  colE.style.display = "flex"; colE.style.flexDirection = "column"; colE.style.gap = "10px";
  colI.style.display = "flex"; colI.style.flexDirection = "column"; colI.style.gap = "10px";
  eng.forEach(x => {
    const b = document.createElement("button");
    b.className = "match-item"; b.textContent = x.t; b.dataset.id = x.id; b.dataset.side = "e";
    b.onclick = () => pick(b);
    colE.appendChild(b);
  });
  ita.forEach(x => {
    const b = document.createElement("button");
    b.className = "match-item"; b.textContent = x.t; b.dataset.id = x.id; b.dataset.side = "i";
    b.onclick = () => pick(b);
    colI.appendChild(b);
  });
  mg.appendChild(colE); mg.appendChild(colI);
}
function pick(btn) {
  if (btn.classList.contains("ok")) return;
  const side = btn.dataset.side;
  const grid = [...mg.querySelectorAll(".match-item")];
  const prev = grid.find(b => b.classList.contains("sel") && b.dataset.side === side);
  if (prev) prev.classList.remove("sel");
  btn.classList.add("sel");
  const other = grid.find(b => b.classList.contains("sel") && b.dataset.side !== side);
  if (other) {
    if (other.dataset.id === btn.dataset.id) {
      other.classList.remove("sel"); other.classList.add("ok");
      btn.classList.remove("sel"); btn.classList.add("ok");
      matchDone++;
      document.getElementById("match-score").textContent = "✅ Matched " + matchDone + " / " + pairs.length;
      if (matchDone === pairs.length) {
        document.getElementById("match-score").textContent = "🎉 Perfect! All 6 matched.";
        document.getElementById("btn-next-1").style.visibility = "visible";
      }
    } else {
      btn.classList.add("err"); other.classList.add("err");
      setTimeout(() => { btn.classList.remove("sel", "err"); other.classList.remove("sel", "err"); }, 600);
    }
  }
}
buildMatch();

/* ---------- Exercise 2: Fill the gap ---------- */
const gaps = [
  { before: "____ at the traffic lights. (destra)", options: ["Turn right", "Go past", "Cross"], ans: "Turn right" },
  { before: "Go ____ on for 200 metres.", options: ["straight", "left", "past"], ans: "straight" },
  { before: "____ the road at the zebra crossing.", options: ["Take", "Cross", "Turn"], ans: "Cross" },
  { before: "Take the ____ street on the left. (seconda)", options: ["first", "second", "third"], ans: "second" },
  { before: "Go ____ the bank and turn left. (davanti a)", options: ["past", "straight", "cross"], ans: "past" },
  { before: "The station is on your ____ (sinistra).", options: ["right", "straight", "left"], ans: "left" }
];
let gapDone = 0;
const gl = document.getElementById("gap-list");
gaps.forEach((g, i) => {
  const div = document.createElement("div");
  div.className = "gap-sent";
  const sel = document.createElement("select");
  sel.innerHTML = "<option value=''>— choose —</option>" + g.options.map(o => "<option>" + o + "</option>").join("");
  sel.onchange = () => {
    const fb = div.querySelector(".gap-feedback");
    if (sel.value === "") { fb.textContent = ""; div.className = "gap-sent"; return; }
    if (sel.value === g.ans) {
      div.className = "gap-sent right"; fb.textContent = "✅ Correct!"; fb.className = "gap-feedback ok";
      sel.disabled = true;
      gapDone++;
      document.getElementById("gap-score").textContent = "✅ " + gapDone + " / " + gaps.length + " correct";
      if (gapDone === gaps.length) {
        document.getElementById("gap-score").textContent = "🎉 All correct! Great job.";
        document.getElementById("btn-next-2").style.visibility = "visible";
      }
    } else {
      div.className = "gap-sent wrong"; fb.textContent = "❌ Try again!"; fb.className = "gap-feedback no";
      setTimeout(() => { div.className = "gap-sent"; fb.textContent = ""; }, 900);
    }
  };
  div.appendChild(document.createTextNode(g.before.replace("____", "")));
  div.insertBefore(sel, div.firstChild);
  div.insertBefore(document.createTextNode(""), div.firstChild);
  div.appendChild(document.createElement("br"));
  const fb = document.createElement("div");
  fb.className = "gap-feedback";
  div.appendChild(fb);
  gl.appendChild(div);
});

/* ---------- Exercise 3: Word order ---------- */
const orders = [
  { words: ["straight", "Go", "on"], ans: "Go straight on", it: "Vai sempre dritto" },
  { words: ["the", "first", "on", "the", "Take", "street", "right"], ans: "Take the first street on the right", it: "Prendi la prima strada a destra" },
  { words: ["left", "the", "at", "Turn", "lights", "traffic"], ans: "Turn left at the traffic lights", it: "Gira a sinistra al semaforo" },
  { words: ["is", "The", "your", "station", "left", "on"], ans: "The station is on your left", it: "La stazione è sulla tua sinistra" }
];
const oa = document.getElementById("order-area");
let orderIndex = 0, orderCorrect = 0;
function buildOrder() {
  oa.innerHTML = "";
  const o = orders[orderIndex];
  const shuffled = [...o.words].sort(() => Math.random() - 0.5);
  const prompt = document.createElement("p");
  prompt.innerHTML = "<strong>" + (orderIndex + 1) + ". </strong> " + o.it;
  oa.appendChild(prompt);
  const line = document.createElement("div");
  line.className = "order-line"; line.id = "order-line";
  const pool = document.createElement("div");
  pool.className = "order-words"; pool.id = "order-pool";
  shuffled.forEach(w => {
    const c = document.createElement("button");
    c.className = "word-chip"; c.textContent = w;
    c.onclick = () => {
      if (c.parentElement === pool) { line.appendChild(c); }
      else { pool.appendChild(c); }
      checkOrder();
    };
    pool.appendChild(c);
  });
  oa.appendChild(line); oa.appendChild(pool);
  const chk = document.createElement("div");
  chk.className = "order-check"; chk.id = "order-check";
  oa.appendChild(chk);
}
function checkOrder() {
  const o = orders[orderIndex];
  const line = document.getElementById("order-line");
  const chk = document.getElementById("order-check");
  const built = [...line.querySelectorAll(".word-chip")].map(c => c.textContent).join(" ");
  if (built.length === 0 || line.children.length < o.words.length) { chk.textContent = ""; return; }
  if (built === o.ans) {
    chk.innerHTML = "✅ Correct! <strong>" + o.ans + "</strong>";
    chk.style.color = "var(--green)";
    orderCorrect++;
    [...line.querySelectorAll(".word-chip")].forEach(c => { c.style.pointerEvents = "none"; c.style.opacity = ".85"; });
    setTimeout(() => {
      orderIndex++;
      if (orderIndex < orders.length) buildOrder();
      else {
        oa.innerHTML = '<div class="celebrate">🎉 4 / 4 correct! You can build full directions now.</div>';
        document.getElementById("btn-next-3").style.visibility = "visible";
      }
    }, 1200);
  } else {
    chk.textContent = "❌ Not yet. Read it aloud: does it sound right? Click a word to remove it.";
    chk.style.color = "var(--red)";
  }
}
buildOrder();

/* ---------- Helpers ---------- */
function toggleModel(id) { document.getElementById(id).classList.toggle("show"); }
renderStepper();
</script>
</body>
</html>
