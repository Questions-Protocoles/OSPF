# OSPF
Repository name : ospf-lsa-quiz Description     : Quiz interactif OSPF — LSA Types 1 à 5 Visibility      : ✅ Public  (obligatoire pour GitHub Pages gratuit)
[index.html](https://github.com/user-attachments/files/25767335/ospf_lsa_course.2.html)
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cours OSPF — Les LSA Types 1 à 5</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&family=Share+Tech+Mono&family=Nunito:wght@300;400;600;700;800&display=swap');

:root {
  --bg: #0c0e14;
  --panel: #12151f;
  --panel2: #181c2a;
  --border: #1e2540;
  --cyan: #00cfff;
  --green: #00e87a;
  --orange: #ff8c00;
  --red: #ff3a5c;
  --purple: #b44fff;
  --yellow: #ffd23f;
  --white: #e8eeff;
  --dim: #3a4a6a;
  --lsa1: #00cfff;
  --lsa2: #00e87a;
  --lsa3: #ffd23f;
  --lsa4: #ff8c00;
  --lsa5: #ff3a5c;
}

* { margin:0; padding:0; box-sizing:border-box; }

body {
  background: var(--bg);
  font-family: 'Nunito', sans-serif;
  color: var(--white);
  min-height: 100vh;
}

/* Grid bg */
body::before {
  content:'';
  position:fixed; inset:0;
  background-image:
    linear-gradient(rgba(0,207,255,0.02) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,207,255,0.02) 1px, transparent 1px);
  background-size:60px 60px;
  pointer-events:none; z-index:0;
}

/* ── HEADER ── */
.site-header {
  position: relative; z-index:10;
  background: linear-gradient(180deg, #0a0d16 0%, transparent 100%);
  padding: 36px 24px 20px;
  text-align: center;
  border-bottom: 1px solid var(--border);
}

.site-header .badge {
  display: inline-block;
  font-family: 'Share Tech Mono', monospace;
  font-size: 0.65rem; letter-spacing: 0.2em;
  color: var(--cyan); border: 1px solid var(--cyan);
  padding: 3px 12px; border-radius: 20px;
  margin-bottom: 14px; opacity: 0.8;
}

.site-header h1 {
  font-family: 'Rajdhani', sans-serif;
  font-size: clamp(1.8rem, 5vw, 3rem);
  font-weight: 700; letter-spacing: 0.05em;
  line-height: 1.1;
}

.site-header h1 span { color: var(--cyan); }

.site-header p {
  color: var(--dim); font-size: 0.85rem;
  margin-top: 8px; letter-spacing: 0.05em;
}

/* ── NAV TABS ── */
.nav-tabs {
  display: flex; gap: 0; overflow-x: auto;
  background: var(--panel); border-bottom: 1px solid var(--border);
  position: sticky; top: 0; z-index: 100;
  scrollbar-width: none;
}

.nav-tabs::-webkit-scrollbar { display:none; }

.nav-tab {
  flex-shrink: 0;
  padding: 14px 20px;
  background: none; border: none;
  font-family: 'Rajdhani', sans-serif;
  font-size: 0.85rem; font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--dim); cursor: pointer;
  border-bottom: 2px solid transparent;
  transition: all 0.2s;
  white-space: nowrap;
}

.nav-tab:hover { color: var(--white); }
.nav-tab.active { color: var(--cyan); border-bottom-color: var(--cyan); }

.nav-tab .tab-num {
  display: inline-flex; align-items:center; justify-content:center;
  width: 20px; height: 20px; border-radius: 50%;
  font-size: 0.7rem; margin-right: 6px;
  background: currentColor; color: var(--bg) !important;
}

/* ── MAIN LAYOUT ── */
.main {
  position: relative; z-index: 1;
  max-width: 1000px; margin: 0 auto;
  padding: 30px 20px 60px;
}

/* ── SECTIONS ── */
.section { display: none; }
.section.active { display: block; }

/* ── INTRO SECTION ── */
.intro-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
  gap: 12px; margin: 24px 0;
}

.lsa-card-mini {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 8px; padding: 16px 14px;
  cursor: pointer; transition: all 0.25s;
  text-align: center;
}

.lsa-card-mini:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 24px rgba(0,0,0,0.4);
}

.lsa-card-mini .type-badge {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.6rem; font-weight: 700;
  margin-bottom: 6px;
}

.lsa-card-mini .type-name {
  font-size: 0.72rem; font-weight: 600;
  letter-spacing: 0.06em; margin-bottom: 4px;
}

.lsa-card-mini .type-who {
  font-size: 0.65rem; color: var(--dim);
  font-family: 'Share Tech Mono', monospace;
}

/* ── SECTION TITLE ── */
.sec-title {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.6rem; font-weight: 700;
  letter-spacing: 0.05em; margin-bottom: 6px;
}

.sec-sub {
  color: var(--dim); font-size: 0.82rem;
  margin-bottom: 24px; line-height: 1.6;
}

/* ── INFO BOX ── */
.info-box {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 10px; padding: 20px 22px;
  margin-bottom: 16px; line-height: 1.75;
  font-size: 0.88rem;
}

.info-box.accent-cyan { border-left: 3px solid var(--cyan); }
.info-box.accent-green { border-left: 3px solid var(--green); }
.info-box.accent-yellow { border-left: 3px solid var(--yellow); }
.info-box.accent-orange { border-left: 3px solid var(--orange); }
.info-box.accent-red { border-left: 3px solid var(--red); }

.info-box h3 {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1rem; font-weight: 700;
  letter-spacing: 0.08em; margin-bottom: 10px;
}

.info-box .field {
  display: flex; gap: 10px; margin-bottom: 6px;
  align-items: flex-start;
}

.info-box .field-label {
  font-family: 'Share Tech Mono', monospace;
  font-size: 0.72rem; color: var(--dim);
  min-width: 130px; flex-shrink: 0; padding-top: 1px;
}

.info-box .field-val {
  font-size: 0.84rem; color: var(--white);
}

.hl-c { color: var(--cyan); font-weight: 700; }
.hl-g { color: var(--green); font-weight: 700; }
.hl-y { color: var(--yellow); font-weight: 700; }
.hl-o { color: var(--orange); font-weight: 700; }
.hl-r { color: var(--red); font-weight: 700; }
.hl-p { color: var(--purple); font-weight: 700; }
code {
  font-family: 'Share Tech Mono', monospace;
  background: #1a2035; padding: 1px 6px;
  border-radius: 3px; font-size: 0.82rem;
  color: var(--cyan);
}

/* ── TOPOLOGY SVG ── */
.topo-wrap {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 10px; padding: 16px;
  margin: 16px 0;
}

.topo-wrap .topo-title {
  font-family: 'Share Tech Mono', monospace;
  font-size: 0.65rem; color: var(--dim);
  letter-spacing: 0.15em; margin-bottom: 12px;
  text-transform: uppercase;
}

.topo-wrap svg { width:100%; height:auto; display:block; }

/* ── TABLE ── */
.data-table {
  width: 100%; border-collapse: collapse;
  font-size: 0.8rem; margin: 16px 0;
}

.data-table th {
  background: var(--panel2);
  color: var(--dim); padding: 9px 12px;
  text-align: left; font-family: 'Share Tech Mono', monospace;
  font-size: 0.7rem; letter-spacing: 0.1em;
  border-bottom: 1px solid var(--border);
}

.data-table td {
  padding: 9px 12px; border-bottom: 1px solid var(--border);
  vertical-align: top; line-height: 1.5;
}

