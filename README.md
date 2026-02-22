# Maddy-007.github.io
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sethu's Fitness Journey</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Rajdhani:wght@400;500;600;700&family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0a0f;
    --surface: #12121a;
    --card: #1a1a26;
    --border: #2a2a40;
    --accent: #ff6b35;
    --accent2: #00d4aa;
    --accent3: #7c5cfc;
    --text: #e8e8f0;
    --muted: #6b6b8a;
    --danger: #ff4466;
    --success: #00d4aa;
  }

- { margin: 0; padding: 0; box-sizing: border-box; }

body {
background: var(–bg);
color: var(–text);
font-family: ‘Rajdhani’, sans-serif;
min-height: 100vh;
overflow-x: hidden;
}

/* Background grid */
body::before {
content: ‘’;
position: fixed;
inset: 0;
background-image:
linear-gradient(rgba(255,107,53,0.03) 1px, transparent 1px),
linear-gradient(90deg, rgba(255,107,53,0.03) 1px, transparent 1px);
background-size: 60px 60px;
pointer-events: none;
z-index: 0;
}

.glow-orb {
position: fixed;
border-radius: 50%;
filter: blur(120px);
pointer-events: none;
z-index: 0;
}
.orb1 { width: 600px; height: 600px; background: rgba(255,107,53,0.08); top: -200px; right: -200px; }
.orb2 { width: 400px; height: 400px; background: rgba(124,92,252,0.06); bottom: -100px; left: -100px; }

/* Header */
header {
position: relative;
z-index: 10;
padding: 24px 40px;
display: flex;
align-items: center;
justify-content: space-between;
border-bottom: 1px solid var(–border);
backdrop-filter: blur(10px);
}

.logo {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 28px;
letter-spacing: 3px;
background: linear-gradient(135deg, var(–accent), var(–accent3));
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
}

.header-stats {
display: flex;
gap: 32px;
font-family: ‘JetBrains Mono’, monospace;
font-size: 12px;
color: var(–muted);
}

.header-stat span {
color: var(–accent);
font-weight: 700;
font-size: 14px;
display: block;
}

/* Main layout */
main {
position: relative;
z-index: 10;
max-width: 1400px;
margin: 0 auto;
padding: 32px 40px;
}

/* Hero section */
.hero {
margin-bottom: 40px;
}

.hero h1 {
font-family: ‘Bebas Neue’, sans-serif;
font-size: clamp(56px, 8vw, 100px);
line-height: 0.9;
letter-spacing: 2px;
}

.hero h1 .name { color: var(–accent); }
.hero h1 .sub { color: var(–muted); font-size: 0.4em; letter-spacing: 8px; display: block; margin-bottom: 8px; }

.hero-meta {
display: flex;
gap: 24px;
margin-top: 20px;
flex-wrap: wrap;
}

.meta-tag {
font-family: ‘JetBrains Mono’, monospace;
font-size: 11px;
padding: 6px 14px;
border: 1px solid var(–border);
border-radius: 4px;
color: var(–muted);
text-transform: uppercase;
letter-spacing: 1px;
}
.meta-tag strong { color: var(–accent2); }

/* Grid */
.grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; margin-bottom: 24px; }
.grid-2 { display: grid; grid-template-columns: 2fr 1fr; gap: 20px; margin-bottom: 24px; }
.grid-4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; margin-bottom: 24px; }

/* Cards */
.card {
background: var(–card);
border: 1px solid var(–border);
border-radius: 12px;
padding: 24px;
position: relative;
overflow: hidden;
transition: border-color 0.3s, transform 0.2s;
}
.card:hover { border-color: rgba(255,107,53,0.3); transform: translateY(-2px); }

.card::before {
content: ‘’;
position: absolute;
top: 0; left: 0; right: 0;
height: 2px;
background: linear-gradient(90deg, transparent, var(–accent), transparent);
opacity: 0;
transition: opacity 0.3s;
}
.card:hover::before { opacity: 1; }

.card-label {
font-family: ‘JetBrains Mono’, monospace;
font-size: 10px;
text-transform: uppercase;
letter-spacing: 2px;
color: var(–muted);
margin-bottom: 12px;
display: flex;
align-items: center;
gap: 8px;
}
.card-label::before {
content: ‘’;
width: 6px; height: 6px;
background: var(–accent);
border-radius: 50%;
display: inline-block;
}

.card-value {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 52px;
line-height: 1;
color: var(–text);
}
.card-value .unit { font-size: 20px; color: var(–muted); }

.card-subtext {
margin-top: 8px;
font-size: 13px;
color: var(–muted);
}

/* Weight tracker */
.weight-input-row {
display: flex;
gap: 12px;
margin-top: 16px;
align-items: center;
}

input[type=“number”], input[type=“date”], input[type=“text”], select, textarea {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 8px;
color: var(–text);
font-family: ‘JetBrains Mono’, monospace;
font-size: 14px;
padding: 10px 14px;
outline: none;
transition: border-color 0.2s;
width: 100%;
}
input:focus, select:focus, textarea:focus { border-color: var(–accent); }