.data-table tr:hover td { background: #161a28; }

/* ── QUIZ ── */
.quiz-wrap {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 10px; padding: 20px 22px;
  margin: 20px 0;
}

.quiz-q {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1rem; font-weight: 600;
  margin-bottom: 14px; color: var(--yellow);
}

.quiz-options { display: flex; flex-direction: column; gap: 8px; }

.quiz-opt {
  background: var(--panel2);
  border: 1px solid var(--border);
  border-radius: 6px; padding: 10px 14px;
  font-size: 0.82rem; cursor: pointer;
  transition: all 0.2s; text-align: left;
  font-family: 'Nunito', sans-serif;
  color: var(--white);
}

.quiz-opt:hover { border-color: var(--cyan); color: var(--cyan); }
.quiz-opt.correct { border-color: var(--green); background: #0a1f12; color: var(--green); }
.quiz-opt.wrong { border-color: var(--red); background: #1f0a0e; color: var(--red); }

.quiz-feedback {
  margin-top: 12px; font-size: 0.82rem;
  padding: 10px 14px; border-radius: 6px;
  display: none; line-height: 1.6;
}

.quiz-feedback.show { display: block; }
.quiz-feedback.ok { background: #0a1f12; border: 1px solid var(--green); color: var(--green); }
.quiz-feedback.ko { background: #1f0a0e; border: 1px solid var(--red); color: #ff8095; }

/* ── PROGRESS BAR ── */
.progress-row {
  display: flex; align-items: center; gap: 12px;
  margin-bottom: 24px;
}

.progress-bar {
  flex: 1; height: 4px; background: var(--border);
  border-radius: 2px; overflow: hidden;
}

.progress-fill {
  height: 100%; border-radius: 2px;
  background: var(--cyan);
  transition: width 0.4s;
}

.progress-label {
  font-family: 'Share Tech Mono', monospace;
  font-size: 0.7rem; color: var(--dim);
  white-space: nowrap;
}

/* ── SUMMARY TABLE ── */
.summary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 10px; margin: 20px 0;
}

.sum-card {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 8px; padding: 14px 16px;
}

.sum-card .sum-type {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.1rem; font-weight: 700;
  margin-bottom: 6px;
}

.sum-card .sum-line {
  font-size: 0.72rem; color: var(--dim);
  margin-bottom: 3px; font-family: 'Share Tech Mono', monospace;
}

.sum-card .sum-line span { color: var(--white); }

/* Animations */
@keyframes fadeSlide {
  from { opacity:0; transform: translateY(12px); }
  to   { opacity:1; transform: translateY(0); }
}

.section.active { animation: fadeSlide 0.35s ease; }

/* ── LSA FLOW ANIMATION ── */
@keyframes flow-lsa {
  0%   { stroke-dashoffset: 200; opacity:0; }
  10%  { opacity:1; }
  90%  { opacity:1; }
  100% { stroke-dashoffset: 0; opacity:0; }
}

.lsa-flow {
  stroke-dasharray: 200;
  stroke-dashoffset: 200;
  animation: flow-lsa 3s linear infinite;
}

/* Scrollbar */
::-webkit-scrollbar { width:6px; height:6px; }
::-webkit-scrollbar-track { background: var(--bg); }
::-webkit-scrollbar-thumb { background: var(--border); border-radius:3px; }
</style>
</head>
<body>

<!-- HEADER -->
<div class="site-header">
  <div class="badge">// COURS INTERACTIF · OSPF</div>
  <h1>Les <span>LSA</span> OSPF<br>Types 1 → 5</h1>
  <p>Link State Advertisements — Comprendre, visualiser, maîtriser</p>
</div>

<!-- NAV -->
<div class="nav-tabs">
  <button class="nav-tab active" onclick="showSection('intro',this)">
    <span class="tab-num" style="color:var(--cyan)">0</span>Introduction
  </button>
  <button class="nav-tab" onclick="showSection('lsa1',this)">
    <span class="tab-num" style="background:var(--lsa1);color:#000">1</span>Type 1
  </button>
  <button class="nav-tab" onclick="showSection('lsa2',this)">
    <span class="tab-num" style="background:var(--lsa2);color:#000">2</span>Type 2
  </button>
  <button class="nav-tab" onclick="showSection('lsa3',this)">
    <span class="tab-num" style="background:var(--lsa3);color:#000">3</span>Type 3
  </button>
  <button class="nav-tab" onclick="showSection('lsa4',this)">
    <span class="tab-num" style="background:var(--lsa4);color:#000">4</span>Type 4
  </button>
  <button class="nav-tab" onclick="showSection('lsa5',this)">
    <span class="tab-num" style="background:var(--lsa5);color:#fff">5</span>Type 5
  </button>
  <button class="nav-tab" onclick="showSection('recap',this)">
    <span class="tab-num" style="background:var(--purple);color:#fff">∑</span>Récap
  </button>
  <button class="nav-tab" onclick="showSection('quiz',this)">
    <span class="tab-num" style="background:var(--yellow);color:#000">50</span>Quiz ×50
  </button>
</div>

<div class="main">

<!-- ═══════════════════ INTRO ═══════════════════ -->
<div class="section active" id="section-intro">

  <div class="sec-title">🌐 Qu'est-ce qu'un LSA ?</div>
  <p class="sec-sub">Un <strong>Link State Advertisement</strong> est le message fondamental qu'OSPF utilise pour partager l'état de la topologie entre routeurs. Chaque type de LSA transporte un type d'information précis et a une portée définie dans les areas.</p>

  <div class="info-box accent-cyan">
    <h3>// PRINCIPE FONDAMENTAL</h3>
    Contrairement à RIP qui partage des <em>routes</em>, OSPF partage l'état des <em>liens</em>. Chaque routeur construit sa propre <strong>LSDB (Link State DataBase)</strong> à partir des LSA reçus, puis calcule les meilleures routes avec l'algorithme <strong>SPF (Dijkstra)</strong>.
  </div>

  <div class="topo-wrap">
    <div class="topo-title">// TOPOLOGIE DE RÉFÉRENCE — utilisée tout au long du cours</div>
    <svg viewBox="0 0 720 320">
      <!-- Area 0 -->
      <rect x="10" y="10" width="700" height="130" rx="8" fill="#060d18" stroke="#1a3a5c" stroke-width="1.5" stroke-dasharray="6 3"/>
      <text x="30" y="30" font-family="Rajdhani" font-size="13" font-weight="700" fill="#00cfff" letter-spacing="2">AREA 0 — BACKBONE</text>

      <!-- Area 1 -->
      <rect x="10" y="160" width="330" height="140" rx="8" fill="#06140a" stroke="#1a4a2a" stroke-width="1.5" stroke-dasharray="6 3"/>
      <text x="30" y="180" font-family="Rajdhani" font-size="13" font-weight="700" fill="#00e87a" letter-spacing="2">AREA 1</text>

      <!-- Area 2 (external) -->
      <rect x="380" y="160" width="330" height="140" rx="8" fill="#140606" stroke="#4a1a1a" stroke-width="1.5" stroke-dasharray="6 3"/>
      <text x="400" y="180" font-family="Rajdhani" font-size="13" font-weight="700" fill="#ff3a5c" letter-spacing="2">AREA 2 / EXTERNE</text>

      <!-- Links Area 0 -->
      <line x1="130" y1="75" x2="310" y2="75" stroke="#00cfff" stroke-width="2" opacity="0.6"/>
      <line x1="310" y1="75" x2="490" y2="75" stroke="#00cfff" stroke-width="2" opacity="0.6"/>
      <line x1="490" y1="75" x2="600" y2="75" stroke="#00cfff" stroke-width="2" opacity="0.6"/>

      <!-- Links Area 0 to Area 1 -->
      <line x1="220" y1="100" x2="190" y2="195" stroke="#00e87a" stroke-width="2" opacity="0.6"/>

      <!-- Links Area 0 to Area 2 -->
      <line x1="490" y1="100" x2="490" y2="195" stroke="#ffd23f" stroke-width="2" opacity="0.6"/>

      <!-- ASBR link to external -->
      <line x1="600" y1="100" x2="660" y2="250" stroke="#ff3a5c" stroke-width="2" opacity="0.5" stroke-dasharray="6 3"/>

      <!-- Routers Area 0 -->
      <!-- R1 -->
      <circle cx="90" cy="75" r="30" fill="#0a1a28" stroke="#00cfff" stroke-width="2"/>
      <text x="90" y="71" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="14" fill="#00cfff">R1</text>
      <text x="90" y="85" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#3a6a8a">1.1.1.1</text>
      <text x="90" y="116" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#00cfff">Backbone</text>

      <!-- R2 (DR on segment) -->
      <circle cx="220" cy="75" r="30" fill="#0a1a28" stroke="#00cfff" stroke-width="2"/>
      <text x="220" y="71" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="14" fill="#00cfff">R2</text>
      <text x="220" y="85" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#3a6a8a">2.2.2.2</text>
      <text x="220" y="116" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#00e87a">ABR</text>
      <circle cx="220" cy="75" r="34" fill="none" stroke="#00e87a" stroke-width="1" stroke-dasharray="3 2" opacity="0.5"/>

      <!-- R3 ABR -->
      <circle cx="370" cy="75" r="30" fill="#0a1a28" stroke="#00cfff" stroke-width="2"/>
      <text x="370" y="71" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="14" fill="#00cfff">R3</text>
      <text x="370" y="85" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#3a6a8a">3.3.3.3</text>
      <text x="370" y="116" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#ffd23f">DR</text>

      <!-- R4 ABR -->
      <circle cx="490" cy="75" r="30" fill="#0a1a28" stroke="#ffd23f" stroke-width="2.5"/>
      <text x="490" y="71" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="14" fill="#ffd23f">R4</text>
      <text x="490" y="85" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#a08000">4.4.4.4</text>
      <text x="490" y="116" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#ffd23f">ABR</text>

      <!-- R5 ASBR -->
      <circle cx="600" cy="75" r="30" fill="#0a1a28" stroke="#ff3a5c" stroke-width="2.5"/>
      <text x="600" y="71" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="14" fill="#ff3a5c">R5</text>
      <text x="600" y="85" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#8a2a2a">5.5.5.5</text>
      <text x="600" y="116" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#ff3a5c">ASBR</text>

      <!-- Area 1 routers -->
      <circle cx="130" cy="240" r="26" fill="#060d08" stroke="#00e87a" stroke-width="1.5"/>
      <text x="130" y="236" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00e87a">R6</text>
      <text x="130" y="249" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">6.6.6.6</text>

      <circle cx="250" cy="240" r="26" fill="#060d08" stroke="#00e87a" stroke-width="1.5"/>
      <text x="250" y="236" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00e87a">R7</text>
      <text x="250" y="249" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">7.7.7.7</text>

      <line x1="156" y1="240" x2="224" y2="240" stroke="#00e87a" stroke-width="1.5" opacity="0.5"/>
      <line x1="190" y1="214" x2="155" y2="214" stroke="#00e87a" stroke-width="1.5" opacity="0.3" stroke-dasharray="3 2"/>

      <!-- Area 2 / external -->
      <circle cx="490" cy="240" r="26" fill="#0e0606" stroke="#ffd23f" stroke-width="1.5"/>
      <text x="490" y="236" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#ffd23f">R8</text>
      <text x="490" y="249" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#6a5000">8.8.8.8</text>

      <circle cx="660" cy="260" r="24" fill="#140606" stroke="#ff3a5c" stroke-width="1.5" stroke-dasharray="4 2"/>
      <text x="660" y="256" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="11" fill="#ff3a5c">BGP</text>
      <text x="660" y="268" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#6a1a1a">Externe</text>

      <line x1="490" y1="214" x2="490" y2="167" stroke="#ffd23f" stroke-width="1.5" opacity="0.4"/>

      <!-- Animated LSA flow on backbone -->
      <line x1="130" y1="62" x2="570" y2="62" stroke="#00cfff" stroke-width="2" stroke-dasharray="8 4" opacity="0.2"/>
    </svg>
  </div>

  <div class="intro-grid">
    <div class="lsa-card-mini" style="border-color:var(--lsa1)" onclick="showSection('lsa1',null)">
      <div class="type-badge" style="color:var(--lsa1)">T1</div>
      <div class="type-name" style="color:var(--lsa1)">Router LSA</div>
      <div class="type-who">Tous les routeurs</div>
    </div>
    <div class="lsa-card-mini" style="border-color:var(--lsa2)" onclick="showSection('lsa2',null)">
      <div class="type-badge" style="color:var(--lsa2)">T2</div>
      <div class="type-name" style="color:var(--lsa2)">Network LSA</div>
      <div class="type-who">DR uniquement</div>
    </div>
    <div class="lsa-card-mini" style="border-color:var(--lsa3)" onclick="showSection('lsa3',null)">
      <div class="type-badge" style="color:var(--lsa3)">T3</div>
      <div class="type-name" style="color:var(--lsa3)">Summary LSA</div>
      <div class="type-who">ABR → inter-area</div>
    </div>
    <div class="lsa-card-mini" style="border-color:var(--lsa4)" onclick="showSection('lsa4',null)">
      <div class="type-badge" style="color:var(--lsa4)">T4</div>
      <div class="type-name" style="color:var(--lsa4)">ASBR Summary</div>
      <div class="type-who">ABR → localise ASBR</div>
    </div>
    <div class="lsa-card-mini" style="border-color:var(--lsa5)" onclick="showSection('lsa5',null)">
      <div class="type-badge" style="color:var(--lsa5)">T5</div>
      <div class="type-name" style="color:var(--lsa5)">AS External</div>
      <div class="type-who">ASBR → domaine entier</div>
    </div>
  </div>

  <div class="info-box" style="background:var(--panel2)">
    <div class="field"><div class="field-label">LSDB</div><div class="field-val">Base de données commune à tous les routeurs d'une même area — contient tous les LSA reçus</div></div>
    <div class="field"><div class="field-label">Flooding</div><div class="field-val">Mécanisme de propagation des LSA — un routeur reçoit un LSA et le retransmet sur toutes ses interfaces OSPF (sauf celle de réception)</div></div>
    <div class="field"><div class="field-label">Portée</div><div class="field-val">Chaque type de LSA a une portée limitée : <span class="hl-c">intra-area</span>, <span class="hl-y">inter-area</span>, ou <span class="hl-r">domaine entier</span></div></div>
  </div>

</div>

<!-- ═══════════════════ LSA TYPE 1 ═══════════════════ -->
<div class="section" id="section-lsa1">

  <div class="sec-title" style="color:var(--lsa1)">Type 1 — Router LSA</div>
  <p class="sec-sub">Le LSA le plus fondamental. Chaque routeur OSPF en génère un pour décrire ses propres interfaces et liens actifs dans une area donnée.</p>

  <div class="info-box accent-cyan">
    <h3 style="color:var(--lsa1)">// DÉFINITION</h3>
    <div class="field"><div class="field-label">Généré par</div><div class="field-val"><span class="hl-c">Tous les routeurs OSPF</span> — sans exception</div></div>
    <div class="field"><div class="field-label">Portée</div><div class="field-val"><span class="hl-c">Intra-area uniquement</span> — ne franchit jamais les frontières d'area</div></div>
    <div class="field"><div class="field-label">Link State ID</div><div class="field-val">= <span class="hl-c">Router ID</span> du routeur qui le génère</div></div>
    <div class="field"><div class="field-label">Contenu</div><div class="field-val">Liste de tous les liens du routeur dans cette area (interfaces, coûts, types de liens)</div></div>
    <div class="field"><div class="field-label">Dans la table</div><div class="field-val">Visible avec <code>show ip ospf database router</code></div></div>
  </div>

  <div class="topo-wrap">
    <div class="topo-title">// PROPAGATION DU LSA TYPE 1 — reste dans Area 1</div>
    <svg viewBox="0 0 600 220">
      <!-- Area 0 -->
      <rect x="10" y="10" width="580" height="80" rx="6" fill="#060d18" stroke="#1a3a5c" stroke-width="1.2" stroke-dasharray="5 3" opacity="0.7"/>
      <text x="26" y="28" font-family="Rajdhani" font-size="11" fill="#00cfff" letter-spacing="1">AREA 0</text>

      <!-- Area 1 -->
      <rect x="10" y="110" width="580" height="100" rx="6" fill="#06140a" stroke="#1a4a2a" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="26" y="128" font-family="Rajdhani" font-size="11" fill="#00e87a" letter-spacing="1">AREA 1 — LSA Type 1 circule ICI uniquement</text>

      <!-- Routers Area 0 -->
      <circle cx="150" cy="50" r="24" fill="#0a1a28" stroke="#00cfff" stroke-width="1.5"/>
      <text x="150" y="46" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R1</text>
      <text x="150" y="58" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#3a6a8a">1.1.1.1</text>

      <circle cx="300" cy="50" r="24" fill="#0a1a28" stroke="#00e87a" stroke-width="2"/>
      <text x="300" y="46" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R2</text>
      <text x="300" y="58" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#00e87a">ABR</text>

      <line x1="174" y1="50" x2="276" y2="50" stroke="#00cfff" stroke-width="1.5" opacity="0.4"/>

      <!-- Routers Area 1 -->
      <circle cx="150" cy="165" r="24" fill="#060d08" stroke="#00e87a" stroke-width="1.5"/>
      <text x="150" y="161" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00e87a">R6</text>
      <text x="150" y="173" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">6.6.6.6</text>

      <circle cx="300" cy="165" r="24" fill="#060d08" stroke="#00e87a" stroke-width="1.5"/>
      <text x="300" y="161" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00e87a">R7</text>
      <text x="300" y="173" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">7.7.7.7</text>

      <circle cx="450" cy="165" r="24" fill="#060d08" stroke="#00e87a" stroke-width="1.5"/>
      <text x="450" y="161" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00e87a">R8</text>
      <text x="450" y="173" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">8.8.8.8</text>

      <!-- Links Area 1 -->
      <line x1="174" y1="165" x2="276" y2="165" stroke="#00e87a" stroke-width="1.5" opacity="0.5"/>
      <line x1="324" y1="165" x2="426" y2="165" stroke="#00e87a" stroke-width="1.5" opacity="0.5"/>
      <line x1="300" y1="74" x2="300" y2="141" stroke="#00e87a" stroke-width="1.5" opacity="0.5"/>

      <!-- LSA T1 animated flows in Area 1 -->
      <circle r="5" fill="#00cfff" opacity="0">
        <animateMotion dur="2.5s" repeatCount="indefinite" begin="0s" path="M150,165 L300,165 L450,165"/>
        <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.05;0.9;1" dur="2.5s" repeatCount="indefinite"/>
      </circle>
      <circle r="5" fill="#00cfff" opacity="0">
        <animateMotion dur="2.5s" repeatCount="indefinite" begin="1.2s" path="M450,165 L300,165 L150,165"/>
        <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.05;0.9;1" dur="2.5s" repeatCount="indefinite" begin="1.2s"/>
      </circle>

      <!-- BLOCKER at ABR -->
      <rect x="280" y="85" width="40" height="18" rx="3" fill="#1f0a0e" stroke="#ff3a5c" stroke-width="1"/>
      <text x="300" y="97" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ff3a5c">STOP</text>
      <text x="300" y="105" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ff6070">non propagé</text>

      <text x="500" y="165" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#00cfff">← LSA T1 circule</text>
      <text x="500" y="178" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#1a4a2a">dans Area 1</text>
    </svg>
  </div>

  <div class="info-box" style="background:var(--panel2); margin-top:12px">
    <h3>// TYPES DE LIENS DANS UN LSA TYPE 1</h3>
    <table class="data-table" style="margin-top:10px">
      <thead><tr><th>Type de lien</th><th>Code</th><th>Description</th></tr></thead>
      <tbody>
        <tr><td><span class="hl-c">Point-to-Point</span></td><td><code>1</code></td><td>Lien direct entre 2 routeurs (serial, /30)</td></tr>
        <tr><td><span class="hl-g">Transit</span></td><td><code>2</code></td><td>Interface connectée à un réseau broadcast (Ethernet avec DR)</td></tr>
        <tr><td><span class="hl-y">Stub</span></td><td><code>3</code></td><td>Réseau sans autre routeur OSPF (LAN terminal)</td></tr>
        <tr><td><span class="hl-o">Virtual Link</span></td><td><code>4</code></td><td>Lien virtuel pour connecter une area disjointe</td></tr>
      </tbody>
    </table>
  </div>

  <div class="quiz-wrap">
    <div class="quiz-q">❓ Un routeur R1 dans Area 1 génère un LSA Type 1. Jusqu'où ce LSA peut-il se propager ?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','Le LSA Type 1 ne franchit pas les ABR.')">Dans tout le domaine OSPF</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'correct','✅ Exact ! Le LSA Type 1 est limité à l\'area dans laquelle il a été généré.')">Uniquement dans Area 1</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','Le LSA Type 1 ne franchit pas les ABR.')">Dans Area 1 et Area 0 uniquement</button>
    </div>
    <div class="quiz-feedback"></div>
  </div>

</div>

<!-- ═══════════════════ LSA TYPE 2 ═══════════════════ -->
<div class="section" id="section-lsa2">

  <div class="sec-title" style="color:var(--lsa2)">Type 2 — Network LSA</div>
  <p class="sec-sub">Généré uniquement sur les réseaux <strong>multi-accès (broadcast)</strong> comme Ethernet, par le routeur élu <strong>DR (Designated Router)</strong>. Il représente le segment réseau et liste tous ses voisins.</p>

  <div class="info-box accent-green">
    <h3 style="color:var(--lsa2)">// DÉFINITION</h3>
    <div class="field"><div class="field-label">Généré par</div><div class="field-val"><span class="hl-g">Le DR uniquement</span> — pas le BDR, pas les DROther</div></div>
    <div class="field"><div class="field-label">Portée</div><div class="field-val"><span class="hl-g">Intra-area uniquement</span> — comme le Type 1</div></div>
    <div class="field"><div class="field-label">Link State ID</div><div class="field-val">= <span class="hl-g">Adresse IP de l'interface DR</span> sur le segment</div></div>
    <div class="field"><div class="field-label">Contenu</div><div class="field-val">Masque du réseau + liste des Router IDs de tous les routeurs connectés au segment</div></div>
    <div class="field"><div class="field-label">Condition</div><div class="field-val">N'existe <span class="hl-r">PAS</span> sur les liens point-à-point (pas de DR élection en P2P)</div></div>
    <div class="field"><div class="field-label">Dans la table</div><div class="field-val"><code>show ip ospf database network</code></div></div>
  </div>

  <div class="topo-wrap">
    <div class="topo-title">// ÉLECTION DR/BDR ET LSA TYPE 2 sur segment Ethernet</div>
    <svg viewBox="0 0 600 240">
      <!-- Ethernet segment -->
      <rect x="60" y="95" width="480" height="12" rx="3" fill="#1a3a5c" stroke="#00cfff" stroke-width="1" opacity="0.6"/>
      <text x="300" y="128" text-anchor="middle" font-family="Share Tech Mono" font-size="9" fill="#3a6a8a">Segment Ethernet 10.0.1.0/24</text>

      <!-- Routers on segment -->
      <!-- R1 - DR -->
      <circle cx="120" cy="65" r="28" fill="#0a1a28" stroke="#00e87a" stroke-width="2.5"/>
      <text x="120" y="61" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="13" fill="#00cfff">R1</text>
      <text x="120" y="73" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#00e87a">DR ★</text>
      <line x1="120" y1="93" x2="120" y2="107" stroke="#00e87a" stroke-width="2"/>
      <rect x="78" y="20" width="84" height="18" rx="3" fill="#0a1f12" stroke="#00e87a" stroke-width="1"/>
      <text x="120" y="32" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#00e87a">Génère LSA T2</text>

      <!-- R2 - BDR -->
      <circle cx="240" cy="65" r="28" fill="#0a1a28" stroke="#00cfff" stroke-width="1.5"/>
      <text x="240" y="61" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="13" fill="#00cfff">R2</text>
      <text x="240" y="73" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#3a8a9a">BDR</text>
      <line x1="240" y1="93" x2="240" y2="107" stroke="#00cfff" stroke-width="1.5" opacity="0.6"/>

      <!-- R3 - DROther -->
      <circle cx="360" cy="65" r="28" fill="#0a1a28" stroke="#3a5a6a" stroke-width="1.5"/>
      <text x="360" y="61" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="13" fill="#8ab0c0">R3</text>
      <text x="360" y="73" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#3a5a6a">DROther</text>
      <line x1="360" y1="93" x2="360" y2="107" stroke="#3a5a6a" stroke-width="1.5" opacity="0.6"/>

      <!-- R4 - DROther -->
      <circle cx="480" cy="65" r="28" fill="#0a1a28" stroke="#3a5a6a" stroke-width="1.5"/>
      <text x="480" y="61" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="13" fill="#8ab0c0">R4</text>
      <text x="480" y="73" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#3a5a6a">DROther</text>
      <line x1="480" y1="93" x2="480" y2="107" stroke="#3a5a6a" stroke-width="1.5" opacity="0.6"/>

      <!-- Adjacency lines (DROther only talk to DR/BDR) -->
      <line x1="140" y1="55" x2="220" y2="55" stroke="#00e87a" stroke-width="1.5" stroke-dasharray="4 2" opacity="0.5"/>

      <!-- Content of LSA T2 -->
      <rect x="60" y="155" width="480" height="70" rx="6" fill="#0a1f12" stroke="#00e87a" stroke-width="1"/>
      <text x="80" y="172" font-family="Share Tech Mono" font-size="8" fill="#00e87a">Contenu du Network LSA (Type 2) généré par R1 (DR) :</text>
      <text x="80" y="188" font-family="Share Tech Mono" font-size="8" fill="#3a8a5a">Link State ID : 10.0.1.1 (IP DR)   Mask : 255.255.255.0</text>
      <text x="80" y="202" font-family="Share Tech Mono" font-size="8" fill="#3a8a5a">Attached Routers : 1.1.1.1  2.2.2.2  3.3.3.3  4.4.4.4</text>
      <text x="80" y="216" font-family="Share Tech Mono" font-size="8" fill="#1a4a2a">→ liste tous les routeurs sur ce segment</text>

      <!-- Animated LSA T2 flood -->
      <circle r="5" fill="#00e87a" opacity="0">
        <animateMotion dur="2s" repeatCount="indefinite" path="M120,65 L240,65 L360,65 L480,65"/>
        <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.05;0.9;1" dur="2s" repeatCount="indefinite"/>
      </circle>
    </svg>
  </div>

  <div class="info-box" style="background:var(--panel2)">
    <h3>// ÉLECTION DR — RÈGLES</h3>
    <div class="field"><div class="field-label">Priorité</div><div class="field-val">Le routeur avec la <span class="hl-g">priorité OSPF la plus haute</span> (défaut = 1, max = 255) devient DR</div></div>
    <div class="field"><div class="field-label">Départage</div><div class="field-val">En cas d'égalité → le <span class="hl-g">Router ID le plus élevé</span> l'emporte</div></div>
    <div class="field"><div class="field-label">Priorité 0</div><div class="field-val">Un routeur avec priorité 0 <span class="hl-r">ne peut jamais devenir DR ou BDR</span></div></div>
    <div class="field"><div class="field-label">Non-préemptif</div><div class="field-val">L'élection n'est <span class="hl-y">pas relancée</span> si un routeur avec une meilleure priorité arrive plus tard</div></div>
    <div class="field"><div class="field-label">Commande</div><div class="field-val"><code>ip ospf priority [0-255]</code> sur l'interface</div></div>
  </div>

  <div class="quiz-wrap">
    <div class="quiz-q">❓ Sur un lien série point-à-point entre R1 et R2, combien de LSA Type 2 sont générés ?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','Il n\'y a pas d\'élection DR/BDR sur les liens P2P.')">1 — par le DR élu</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','Il n\'y a pas d\'élection DR/BDR sur les liens P2P.')">2 — un par routeur</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'correct','✅ Correct ! Sur un lien P2P, il n\'y a pas d\'élection DR/BDR donc aucun LSA Type 2 n\'est généré.')">0 — aucun</button>
    </div>
    <div class="quiz-feedback"></div>
  </div>

</div>

<!-- ═══════════════════ LSA TYPE 3 ═══════════════════ -->
<div class="section" id="section-lsa3">

  <div class="sec-title" style="color:var(--lsa3)">Type 3 — Summary LSA</div>
  <p class="sec-sub">La clé du routage <strong>inter-area</strong>. Généré par les ABR pour annoncer des réseaux d'une area vers les autres areas. C'est lui qui permet à PC1 de joindre PC4 dans votre lab !</p>

  <div class="info-box accent-yellow">
    <h3 style="color:var(--lsa3)">// DÉFINITION</h3>
    <div class="field"><div class="field-label">Généré par</div><div class="field-val"><span class="hl-y">Les ABR (Area Border Routers)</span> uniquement</div></div>
    <div class="field"><div class="field-label">Portée</div><div class="field-val"><span class="hl-y">Inter-area</span> — traverse les frontières d'areas VIA Area 0</div></div>
    <div class="field"><div class="field-label">Link State ID</div><div class="field-val">= <span class="hl-y">Adresse du réseau annoncé</span></div></div>
    <div class="field"><div class="field-label">Contenu</div><div class="field-val">Réseau de destination + masque + coût depuis l'ABR</div></div>
    <div class="field"><div class="field-label">Résultat table</div><div class="field-val">Apparaît comme <code>O IA</code> dans la table de routage des routeurs non-ABR</div></div>
    <div class="field"><div class="field-label">Dans la table</div><div class="field-val"><code>show ip ospf database summary</code></div></div>
  </div>

  <div class="topo-wrap">
    <div class="topo-title">// PROPAGATION LSA TYPE 3 — Area 1 vers Area 0 vers Area 2</div>
    <svg viewBox="0 0 700 280">
      <!-- Areas -->
      <rect x="10" y="10" width="200" height="260" rx="6" fill="#06140a" stroke="#1a4a2a" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="110" y="28" text-anchor="middle" font-family="Rajdhani" font-size="11" fill="#00e87a" letter-spacing="1">AREA 1</text>

      <rect x="240" y="10" width="200" height="260" rx="6" fill="#060d18" stroke="#1a3a5c" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="340" y="28" text-anchor="middle" font-family="Rajdhani" font-size="11" fill="#00cfff" letter-spacing="1">AREA 0</text>

      <rect x="470" y="10" width="200" height="260" rx="6" fill="#0e100a" stroke="#3a4a1a" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="570" y="28" text-anchor="middle" font-family="Rajdhani" font-size="11" fill="#a0c040" letter-spacing="1">AREA 2</text>

      <!-- Routers -->
      <!-- R6 Area 1 -->
      <circle cx="90" cy="155" r="26" fill="#060d08" stroke="#00e87a" stroke-width="1.5"/>
      <text x="90" y="151" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00e87a">R6</text>
      <text x="90" y="163" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">192.168.6.0/24</text>

      <!-- R2 ABR -->
      <circle cx="220" cy="155" r="26" fill="#0a1a28" stroke="#ffd23f" stroke-width="2.5"/>
      <text x="220" y="151" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#ffd23f">R2</text>
      <text x="220" y="163" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">ABR</text>

      <!-- R3 Area 0 -->
      <circle cx="340" cy="155" r="26" fill="#060d18" stroke="#00cfff" stroke-width="1.5"/>
      <text x="340" y="151" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R3</text>
      <text x="340" y="163" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#3a6a8a">backbone</text>

      <!-- R4 ABR -->
      <circle cx="460" cy="155" r="26" fill="#0a1a28" stroke="#ffd23f" stroke-width="2.5"/>
      <text x="460" y="151" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#ffd23f">R4</text>
      <text x="460" y="163" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">ABR</text>

      <!-- R8 Area 2 -->
      <circle cx="580" cy="155" r="26" fill="#0a120a" stroke="#a0c040" stroke-width="1.5"/>
      <text x="580" y="151" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#a0c040">R8</text>
      <text x="580" y="163" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#506020">192.168.8.0/24</text>

      <!-- Links -->
      <line x1="116" y1="155" x2="194" y2="155" stroke="#00e87a" stroke-width="1.5" opacity="0.5"/>
      <line x1="246" y1="155" x2="314" y2="155" stroke="#00cfff" stroke-width="1.5" opacity="0.5"/>
      <line x1="366" y1="155" x2="434" y2="155" stroke="#00cfff" stroke-width="1.5" opacity="0.5"/>
      <line x1="486" y1="155" x2="554" y2="155" stroke="#a0c040" stroke-width="1.5" opacity="0.5"/>

      <!-- LSA T3 flow R2 generates for Area 1 networks -->
      <text x="110" y="80" text-anchor="middle" font-family="Share Tech Mono" font-size="7.5" fill="#00e87a">192.168.6.0/24</text>
      <text x="110" y="92" text-anchor="middle" font-family="Share Tech Mono" font-size="7.5" fill="#00e87a">dans Area 1</text>

      <!-- Arrow annotations -->
      <text x="220" y="105" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">① R2 lit LSA T1</text>
      <text x="220" y="116" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">de R6</text>
      <text x="220" y="128" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">② génère LSA T3</text>
      <text x="220" y="139" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">vers Area 0</text>

      <text x="460" y="105" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">③ R4 reçoit LSA T3</text>
      <text x="460" y="116" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">d'Area 0</text>
      <text x="460" y="128" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">④ re-génère LSA T3</text>
      <text x="460" y="139" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">vers Area 2</text>

      <!-- Result in routing table -->
      <rect x="490" y="195" width="180" height="60" rx="4" fill="#0a120a" stroke="#a0c040" stroke-width="1"/>
      <text x="500" y="210" font-family="Share Tech Mono" font-size="7.5" fill="#a0c040">Table de R8 :</text>
      <text x="500" y="224" font-family="Share Tech Mono" font-size="7.5" fill="#a0c040">O IA 192.168.6.0/24</text>
      <text x="500" y="236" font-family="Share Tech Mono" font-size="7.5" fill="#506020">  [110/x] via 10.0.x.x</text>
      <text x="500" y="248" font-family="Share Tech Mono" font-size="7" fill="#304010">← route inter-area !</text>

      <!-- Animated LSA T3 -->
      <circle r="5" fill="#ffd23f" opacity="0">
        <animateMotion dur="3s" repeatCount="indefinite" path="M220,155 L340,155 L460,155 L580,155"/>
        <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.05;0.9;1" dur="3s" repeatCount="indefinite"/>
      </circle>
      <circle r="4" fill="#ffd23f" opacity="0">
        <animateMotion dur="3s" repeatCount="indefinite" begin="1.5s" path="M580,155 L460,155 L340,155 L220,155"/>
        <animate attributeName="opacity" values="0;0.6;0.6;0" keyTimes="0;0.05;0.9;1" dur="3s" repeatCount="indefinite" begin="1.5s"/>
      </circle>
    </svg>
  </div>

  <div class="info-box accent-yellow" style="margin-top:12px">
    <h3>// POINT CRITIQUE — Lien avec votre lab</h3>
    Dans votre lab GNS3 : quand <strong>PC4 pinguait PC1 avec timeout</strong>, la raison était l'absence de LSA Type 3 corrects. Une fois Area 1 correctement intercalée entre Area 0 et Area 2 :<br><br>
    R3 (ABR Area1↔Area2) génère des LSA Type 3 → <code>O IA 192.168.1.0/24</code> apparaît dans la table de R4 → PC4 sait où envoyer ses paquets vers PC1. ✅
  </div>

  <div class="quiz-wrap">
    <div class="quiz-q">❓ Quel code apparaît dans la table de routage pour une route apprise via LSA Type 3 ?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','O désigne une route OSPF intra-area (LSA Type 1/2).')">O</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'correct','✅ Parfait ! O IA = OSPF Inter-Area, issu des LSA Type 3 générés par les ABR.')">O IA</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','O E2 désigne une route externe OSPF (LSA Type 5).')">O E2</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','B désigne BGP, pas OSPF.')">B</button>
    </div>
    <div class="quiz-feedback"></div>
  </div>

</div>

<!-- ═══════════════════ LSA TYPE 4 ═══════════════════ -->
<div class="section" id="section-lsa4">

  <div class="sec-title" style="color:var(--lsa4)">Type 4 — ASBR Summary LSA</div>
  <p class="sec-sub">Souvent oublié, ce LSA est indispensable pour que les routeurs d'autres areas puissent <strong>localiser l'ASBR</strong> (le routeur qui redistribue des routes externes). Il répond à la question : <em>"Où est l'ASBR ?"</em></p>

  <div class="info-box accent-orange">
    <h3 style="color:var(--lsa4)">// DÉFINITION</h3>
    <div class="field"><div class="field-label">Généré par</div><div class="field-val"><span class="hl-o">L'ABR</span> qui est adjacent à l'ASBR</div></div>
    <div class="field"><div class="field-label">Portée</div><div class="field-val"><span class="hl-o">Tout le domaine OSPF</span> sauf l'area de l'ASBR lui-même</div></div>
    <div class="field"><div class="field-label">Link State ID</div><div class="field-val">= <span class="hl-o">Router ID de l'ASBR</span></div></div>
    <div class="field"><div class="field-label">Contenu</div><div class="field-val">Router ID de l'ASBR + coût pour l'atteindre</div></div>
    <div class="field"><div class="field-label">Pourquoi nécessaire ?</div><div class="field-val">Sans lui, les routeurs distants reçoivent des LSA Type 5 mais ne savent pas <span class="hl-r">par où atteindre l'ASBR</span></div></div>
    <div class="field"><div class="field-label">Dans la table</div><div class="field-val"><code>show ip ospf database asbr-summary</code></div></div>
  </div>

  <div class="topo-wrap">
    <div class="topo-title">// RÔLE DU LSA TYPE 4 — localiser l'ASBR depuis d'autres areas</div>
    <svg viewBox="0 0 700 260">
      <!-- Areas -->
      <rect x="10" y="10" width="180" height="240" rx="6" fill="#06140a" stroke="#1a4a2a" stroke-width="1.2" stroke-dasharray="5 3" opacity="0.8"/>
      <text x="100" y="26" text-anchor="middle" font-family="Rajdhani" font-size="10" fill="#00e87a">AREA 1</text>

      <rect x="210" y="10" width="250" height="240" rx="6" fill="#060d18" stroke="#1a3a5c" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="335" y="26" text-anchor="middle" font-family="Rajdhani" font-size="10" fill="#00cfff">AREA 0</text>
      <text x="335" y="38" text-anchor="middle" font-family="Rajdhani" font-size="9" fill="#1a3a5c">(ASBR est ici)</text>

      <rect x="480" y="10" width="210" height="240" rx="6" fill="#120c06" stroke="#4a2a1a" stroke-width="1.2" stroke-dasharray="5 3" opacity="0.8"/>
      <text x="585" y="26" text-anchor="middle" font-family="Rajdhani" font-size="10" fill="#ff8c00">AREA 2</text>

      <!-- Routers -->
      <circle cx="100" cy="140" r="26" fill="#060d08" stroke="#00e87a" stroke-width="1.5"/>
      <text x="100" y="136" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00e87a">R6</text>
      <text x="100" y="170" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">besoin de T4</text>
      <text x="100" y="181" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#1a4a2a">pour joindre ASBR</text>

      <circle cx="230" cy="140" r="26" fill="#0a1a28" stroke="#ffd23f" stroke-width="2"/>
      <text x="230" y="136" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#ffd23f">R2</text>
      <text x="230" y="148" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">ABR</text>
      <text x="230" y="170" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">génère LSA T4</text>
      <text x="230" y="181" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ffd23f">vers Area 1</text>

      <circle cx="350" cy="100" r="26" fill="#060d18" stroke="#00cfff" stroke-width="1.5"/>
      <text x="350" y="96" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R3</text>
      <text x="350" y="108" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#3a6a8a">backbone</text>

      <!-- ASBR R5 -->
      <circle cx="430" cy="140" r="28" fill="#0d0a06" stroke="#ff3a5c" stroke-width="2.5"/>
      <text x="430" y="135" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#ff3a5c">R5</text>
      <text x="430" y="147" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ff3a5c">ASBR</text>
      <text x="430" y="158" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#8a1a2a">5.5.5.5</text>
      <circle cx="430" cy="140" r="33" fill="none" stroke="#ff3a5c" stroke-width="1" stroke-dasharray="3 2" opacity="0.4"/>

      <circle cx="560" cy="140" r="26" fill="#120c06" stroke="#ff8c00" stroke-width="1.5"/>
      <text x="560" y="136" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#ff8c00">R4</text>
      <text x="560" y="148" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#8a4a00">ABR</text>
      <text x="560" y="170" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ff8c00">génère LSA T4</text>
      <text x="560" y="181" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ff8c00">vers Area 2</text>

      <!-- Links -->
      <line x1="126" y1="140" x2="204" y2="140" stroke="#00e87a" stroke-width="1.5" opacity="0.5"/>
      <line x1="256" y1="140" x2="402" y2="140" stroke="#00cfff" stroke-width="1.5" opacity="0.5"/>
      <line x1="458" y1="140" x2="534" y2="140" stroke="#ff8c00" stroke-width="1.5" opacity="0.5"/>
      <line x1="350" y1="126" x2="350" y2="140" stroke="#00cfff" stroke-width="1.5" opacity="0.3"/>
      <line x1="350" y1="140" x2="402" y2="140" stroke="#00cfff" stroke-width="1.5" opacity="0.3"/>

      <!-- LSA T4 animation -->
      <circle r="5" fill="#ff8c00" opacity="0">
        <animateMotion dur="3s" repeatCount="indefinite" path="M430,140 L256,140 L126,140"/>
        <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.05;0.9;1" dur="3s" repeatCount="indefinite"/>
      </circle>
      <circle r="5" fill="#ff8c00" opacity="0">
        <animateMotion dur="3s" repeatCount="indefinite" begin="1.5s" path="M430,140 L458,140 L560,140"/>
        <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.05;0.9;1" dur="3s" repeatCount="indefinite" begin="1.5s"/>
      </circle>

      <!-- External cloud -->
      <ellipse cx="430" cy="220" rx="50" ry="20" fill="#0d0608" stroke="#ff3a5c" stroke-width="1" stroke-dasharray="4 2" opacity="0.6"/>
      <text x="430" y="225" text-anchor="middle" font-family="Share Tech Mono" font-size="8" fill="#ff3a5c">BGP / RIP</text>
      <line x1="430" y1="168" x2="430" y2="200" stroke="#ff3a5c" stroke-width="1.5" stroke-dasharray="4 2" opacity="0.5"/>
    </svg>
  </div>

  <div class="info-box" style="background:var(--panel2)">
    <h3>// RELATION TYPE 4 ↔ TYPE 5</h3>
    Le LSA Type 4 et le LSA Type 5 fonctionnent <strong>toujours en tandem</strong> :<br><br>
    <span class="hl-r">Type 5</span> dit <em>"voici une route externe : 8.8.8.0/24 accessible via ASBR 5.5.5.5"</em><br>
    <span class="hl-o">Type 4</span> dit <em>"pour atteindre l'ASBR 5.5.5.5, passe par moi (l'ABR)"</em><br><br>
    Sans le Type 4, les routeurs distants reçoivent le Type 5 mais <span class="hl-r">ne savent pas comment joindre l'ASBR</span> → les routes externes sont inutilisables.
  </div>

  <div class="quiz-wrap">
    <div class="quiz-q">❓ Qui génère le LSA Type 4 ?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','L\'ASBR génère le Type 5, pas le Type 4.')">L'ASBR lui-même</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'correct','✅ Exact ! L\'ABR adjacent à l\'ASBR génère le Type 4 pour annoncer où se trouve l\'ASBR aux autres areas.')">L'ABR adjacent à l'ASBR</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','Le DR gère les LSA Type 2, pas le Type 4.')">Le DR du segment</button>
    </div>
    <div class="quiz-feedback"></div>
  </div>