button {
background: var(–accent);
color: white;
border: none;
border-radius: 8px;
padding: 10px 20px;
font-family: ‘Rajdhani’, sans-serif;
font-size: 14px;
font-weight: 700;
cursor: pointer;
letter-spacing: 1px;
text-transform: uppercase;
transition: background 0.2s, transform 0.1s;
white-space: nowrap;
}
button:hover { background: #ff8555; transform: translateY(-1px); }
button:active { transform: translateY(0); }

.btn-secondary {
background: transparent;
border: 1px solid var(–border);
color: var(–muted);
}
.btn-secondary:hover { border-color: var(–accent); color: var(–accent); background: transparent; }

.btn-success { background: var(–success); }
.btn-success:hover { background: #00eebb; }

/* Progress bar */
.progress-bar {
height: 6px;
background: var(–border);
border-radius: 3px;
margin-top: 12px;
overflow: hidden;
}
.progress-fill {
height: 100%;
border-radius: 3px;
background: linear-gradient(90deg, var(–accent), var(–accent3));
transition: width 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

/* Weight chart */
#weightChart {
width: 100%;
height: 180px;
margin-top: 16px;
}

/* Fasting timer */
.timer-display {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 72px;
line-height: 1;
text-align: center;
letter-spacing: 4px;
color: var(–accent2);
text-shadow: 0 0 40px rgba(0,212,170,0.3);
transition: color 0.3s;
}

.timer-display.warning { color: var(–accent); text-shadow: 0 0 40px rgba(255,107,53,0.3); }
.timer-display.complete { color: var(–success); }

.fasting-phase {
text-align: center;
font-size: 13px;
color: var(–muted);
margin-top: 8px;
font-family: ‘JetBrains Mono’, monospace;
text-transform: uppercase;
letter-spacing: 2px;
}

.timer-controls { display: flex; gap: 12px; margin-top: 20px; justify-content: center; }

/* Fasting phases */
.phases-list { margin-top: 16px; }
.phase-item {
display: flex;
align-items: center;
gap: 12px;
padding: 10px 0;
border-bottom: 1px solid var(–border);
font-size: 13px;
}
.phase-item:last-child { border-bottom: none; }
.phase-dot {
width: 10px; height: 10px;
border-radius: 50%;
background: var(–border);
flex-shrink: 0;
transition: background 0.3s;
}
.phase-dot.active { background: var(–accent2); box-shadow: 0 0 8px rgba(0,212,170,0.5); }
.phase-dot.done { background: var(–success); }
.phase-hours { font-family: ‘JetBrains Mono’, monospace; color: var(–accent); font-size: 11px; min-width: 60px; }

/* Workout tracker */
.day-grid {
display: grid;
grid-template-columns: repeat(7, 1fr);
gap: 8px;
margin-top: 16px;
}
.day-card {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 8px;
padding: 10px 8px;
text-align: center;
cursor: pointer;
transition: all 0.2s;
font-size: 12px;
}
.day-card:hover { border-color: var(–accent); }
.day-card.done { background: rgba(0,212,170,0.1); border-color: var(–success); }
.day-card .day-name { font-family: ‘JetBrains Mono’, monospace; font-size: 10px; color: var(–muted); margin-bottom: 4px; text-transform: uppercase; }
.day-card .day-icon { font-size: 20px; margin: 4px 0; }
.day-card .day-focus { font-size: 10px; color: var(–muted); }
.day-card.done .day-focus { color: var(–success); }

/* Meals */
.meal-row {
display: flex;
justify-content: space-between;
align-items: flex-start;
padding: 12px 0;
border-bottom: 1px solid var(–border);
gap: 12px;
}
.meal-row:last-child { border-bottom: none; }
.meal-time { font-family: ‘JetBrains Mono’, monospace; font-size: 11px; color: var(–accent); min-width: 70px; }
.meal-text { font-size: 13px; color: var(–text); flex: 1; }
.meal-check {
width: 24px; height: 24px;
border: 2px solid var(–border);
border-radius: 6px;
cursor: pointer;
display: flex;
align-items: center;
justify-content: center;
transition: all 0.2s;
flex-shrink: 0;
}
.meal-check.checked { background: var(–success); border-color: var(–success); }
.meal-check.checked::after { content: ‘✓’; color: white; font-size: 14px; font-weight: bold; }

/* Day selector */
.day-selector {
display: flex;
gap: 8px;
margin-bottom: 20px;
flex-wrap: wrap;
}
.day-btn {
padding: 6px 14px;
border-radius: 20px;
background: var(–surface);
border: 1px solid var(–border);
color: var(–muted);
font-size: 13px;
cursor: pointer;
transition: all 0.2s;
font-family: ‘Rajdhani’, sans-serif;
font-weight: 600;
}
.day-btn.active { background: var(–accent); border-color: var(–accent); color: white; }
.day-btn:hover:not(.active) { border-color: var(–accent); color: var(–accent); }

/* Macros */
.macro-item {
display: flex;
justify-content: space-between;
align-items: center;
padding: 12px 0;
border-bottom: 1px solid var(–border);
}
.macro-item:last-child { border-bottom: none; }
.macro-name { font-size: 14px; color: var(–muted); }
.macro-val { font-family: ‘JetBrains Mono’, monospace; font-size: 14px; color: var(–text); }
.macro-bar { height: 4px; background: var(–border); border-radius: 2px; margin-top: 6px; }
.macro-bar-fill { height: 100%; border-radius: 2px; }

/* Journal */
.journal-entry {
background: var(–surface);
border: 1px solid var(–border);
border-radius: 8px;
padding: 16px;
margin-bottom: 12px;
position: relative;
}
.journal-date { font-family: ‘JetBrains Mono’, monospace; font-size: 11px; color: var(–accent); margin-bottom: 8px; }
.journal-text { font-size: 14px; line-height: 1.6; }
.delete-btn {
position: absolute;
top: 12px; right: 12px;
background: transparent;
border: none;
color: var(–muted);
cursor: pointer;
font-size: 16px;
padding: 4px;
border-radius: 4px;
transition: color 0.2s;
}
.delete-btn:hover { color: var(–danger); background: transparent; transform: none; }

/* Section title */
.section-title {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 32px;
letter-spacing: 2px;
margin-bottom: 20px;
display: flex;
align-items: center;
gap: 16px;
color: var(–text);
}
.section-title::after {
content: ‘’;
flex: 1;
height: 1px;
background: linear-gradient(90deg, var(–border), transparent);
}

/* BMI ring */
.bmi-ring {
display: flex;
flex-direction: column;
align-items: center;
margin: 16px 0;
}
.ring-container { position: relative; width: 140px; height: 140px; }
.ring-container svg { transform: rotate(-90deg); }
.ring-center {
position: absolute;
inset: 0;
display: flex;
flex-direction: column;
align-items: center;
justify-content: center;
}
.ring-val { font-family: ‘Bebas Neue’, sans-serif; font-size: 36px; line-height: 1; color: var(–accent); }
.ring-lbl { font-size: 10px; color: var(–muted); text-transform: uppercase; letter-spacing: 1px; font-family: ‘JetBrains Mono’, monospace; }

/* Goal badges */
.goals-list { margin-top: 16px; }
.goal-item {
display: flex;
align-items: center;
gap: 12px;
padding: 14px 0;
border-bottom: 1px solid var(–border);
}
.goal-item:last-child { border-bottom: none; }
.goal-icon { font-size: 24px; }
.goal-info { flex: 1; }
.goal-name { font-size: 15px; font-weight: 600; }
.goal-target { font-size: 12px; color: var(–muted); margin-top: 2px; }
.goal-pct { font-family: ‘JetBrains Mono’, monospace; font-size: 13px; color: var(–accent); }

/* Streak */
.streak-num {
font-family: ‘Bebas Neue’, sans-serif;
font-size: 80px;
line-height: 1;
color: var(–accent);
text-align: center;
text-shadow: 0 0 60px rgba(255,107,53,0.4);
}
.streak-label { text-align: center; color: var(–muted); font-size: 12px; text-transform: uppercase; letter-spacing: 2px; font-family: ‘JetBrains Mono’, monospace; }

/* Tabs */
.tabs {
display: flex;
gap: 0;
border-bottom: 1px solid var(–border);
margin-bottom: 24px;
}
.tab {
padding: 12px 20px;
font-family: ‘Rajdhani’, sans-serif;
font-size: 15px;
font-weight: 600;
color: var(–muted);
cursor: pointer;
border-bottom: 2px solid transparent;
margin-bottom: -1px;
transition: all 0.2s;
text-transform: uppercase;
letter-spacing: 1px;
}
.tab.active { color: var(–accent); border-bottom-color: var(–accent); }
.tab:hover:not(.active) { color: var(–text); }

.tab-content { display: none; }
.tab-content.active { display: block; }

/* Notification */
.notification {
position: fixed;
bottom: 32px;
right: 32px;
background: var(–card);
border: 1px solid var(–accent);
border-radius: 12px;
padding: 16px 24px;
font-size: 14px;
z-index: 100;
animation: slideIn 0.3s ease;
max-width: 320px;
}
@keyframes slideIn {
from { transform: translateY(20px); opacity: 0; }
to { transform: translateY(0); opacity: 1; }
}

/* Animations */
@keyframes fadeUp {
from { opacity: 0; transform: translateY(20px); }
to { opacity: 1; transform: translateY(0); }
}
.card { animation: fadeUp 0.4s ease both; }
.card:nth-child(1) { animation-delay: 0.05s; }
.card:nth-child(2) { animation-delay: 0.1s; }
.card:nth-child(3) { animation-delay: 0.15s; }
.card:nth-child(4) { animation-delay: 0.2s; }

/* Water tracker */
.water-glasses {
display: flex;
gap: 8px;
flex-wrap: wrap;
margin-top: 16px;
justify-content: center;
}
.glass {
font-size: 32px;
cursor: pointer;
transition: transform 0.2s;
opacity: 0.3;
filter: grayscale(1);
}
.glass.filled { opacity: 1; filter: none; }
.glass:hover { transform: scale(1.2); }

/* Responsive */
@media (max-width: 900px) {
main { padding: 20px; }
header { padding: 16px 20px; }
.grid-3, .grid-4 { grid-template-columns: 1fr 1fr; }
.grid-2 { grid-template-columns: 1fr; }
.day-grid { grid-template-columns: repeat(4, 1fr); }
}
@media (max-width: 600px) {
.grid-3, .grid-4 { grid-template-columns: 1fr; }
.hero h1 { font-size: 48px; }
.header-stats { display: none; }
}
</style>

</head>
<body>

<div class="glow-orb orb1"></div>
<div class="glow-orb orb2"></div>

<header>
  <div class="logo">SETHU · FIT</div>
  <div class="header-stats">
    <div class="header-stat">
      <span id="hdr-days">0</span>
      DAY STREAK
    </div>
    <div class="header-stat">
      <span id="hdr-weight">110</span>
      CURR KG
    </div>
    <div class="header-stat">
      <span id="hdr-goal">90</span>
      GOAL KG
    </div>
  </div>
</header>

<main>
  <!-- Hero -->
  <div class="hero">
    <h1>
      <span class="sub">YOUR JOURNEY</span>
      SETHU <span class="name">REDDY</span>
    </h1>
    <div class="hero-meta">
      <div class="meta-tag">Age <strong>30</strong></div>
      <div class="meta-tag">Height <strong>6ft / 183cm</strong></div>
      <div class="meta-tag">Protocol <strong>16:8 IF</strong></div>
      <div class="meta-tag">BMR <strong>~2100 kcal</strong></div>
      <div class="meta-tag">Protein Goal <strong>120–140g</strong></div>
    </div>
  </div>

  <!-- Tabs -->

  <div class="tabs">
    <div class="tab active" onclick="switchTab('dashboard')">DASHBOARD</div>
    <div class="tab" onclick="switchTab('fasting')">FASTING</div>
    <div class="tab" onclick="switchTab('workouts')">WORKOUTS</div>
    <div class="tab" onclick="switchTab('nutrition')">NUTRITION</div>
    <div class="tab" onclick="switchTab('journal')">JOURNAL</div>
  </div>

  <!-- DASHBOARD TAB -->

  <div id="tab-dashboard" class="tab-content active">
    <div class="grid-4">
      <!-- Current Weight -->
      <div class="card">
        <div class="card-label">Current Weight</div>
        <div class="card-value" id="dash-weight">110<span class="unit"> kg</span></div>
        <div class="card-subtext">Started: 110 kg</div>
        <div class="progress-bar">
          <div class="progress-fill" id="weight-progress" style="width: 0%"></div>
        </div>
        <div class="card-subtext" id="weight-lost-text" style="margin-top:6px;">Goal: 90 kg · 0 kg lost</div>
      </div>

```
  <!-- BMI -->
  <div class="card">
    <div class="card-label">BMI Tracker</div>
    <div class="bmi-ring">
      <div class="ring-container">
        <svg width="140" height="140" viewBox="0 0 140 140">
          <circle cx="70" cy="70" r="58" fill="none" stroke="var(--border)" stroke-width="10"/>
          <circle cx="70" cy="70" r="58" fill="none" stroke="var(--accent)" stroke-width="10"
            stroke-dasharray="364.4" id="bmi-ring-fill" stroke-dashoffset="200" stroke-linecap="round"/>
        </svg>
        <div class="ring-center">
          <div class="ring-val" id="bmi-val">32.8</div>
          <div class="ring-lbl">BMI</div>
        </div>
      </div>
    </div>
    <div class="card-subtext" style="text-align:center;" id="bmi-category">Obese Range → Target: &lt;25</div>
  </div>

  <!-- Streak -->
  <div class="card">
    <div class="card-label">Active Streak</div>
    <div class="streak-num" id="streak-num">0</div>
    <div class="streak-label">days in a row 🔥</div>
    <div style="display:flex; gap:8px; margin-top:16px;">
      <button onclick="addStreakDay()" class="btn-success" style="flex:1; font-size:12px;">LOG TODAY</button>
      <button onclick="resetStreak()" class="btn-secondary" style="font-size:12px;">RESET</button>
    </div>
  </div>

  <!-- Water -->
  <div class="card">
    <div class="card-label">Water Intake</div>
    <div class="card-value"><span id="water-count">0</span><span class="unit"> / 8</span></div>
    <div class="card-subtext">glasses · 250ml each</div>
    <div class="water-glasses" id="water-glasses"></div>
  </div>
</div>

<!-- Weight Chart + Goals -->
<div class="grid-2">
  <div class="card">
    <div class="card-label">Weight Progress</div>
    <div class="weight-input-row">
      <input type="number" id="weight-input" placeholder="Enter today's weight (kg)" step="0.1" min="50" max="200">
      <button onclick="logWeight()">LOG</button>
    </div>
    <canvas id="weightChart"></canvas>
  </div>

  <div class="card">
    <div class="card-label">Your Goals</div>
    <div class="goals-list">
      <div class="goal-item">
        <div class="goal-icon">⚖️</div>
        <div class="goal-info">
          <div class="goal-name">Weight Loss</div>
          <div class="goal-target">Target: 90 kg · Lose 20 kg</div>
          <div class="progress-bar" style="margin-top:6px;">
            <div class="progress-fill" id="goal-weight-bar" style="width:0%"></div>
          </div>
        </div>
        <div class="goal-pct" id="goal-weight-pct">0%</div>
      </div>
      <div class="goal-item">
        <div class="goal-icon">💪</div>
        <div class="goal-info">
          <div class="goal-name">BMI Target</div>
          <div class="goal-target">Reach BMI &lt;25 (Healthy)</div>
          <div class="progress-bar" style="margin-top:6px;">
            <div class="progress-fill" style="width:15%; background: linear-gradient(90deg, var(--accent), var(--accent3));"></div>
          </div>
        </div>
        <div class="goal-pct">15%</div>
      </div>
      <div class="goal-item">
        <div class="goal-icon">🏃</div>
        <div class="goal-info">
          <div class="goal-name">Workout Consistency</div>
          <div class="goal-target">6 days/week · Active rest Sunday</div>
          <div class="progress-bar" style="margin-top:6px;">
            <div class="progress-fill" id="workout-consistency-bar" style="width:0%"></div>
          </div>
        </div>
        <div class="goal-pct" id="workout-consistency-pct">0%</div>
      </div>
      <div class="goal-item">
        <div class="goal-icon">⏱️</div>
        <div class="goal-info">
          <div class="goal-name">IF Adherence</div>
          <div class="goal-target">16:8 daily · 8PM–12PM</div>
        </div>
        <div class="goal-pct" id="if-streak-pct">0 days</div>
      </div>
    </div>
  </div>
</div>

<!-- Quick stats row -->
<div class="grid-3">
  <div class="card">
    <div class="card-label">Calorie Target</div>
    <div class="card-value">1900<span class="unit"> kcal</span></div>
    <div class="card-subtext">1800–2000 kcal/day range</div>
    <div class="macro-item" style="padding-top:16px;">
      <div class="macro-name">Protein</div>
      <div class="macro-val">120–140g</div>
    </div>
    <div class="macro-item">
      <div class="macro-name">Carbs</div>
      <div class="macro-val">~180g</div>
    </div>
    <div class="macro-item">
      <div class="macro-name">Fats</div>
      <div class="macro-val">~55g</div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Today's Schedule</div>
    <div style="margin-top:8px;">
      <div class="meal-row">
        <div class="meal-time">6:00 AM</div>
        <div class="meal-text">Wake up · Lemon water</div>
      </div>
      <div class="meal-row">
        <div class="meal-time">6:15 AM</div>
        <div class="meal-text">Fasted workout 🏋️</div>
      </div>
      <div class="meal-row">
        <div class="meal-time">12:00 PM</div>
        <div class="meal-text">Break Fast — eating opens</div>
      </div>
      <div class="meal-row">
        <div class="meal-time">8:00 PM</div>
        <div class="meal-text">Last meal · eating closes</div>
      </div>
      <div class="meal-row">
        <div class="meal-time">11:30 PM</div>
        <div class="meal-text">Sleep 💤</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-label">Notes & Reminders</div>
    <div style="margin-top:8px; font-size:13px; line-height:1.8; color:var(--muted);">
      ✅ Get blood test before first extended fast<br>
      ✅ Electrolytes essential during fasting<br>
      ⚡ Max fat burn during fasted workout<br>
      🥤 Water + black coffee/green tea OK while fasting<br>
      🛌 Aim for 6.5–7 hrs sleep<br>
      🚶 Short walk after work (10PM) for digestion
    </div>
  </div>
</div>
```

  </div>

  <!-- FASTING TAB -->

  <div id="tab-fasting" class="tab-content">
    <div class="grid-2">
      <div class="card">
        <div class="card-label">Fasting Timer</div>
        <div class="timer-display" id="timer-display">00:00:00</div>
        <div class="fasting-phase" id="fasting-phase">Not fasting · Press START to begin</div>
        <div class="progress-bar" style="margin-top:16px;">
          <div class="progress-fill" id="fasting-progress" style="width:0%"></div>
        </div>
        <div style="text-align:center; font-size:12px; color:var(--muted); margin-top:8px; font-family:'JetBrains Mono',monospace;">
          <span id="fast-target">Target: 16h</span> · <span id="fast-pct">0%</span> complete
        </div>
        <div class="timer-controls">
          <button onclick="startFast()" id="start-btn">▶ START FAST</button>
          <button onclick="endFast()" class="btn-secondary" id="end-btn" style="display:none;">■ END FAST</button>
          <button onclick="resetFast()" class="btn-secondary">↺ RESET</button>
        </div>
        <div style="margin-top:16px; padding:16px; background:var(--surface); border-radius:8px; font-size:13px; color:var(--muted); line-height:1.7;">
          <strong style="color:var(--text);">Sethu's 16:8 Window</strong><br>
          🕗 Fast starts: <strong style="color:var(--accent);">8:00 PM</strong><br>
          🕛 Fast ends: <strong style="color:var(--accent2);">12:00 PM</strong> (next day)<br>
          ✅ Allowed: Water, black coffee, green tea, lemon water
        </div>
      </div>

```
  <div class="card">
    <div class="card-label">Fasting Phases — Hour by Hour</div>
    <div class="phases-list" id="phases-list">
      <div class="phase-item">
        <div class="phase-dot" id="phase-0"></div>
        <div class="phase-hours">0–12h</div>
        <div>Fed → Fasted transition. Glucose burns, glycogen depletes, insulin drops.</div>
      </div>
      <div class="phase-item">
        <div class="phase-dot" id="phase-1"></div>
        <div class="phase-hours">12–18h</div>
        <div>Early fasting. Fat cells release fatty acids. Light ketone production begins.</div>
      </div>
      <div class="phase-item">
        <div class="phase-dot" id="phase-2"></div>
        <div class="phase-hours">18–24h</div>
        <div>✨ Ketosis begins. Autophagy starts. Growth hormone spikes 5x.</div>
      </div>
      <div class="phase-item">
        <div class="phase-dot" id="phase-3"></div>
        <div class="phase-hours">24–36h</div>
        <div>🔥 Full ketosis. Max fat oxidation. Insulin near zero.</div>
      </div>
      <div class="phase-item">
        <div class="phase-dot" id="phase-4"></div>
        <div class="phase-hours">36–48h</div>
        <div>⚡ Ketone peak. Hunger disappears. Stem cell activity increases.</div>
      </div>
      <div class="phase-item">
        <div class="phase-dot" id="phase-5"></div>
        <div class="phase-hours">48–72h</div>
        <div>🧬 Immune regeneration. Maximum autophagy. Metabolic reset.</div>
      </div>
    </div>
  </div>
</div>

<!-- Fasting Log -->
<div class="card" style="margin-top:0;">
  <div class="card-label">Fasting History</div>
  <div id="fasting-log" style="margin-top:12px; font-size:13px; color:var(--muted);">No fasts logged yet.</div>
</div>
```

  </div>

  <!-- WORKOUTS TAB -->

  <div id="tab-workouts" class="tab-content">
    <div class="section-title">THIS WEEK</div>
    <div class="day-grid" id="week-grid"></div>

```
<div style="height:24px;"></div>
<div class="grid-2">
  <div class="card">
    <div class="card-label">Weekly Plan</div>
    <div id="workout-plan-list" style="margin-top:8px;"></div>
  </div>
  <div class="card">
    <div class="card-label">Log A Workout</div>
    <div style="display:flex; flex-direction:column; gap:12px; margin-top:12px;">
      <div>
        <label style="font-size:12px; color:var(--muted); display:block; margin-bottom:6px; text-transform:uppercase; letter-spacing:1px; font-family:'JetBrains Mono',monospace;">Date</label>
        <input type="date" id="workout-date">
      </div>
      <div>
        <label style="font-size:12px; color:var(--muted); display:block; margin-bottom:6px; text-transform:uppercase; letter-spacing:1px; font-family:'JetBrains Mono',monospace;">Exercise Type</label>
        <input type="text" id="workout-type" placeholder="e.g. Morning jog, Push-ups, Squats...">
      </div>
      <div>
        <label style="font-size:12px; color:var(--muted); display:block; margin-bottom:6px; text-transform:uppercase; letter-spacing:1px; font-family:'JetBrains Mono',monospace;">Duration (minutes)</label>
        <input type="number" id="workout-duration" placeholder="45" min="1" max="300">
      </div>
      <div>
        <label style="font-size:12px; color:var(--muted); display:block; margin-bottom:6px; text-transform:uppercase; letter-spacing:1px; font-family:'JetBrains Mono',monospace;">Notes</label>
        <input type="text" id="workout-notes" placeholder="How did it feel?">
      </div>
      <button onclick="logWorkout()" class="btn-success">LOG WORKOUT</button>
    </div>
  </div>
</div>

<div class="card" style="margin-top:0;">
  <div class="card-label">Workout Log</div>
  <div id="workout-log" style="margin-top:12px;"></div>
</div>
```

  </div>

  <!-- NUTRITION TAB -->

  <div id="tab-nutrition" class="tab-content">
    <div class="day-selector" id="meal-day-selector"></div>
    <div class="grid-2">
      <div class="card">
        <div class="card-label">Today's Meal Plan</div>
        <div id="meal-plan-display"></div>
      </div>
      <div class="card">
        <div class="card-label">Log Custom Meal</div>
        <div style="display:flex; flex-direction:column; gap:12px; margin-top:12px;">
          <input type="text" id="meal-name" placeholder="Meal description">
          <input type="number" id="meal-cals" placeholder="Calories (kcal)" min="0">
          <input type="number" id="meal-protein" placeholder="Protein (g)" min="0">
          <button onclick="logMeal()">ADD MEAL</button>
        </div>
        <div id="custom-meals-list" style="margin-top:16px;"></div>

```
    <div style="margin-top:20px; padding:16px; background:var(--surface); border-radius:8px;">
      <div class="card-label" style="margin-bottom:12px;">Daily Tracker</div>
      <div class="macro-item">
        <div style="flex:1;">
          <div class="macro-name">Calories</div>
          <div class="macro-bar" style="margin-top:6px;"><div class="macro-bar-fill" id="cal-bar" style="background:var(--accent); width:0%;"></div></div>
        </div>
        <div class="macro-val" id="cal-val" style="margin-left:12px;">0 / 1900</div>
      </div>
      <div class="macro-item">
        <div style="flex:1;">
          <div class="macro-name">Protein</div>
          <div class="macro-bar" style="margin-top:6px;"><div class="macro-bar-fill" id="prot-bar" style="background:var(--accent2); width:0%;"></div></div>
        </div>
        <div class="macro-val" id="prot-val" style="margin-left:12px;">0 / 130g</div>
      </div>
    </div>
  </div>
</div>
```

  </div>

  <!-- JOURNAL TAB -->

  <div id="tab-journal" class="tab-content">
    <div class="grid-2">
      <div class="card">
        <div class="card-label">New Entry</div>
        <div style="display:flex; flex-direction:column; gap:12px; margin-top:12px;">
          <input type="date" id="journal-date">
          <textarea id="journal-text" rows="6" placeholder="How did today go? Energy levels, mood, challenges, wins..." style="resize:vertical;"></textarea>
          <div style="display:flex; gap:8px;">
            <select id="journal-mood" style="flex:1;">
              <option value="">Mood...</option>
              <option value="💪 Crushed it">💪 Crushed it</option>
              <option value="😊 Good day">😊 Good day</option>
              <option value="😐 Average">😐 Average</option>
              <option value="😓 Tough day">😓 Tough day</option>
              <option value="🤒 Not well">🤒 Not well</option>
            </select>
            <input type="number" id="journal-weight" placeholder="Weight today" step="0.1" style="flex:1;">
          </div>
          <button onclick="addJournalEntry()">SAVE ENTRY</button>
        </div>
      </div>
      <div class="card">
        <div class="card-label">Journal Entries</div>
        <div id="journal-entries" style="margin-top:12px; max-height:500px; overflow-y:auto;"></div>
      </div>
    </div>
  </div>
</main>

<script>
// =============================================
// DATA STORE
// =============================================
const S = {
  get: (k, def) => {
    try { const v = localStorage.getItem(k); return v !== null ? JSON.parse(v) : def; } catch { return def; }
  },
  set: (k, v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} }
};

// =============================================
// TAB SYSTEM
// =============================================
function switchTab(name) {
  document.querySelectorAll('.tab').forEach((t,i) => {
    const tabs = ['dashboard','fasting','workouts','nutrition','journal'];
    t.classList.toggle('active', tabs[i] === name);
  });
  document.querySelectorAll('.tab-content').forEach(c => {
    c.classList.toggle('active', c.id === 'tab-' + name);
  });
  if (name === 'nutrition') renderMealDay(currentMealDay);
  if (name === 'workouts') renderWorkoutLog();
}

// =============================================
// WEIGHT TRACKER
// =============================================
let weightData = S.get('weightData', [{date: '2026-01-01', weight: 110}]);

function logWeight() {
  const v = parseFloat(document.getElementById('weight-input').value);
  if (!v || v < 50 || v > 200) return notify('Enter a valid weight (50–200 kg)');
  const today = new Date().toISOString().split('T')[0];
  const exists = weightData.findIndex(d => d.date === today);
  if (exists >= 0) weightData[exists].weight = v;
  else weightData.push({date: today, weight: v});
  weightData.sort((a,b) => a.date.localeCompare(b.date));
  S.set('weightData', weightData);
  document.getElementById('weight-input').value = '';
  updateWeightDisplay();
  drawChart();
  notify(`✅ Weight logged: ${v} kg`);
}

function updateWeightDisplay() {
  const latest = weightData[weightData.length - 1].weight;
  const lost = 110 - latest;
  const pct = Math.max(0, Math.min(100, (lost / 20) * 100));
  
  document.getElementById('dash-weight').innerHTML = `${latest}<span class="unit"> kg</span>`;
  document.getElementById('hdr-weight').textContent = latest;
  document.getElementById('weight-progress').style.width = pct + '%';
  document.getElementById('weight-lost-text').textContent = `Goal: 90 kg · ${Math.max(0, lost).toFixed(1)} kg lost`;
  document.getElementById('goal-weight-bar').style.width = pct + '%';
  document.getElementById('goal-weight-pct').textContent = Math.round(pct) + '%';

  // BMI
  const bmi = (latest / (1.83 * 1.83)).toFixed(1);
  document.getElementById('bmi-val').textContent = bmi;
  const bmiPct = Math.min(100, ((bmi - 15) / (40 - 15)) * 100);
  const circumference = 364.4;
  const offset = circumference - (circumference * (bmiPct / 100));
  document.getElementById('bmi-ring-fill').style.strokeDashoffset = offset;
  document.getElementById('bmi-category').textContent = bmi >= 30 ? 'Obese → Target: <25' : bmi >= 25 ? 'Overweight → Getting closer!' : '✅ Healthy BMI!';
}

// =============================================
// CHART
// =============================================
function drawChart() {
  const canvas = document.getElementById('weightChart');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  const w = canvas.offsetWidth;
  const h = 180;
  canvas.width = w;
  canvas.height = h;

  const data = weightData;
  if (data.length < 1) return;

  const weights = data.map(d => d.weight);
  const minW = Math.min(...weights) - 2;
  const maxW = Math.max(...weights) + 2;
  const pad = {top: 16, bottom: 32, left: 40, right: 16};
  const chartW = w - pad.left - pad.right;
  const chartH = h - pad.top - pad.bottom;

  ctx.clearRect(0, 0, w, h);

  // Grid lines
  ctx.strokeStyle = 'rgba(42,42,64,0.8)';
  ctx.lineWidth = 1;
  for (let i = 0; i <= 4; i++) {
    const y = pad.top + (chartH / 4) * i;
    ctx.beginPath(); ctx.moveTo(pad.left, y); ctx.lineTo(w - pad.right, y); ctx.stroke();
    const val = maxW - ((maxW - minW) / 4) * i;
    ctx.fillStyle = '#6b6b8a';
    ctx.font = '10px JetBrains Mono, monospace';
    ctx.fillText(val.toFixed(0), 0, y + 4);
  }

  if (data.length === 1) {
    const x = pad.left + chartW / 2;
    const y = pad.top + chartH / 2;
    ctx.fillStyle = '#ff6b35';
    ctx.beginPath(); ctx.arc(x, y, 5, 0, Math.PI * 2); ctx.fill();
    return;
  }

  // Goal line at 90
  const goalY = pad.top + ((maxW - 90) / (maxW - minW)) * chartH;
  if (goalY > pad.top && goalY < pad.top + chartH) {
    ctx.strokeStyle = 'rgba(0,212,170,0.3)';
    ctx.setLineDash([4, 4]);
    ctx.beginPath(); ctx.moveTo(pad.left, goalY); ctx.lineTo(w - pad.right, goalY); ctx.stroke();
    ctx.setLineDash([]);
    ctx.fillStyle = 'rgba(0,212,170,0.6)';
    ctx.font = '10px JetBrains Mono';
    ctx.fillText('90kg goal', pad.left + 4, goalY - 4);
  }

  // Gradient fill
  const points = data.map((d, i) => ({
    x: pad.left + (i / (data.length - 1)) * chartW,
    y: pad.top + ((maxW - d.weight) / (maxW - minW)) * chartH
  }));

  const grad = ctx.createLinearGradient(0, pad.top, 0, pad.top + chartH);
  grad.addColorStop(0, 'rgba(255,107,53,0.3)');
  grad.addColorStop(1, 'rgba(255,107,53,0)');
  ctx.fillStyle = grad;
  ctx.beginPath();
  ctx.moveTo(points[0].x, pad.top + chartH);
  points.forEach(p => ctx.lineTo(p.x, p.y));
  ctx.lineTo(points[points.length - 1].x, pad.top + chartH);
  ctx.closePath(); ctx.fill();

  // Line
  ctx.strokeStyle = '#ff6b35';
  ctx.lineWidth = 2.5;
  ctx.beginPath();
  points.forEach((p, i) => i === 0 ? ctx.moveTo(p.x, p.y) : ctx.lineTo(p.x, p.y));
  ctx.stroke();

  // Dots
  points.forEach(p => {
    ctx.fillStyle = '#ff6b35';
    ctx.beginPath(); ctx.arc(p.x, p.y, 4, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#0a0a0f';
    ctx.beginPath(); ctx.arc(p.x, p.y, 2, 0, Math.PI * 2); ctx.fill();
  });
}

// =============================================
// STREAK
// =============================================
let streak = S.get('streak', {count: 0, lastDate: null});

function addStreakDay() {
  const today = new Date().toISOString().split('T')[0];
  if (streak.lastDate === today) return notify('Already logged today!');
  const yesterday = new Date(Date.now() - 86400000).toISOString().split('T')[0];
  if (streak.lastDate === yesterday) streak.count++;
  else if (streak.lastDate !== today) streak.count = 1;
  streak.lastDate = today;
  S.set('streak', streak);
  updateStreak();
  notify(`🔥 ${streak.count} day streak!`);
}

function resetStreak() {
  if (!confirm('Reset streak to 0?')) return;
  streak = {count: 0, lastDate: null};
  S.set('streak', streak);
  updateStreak();
}

function updateStreak() {
  document.getElementById('streak-num').textContent = streak.count;
  document.getElementById('hdr-days').textContent = streak.count;
}

// =============================================
// WATER
// =============================================
function initWater() {
  const container = document.getElementById('water-glasses');
  container.innerHTML = '';
  const today = new Date().toISOString().split('T')[0];
  let waterToday = S.get('water_' + today, 0);
  for (let i = 0; i < 8; i++) {
    const g = document.createElement('div');
    g.className = 'glass' + (i < waterToday ? ' filled' : '');
    g.textContent = '💧';
    g.onclick = () => toggleGlass(i);
    container.appendChild(g);
  }
  document.getElementById('water-count').textContent = waterToday;
}

function toggleGlass(idx) {
  const today = new Date().toISOString().split('T')[0];
  let waterToday = S.get('water_' + today, 0);
  waterToday = idx < waterToday ? idx : idx + 1;
  S.set('water_' + today, waterToday);
  initWater();
  if (waterToday === 8) notify('💧 Hydration goal complete!');
}

// =============================================
// FASTING TIMER
// =============================================
let fastTimer = null;
let fastData = S.get('fastData', {running: false, start: null, goal: 16});

function startFast() {
  fastData.running = true;
  fastData.start = Date.now();
  S.set('fastData', fastData);
  document.getElementById('start-btn').style.display = 'none';
  document.getElementById('end-btn').style.display = 'inline-block';
  runTimer();
  notify('⏱️ Fast started! Stay strong, Sethu.');
}

function endFast() {
  if (!fastData.start) return;
  const duration = (Date.now() - fastData.start) / 3600000;
  const logs = S.get('fastLogs', []);
  logs.unshift({date: new Date().toLocaleDateString(), hours: duration.toFixed(1), start: new Date(fastData.start).toLocaleTimeString()});
  S.set('fastLogs', logs);
  clearInterval(fastTimer);
  fastData = {running: false, start: null, goal: 16};
  S.set('fastData', fastData);
  document.getElementById('start-btn').style.display = 'inline-block';
  document.getElementById('end-btn').style.display = 'none';
  document.getElementById('timer-display').textContent = '00:00:00';
  document.getElementById('fasting-phase').textContent = 'Fast complete! Great work.';
  document.getElementById('fasting-progress').style.width = '0%';
  renderFastLog();
  notify(`✅ Fast complete: ${duration.toFixed(1)} hours!`);
}

function resetFast() {
  clearInterval(fastTimer);
  fastData = {running: false, start: null, goal: 16};
  S.set('fastData', fastData);
  document.getElementById('start-btn').style.display = 'inline-block';
  document.getElementById('end-btn').style.display = 'none';
  document.getElementById('timer-display').textContent = '00:00:00';
  document.getElementById('fasting-phase').textContent = 'Not fasting · Press START to begin';
  document.getElementById('fasting-progress').style.width = '0%';
}

function runTimer() {
  clearInterval(fastTimer);
  fastTimer = setInterval(() => {
    if (!fastData.start) return;
    const elapsed = (Date.now() - fastData.start) / 1000;
    const h = Math.floor(elapsed / 3600);
    const m = Math.floor((elapsed % 3600) / 60);
    const s = Math.floor(elapsed % 60);
    const display = `${String(h).padStart(2,'0')}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
    document.getElementById('timer-display').textContent = display;

    const hours = elapsed / 3600;
    const pct = Math.min(100, (hours / 16) * 100);
    document.getElementById('fasting-progress').style.width = pct + '%';
    document.getElementById('fast-pct').textContent = Math.round(pct) + '%';

    const el = document.getElementById('timer-display');
    el.className = 'timer-display' + (hours >= 16 ? ' complete' : hours >= 12 ? '' : '');

    // Phase detection
    let phase = 'Fed → Fasted Transition';
    const phaseIds = ['phase-0','phase-1','phase-2','phase-3','phase-4','phase-5'];
    phaseIds.forEach(id => document.getElementById(id).className = 'phase-dot');
    if (hours >= 48) { phase = '🧬 Cellular Reset & Immune Regeneration'; document.getElementById('phase-5').className = 'phase-dot active'; }
    else if (hours >= 36) { phase = '⚡ Metabolic Shift — Ketone Peak'; document.getElementById('phase-4').className = 'phase-dot active'; }
    else if (hours >= 24) { phase = '🔥 Deep Fat Burning — Full Ketosis'; document.getElementById('phase-3').className = 'phase-dot active'; }
    else if (hours >= 18) { phase = '✨ Ketosis Begins — Autophagy Active'; document.getElementById('phase-2').className = 'phase-dot active'; }
    else if (hours >= 12) { phase = 'Early Fasting — Fatty Acids Released'; document.getElementById('phase-1').className = 'phase-dot active'; }
    else { document.getElementById('phase-0').className = 'phase-dot active'; }
    if (hours >= 16) phase = '✅ 16:8 Goal COMPLETE! ' + phase;
    document.getElementById('fasting-phase').textContent = phase;
  }, 1000);
}

function renderFastLog() {
  const logs = S.get('fastLogs', []);
  const el = document.getElementById('fasting-log');
  if (!logs.length) { el.textContent = 'No fasts logged yet.'; return; }
  el.innerHTML = logs.slice(0, 10).map(l => `
    <div style="display:flex; justify-content:space-between; padding:10px 0; border-bottom:1px solid var(--border); font-size:13px;">
      <div style="color:var(--muted);">${l.date} · started ${l.start}</div>
      <div style="color:var(--accent); font-family:'JetBrains Mono',monospace;">${l.hours}h fasted</div>
    </div>
  `).join('');
}

// =============================================
// WORKOUTS
// =============================================
const workoutPlan = [
  {day: 'MON', icon: '🏃', focus: 'Cardio', exercises: 'Brisk walk/jog + jump rope'},
  {day: 'TUE', icon: '💪', focus: 'Upper Body', exercises: 'Push-ups, dumbbell rows, shoulder press, bicep curls'},
  {day: 'WED', icon: '🚴', focus: 'Cardio', exercises: 'Cycling or fast walk'},
  {day: 'THU', icon: '🦵', focus: 'Lower Body', exercises: 'Squats, lunges, calf raises, leg press'},
  {day: 'FRI', icon: '🏋️', focus: 'Cardio + Core', exercises: '20 min jog + planks, crunches, leg raises'},
  {day: 'SAT', icon: '⚡', focus: 'Full Body', exercises: 'Burpees, mountain climbers, squats, push-ups'},
  {day: 'SUN', icon: '😴', focus: 'Rest', exercises: 'Active rest — light walk or yoga'},
];

function renderWeekGrid() {
  const grid = document.getElementById('week-grid');
  const completedWorkouts = S.get('completedWorkouts', []);
  const today = new Date().getDay(); // 0=Sun
  const dayMap = [6,0,1,2,3,4,5]; // Sun=6, Mon=0...
  
  grid.innerHTML = workoutPlan.map((w, i) => {
    const isDone = completedWorkouts.includes(getCurrentWeekKey(i));
    const isToday = dayMap[today] === i;
    return `
      <div class="day-card ${isDone ? 'done' : ''}" onclick="toggleWorkoutDay(${i})">
        <div class="day-name">${w.day}${isToday ? ' ◀' : ''}</div>
        <div class="day-icon">${isDone ? '✅' : w.icon}</div>
        <div class="day-focus">${w.focus}</div>
      </div>
    `;
  }).join('');

  // Plan list
  const planList = document.getElementById('workout-plan-list');
  planList.innerHTML = workoutPlan.map(w => `
    <div class="meal-row">
      <div class="meal-time">${w.day}</div>
      <div class="meal-text">${w.icon} <strong>${w.focus}</strong> — ${w.exercises}</div>
    </div>
  `).join('');
}

function getCurrentWeekKey(dayIndex) {
  const now = new Date();
  const weekStart = new Date(now);
  weekStart.setDate(now.getDate() - now.getDay() + 1); // Monday
  weekStart.setDate(weekStart.getDate() + dayIndex);
  return weekStart.toISOString().split('T')[0];
}

function toggleWorkoutDay(i) {
  const completedWorkouts = S.get('completedWorkouts', []);
  const key = getCurrentWeekKey(i);
  const idx = completedWorkouts.indexOf(key);
  if (idx >= 0) completedWorkouts.splice(idx, 1);
  else completedWorkouts.push(key);
  S.set('completedWorkouts', completedWorkouts);
  renderWeekGrid();
  updateWorkoutConsistency();
}

function updateWorkoutConsistency() {
  const completedWorkouts = S.get('completedWorkouts', []);
  const thisWeekKeys = Array.from({length: 6}, (_, i) => getCurrentWeekKey(i));
  const doneThisWeek = thisWeekKeys.filter(k => completedWorkouts.includes(k)).length;
  const pct = Math.round((doneThisWeek / 6) * 100);
  document.getElementById('workout-consistency-bar').style.width = pct + '%';
  document.getElementById('workout-consistency-pct').textContent = pct + '%';
}

function logWorkout() {
  const date = document.getElementById('workout-date').value;
  const type = document.getElementById('workout-type').value;
  const duration = document.getElementById('workout-duration').value;
  const notes = document.getElementById('workout-notes').value;
  if (!date || !type) return notify('Fill in date and exercise type');
  const logs = S.get('workoutLogs', []);
  logs.unshift({date, type, duration, notes});
  S.set('workoutLogs', logs);
  document.getElementById('workout-date').value = '';
  document.getElementById('workout-type').value = '';
  document.getElementById('workout-duration').value = '';
  document.getElementById('workout-notes').value = '';
  renderWorkoutLog();
  notify(`✅ Workout logged: ${type}`);
}

function renderWorkoutLog() {
  const logs = S.get('workoutLogs', []);
  const el = document.getElementById('workout-log');
  if (!logs.length) { el.innerHTML = '<p style="color:var(--muted); font-size:13px;">No workouts logged yet. Keep moving!</p>'; return; }
  el.innerHTML = logs.slice(0,20).map(l => `
    <div style="display:flex; justify-content:space-between; align-items:center; padding:12px 0; border-bottom:1px solid var(--border); font-size:13px;">
      <div>
        <div style="font-family:'JetBrains Mono',monospace; font-size:11px; color:var(--accent);">${l.date}</div>
        <div style="margin-top:4px;">${l.type}${l.duration ? ` · ${l.duration} min` : ''}</div>
        ${l.notes ? `<div style="color:var(--muted); font-size:12px; margin-top:2px;">${l.notes}</div>` : ''}
      </div>
    </div>
  `).join('');
}

// =============================================
// NUTRITION / MEALS
// =============================================
const mealPlan = {
  'MON': [{t:'12:00 PM', m:'3 boiled eggs + 1 whole grain toast + 1 banana + green tea'},{t:'3:00 PM', m:'2 roti + dal + grilled chicken (150g) + cucumber & tomato salad'},{t:'6:30 PM', m:'Greek yogurt + handful of almonds'},{t:'8:00 PM', m:'Vegetable soup + 2 boiled eggs'}],
  'TUE': [{t:'12:00 PM', m:'Oats with milk + chia seeds + apple + black coffee'},{t:'3:00 PM', m:'Brown rice (1 cup) + fish curry + stir-fried vegetables'},{t:'6:30 PM', m:'Protein shake + 1 fruit'},{t:'8:00 PM', m:'Grilled paneer (100g) + salad'}],
  'WED': [{t:'12:00 PM', m:'2 egg omelette with veggies + 1 toast + orange + green tea'},{t:'3:00 PM', m:'2 roti + chicken curry + dal + salad'},{t:'6:30 PM', m:'Roasted chana + lemon water'},{t:'8:00 PM', m:'Vegetable soup + boiled eggs'}],
  'THU': [{t:'12:00 PM', m:'Smoothie: banana + oats + milk + peanut butter + chia seeds'},{t:'3:00 PM', m:'Brown rice + egg curry + stir-fried spinach'},{t:'6:30 PM', m:'Mixed nuts + green tea'},{t:'8:00 PM', m:'Grilled chicken salad (150g) + olive oil dressing'}],
  'FRI': [{t:'12:00 PM', m:'3 boiled eggs + 2 idlis + coconut chutney + black coffee'},{t:'3:00 PM', m:'2 roti + palak paneer + dal + salad'},{t:'6:30 PM', m:'Greek yogurt + berries'},{t:'8:00 PM', m:'Vegetable soup + tofu stir-fry'}],
  'SAT': [{t:'12:00 PM', m:'Oats + milk + banana + chia seeds + green tea'},{t:'3:00 PM', m:'Brown rice + fish/chicken + vegetables'},{t:'6:30 PM', m:'Protein bar + 1 fruit'},{t:'8:00 PM', m:'Egg white omelette + salad'}],
  'SUN': [{t:'12:00 PM', m:'Eggs + toast + fruit (clean meal)'},{t:'3:00 PM', m:'🎉 CONTROLLED CHEAT MEAL — enjoy your favourite in moderate portion'},{t:'6:30 PM', m:'Light snack — nuts or fruit only'},{t:'8:00 PM', m:'Clear soup + salad (keep dinner clean)'}],
};
const days = ['MON','TUE','WED','THU','FRI','SAT','SUN'];
let currentMealDay = days[Math.min(new Date().getDay() === 0 ? 6 : new Date().getDay() - 1, 6)];

function initMealDaySelector() {
  const sel = document.getElementById('meal-day-selector');
  sel.innerHTML = days.map(d => `
    <div class="day-btn ${d === currentMealDay ? 'active' : ''}" onclick="selectMealDay('${d}')">${d}</div>
  `).join('');
}

function selectMealDay(d) {
  currentMealDay = d;
  initMealDaySelector();
  renderMealDay(d);
}

function renderMealDay(d) {
  const meals = mealPlan[d] || [];
  const checkedMeals = S.get('checkedMeals_' + d, []);
  document.getElementById('meal-plan-display').innerHTML = meals.map((meal, i) => `
    <div class="meal-row">
      <div class="meal-time">${meal.t}</div>
      <div class="meal-text">${meal.m}</div>
      <div class="meal-check ${checkedMeals.includes(i) ? 'checked' : ''}" onclick="toggleMeal('${d}',${i})"></div>
    </div>
  `).join('');
  renderCustomMeals();
}

function toggleMeal(d, i) {
  const checked = S.get('checkedMeals_' + d, []);
  const idx = checked.indexOf(i);
  if (idx >= 0) checked.splice(idx, 1); else checked.push(i);
  S.set('checkedMeals_' + d, checked);
  renderMealDay(d);
}

function logMeal() {
  const name = document.getElementById('meal-name').value;
  const cals = parseInt(document.getElementById('meal-cals').value) || 0;
  const protein = parseInt(document.getElementById('meal-protein').value) || 0;
  if (!name) return notify('Enter meal description');
  const today = new Date().toISOString().split('T')[0];
  const meals = S.get('customMeals_' + today, []);
  meals.push({name, cals, protein, time: new Date().toLocaleTimeString()});
  S.set('customMeals_' + today, meals);
  document.getElementById('meal-name').value = '';
  document.getElementById('meal-cals').value = '';
  document.getElementById('meal-protein').value = '';
  renderCustomMeals();
  notify(`✅ Logged: ${name}`);
}

function renderCustomMeals() {
  const today = new Date().toISOString().split('T')[0];
  const meals = S.get('customMeals_' + today, []);
  const totalCals = meals.reduce((s, m) => s + m.cals, 0);
  const totalProt = meals.reduce((s, m) => s + m.protein, 0);
  
  const calPct = Math.min(100, (totalCals / 1900) * 100);
  const protPct = Math.min(100, (totalProt / 130) * 100);
  document.getElementById('cal-bar').style.width = calPct + '%';
  document.getElementById('prot-bar').style.width = protPct + '%';
  document.getElementById('cal-val').textContent = `${totalCals} / 1900`;
  document.getElementById('prot-val').textContent = `${totalProt}g / 130g`;

  const list = document.getElementById('custom-meals-list');
  if (!meals.length) { list.innerHTML = ''; return; }
  list.innerHTML = `<div style="font-family:'JetBrains Mono',monospace; font-size:10px; color:var(--muted); text-transform:uppercase; letter-spacing:2px; margin-bottom:8px;">Today's custom meals</div>` +
    meals.map((m, i) => `
      <div style="display:flex; justify-content:space-between; padding:8px 0; border-bottom:1px solid var(--border); font-size:13px; align-items:center;">
        <div>
          <div>${m.name}</div>
          <div style="color:var(--muted); font-size:11px;">${m.time}${m.cals ? ' · ' + m.cals + ' kcal' : ''}${m.protein ? ' · ' + m.protein + 'g protein' : ''}</div>
        </div>
        <button onclick="deleteCustomMeal(${i})" style="background:transparent; color:var(--muted); border:none; cursor:pointer; font-size:16px; padding:4px;">×</button>
      </div>
    `).join('');
}

function deleteCustomMeal(i) {
  const today = new Date().toISOString().split('T')[0];
  const meals = S.get('customMeals_' + today, []);
  meals.splice(i, 1);
  S.set('customMeals_' + today, meals);
  renderCustomMeals();
}

// =============================================
// JOURNAL
// =============================================
function addJournalEntry() {
  const date = document.getElementById('journal-date').value;
  const text = document.getElementById('journal-text').value;
  const mood = document.getElementById('journal-mood').value;
  const weight = document.getElementById('journal-weight').value;
  if (!text) return notify('Write something first!');
  const entries = S.get('journalEntries', []);
  entries.unshift({date: date || new Date().toLocaleDateString(), text, mood, weight, created: Date.now()});
  S.set('journalEntries', entries);
  document.getElementById('journal-text').value = '';
  document.getElementById('journal-mood').value = '';
  document.getElementById('journal-weight').value = '';
  renderJournal();
  notify('📔 Entry saved!');
}

function deleteJournalEntry(i) {
  const entries = S.get('journalEntries', []);
  entries.splice(i, 1);
  S.set('journalEntries', entries);
  renderJournal();
}

function renderJournal() {
  const entries = S.get('journalEntries', []);
  const el = document.getElementById('journal-entries');
  if (!entries.length) { el.innerHTML = '<p style="color:var(--muted); font-size:13px;">No entries yet. Start writing your journey!</p>'; return; }
  el.innerHTML = entries.map((e, i) => `
    <div class="journal-entry">
      <button class="delete-btn" onclick="deleteJournalEntry(${i})">×</button>
      <div class="journal-date">${e.date}${e.mood ? ' · ' + e.mood : ''}${e.weight ? ' · ' + e.weight + ' kg' : ''}</div>
      <div class="journal-text">${e.text}</div>
    </div>
  `).join('');
}

// =============================================
// NOTIFICATIONS
// =============================================
let notifTimer;
function notify(msg) {
  const el = document.querySelector('.notification');
  if (el) el.remove();
  const n = document.createElement('div');
  n.className = 'notification';
  n.textContent = msg;
  document.body.appendChild(n);
  clearTimeout(notifTimer);
  notifTimer = setTimeout(() => n.remove(), 3000);
}

// =============================================
// INIT
// =============================================
function init() {
  // Set today's date on inputs
  const today = new Date().toISOString().split('T')[0];
  document.getElementById('workout-date').value = today;
  document.getElementById('journal-date').value = today;

  updateWeightDisplay();
  drawChart();
  updateStreak();
  initWater();
  renderWeekGrid();
  updateWorkoutConsistency();
  initMealDaySelector();
  renderMealDay(currentMealDay);
  renderCustomMeals();
  renderJournal();
  renderFastLog();

  // Resume fasting timer if running
  if (fastData.running && fastData.start) {
    document.getElementById('start-btn').style.display = 'none';
    document.getElementById('end-btn').style.display = 'inline-block';
    runTimer();
  }

  // Redraw chart on resize
  window.addEventListener('resize', drawChart);
  setTimeout(drawChart, 200);
}

init();
</script>

</body>
</html>