</div>

<!-- ═══════════════════ LSA TYPE 5 ═══════════════════ -->
<div class="section" id="section-lsa5">

  <div class="sec-title" style="color:var(--lsa5)">Type 5 — AS External LSA</div>
  <p class="sec-sub">Le LSA qui <strong>sort du domaine OSPF</strong> pour annoncer des routes apprises d'autres protocoles (BGP, RIP, statiques...). Généré par l'ASBR, il se propage dans <strong>tout le domaine OSPF</strong>.</p>

  <div class="info-box accent-red">
    <h3 style="color:var(--lsa5)">// DÉFINITION</h3>
    <div class="field"><div class="field-label">Généré par</div><div class="field-val"><span class="hl-r">L'ASBR (AS Boundary Router)</span> — le routeur qui fait la redistribution</div></div>
    <div class="field"><div class="field-label">Portée</div><div class="field-val"><span class="hl-r">Tout le domaine OSPF</span> — toutes les areas normales (sauf Stub/NSSA)</div></div>
    <div class="field"><div class="field-label">Link State ID</div><div class="field-val">= <span class="hl-r">Adresse du réseau externe</span> annoncé</div></div>
    <div class="field"><div class="field-label">Contenu</div><div class="field-val">Réseau externe + masque + Router ID de l'ASBR + métrique + type (E1 ou E2)</div></div>
    <div class="field"><div class="field-label">Résultat table</div><div class="field-val"><code>O E1</code> ou <code>O E2</code> dans la table de routage</div></div>
    <div class="field"><div class="field-label">Dans la table</div><div class="field-val"><code>show ip ospf database external</code></div></div>
  </div>

  <div class="info-box" style="background:var(--panel2); margin-top:12px">
    <h3>// E1 vs E2 — différence fondamentale</h3>
    <table class="data-table" style="margin-top:10px">
      <thead><tr><th>Type</th><th>Métrique</th><th>Calcul</th><th>Usage</th></tr></thead>
      <tbody>
        <tr>
          <td><span class="hl-o">E1</span></td>
          <td>Croissante</td>
          <td>Coût externe + coût interne OSPF jusqu'à l'ASBR</td>
          <td>Préféré quand plusieurs ASBR existent — choisit le plus proche</td>
        </tr>
        <tr>
          <td><span class="hl-r">E2</span> (défaut)</td>
          <td>Fixe</td>
          <td>Coût externe seulement — le coût interne est ignoré</td>
          <td>Simple, mais ne différencie pas 2 ASBR équidistants</td>
        </tr>
      </tbody>
    </table>
  </div>

  <div class="topo-wrap">
    <div class="topo-title">// REDISTRIBUTION ET PROPAGATION LSA TYPE 5</div>
    <svg viewBox="0 0 700 240">
      <!-- Areas -->
      <rect x="10" y="20" width="580" height="100" rx="6" fill="#060d18" stroke="#1a3a5c" stroke-width="1.5" stroke-dasharray="5 3"/>
      <text x="300" y="36" text-anchor="middle" font-family="Rajdhani" font-size="11" fill="#00cfff" letter-spacing="1">DOMAINE OSPF COMPLET — LSA T5 se propage partout</text>

      <!-- External -->
      <rect x="10" y="150" width="580" height="70" rx="6" fill="#140606" stroke="#4a1a1a" stroke-width="1.2" stroke-dasharray="5 3" opacity="0.7"/>
      <text x="300" y="168" text-anchor="middle" font-family="Rajdhani" font-size="10" fill="#ff3a5c">RÉSEAU EXTERNE (BGP / RIP / statiques)</text>
      <text x="300" y="205" text-anchor="middle" font-family="Share Tech Mono" font-size="10" fill="#ff6070">10.100.0.0/16  ·  172.16.0.0/12  ·  8.8.8.0/24</text>

      <!-- Routers -->
      <circle cx="80" cy="70" r="24" fill="#0a1a28" stroke="#00cfff" stroke-width="1.5"/>
      <text x="80" y="74" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R1</text>

      <circle cx="200" cy="70" r="24" fill="#0a1a28" stroke="#00cfff" stroke-width="1.5"/>
      <text x="200" y="74" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R2</text>

      <circle cx="330" cy="70" r="24" fill="#0a1a28" stroke="#00cfff" stroke-width="1.5"/>
      <text x="330" y="74" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R3</text>

      <circle cx="460" cy="70" r="24" fill="#0a1a28" stroke="#00cfff" stroke-width="1.5"/>
      <text x="460" y="74" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#00cfff">R4</text>

      <!-- ASBR R5 -->
      <circle cx="570" cy="70" r="26" fill="#0d0608" stroke="#ff3a5c" stroke-width="2.5"/>
      <text x="570" y="65" text-anchor="middle" font-family="Rajdhani" font-weight="700" font-size="12" fill="#ff3a5c">R5</text>
      <text x="570" y="77" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ff3a5c">ASBR</text>
      <line x1="570" y1="96" x2="570" y2="150" stroke="#ff3a5c" stroke-width="1.5" stroke-dasharray="4 2" opacity="0.6"/>
      <text x="570" y="140" text-anchor="middle" font-family="Share Tech Mono" font-size="7" fill="#ff3a5c">redistribute</text>

      <!-- Links -->
      <line x1="104" y1="70" x2="176" y2="70" stroke="#00cfff" stroke-width="1.5" opacity="0.4"/>
      <line x1="224" y1="70" x2="306" y2="70" stroke="#00cfff" stroke-width="1.5" opacity="0.4"/>
      <line x1="354" y1="70" x2="436" y2="70" stroke="#00cfff" stroke-width="1.5" opacity="0.4"/>
      <line x1="484" y1="70" x2="544" y2="70" stroke="#00cfff" stroke-width="1.5" opacity="0.4"/>

      <!-- LSA T5 flood -->
      <circle r="5" fill="#ff3a5c" opacity="0">
        <animateMotion dur="3.5s" repeatCount="indefinite" path="M570,70 L460,70 L330,70 L200,70 L80,70"/>
        <animate attributeName="opacity" values="0;1;1;0" keyTimes="0;0.05;0.9;1" dur="3.5s" repeatCount="indefinite"/>
      </circle>
      <circle r="4" fill="#ff3a5c" opacity="0">
        <animateMotion dur="3.5s" repeatCount="indefinite" begin="1.75s" path="M570,70 L460,70 L330,70 L200,70 L80,70"/>
        <animate attributeName="opacity" values="0;0.5;0.5;0" keyTimes="0;0.05;0.9;1" dur="3.5s" repeatCount="indefinite" begin="1.75s"/>
      </circle>

      <!-- Table result R1 -->
      <rect x="10" y="125" width="220" height="18" rx="3" fill="#1f0a0e" stroke="#ff3a5c" stroke-width="1"/>
      <text x="120" y="137" text-anchor="middle" font-family="Share Tech Mono" font-size="7.5" fill="#ff6070">O E2 10.100.0.0/16 [110/20] via ASBR</text>
    </svg>
  </div>

  <div class="info-box accent-red" style="margin-top:12px">
    <h3>// STUB AREAS — pourquoi bloquer les LSA Type 5 ?</h3>
    Dans une <strong>Stub Area</strong>, les LSA Type 5 (et Type 4) sont <span class="hl-r">bloqués</span> à la frontière de l'ABR. À la place, l'ABR injecte une <span class="hl-g">route par défaut</span> <code>O IA 0.0.0.0/0</code>.<br><br>
    <strong>Avantage :</strong> réduit la taille de la LSDB et de la table de routage sur les routeurs d'extrémité.<br>
    <strong>Variante :</strong> la <span class="hl-y">NSSA (Not-So-Stubby Area)</span> bloque les Type 5 mais utilise des <span class="hl-y">LSA Type 7</span> pour redistribuer localement.
  </div>

  <div class="quiz-wrap">
    <div class="quiz-q">❓ Quelle est la différence entre une route O E1 et O E2 dans la table de routage ?</div>
    <div class="quiz-options">
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','C\'est l\'inverse — E2 est la valeur par défaut.')">E1 est la valeur par défaut, E2 est optionnel</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'correct','✅ Exact ! E1 cumule coût externe + coût interne OSPF. E2 (défaut) garde uniquement le coût externe fixe.')">E1 cumule coût externe + interne, E2 garde le coût externe fixe</button>
      <button class="quiz-opt" onclick="checkQuiz(this,'wrong','Les deux types viennent de l\'ASBR.')">E1 vient du DR, E2 vient de l'ASBR</button>
    </div>
    <div class="quiz-feedback"></div>
  </div>

</div>

<!-- ═══════════════════ RÉCAP ═══════════════════ -->
<div class="section" id="section-recap">

  <div class="sec-title">∑ Tableau Récapitulatif</div>
  <p class="sec-sub">Tous les types de LSA OSPF en un seul coup d'œil.</p>

  <table class="data-table">
    <thead>
      <tr>
        <th>Type</th>
        <th>Nom</th>
        <th>Généré par</th>
        <th>Portée</th>
        <th>Code table</th>
        <th>Contenu clé</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong style="color:var(--lsa1)">T1</strong></td>
        <td>Router LSA</td>
        <td>Tous routeurs</td>
        <td style="color:var(--lsa1)">Intra-area</td>
        <td><code>O</code></td>
        <td>Interfaces + coûts du routeur</td>
      </tr>
      <tr>
        <td><strong style="color:var(--lsa2)">T2</strong></td>
        <td>Network LSA</td>
        <td>DR uniquement</td>
        <td style="color:var(--lsa2)">Intra-area</td>
        <td><code>O</code></td>
        <td>Routeurs sur segment broadcast</td>
      </tr>
      <tr>
        <td><strong style="color:var(--lsa3)">T3</strong></td>
        <td>Summary LSA</td>
        <td>ABR</td>
        <td style="color:var(--lsa3)">Inter-area</td>
        <td><code>O IA</code></td>
        <td>Réseaux d'autres areas</td>
      </tr>
      <tr>
        <td><strong style="color:var(--lsa4)">T4</strong></td>
        <td>ASBR Summary</td>
        <td>ABR (adj. ASBR)</td>
        <td style="color:var(--lsa4)">Domaine entier</td>
        <td><code>O IA</code></td>
        <td>Localisation de l'ASBR</td>
      </tr>
      <tr>
        <td><strong style="color:var(--lsa5)">T5</strong></td>
        <td>AS External</td>
        <td>ASBR</td>
        <td style="color:var(--lsa5)">Domaine entier</td>
        <td><code>O E1 / O E2</code></td>
        <td>Routes externes redistribuées</td>
      </tr>
    </tbody>
  </table>

  <div class="summary-grid">
    <div class="sum-card" style="border-color:var(--lsa1)">
      <div class="sum-type" style="color:var(--lsa1)">Type 1 — Router</div>
      <div class="sum-line">Qui : <span>Tous</span></div>
      <div class="sum-line">Portée : <span>Area locale</span></div>
      <div class="sum-line">Clé : <span>topologie interne</span></div>
    </div>
    <div class="sum-card" style="border-color:var(--lsa2)">
      <div class="sum-type" style="color:var(--lsa2)">Type 2 — Network</div>
      <div class="sum-line">Qui : <span>DR</span></div>
      <div class="sum-line">Portée : <span>Area locale</span></div>
      <div class="sum-line">Clé : <span>segment broadcast</span></div>
    </div>
    <div class="sum-card" style="border-color:var(--lsa3)">
      <div class="sum-type" style="color:var(--lsa3)">Type 3 — Summary</div>
      <div class="sum-line">Qui : <span>ABR</span></div>
      <div class="sum-line">Portée : <span>Inter-area</span></div>
      <div class="sum-line">Clé : <span>O IA dans tables</span></div>
    </div>
    <div class="sum-card" style="border-color:var(--lsa4)">
      <div class="sum-type" style="color:var(--lsa4)">Type 4 — ASBR Sum.</div>
      <div class="sum-line">Qui : <span>ABR adj. ASBR</span></div>
      <div class="sum-line">Portée : <span>Domaine entier</span></div>
      <div class="sum-line">Clé : <span>localise l'ASBR</span></div>
    </div>
    <div class="sum-card" style="border-color:var(--lsa5)">
      <div class="sum-type" style="color:var(--lsa5)">Type 5 — External</div>
      <div class="sum-line">Qui : <span>ASBR</span></div>
      <div class="sum-line">Portée : <span>Domaine entier</span></div>
      <div class="sum-line">Clé : <span>O E1 / O E2</span></div>
    </div>
  </div>

  <div class="info-box accent-cyan">
    <h3>// MOYEN MÉMO-TECHNIQUE</h3>
    <strong style="color:var(--lsa1)">1</strong> = <em>Routeur parle de lui-même</em><br>
    <strong style="color:var(--lsa2)">2</strong> = <em>DR parle du réseau (2 routeurs minimum sur segment)</em><br>
    <strong style="color:var(--lsa3)">3</strong> = <em>ABR fait le Summary (résumé inter-area)</em><br>
    <strong style="color:var(--lsa4)">4</strong> = <em>ABR dit "l'ASBR est là" (4 lettres : ASBR)</em><br>
    <strong style="color:var(--lsa5)">5</strong> = <em>ASBR exporte vers l'Extérieur (5 = Exit)</em>
  </div>

  <div class="info-box" style="background:var(--panel2); border-left:3px solid var(--purple)">
    <h3>// COMMANDES DE VÉRIFICATION</h3>
    <div class="field"><div class="field-label">LSDB complète</div><div class="field-val"><code>show ip ospf database</code></div></div>
    <div class="field"><div class="field-label">LSA Type 1</div><div class="field-val"><code>show ip ospf database router</code></div></div>
    <div class="field"><div class="field-label">LSA Type 2</div><div class="field-val"><code>show ip ospf database network</code></div></div>
    <div class="field"><div class="field-label">LSA Type 3</div><div class="field-val"><code>show ip ospf database summary</code></div></div>
    <div class="field"><div class="field-label">LSA Type 4</div><div class="field-val"><code>show ip ospf database asbr-summary</code></div></div>
    <div class="field"><div class="field-label">LSA Type 5</div><div class="field-val"><code>show ip ospf database external</code></div></div>
    <div class="field"><div class="field-label">Voisins OSPF</div><div class="field-val"><code>show ip ospf neighbor</code></div></div>
    <div class="field"><div class="field-label">Table routage</div><div class="field-val"><code>show ip route ospf</code></div></div>
  </div>

</div>

<!-- ═══════════════════ QUIZ 50 QUESTIONS ═══════════════════ -->
<div class="section" id="section-quiz">

<style>
.quiz-tabs { display:flex; gap:6px; flex-wrap:wrap; margin-bottom:20px; }
.qtab {
  padding:8px 16px; border-radius:4px; border:1px solid var(--border);
  background:var(--panel); font-family:'Rajdhani',sans-serif;
  font-size:0.8rem; font-weight:600; letter-spacing:0.08em;
  cursor:pointer; color:var(--dim); transition:all 0.2s;
}
.qtab:hover { color:var(--white); }
.qtab.qactive { color:var(--bg); }
.qsection { display:none; }
.qsection.qshow { display:block; animation: fadeSlide 0.3s ease; }
.score-badge {
  display:inline-flex; align-items:center; gap:6px;
  padding:4px 14px; border-radius:20px;
  font-family:'Share Tech Mono',monospace; font-size:0.75rem;
  border:1px solid; margin-left:8px;
}
.result-bar {
  margin-top:16px; background:var(--panel2); border:1px solid var(--border);
  border-radius:8px; padding:14px 18px;
  font-size:0.82rem; display:none;
}
.result-bar.show { display:block; }
</style>

  <div class="sec-title">❓ Quiz — 50 Questions</div>
  <p class="sec-sub">10 questions par type de LSA. Naviguez entre les blocs, répondez à toutes les questions et consultez votre score en bas de chaque section.</p>

  <!-- Quiz tab navigation -->
  <div class="quiz-tabs">
    <button class="qtab qactive" id="qtab-t1" style="background:var(--lsa1);border-color:var(--lsa1)" onclick="showQTab('t1')">Type 1 — Router LSA</button>
    <button class="qtab" id="qtab-t2" onclick="showQTab('t2')" style="border-color:var(--lsa2);color:var(--lsa2)">Type 2 — Network LSA</button>
    <button class="qtab" id="qtab-t3" onclick="showQTab('t3')" style="border-color:var(--lsa3);color:var(--lsa3)">Type 3 — Summary LSA</button>
    <button class="qtab" id="qtab-t4" onclick="showQTab('t4')" style="border-color:var(--lsa4);color:var(--lsa4)">Type 4 — ASBR Summary</button>
    <button class="qtab" id="qtab-t5" onclick="showQTab('t5')" style="border-color:var(--lsa5);color:var(--lsa5)">Type 5 — AS External</button>
  </div>

  <!-- ══════════ TYPE 1 — 10 questions ══════════ -->
  <div class="qsection qshow" id="qs-t1">
    <div class="progress-row">
      <div class="progress-bar"><div class="progress-fill" id="prog-t1" style="width:0%;background:var(--lsa1)"></div></div>
      <div class="progress-label"><span id="sc-t1">0</span>/10 &nbsp;<span class="score-badge" style="color:var(--lsa1);border-color:var(--lsa1)">Type 1 — Router LSA</span></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q1 — Quel routeur génère un LSA Type 1 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Seul le DR génère le LSA Type 2, pas le Type 1.')">Le DR uniquement</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Exact ! Chaque routeur OSPF, sans exception, génère un LSA Type 1 pour décrire ses propres liens dans l\'area.')">Tous les routeurs OSPF sans exception</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','L\'ABR génère les LSA Type 3, pas seulement le Type 1.')">L'ABR uniquement</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q2 — Quelle est la portée de propagation d'un LSA Type 1 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Correct ! Le LSA Type 1 reste confiné à son area d\'origine. Les ABR ne le transmettent jamais à d\'autres areas.')">Intra-area uniquement — ne franchit pas les ABR</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Le LSA T1 est strictement limité à l\'area locale.')">Tout le domaine OSPF</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Le LSA T1 ne passe pas dans Area 0 depuis une autre area.')">Area locale + Area 0 uniquement</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q3 — Quelle valeur est utilisée comme Link State ID dans un LSA Type 1 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','L\'adresse IP de l\'interface est utilisée pour le LSA Type 2.')">L'adresse IP de l'interface principale</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Parfait ! Le Link State ID du LSA Type 1 = Router ID du routeur qui le génère (ex: 1.1.1.1).')">Le Router ID du routeur générateur</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','L\'adresse du réseau est utilisée pour le LSA Type 3.')">L'adresse du réseau annoncé</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q4 — Quel type de lien est utilisé dans un LSA Type 1 pour décrire une interface connectée à un réseau sans autre routeur OSPF (ex: LAN terminal) ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Transit = réseau broadcast avec DR. Le LAN terminal n\'a pas de DR.')">Transit (Type 2)</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Point-to-Point = lien direct entre 2 routeurs OSPF.')">Point-to-Point (Type 1)</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Correct ! Un réseau Stub (Type 3 dans le LSA T1) décrit un réseau sans autre routeur OSPF. Le routeur y est seul — c\'est typiquement un LAN d\'accès.')">Stub (Type 3)</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q5 — Quelle commande Cisco permet d'afficher uniquement les LSA Type 1 dans la LSDB ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Cette commande affiche toute la LSDB sans distinction.')">show ip ospf database</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Exact ! show ip ospf database router affiche la section "Router Link States" qui correspond aux LSA Type 1.')">show ip ospf database router</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','network affiche les LSA Type 2 (Network LSA).')">show ip ospf database network</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q6 — Un routeur R1 appartient à Area 1 et Area 0 simultanément (ABR). Combien de LSA Type 1 génère-t-il ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Un seul ne suffit pas — les deux areas ont des topologies distinctes.')">1 — un seul pour tout le routeur</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Exact ! Un ABR génère un LSA Type 1 distinct par area. Chaque LSA décrit les interfaces de ce routeur dans l\'area concernée.')">2 — un par area (un pour Area 0, un pour Area 1)</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Il n\'y a pas de LSA Type 1 par interface, mais par area.')">Autant que d'interfaces actives</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q7 — Quel algorithme utilise les informations du LSA Type 1 pour calculer les meilleures routes ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Bellman-Ford est utilisé par RIP et EIGRP, pas OSPF.')">Bellman-Ford</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Parfait ! OSPF utilise l\'algorithme SPF de Dijkstra sur la LSDB (alimentée par les T1 et T2) pour construire l\'arbre des plus courts chemins.')">SPF de Dijkstra</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','DUAL est l\'algorithme d\'EIGRP, pas d\'OSPF.')">DUAL</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q8 — Que contient le champ "Link Count" dans un LSA Type 1 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Le nombre de voisins OSPF adjacents est distinct du nombre de liens décrits.')">Le nombre de voisins OSPF adjacents</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','Le nombre d\'areas n\'est pas un champ du LSA T1.')">Le nombre d\'areas auxquelles appartient le routeur</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Correct ! Le champ Link Count indique le nombre de liens (interfaces) décrits dans ce LSA Type 1. Chaque lien a son propre type, ID, données et coût.')">Le nombre de liens (interfaces) décrits dans le LSA</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q9 — Dans la sortie de <code>show ip ospf data router</code>, le champ "ADV Router" correspond à :</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Exact ! ADV Router = Advertising Router = le Router ID du routeur qui a généré et inondé ce LSA Type 1.')">Le Router ID du routeur qui a généré le LSA</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','L\'adresse du prochain saut appartient à la table de routage, pas à la LSDB.')">L'adresse IP du prochain saut</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','L\'ABR n\'est pas nécessairement l\'annonceur du LSA T1.')">Le Router ID de l'ABR le plus proche</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T1·Q10 — Quel code apparaît dans la table de routage Cisco pour une route calculée à partir des LSA Type 1 et 2 d'une même area ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','O IA indique une route inter-area (issue des LSA Type 3).')">O IA</button>
        <button class="quiz-opt" onclick="Q('t1',this,'wrong','O E2 indique une route externe OSPF (issue des LSA Type 5).')">O E2</button>
        <button class="quiz-opt" onclick="Q('t1',this,'correct','✅ Parfait ! O seul (sans suffixe) signifie route OSPF intra-area — calculée à partir des LSA Type 1 et 2 dans la même area que le routeur.')">O (OSPF intra-area)</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="result-bar" id="res-t1">
      <strong style="color:var(--lsa1)">Résultat Type 1 :</strong> <span id="res-t1-txt"></span>
    </div>
  </div>

  <!-- ══════════ TYPE 2 — 10 questions ══════════ -->
  <div class="qsection" id="qs-t2">
    <div class="progress-row">
      <div class="progress-bar"><div class="progress-fill" id="prog-t2" style="width:0%;background:var(--lsa2)"></div></div>
      <div class="progress-label"><span id="sc-t2">0</span>/10 &nbsp;<span class="score-badge" style="color:var(--lsa2);border-color:var(--lsa2)">Type 2 — Network LSA</span></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q1 — Qui génère le LSA Type 2 sur un segment Ethernet ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Le BDR prend le relais si le DR tombe, mais ne génère pas le T2 normalement.')">Le BDR (Backup Designated Router)</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Correct ! Le LSA Type 2 est exclusivement généré par le DR. Il représente le réseau multi-accès et liste tous les routeurs connectés.')">Le DR (Designated Router)</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Tous les routeurs génèrent des T1, mais seul le DR génère le T2.')">Tous les routeurs du segment</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q2 — Sur quel type de lien le LSA Type 2 n'est-il PAS généré ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Ethernet est un réseau broadcast — le T2 y est généré.')">Lien Ethernet (broadcast)</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Exact ! Sur un lien point-à-point (/30, serial), il n\'y a pas d\'élection DR/BDR → donc aucun LSA Type 2 n\'est généré.')">Lien point-à-point (serial /30)</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','NBMA peut avoir un DR si configuré en broadcast mode.')">Lien NBMA en mode broadcast</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q3 — Quelle valeur est utilisée comme Link State ID dans un LSA Type 2 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Parfait ! Le Link State ID du LSA Type 2 = adresse IP de l\'interface du DR sur ce segment (ex: 10.0.1.1 si le DR a cette IP).')">L'adresse IP de l'interface DR sur le segment</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Le Router ID est utilisé pour le LSA Type 1.')">Le Router ID du DR</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','L\'adresse réseau est utilisée pour les LSA Type 3.')">L'adresse du réseau (ex: 10.0.1.0)</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q4 — Quelle est la portée du LSA Type 2 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Comme le T1, le T2 ne quitte pas son area.')">Tout le domaine OSPF</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Correct ! Le LSA Type 2, comme le Type 1, reste confiné à l\'area dans laquelle le segment existe. Il ne franchit pas les ABR.')">Intra-area uniquement</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Il ne se propage pas dans Area 0 depuis une autre area.')">Area locale + Area 0</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q5 — Que contient la liste "Attached Routers" dans un LSA Type 2 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Les adresses IP des interfaces sont dans les LSA T1.')">Les adresses IP des interfaces de tous les routeurs</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Exact ! La liste Attached Routers contient les Router IDs de tous les routeurs qui ont formé une adjacence avec le DR sur ce segment.')">Les Router IDs de tous les routeurs adjacents au DR</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Seul le DR et BDR ne sont pas la totalité des routeurs du segment.')">Uniquement le Router ID du DR et du BDR</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q6 — Un routeur R1 a une priorité OSPF de 100, R2 a une priorité de 200, R3 a une priorité de 0. Qui devient DR ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','R1 a la priorité 100, inférieure à 200.')">R1 (priorité 100)</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Parfait ! R2 a la priorité la plus haute (200). La priorité 0 de R3 signifie qu\'il ne peut JAMAIS devenir DR ou BDR.')">R2 (priorité 200)</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Priorité 0 = jamais DR ou BDR.')">R3 (priorité 0 = spéciale)</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q7 — L'élection DR/BDR est-elle préemptive dans OSPF ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','OSPF ne relance pas l\'élection quand un meilleur candidat arrive.')">Oui — un routeur avec une meilleure priorité prend immédiatement la place</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Exact ! L\'élection DR/BDR n\'est pas préemptive. Si un routeur avec une meilleure priorité arrive après l\'élection, il ne détrône pas le DR en place. Il faudra un reset OSPF.')">Non — le DR reste en place même si un meilleur candidat arrive</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','La préemption ne dépend pas de la bande passante.')">Cela dépend de la bande passante du lien</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q8 — Quelle commande affiche les LSA Type 2 dans la LSDB ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','router affiche les LSA Type 1.')">show ip ospf database router</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Correct ! show ip ospf database network affiche la section "Net Link States" — ce sont les LSA Type 2.')">show ip ospf database network</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','summary affiche les LSA Type 3.')">show ip ospf database summary</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q9 — R1 est DR sur un segment. R1 tombe. Que se passe-t-il avec le LSA Type 2 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Sans DR, le LSA T2 ne peut pas être maintenu par les DROther.')">Le LSA Type 2 est maintenu par les DROther</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Exact ! Le BDR devient DR, génère un nouveau LSA Type 2 avec son adresse IP comme Link State ID. Les autres routeurs passent à l\'état DROther ou BDR.')">Le BDR prend le rôle de DR et génère un nouveau LSA Type 2</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','OSPF ne supprime pas les segments — il réélit un nouveau DR.')">Le segment est supprimé de la LSDB</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T2·Q10 — Quelle est la commande pour forcer un routeur à ne jamais devenir DR sur une interface ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','Cette commande active OSPF sur l\'interface, elle ne concerne pas la priorité DR.')">ip ospf 1 area 0</button>
        <button class="quiz-opt" onclick="Q('t2',this,'correct','✅ Parfait ! ip ospf priority 0 sur une interface empêche définitivement ce routeur de devenir DR ou BDR sur ce segment.')">ip ospf priority 0</button>
        <button class="quiz-opt" onclick="Q('t2',this,'wrong','no ip ospf dr désactive OSPF sur l\'interface mais n\'est pas une commande valide.')">no ip ospf dr</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="result-bar" id="res-t2">
      <strong style="color:var(--lsa2)">Résultat Type 2 :</strong> <span id="res-t2-txt"></span>
    </div>
  </div>

  <!-- ══════════ TYPE 3 — 10 questions ══════════ -->
  <div class="qsection" id="qs-t3">
    <div class="progress-row">
      <div class="progress-bar"><div class="progress-fill" id="prog-t3" style="width:0%;background:var(--lsa3)"></div></div>
      <div class="progress-label"><span id="sc-t3">0</span>/10 &nbsp;<span class="score-badge" style="color:var(--lsa3);border-color:var(--lsa3)">Type 3 — Summary LSA</span></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q1 — Qui génère les LSA Type 3 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','L\'ASBR génère les LSA Type 5 (routes externes).')">L'ASBR</button>
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Exact ! Les ABR (Area Border Routers) génèrent les LSA Type 3 pour annoncer les réseaux d\'une area vers les autres areas via Area 0.')">L'ABR (Area Border Router)</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','Le DR gère le LSA Type 2, pas le Type 3.')">Le DR</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q2 — Quel code apparaît dans la table de routage pour une route apprise via LSA Type 3 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','O seul désigne une route intra-area (T1/T2).')">O</button>
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Parfait ! O IA = OSPF Inter-Area. C\'est le code visible dans show ip route pour les routes provenant des LSA Type 3.')">O IA</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','O E2 désigne une route externe (LSA Type 5).')">O E2</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q3 — Un ABR reçoit un LSA Type 3 d'Area 0. Que fait-il avec ce LSA ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','L\'ABR ne retransmet pas tel quel le LSA T3 — il en génère un nouveau.')">Il le retransmet tel quel dans son area non-backbone</button>
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Exact ! L\'ABR ne flood pas le T3 reçu. Il en génère un NOUVEAU avec lui comme annonceur, en recalculant le coût depuis lui-même vers le réseau de destination.')">Il génère un nouveau LSA Type 3 avec lui comme annonceur</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','L\'ABR ne supprime pas les LSA T3 — il les propage sous sa propre identité.')">Il supprime le LSA pour éviter les boucles</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q4 — Quelle valeur est utilisée comme Link State ID dans un LSA Type 3 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Correct ! Le Link State ID du LSA Type 3 est l\'adresse du réseau de destination annoncé (ex: 10.10.10.0 pour le réseau 10.10.10.0/24).')">L'adresse du réseau annoncé (destination)</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','Le Router ID de l\'ABR est utilisé comme ADV Router, pas comme Link State ID.')">Le Router ID de l'ABR</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','L\'adresse de l\'interface ABR est un next-hop, pas le LSI.')">L'adresse de l'interface ABR vers Area 0</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q5 — Dans votre lab GNS3, PC1 (192.168.1.2) ne pouvait pas être joint par PC4 (192.168.4.2). Quelle était la cause liée aux LSA Type 3 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','Le problème n\'était pas la priorité DR.')">La priorité DR de R3 était trop basse</button>
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Exact ! Sans Area 1 correctement intercalée, R3 ne pouvait pas être ABR entre Area 0 et Area 2. Les LSA Type 3 n\'étaient pas générés → pas de routes O IA dans les tables → timeout.')">Area 2 n'était pas correctement connectée à Area 0 — les ABR ne généraient pas les LSA Type 3</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','Les passerelles étaient correctes dans le lab.')">Les passerelles des PC étaient mal configurées</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q6 — Peut-on avoir des LSA Type 3 dans une Stub Area ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Parfait ! Une Stub Area bloque les LSA Type 4 et 5 mais accepte les Type 3. L\'ABR injecte aussi une route par défaut O IA 0.0.0.0/0 en Type 3.')">Oui — les LSA Type 3 sont autorisés dans une Stub Area</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','La Stub Area bloque T4 et T5, mais pas T3.')">Non — tous les LSA Summary sont bloqués</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','La Totally Stub Area bloque T3, mais pas la Stub Area normale.')">Cela dépend de la version d'OSPF</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q7 — Quelle commande affiche les LSA Type 3 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','external affiche les LSA Type 5.')">show ip ospf database external</button>
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Exact ! show ip ospf database summary affiche la section "Summary Net Link States" — ce sont les LSA Type 3.')">show ip ospf database summary</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','router affiche les LSA Type 1.')">show ip ospf database router</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q8 — Un ABR peut-il générer des LSA Type 3 depuis Area 0 vers ses areas non-backbone ET depuis ses areas non-backbone vers Area 0 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Correct ! L\'ABR travaille dans les deux sens : il annonce vers Area 0 les réseaux de ses areas non-backbone, ET il annonce vers ses areas non-backbone les réseaux d\'Area 0 et des autres areas.')">Oui — l'ABR génère des T3 dans les deux directions</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','L\'ABR propage dans les deux sens.')">Non — seulement depuis Area 0 vers les autres areas</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','L\'ABR propage dans les deux sens, pas seulement vers Area 0.')">Non — seulement depuis les areas non-backbone vers Area 0</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q9 — Que se passe-t-il si on configure <code>area 1 filter-list prefix FILTRE in</code> sur un ABR ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','filter-list agit sur les LSA T3 entrant dans Area 1, pas sur les routes actives de l\'ABR.')">Cela bloque les routes actives sur l'ABR dans Area 1</button>
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Exact ! area filter-list filtre les LSA Type 3 entrant dans (in) ou sortant de (out) une area. Ici, les LSA T3 entrant dans Area 1 qui correspondent au préfixe FILTRE sont bloqués.')">Cela filtre les LSA Type 3 entrant dans Area 1</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','filter-list ne concerne pas les LSA Type 5.')">Cela filtre les routes externes de Type 5</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T3·Q10 — Dans la table de routage, une route <code>O IA 10.2.0.0/24 [110/30]</code> est visible. Que signifie le 30 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','110 est la distance administrative d\'OSPF, pas 30.')">La distance administrative d'OSPF</button>
        <button class="quiz-opt" onclick="Q('t3',this,'correct','✅ Parfait ! Dans [110/30], 110 = distance administrative OSPF et 30 = métrique (coût SPF cumulé) pour atteindre le réseau 10.2.0.0/24.')">La métrique OSPF (coût total cumulé pour atteindre le réseau)</button>
        <button class="quiz-opt" onclick="Q('t3',this,'wrong','30 n\'est pas le TTL dans ce contexte.')">Le TTL des paquets vers cette destination</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="result-bar" id="res-t3">
      <strong style="color:var(--lsa3)">Résultat Type 3 :</strong> <span id="res-t3-txt"></span>
    </div>
  </div>

  <!-- ══════════ TYPE 4 — 10 questions ══════════ -->
  <div class="qsection" id="qs-t4">
    <div class="progress-row">
      <div class="progress-bar"><div class="progress-fill" id="prog-t4" style="width:0%;background:var(--lsa4)"></div></div>
      <div class="progress-label"><span id="sc-t4">0</span>/10 &nbsp;<span class="score-badge" style="color:var(--lsa4);border-color:var(--lsa4)">Type 4 — ASBR Summary</span></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q1 — Quel est le rôle principal du LSA Type 4 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Les routes externes sont annoncées par le LSA Type 5, pas le Type 4.')">Annoncer les routes externes redistribuées</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Exact ! Le LSA Type 4 permet aux routeurs des autres areas de localiser l\'ASBR — c\'est-à-dire de savoir par quel chemin le joindre pour utiliser les routes Type 5.')">Indiquer aux autres areas comment atteindre l'ASBR</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','La topologie interne est décrite par le LSA Type 1.')">Décrire la topologie interne d'une area</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q2 — Qui génère le LSA Type 4 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','L\'ASBR génère le Type 5 pour les routes externes. Le Type 4 est généré par l\'ABR adjacent.')">L'ASBR lui-même</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Correct ! L\'ABR adjacent à l\'ASBR génère le LSA Type 4 et le propage vers les autres areas pour que tous sachent comment joindre l\'ASBR.')">L'ABR adjacent à l'ASBR</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Le DR ne génère que le LSA Type 2.')">Le DR du segment où se trouve l'ASBR</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q3 — Quelle valeur est utilisée comme Link State ID dans un LSA Type 4 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','L\'adresse IP de l\'ABR est le next-hop, pas le Link State ID.')">L'adresse IP de l'interface de l'ABR</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Parfait ! Le Link State ID du LSA Type 4 = Router ID de l\'ASBR. Cela permet aux autres routeurs d\'identifier et de localiser cet ASBR spécifique.')">Le Router ID de l'ASBR</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','L\'adresse réseau est utilisée pour le Type 3.')">L'adresse du réseau externe annoncé</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q4 — Le LSA Type 4 est-il présent dans l'area de l'ASBR lui-même ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Exact ! Dans l\'area de l\'ASBR, les routeurs connaissent déjà directement l\'ASBR via le LSA Type 1. Le Type 4 est inutile là — il sert uniquement aux routeurs des AUTRES areas.')">Non — il est inutile dans l'area de l'ASBR car le T1 suffit</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Le Type 4 ne se propage pas dans l\'area de l\'ASBR.')">Oui — il est flood dans toutes les areas sans exception</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Ce n\'est pas une question de stub area ici.')">Cela dépend si l'area est Stub ou non</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q5 — Que se passe-t-il si le LSA Type 4 est absent mais que le LSA Type 5 est présent dans la table d'un routeur ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','La route O E2 apparaît mais est inutilisable sans T4 pour localiser l\'ASBR.')">La route O E2 est installée et utilisée normalement</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Exact ! Sans LSA Type 4, le routeur voit la route O E2 dans la LSDB mais ne peut pas calculer comment atteindre l\'ASBR → la route n\'est pas installée dans la table de routage active.')">La route O E2 est visible dans la LSDB mais non installée dans la table de routage</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','OSPF ne crée pas de route par défaut automatiquement dans ce cas.')">OSPF génère automatiquement une route par défaut</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q6 — Quelle commande affiche les LSA Type 4 dans la LSDB ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','summary affiche les LSA Type 3.')">show ip ospf database summary</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Exact ! show ip ospf database asbr-summary affiche la section "Summary ASB Link States" — ce sont les LSA Type 4.')">show ip ospf database asbr-summary</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','external affiche les LSA Type 5.')">show ip ospf database external</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q7 — Dans une Totally Stub Area, les LSA Type 4 sont-ils autorisés ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','La Totally Stub Area bloque T3, T4 et T5.')">Oui — seuls les T5 sont bloqués</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Correct ! Une Totally Stub Area bloque les LSA Type 3, 4 et 5. Seule une route par défaut O IA 0.0.0.0/0 est injectée par l\'ABR.')">Non — les T3, T4 et T5 sont tous bloqués dans une Totally Stub Area</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Les T4 sont spécifiquement bloqués dans Totally Stub.')">Oui — les T4 sont toujours autorisés dans toutes les areas</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q8 — Combien de LSA Type 4 différents peut-on trouver dans une area si le domaine OSPF contient 3 ASBR distincts ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Un seul ne suffit pas pour 3 ASBR distincts.')">1 — un seul LSA Type 4 consolidé</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Parfait ! Il y a un LSA Type 4 par ASBR — chacun avec le Router ID de l\'ASBR correspondant comme Link State ID. 3 ASBR = 3 LSA Type 4 différents.')">3 — un LSA Type 4 par ASBR</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Le nombre d\'ABR ne détermine pas le nombre de LSA T4.')">Dépend du nombre d'ABR, pas d'ASBR</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q9 — Le LSA Type 4 et le LSA Type 5 fonctionnent toujours en tandem. Quel est le rôle de chacun en une phrase ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','C\'est l\'inverse : T5 annonce la route, T4 localise l\'ASBR.')">T4 annonce la route externe, T5 localise l'ASBR</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Parfait ! T5 dit "voici la route externe 8.8.8.0/24 accessible via l\'ASBR 5.5.5.5" et T4 dit "pour atteindre l\'ASBR 5.5.5.5, passe par moi (l\'ABR)".')">T5 annonce la route externe, T4 localise l'ASBR pour l'atteindre</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','T4 et T5 n\'ont pas des rôles identiques.')">T4 et T5 contiennent exactement la même information</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T4·Q10 — L'ASBR R5 (Router ID 5.5.5.5) est dans Area 0. R4 est ABR entre Area 0 et Area 2. Quel routeur génère le LSA Type 4 vers Area 2 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','R5 génère le Type 5, pas le Type 4 vers Area 2.')">R5 (l'ASBR lui-même)</button>
        <button class="quiz-opt" onclick="Q('t4',this,'correct','✅ Exact ! R4 est l\'ABR entre Area 0 et Area 2. Il génère le LSA Type 4 vers Area 2 pour indiquer que l\'ASBR 5.5.5.5 est accessible via lui.')">R4 (l'ABR adjacent entre Area 0 et Area 2)</button>
        <button class="quiz-opt" onclick="Q('t4',this,'wrong','Le DR n\'a pas ce rôle dans la génération du T4.')">Le DR du segment de R5</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="result-bar" id="res-t4">
      <strong style="color:var(--lsa4)">Résultat Type 4 :</strong> <span id="res-t4-txt"></span>
    </div>
  </div>

  <!-- ══════════ TYPE 5 — 10 questions ══════════ -->
  <div class="qsection" id="qs-t5">
    <div class="progress-row">
      <div class="progress-bar"><div class="progress-fill" id="prog-t5" style="width:0%;background:var(--lsa5)"></div></div>
      <div class="progress-label"><span id="sc-t5">0</span>/10 &nbsp;<span class="score-badge" style="color:var(--lsa5);border-color:var(--lsa5)">Type 5 — AS External</span></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q1 — Qui génère les LSA Type 5 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','L\'ABR génère les Type 3 et 4, pas le Type 5.')">L'ABR</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Exact ! L\'ASBR (AS Boundary Router) génère les LSA Type 5 lors de la redistribution de routes externes (BGP, RIP, statiques, connectées) dans OSPF.')">L'ASBR (AS Boundary Router)</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Le DR génère le Type 2, pas le Type 5.')">Le DR</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q2 — Quelle est la portée de propagation du LSA Type 5 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Le T5 ne reste pas dans une seule area.')">Intra-area uniquement</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Parfait ! Le LSA Type 5 se propage dans tout le domaine OSPF — toutes les areas normales. Il est bloqué uniquement dans les Stub Areas, NSSA et Totally Stub Areas.')">Tout le domaine OSPF (sauf Stub/NSSA/Totally Stub)</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Le T5 dépasse Area 0 pour se propager partout.')">Area 0 uniquement</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q3 — Quelle est la différence fondamentale entre O E1 et O E2 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','E1 et E2 ne diffèrent pas par leur source de redistribution.')">E1 provient de BGP, E2 provient de RIP</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Exact ! E1 : coût = coût externe + coût interne OSPF (croissant selon la distance à l\'ASBR). E2 : coût = coût externe fixe uniquement (ne varie pas). E2 est le type par défaut.')">E1 cumule coût externe + coût interne, E2 garde le coût externe fixe</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','E1 et E2 peuvent tous deux être propagés dans le même domaine OSPF.')">E1 reste dans Area 0, E2 se propage partout</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q4 — Quelle commande permet de redistribuer les routes BGP dans OSPF en créant des LSA Type 5 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','network annonce des réseaux directement connectés dans OSPF, pas redistribution BGP.')">network 0.0.0.0 255.255.255.255 area 0</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Exact ! redistribute bgp [AS] subnets dans le mode de configuration OSPF crée des LSA Type 5 pour toutes les routes BGP. Le mot clé subnets est crucial pour inclure les sous-réseaux.')">redistribute bgp [AS] subnets (dans router ospf)</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','import route n\'est pas une commande Cisco IOS valide pour OSPF.')">import route bgp</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q5 — Pourquoi une Stub Area ne peut-elle pas accueillir un ASBR ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','La RAM n\'est pas le critère ici.')">Manque de ressources RAM pour stocker les LSA externes</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Parfait ! Une Stub Area bloque les LSA Type 5. Or un ASBR en génère. Il y a incompatibilité fondamentale : les LSA T5 ne pourraient pas être propagés hors de la Stub Area.')">Les LSA Type 5 sont bloqués dans une Stub Area — incompatible avec un ASBR</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','OSPF version 2 ou 3 ne fait pas de différence ici.')">L'ASBR nécessite OSPFv3 non supporté en Stub</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q6 — Quelle est la métrique par défaut des routes redistribuées en O E2 dans OSPF ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','110 est la distance administrative d\'OSPF, pas la métrique par défaut des routes E2.')">110</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Exact ! La métrique par défaut des routes O E2 redistribuées est 20. Elle peut être modifiée avec default-metric ou metric dans la commande redistribute.')">20</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','1 est la métrique par défaut de RIP, pas d\'OSPF E2.')">1</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q7 — Quelle commande affiche les LSA Type 5 dans la LSDB ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','asbr-summary affiche les LSA Type 4.')">show ip ospf database asbr-summary</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Exact ! show ip ospf database external affiche la section "AS External Link States" — ce sont les LSA Type 5 générés par les ASBR.')">show ip ospf database external</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','summary affiche les LSA Type 3.')">show ip ospf database summary</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q8 — La NSSA (Not-So-Stubby Area) utilise quel type de LSA pour redistribuer des routes externes localement ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Le Type 5 est bloqué dans une NSSA, c\'est justement son intérêt.')">LSA Type 5</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Parfait ! La NSSA utilise les LSA Type 7 pour la redistribution locale. Ces T7 sont convertis en T5 par l\'ABR NSSA lorsqu\'ils passent vers Area 0.')">LSA Type 7</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Le Type 3 est le Summary LSA inter-area.')">LSA Type 3</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q9 — Deux ASBR R5 et R6 redistribuent la même route externe 8.8.8.0/24 en O E2. Un routeur R1 distant doit choisir lequel utiliser. Quel critère est utilisé en E2 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','En E2, la métrique externe est fixe — le coût interne n\'est pas le critère principal.')">Le coût interne OSPF pour atteindre chaque ASBR</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Exact ! En E2, les deux routes ont la même métrique externe (ex: 20). Le départage se fait par le coût interne OSPF pour atteindre chaque ASBR. Si égal, les deux routes sont installées (load-balancing).')">La métrique externe étant égale, le coût interne vers l'ASBR départage</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Le Router ID sert de départage en dernier recours, pas en premier.')">Le Router ID le plus bas de l'ASBR</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="quiz-wrap">
      <div class="quiz-q">T5·Q10 — Quelle est la valeur du champ "Forward Address" dans un LSA Type 5 et quand est-il différent de 0.0.0.0 ?</div>
      <div class="quiz-options">
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Le Forward Address n\'indique pas l\'interface de l\'ABR.')">L'adresse IP de l'interface ABR — toujours renseignée</button>
        <button class="quiz-opt" onclick="Q('t5',this,'correct','✅ Parfait ! Forward Address = 0.0.0.0 par défaut (trafic vers l\'ASBR). Il est renseigné quand l\'ASBR apprend la route externe sur une interface OSPF vers un next-hop non-OSPF — cela permet un routage direct plus efficace.')">0.0.0.0 par défaut ; renseigné si l'ASBR a une interface OSPF vers le next-hop externe</button>
        <button class="quiz-opt" onclick="Q('t5',this,'wrong','Forward Address n\'est pas l\'adresse du réseau annoncé.')">Toujours égal à l'adresse du réseau externe annoncé</button>
      </div><div class="quiz-feedback"></div>
    </div>

    <div class="result-bar" id="res-t5">
      <strong style="color:var(--lsa5)">Résultat Type 5 :</strong> <span id="res-t5-txt"></span>
    </div>
  </div>


</div><!-- end section-quiz -->

</div><!-- end main -->

<!-- ══════════════════════════════════════════════════════
     SCOREBOARD + BILAN — EN DEHORS DU SYSTÈME DE SECTIONS
     Toujours visible, indépendant de la navigation
     ══════════════════════════════════════════════════════ -->

<!-- Barre sticky score live -->
<div id="scoreboard" style="
  position:fixed; bottom:0; left:0; right:0; z-index:9999;
  background:#0a0c18f5; border-top:1px solid #1e2540;
  padding:10px 20px;
  display:flex; align-items:center; gap:8px; flex-wrap:wrap;
  backdrop-filter:blur(12px);
  box-shadow: 0 -4px 20px rgba(0,0,0,0.6);
">
  <span style="font-family:'Rajdhani',monospace;font-size:0.75rem;color:#3a4a6a;letter-spacing:.1em;white-space:nowrap">SCORE :</span>
  <span id="live-t1" style="font-family:'Share Tech Mono',monospace;font-size:0.72rem;padding:2px 9px;border-radius:10px;border:1px solid #00cfff;color:#00cfff">T1:0/10</span>
  <span id="live-t2" style="font-family:'Share Tech Mono',monospace;font-size:0.72rem;padding:2px 9px;border-radius:10px;border:1px solid #00e87a;color:#00e87a">T2:0/10</span>
  <span id="live-t3" style="font-family:'Share Tech Mono',monospace;font-size:0.72rem;padding:2px 9px;border-radius:10px;border:1px solid #ffd23f;color:#ffd23f">T3:0/10</span>
  <span id="live-t4" style="font-family:'Share Tech Mono',monospace;font-size:0.72rem;padding:2px 9px;border-radius:10px;border:1px solid #ff8c00;color:#ff8c00">T4:0/10</span>
  <span id="live-t5" style="font-family:'Share Tech Mono',monospace;font-size:0.72rem;padding:2px 9px;border-radius:10px;border:1px solid #ff3a5c;color:#ff3a5c">T5:0/10</span>
  <span id="live-total" style="font-family:'Rajdhani',monospace;font-size:0.85rem;font-weight:700;color:#00cfff;margin-left:6px;white-space:nowrap">| 0/50</span>
  <button onclick="showResults()" style="
    margin-left:auto;
    font-family:'Rajdhani',monospace;font-size:0.72rem;font-weight:700;
    letter-spacing:.1em;padding:6px 16px;border-radius:4px;
    background:#00cfff;color:#000;border:none;cursor:pointer;white-space:nowrap;
  ">📊 VOIR MON BILAN</button>
</div>

<!-- Padding pour que le contenu ne soit pas caché par la barre sticky -->
<div style="height:54px"></div>

<!-- MODAL BILAN -->
<div id="results-modal" style="
  display:none;
  position:fixed; inset:0; z-index:99999;
  background:rgba(6,8,18,0.97);
  overflow-y:auto; padding:24px 16px 80px;
">
  <div style="max-width:780px;margin:0 auto">

    <!-- Header modal -->
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px">
      <div style="font-family:'Rajdhani',sans-serif;font-size:1.6rem;font-weight:700;color:#00cfff;letter-spacing:.05em">
        📊 BILAN COMPLET & RÉVISIONS
      </div>
      <button onclick="closeResults()" style="
        font-family:'Rajdhani',monospace;font-size:0.75rem;font-weight:700;
        padding:7px 16px;border-radius:4px;
        background:transparent;color:#e8eeff;border:1px solid #1e2540;cursor:pointer;
      ">✕ FERMER</button>
    </div>

    <!-- Score cercle -->
    <div style="background:#12151f;border:1px solid #1e2540;border-radius:12px;padding:28px 20px;margin-bottom:16px;text-align:center">
      <div id="score-circle" style="
        display:inline-flex;flex-direction:column;align-items:center;justify-content:center;
        width:140px;height:140px;border-radius:50%;border:5px solid #00cfff;
        background:#181c2a;margin-bottom:16px;
      ">
        <span id="score-num" style="font-family:'Rajdhani',monospace;font-size:2.6rem;font-weight:900;color:#00cfff;line-height:1">0</span>
        <span style="font-family:'Share Tech Mono',monospace;font-size:.7rem;color:#3a4a6a">/50</span>
      </div>
      <div id="score-mention" style="font-family:'Rajdhani',sans-serif;font-size:1.25rem;font-weight:700;margin-bottom:8px"></div>
      <div id="score-pct" style="font-family:'Share Tech Mono',monospace;font-size:.78rem;color:#3a4a6a"></div>
    </div>

    <!-- Barres par type -->
    <div style="background:#12151f;border:1px solid #1e2540;border-radius:10px;padding:20px;margin-bottom:16px">
      <div style="font-family:'Rajdhani',monospace;font-size:.72rem;color:#3a4a6a;letter-spacing:.15em;margin-bottom:14px">// SCORE PAR TYPE DE LSA</div>
      <div id="bars-content"></div>
    </div>

    <!-- Plan de révision -->
    <div style="background:#12151f;border:1px solid #1e2540;border-radius:10px;padding:20px;margin-bottom:16px">
      <div style="font-family:'Rajdhani',monospace;font-size:.72rem;color:#3a4a6a;letter-spacing:.15em;margin-bottom:16px">// PLAN DE RÉVISION PERSONNALISÉ</div>
      <div id="revision-content"></div>
    </div>

    <!-- Commandes & parcours -->
    <div style="background:#12151f;border:1px solid #1e2540;border-radius:10px;padding:20px;margin-bottom:20px">
      <div style="font-family:'Rajdhani',monospace;font-size:.72rem;color:#3a4a6a;letter-spacing:.15em;margin-bottom:14px">// COMMANDES CISCO À MAÎTRISER</div>
      <div id="resources-content"></div>
    </div>

    <!-- Boutons action -->
    <div style="display:flex;gap:12px;justify-content:center;flex-wrap:wrap">
      <button onclick="closeResults()" style="
        font-family:'Rajdhani',monospace;font-size:.8rem;font-weight:700;
        letter-spacing:.1em;padding:10px 24px;border-radius:4px;
        background:#00cfff;color:#000;border:none;cursor:pointer;
      ">← RETOUR AU QUIZ</button>
      <button onclick="resetQuiz()" style="
        font-family:'Rajdhani',monospace;font-size:.8rem;font-weight:700;
        letter-spacing:.1em;padding:10px 24px;border-radius:4px;
        background:transparent;color:#00cfff;border:1px solid #00cfff;cursor:pointer;
      ">↺ RECOMMENCER</button>
    </div>

  </div>
</div>

<script>
const scores   = { t1:0, t2:0, t3:0, t4:0, t5:0 };
const answered = { t1:0, t2:0, t3:0, t4:0, t5:0 };
const TOTAL_PER = 10;

// ── Data pour révisions ──
const lsaData = {
  t1: {
    color:'#00cfff', label:'Type 1 — Router LSA',
    section:'lsa1',
    topics:['Génération par tous les routeurs','Portée intra-area','Link State ID = Router ID','Types de liens (Stub/Transit/P2P/Virtual)','Commande show ip ospf database router','ABR génère 1 LSA T1 par area','Algorithme SPF Dijkstra','Champ Link Count','ADV Router dans la LSDB','Code O dans la table de routage'],
    revision:`<p>Le LSA Type 1 est la <strong>brique fondamentale</strong> d'OSPF. Chaque routeur décrit ses propres liens.</p>
    <ul style="margin-top:8px;padding-left:16px;line-height:2">
      <li>Relire la section <strong style="color:#00cfff">Type 1 du cours</strong> — notamment les 4 types de liens internes</li>
      <li>Pratiquer : <code>show ip ospf database router</code> sur GNS3 et identifier chaque champ</li>
      <li>Retenir : T1 ne franchit <strong>jamais</strong> un ABR</li>
      <li>Exercice : Dessiner la LSDB d'une area avec 3 routeurs et identifier tous les LSA T1</li>
    </ul>`,
    commands:['show ip ospf database router','show ip ospf database','show ip ospf neighbor','show ip route ospf']
  },
  t2: {
    color:'#00e87a', label:'Type 2 — Network LSA',
    section:'lsa2',
    topics:['DR seul génère le T2','Absent sur liens P2P','Link State ID = IP interface DR','Portée intra-area','Contenu : Attached Routers','Élection DR — priorité + RID','Non-préemptif','show ip ospf database network','Failover BDR → DR','ip ospf priority 0'],
    revision:`<p>Le LSA Type 2 n'existe que sur les <strong>réseaux multi-accès broadcast</strong>. Sa compréhension nécessite de maîtriser l'élection DR/BDR.</p>
    <ul style="margin-top:8px;padding-left:16px;line-height:2">
      <li>Relire la section <strong style="color:#00e87a">Type 2 du cours</strong> — focus sur l'élection DR/BDR</li>
      <li>Pratiquer : configurer <code>ip ospf priority 200</code> et vérifier l'élection avec <code>show ip ospf interface</code></li>
      <li>Retenir : sur lien serial /30 → <strong>zéro</strong> LSA T2</li>
      <li>Lab : créer un segment Ethernet avec 3 routeurs OSPF et observer le DR élu</li>
    </ul>`,
    commands:['show ip ospf database network','show ip ospf interface','show ip ospf neighbor detail','ip ospf priority [0-255]']
  },
  t3: {
    color:'#ffd23f', label:'Type 3 — Summary LSA',
    section:'lsa3',
    topics:['ABR génère les T3','Code O IA','ABR re-génère (pas retransmet)','Link State ID = adresse réseau','Lab GNS3 — causes du timeout','T3 autorisé en Stub Area','show ip ospf database summary','Bidirectionnel ABR','area filter-list','Métrique [110/coût]'],
    revision:`<p>Le LSA Type 3 est <strong>le cœur du routage inter-area</strong>. C'est lui qui a causé le timeout dans votre lab GNS3.</p>
    <ul style="margin-top:8px;padding-left:16px;line-height:2">
      <li>Relire la section <strong style="color:#ffd23f">Type 3 du cours</strong> — comprendre le mécanisme de re-génération</li>
      <li>Pratiquer : vérifier <code>show ip route ospf</code> et identifier toutes les routes <code>O IA</code></li>
      <li>Lab : déconnecter un ABR et observer la disparition des routes O IA</li>
      <li>Avancé : configurer <code>area X filter-list prefix LISTE in/out</code> pour filtrer les T3</li>
    </ul>`,
    commands:['show ip ospf database summary','show ip route ospf','show ip ospf border-routers','area X filter-list prefix LISTE in/out']
  },
  t4: {
    color:'#ff8c00', label:'Type 4 — ASBR Summary LSA',
    section:'lsa4',
    topics:['ABR adjacent génère le T4','Link State ID = RID de l\'ASBR','Absent dans l\'area de l\'ASBR','Sans T4 les routes E2 sont inutilisables','show ip ospf database asbr-summary','Totally Stub bloque T4','Un T4 par ASBR','Tandem T4+T5','Scénario ABR↔ASBR','Portée domaine entier sauf area ASBR'],
    revision:`<p>Le LSA Type 4 est souvent <strong>le plus oublié</strong> mais indispensable au fonctionnement du Type 5. Il répond à "où est l'ASBR ?".</p>
    <ul style="margin-top:8px;padding-left:16px;line-height:2">
      <li>Relire la section <strong style="color:#ff8c00">Type 4 du cours</strong> — focus sur le tandem T4+T5</li>
      <li>Mémoriser : T4 = <em>"localise l'ASBR"</em>, T5 = <em>"annonce la route externe"</em></li>
      <li>Lab : configurer une redistribution BGP et vérifier T4 + T5 avec <code>show ip ospf database asbr-summary</code></li>
      <li>Tester : désactiver le T4 manuellement (Stub Area) et observer l'impact sur les routes E2</li>
    </ul>`,
    commands:['show ip ospf database asbr-summary','show ip ospf database external','show ip ospf border-routers','show ip route ospf']
  },
  t5: {
    color:'#ff3a5c', label:'Type 5 — AS External LSA',
    section:'lsa5',
    topics:['ASBR génère les T5','Portée domaine entier','E1 vs E2 (métrique)','redistribute bgp subnets','Incompatibilité Stub/ASBR','Métrique défaut = 20','show ip ospf database external','NSSA utilise LSA Type 7','Départage deux ASBR en E2','Forward Address'],
    revision:`<p>Le LSA Type 5 est le pont entre OSPF et le monde extérieur. Maîtriser E1/E2 et la redistribution est essentiel pour les environnements réels.</p>
    <ul style="margin-top:8px;padding-left:16px;line-height:2">
      <li>Relire la section <strong style="color:#ff3a5c">Type 5 du cours</strong> — focus sur E1 vs E2 et NSSA</li>
      <li>Lab : redistribuer des routes statiques dans OSPF → <code>redistribute static subnets metric 50</code></li>
      <li>Comparer E1 et E2 : observer comment le coût change avec la distance à l'ASBR</li>
      <li>Avancé : configurer une NSSA et observer la conversion T7→T5 à l'ABR NSSA</li>
    </ul>`,
    commands:['show ip ospf database external','redistribute bgp [AS] subnets','redistribute static subnets','show ip route ospf | include E']
  }
};

function Q(type, btn, result, msg) {
  const opts = btn.parentElement.querySelectorAll('.quiz-opt');
  if (opts[0].disabled) return;
  opts.forEach(o => { o.disabled = true; o.style.cursor = 'default'; });
  btn.classList.add(result);
  const fb = btn.parentElement.nextElementSibling;
  fb.textContent = msg;
  fb.className = 'quiz-feedback show ' + (result === 'correct' ? 'ok' : 'ko');

  if (result === 'correct') scores[type]++;
  answered[type]++;

  // Mise à jour progress bar locale
  const pct = Math.round((answered[type] / TOTAL_PER) * 100);
  document.getElementById('prog-' + type).style.width = pct + '%';
  document.getElementById('sc-' + type).textContent = scores[type];

  // Mise à jour scoreboard sticky
  updateScoreboard();

  // Affiche résultat de section si terminé
  if (answered[type] === TOTAL_PER) {
    const s = scores[type];
    const rb = document.getElementById('res-' + type);
    rb.classList.add('show');
    const grade = s >= 9 ? '🏆 Excellent !' : s >= 7 ? '✅ Bien !' : s >= 5 ? '📚 Passable — à revoir' : '❌ Lacune importante';
    const color = s >= 9 ? '#00e87a' : s >= 7 ? '#00cfff' : s >= 5 ? '#ffd23f' : '#ff3a5c';
    document.getElementById('res-' + type + '-txt').innerHTML =
      `<span style="font-size:1.1rem;color:${color}"><strong>${s}/10</strong></span> — ${grade} &nbsp;(${s*10}%) &nbsp;
       <button onclick="showResults()" style="margin-left:12px;font-family:'Rajdhani',monospace;font-size:.72rem;font-weight:700;padding:4px 12px;border-radius:4px;background:${color};color:#000;border:none;cursor:pointer;letter-spacing:.08em">VOIR MON BILAN ▶</button>`;
  }
}

function updateScoreboard() {
  const types = ['t1','t2','t3','t4','t5'];
  let total = 0;
  types.forEach(t => {
    const s = scores[t];
    const a = answered[t];
    total += s;
    const el = document.getElementById('live-' + t);
    const num = t.replace('t','');
    el.textContent = `T${num}: ${s}/${a}`;
    if (a === TOTAL_PER) {
      const color = s >= 9 ? '#00e87a' : s >= 7 ? '#00cfff' : s >= 5 ? '#ffd23f' : '#ff3a5c';
      el.style.borderColor = color;
      el.style.color = color;
      el.style.fontWeight = '700';
    }
  });
  const totalAnswered = Object.values(answered).reduce((a,b)=>a+b,0);
  document.getElementById('live-total').textContent = `| ${total}/${totalAnswered}`;
}

function closeResults() {
  document.getElementById('results-modal').style.display = 'none';
  document.body.style.overflow = '';
}

function showResults() {
  const modal = document.getElementById('results-modal');
  modal.style.display = 'block';
  document.body.style.overflow = 'hidden';

  const types = ['t1','t2','t3','t4','t5'];
  const totalScore = Object.values(scores).reduce((a,b)=>a+b,0);
  const totalAnswered = Object.values(answered).reduce((a,b)=>a+b,0);
  const pct = Math.round(totalScore / 50 * 100);

  // Circle
  document.getElementById('score-num').textContent = totalScore;
  const circleColor = pct >= 80 ? '#00e87a' : pct >= 60 ? '#00cfff' : pct >= 40 ? '#ffd23f' : '#ff3a5c';
  document.getElementById('score-circle').style.borderColor = circleColor;
  document.getElementById('score-num').style.color = circleColor;

  const mention = pct >= 90 ? '🏆 Maîtrise excellente — Prêt pour la certification !'
    : pct >= 75 ? '✅ Bonne maîtrise — Quelques points à consolider'
    : pct >= 55 ? '📚 Niveau intermédiaire — Des révisions ciblées nécessaires'
    : pct >= 40 ? '⚠️ Niveau débutant — Révisions approfondies recommandées'
    : '❌ Bases insuffisantes — Reprendre le cours depuis le début';

  document.getElementById('score-mention').innerHTML = `<span style="color:${circleColor}">${mention}</span>`;
  document.getElementById('score-pct').textContent = `${totalScore} bonnes réponses sur ${totalAnswered} répondues (${pct}%)`;

  // Barres détaillées
  let barsHtml = '';
  types.forEach(t => {
    const d = lsaData[t];
    const s = scores[t];
    const a = answered[t];
    const p = a > 0 ? Math.round(s/a*100) : 0;
    const barColor = s >= 9 ? '#00e87a' : s >= 7 ? '#00cfff' : s >= 5 ? '#ffd23f' : '#ff3a5c';
    const status = a < TOTAL_PER ? `<span style="color:var(--dim);font-size:.7rem">(${a}/10 répondues)</span>` : '';
    barsHtml += `
      <div style="margin-bottom:14px">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:5px">
          <span style="font-family:'Rajdhani',monospace;font-size:.82rem;font-weight:600;color:${d.color}">${d.label}</span>
          <span style="font-family:'Share Tech Mono',monospace;font-size:.78rem;color:${barColor};font-weight:700">${s}/${a} ${status}</span>
        </div>
        <div style="background:var(--border);border-radius:3px;height:8px;overflow:hidden">
          <div style="height:100%;border-radius:3px;background:${barColor};width:${p}%;transition:width .6s ease"></div>
        </div>
      </div>`;
  });
  document.getElementById('bars-content').innerHTML = barsHtml;

  // Plan de révision personnalisé
  let revHtml = '';
  const toReview = types.filter(t => scores[t] < 7);
  const toConsolidate = types.filter(t => scores[t] >= 7 && scores[t] < 9);
  const mastered = types.filter(t => scores[t] >= 9);

  if (mastered.length > 0) {
    revHtml += `<div style="background:#0a1f0a;border:1px solid #1a4a1a;border-radius:8px;padding:14px;margin-bottom:12px">
      <div style="font-family:'Rajdhani',monospace;font-size:.8rem;color:#00e87a;letter-spacing:.1em;margin-bottom:8px">✅ MAÎTRISÉ — Aucune révision requise</div>
      ${mastered.map(t=>`<span style="display:inline-block;margin:3px;padding:3px 10px;border-radius:12px;background:#0f2f0f;border:1px solid ${lsaData[t].color};color:${lsaData[t].color};font-size:.75rem">${lsaData[t].label}</span>`).join('')}
    </div>`;
  }

  if (toConsolidate.length > 0) {
    revHtml += `<div style="background:#101408;border:1px solid #3a3a10;border-radius:8px;padding:14px;margin-bottom:12px">
      <div style="font-family:'Rajdhani',monospace;font-size:.8rem;color:#ffd23f;letter-spacing:.1em;margin-bottom:10px">📚 À CONSOLIDER — Révision légère recommandée</div>
      ${toConsolidate.map(t => `
        <div style="margin-bottom:10px;padding:10px;background:#0c100a;border-radius:6px;border-left:3px solid ${lsaData[t].color}">
          <div style="font-family:'Rajdhani',monospace;font-size:.82rem;font-weight:700;color:${lsaData[t].color};margin-bottom:6px">${lsaData[t].label} — ${scores[t]}/10</div>
          <div style="font-size:.78rem;color:#c0c8d0;line-height:1.7">${lsaData[t].revision}</div>
          <button onclick="showSection('${lsaData[t].section}',null)" style="margin-top:8px;font-family:'Rajdhani',monospace;font-size:.7rem;font-weight:700;padding:5px 14px;border-radius:4px;background:${lsaData[t].color};color:#000;border:none;cursor:pointer;letter-spacing:.08em">
            → REVOIR CE CHAPITRE
          </button>
        </div>`).join('')}
    </div>`;
  }

  if (toReview.length > 0) {
    revHtml += `<div style="background:#180808;border:1px solid #4a1010;border-radius:8px;padding:14px;margin-bottom:12px">
      <div style="font-family:'Rajdhani',monospace;font-size:.8rem;color:#ff3a5c;letter-spacing:.1em;margin-bottom:10px">❌ LACUNES — Révision approfondie nécessaire</div>
      ${toReview.map(t => `
        <div style="margin-bottom:12px;padding:12px;background:#100808;border-radius:6px;border-left:3px solid ${lsaData[t].color}">
          <div style="font-family:'Rajdhani',monospace;font-size:.85rem;font-weight:700;color:${lsaData[t].color};margin-bottom:8px">${lsaData[t].label} — ${scores[t]}/10 (${scores[t]*10}%)</div>
          <div style="font-size:.78rem;color:#c0c8d0;line-height:1.7;margin-bottom:8px">${lsaData[t].revision}</div>
          <div style="font-size:.72rem;color:var(--dim);margin-bottom:6px;font-family:'Share Tech Mono',monospace">Points faibles identifiés :</div>
          <div style="display:flex;flex-wrap:wrap;gap:5px;margin-bottom:10px">
            ${lsaData[t].topics.map((tp,i) => `<span style="font-size:.65rem;padding:2px 8px;border-radius:10px;background:#1a0808;border:1px solid #3a1010;color:#ff8095">${i+1}. ${tp}</span>`).join('')}
          </div>
          <button onclick="showSection('${lsaData[t].section}',null)" style="font-family:'Rajdhani',monospace;font-size:.72rem;font-weight:700;padding:7px 18px;border-radius:4px;background:${lsaData[t].color};color:#fff;border:none;cursor:pointer;letter-spacing:.08em">
            → REPRENDRE CE CHAPITRE MAINTENANT
          </button>
        </div>`).join('')}
    </div>`;
  }

  if (revHtml === '') {
    revHtml = `<div style="text-align:center;padding:20px;color:#00e87a;font-family:'Rajdhani',monospace;font-size:1rem">
      🏆 Félicitations ! Vous maîtrisez tous les types de LSA OSPF.
    </div>`;
  }

  document.getElementById('revision-content').innerHTML = revHtml;

  // Ressources et commandes
  let resHtml = `<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px">`;
  types.forEach(t => {
    const d = lsaData[t];
    resHtml += `<div style="background:#181c2a;border:1px solid #1e2540;border-radius:8px;padding:12px">
      <div style="font-family:'Rajdhani',monospace;font-size:.78rem;font-weight:700;color:${d.color};margin-bottom:8px">${d.label}</div>
      ${d.commands.map(c=>`<div style="font-family:'Share Tech Mono',monospace;font-size:.68rem;color:#7090b0;padding:3px 0;border-bottom:1px solid #1e2540">${c}</div>`).join('')}
    </div>`;
  });
  resHtml += `</div>
  <div style="margin-top:16px;background:#181c2a;border:1px solid #1e2540;border-radius:8px;padding:14px">
    <div style="font-family:'Rajdhani',monospace;font-size:.75rem;color:#3a4a6a;letter-spacing:.1em;margin-bottom:10px">// PARCOURS D'APPRENTISSAGE RECOMMANDÉ</div>
    <div style="font-size:.8rem;line-height:2;color:#e8eeff">
      <strong style="color:#00cfff">Étape 1</strong> — Maîtriser T1 + T2 : topologie intra-area et élection DR/BDR sur GNS3<br>
      <strong style="color:#ffd23f">Étape 2</strong> — Comprendre T3 : monter un lab multi-area et tracer les routes O IA<br>
      <strong style="color:#ff8c00">Étape 3</strong> — Comprendre T4+T5 : redistribuer BGP/statique et observer le tandem<br>
      <strong style="color:#b44fff">Étape 4</strong> — Stub / NSSA / Totally Stub : tester le blocage des LSA et la route par défaut<br>
      <strong style="color:#00e87a">Étape 5</strong> — Certification CCNA/CCNP : lire RFC 2328 (OSPFv2) pour consolider
    </div>
  </div>`;
  document.getElementById('resources-content').innerHTML = resHtml;

  // Scroll modal vers le haut
  modal.scrollTop = 0;
}

function resetQuiz() {
  Object.keys(scores).forEach(k => scores[k] = 0);
  Object.keys(answered).forEach(k => answered[k] = 0);
  document.querySelectorAll('.quiz-opt').forEach(b => {
    b.disabled = false; b.style.cursor = 'pointer';
    b.classList.remove('correct','wrong');
  });
  document.querySelectorAll('.quiz-feedback').forEach(f => {
    f.className = 'quiz-feedback'; f.textContent = '';
  });
  document.querySelectorAll('.result-bar').forEach(r => r.classList.remove('show'));
  ['t1','t2','t3','t4','t5'].forEach(t => {
    document.getElementById('prog-'+t).style.width = '0%';
    document.getElementById('sc-'+t).textContent = '0';
    document.getElementById('res-'+t+'-txt').innerHTML = '';
    document.getElementById('live-'+t).textContent = `T${t.replace('t','')}: 0/10`;
  });
  document.getElementById('live-total').textContent = '| 0/50';
  document.getElementById('results-modal').style.display = 'none';
  document.body.style.overflow = '';
  showQTab('t1');
  window.scrollTo({top:0,behavior:'smooth'});
}

function showQTab(id) {
  document.querySelectorAll('.qsection').forEach(s => s.classList.remove('qshow'));
  document.querySelectorAll('.qtab').forEach(t => {
    t.classList.remove('qactive');
    const colors = {t1:'#00cfff',t2:'#00e87a',t3:'#ffd23f',t4:'#ff8c00',t5:'#ff3a5c'};
    const tid = t.id.replace('qtab-','');
    t.style.color = colors[tid] || 'var(--dim)';
    t.style.background = 'var(--panel)';
  });
  document.getElementById('qs-' + id).classList.add('qshow');
  const activeTab = document.getElementById('qtab-' + id);
  activeTab.classList.add('qactive');
  const colors = {t1:'#00cfff',t2:'#00e87a',t3:'#ffd23f',t4:'#ff8c00',t5:'#ff3a5c'};
  activeTab.style.background = colors[id];
  activeTab.style.color = id === 't5' ? '#fff' : '#000';
}

function showSection(id, btn) {
  // Fermer le modal bilan si ouvert
  const modal = document.getElementById('results-modal');
  if (modal) { modal.style.display = 'none'; document.body.style.overflow = ''; }
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
  document.getElementById('section-' + id).classList.add('active');
  if (btn) { btn.classList.add('active'); }
  else {
    document.querySelectorAll('.nav-tab').forEach(t => {
      if (t.getAttribute('onclick') && t.getAttribute('onclick').includes("'" + id + "'"))
        t.classList.add('active');
    });
  }
  window.scrollTo({top:0, behavior:'smooth'});
}

function checkQuiz(btn, result, msg) {
  const opts = btn.parentElement.querySelectorAll('.quiz-opt');
  opts.forEach(o => { o.disabled = true; o.style.cursor = 'default'; });
  btn.classList.add(result);
  const fb = btn.parentElement.nextElementSibling;
  fb.textContent = msg;
  fb.className = 'quiz-feedback show ' + (result === 'correct' ? 'ok' : 'ko');
}
</script>
</body>
</html>
