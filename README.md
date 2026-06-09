<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#534AB7" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Stress-Tagebuch" />
  <meta name="description" content="Dein persönliches Stress-Tagebuch mit Ampelsystem und Check-ups alle 2 Stunden." />
  <title>Stress-Tagebuch 🌱</title>
  <link rel="manifest" href="manifest.json" />
  <link rel="apple-touch-icon" href="icons/icon-192.png" />
  <link rel="icon" href="icons/icon-192.png" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --purple: #534AB7;
      --purple-dark: #3C3489;
      --purple-light: #EEEDFE;
      --green: #639922;
      --green-bg: #EAF3DE;
      --green-text: #27500A;
      --yellow: #BA7517;
      --yellow-bg: #FAEEDA;
      --yellow-text: #633806;
      --red: #A32D2D;
      --red-bg: #FCEBEB;
      --red-text: #501313;
      --bg: #ffffff;
      --bg2: #f7f7f5;
      --border: rgba(0,0,0,0.12);
      --text: #1a1a1a;
      --text2: #666;
      --text3: #aaa;
      --radius: 12px;
      --radius-sm: 8px;
    }

    @media (prefers-color-scheme: dark) {
      :root {
        --bg: #1a1a1a;
        --bg2: #242424;
        --border: rgba(255,255,255,0.12);
        --text: #f0f0f0;
        --text2: #aaa;
        --text3: #666;
        --purple-light: #2a2660;
        --green-bg: #1a2e0a;
        --green-text: #97C459;
        --yellow-bg: #2e1f05;
        --yellow-text: #EF9F27;
        --red-bg: #2e0808;
        --red-text: #F09595;
      }
    }

    html, body {
      height: 100%;
      background: var(--bg2);
      color: var(--text);
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      font-size: 16px;
      line-height: 1.5;
      overscroll-behavior: none;
    }

    /* Safe area for iPhone notch */
    .app {
      max-width: 430px;
      margin: 0 auto;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      background: var(--bg);
      position: relative;
    }

    /* Header */
    .header {
      background: linear-gradient(135deg, var(--purple-dark), var(--purple));
      padding: 16px 20px;
      padding-top: calc(16px + env(safe-area-inset-top));
      display: flex;
      align-items: center;
      gap: 12px;
      color: #fff;
    }
    .logo {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: rgba(255,255,255,0.2);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
      flex-shrink: 0;
    }
    .header-text h1 { font-size: 17px; font-weight: 600; }
    .header-text p { font-size: 12px; opacity: 0.8; margin-top: 1px; }

    /* Notification banner */
    .notif-banner {
      display: none;
      background: var(--purple-light);
      border-left: 3px solid var(--purple);
      padding: 10px 16px;
      font-size: 13px;
      color: var(--purple);
      align-items: center;
      gap: 8px;
    }
    .notif-banner.show { display: flex; }
    .notif-banner button {
      margin-left: auto;
      background: var(--purple);
      color: #fff;
      border: none;
      border-radius: 6px;
      padding: 4px 10px;
      font-size: 12px;
      cursor: pointer;
    }

    /* Navigation */
    nav {
      display: flex;
      border-bottom: 0.5px solid var(--border);
      background: var(--bg);
      position: sticky;
      top: 0;
      z-index: 10;
    }
    .nav-btn {
      flex: 1;
      padding: 10px 0;
      font-size: 11px;
      color: var(--text2);
      background: none;
      border: none;
      border-bottom: 2px solid transparent;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
      transition: color 0.15s;
    }
    .nav-btn .icon { font-size: 20px; }
    .nav-btn.active { color: var(--purple); border-bottom-color: var(--purple); font-weight: 500; }

    /* Content area */
    .content { flex: 1; overflow-y: auto; -webkit-overflow-scrolling: touch; }
    .section { display: none; padding: 16px; }
    .section.active { display: block; }

    /* Date pill */
    .date-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--bg2);
      border-radius: 20px;
      padding: 6px 14px;
      font-size: 12px;
      color: var(--text2);
      margin-bottom: 16px;
    }

    /* Cards */
    .card {
      background: var(--bg);
      border: 0.5px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 12px;
    }
    .card h3 { font-size: 15px; font-weight: 600; margin-bottom: 12px; }

    /* Textarea */
    textarea {
      width: 100%;
      border: 0.5px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 12px;
      font-size: 15px;
      font-family: inherit;
      resize: none;
      min-height: 100px;
      background: var(--bg2);
      color: var(--text);
      outline: none;
      transition: border-color 0.15s;
    }
    textarea:focus { border-color: var(--purple); }

    /* Traffic light */
    .traffic-light {
      display: flex;
      gap: 8px;
      margin: 12px 0;
    }
    .tl-btn {
      flex: 1;
      padding: 14px 4px;
      border-radius: var(--radius-sm);
      border: 1.5px solid transparent;
      cursor: pointer;
      text-align: center;
      font-size: 13px;
      font-weight: 500;
      transition: all 0.15s;
      line-height: 1.4;
    }
    .tl-btn .tl-icon { font-size: 20px; display: block; margin-bottom: 4px; }
    .tl-btn.green { background: var(--green-bg); color: var(--green-text); border-color: #97C459; }
    .tl-btn.yellow { background: var(--yellow-bg); color: var(--yellow-text); border-color: #EF9F27; }
    .tl-btn.red { background: var(--red-bg); color: var(--red-text); border-color: #F09595; }
    .tl-btn.selected.green { background: var(--green); color: #fff; border-color: var(--green); }
    .tl-btn.selected.yellow { background: var(--yellow); color: #fff; border-color: var(--yellow); }
    .tl-btn.selected.red { background: var(--red); color: #fff; border-color: var(--red); }
    .tl-btn:active { transform: scale(0.97); }

    /* Save button */
    .save-btn {
      width: 100%;
      padding: 14px;
      background: var(--purple);
      color: #fff;
      border: none;
      border-radius: var(--radius-sm);
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      margin-top: 8px;
      transition: opacity 0.15s;
    }
    .save-btn:active { opacity: 0.85; }

    /* Success message */
    .success-msg {
      display: none;
      text-align: center;
      color: var(--green);
      font-size: 14px;
      padding: 10px;
      animation: fadeIn 0.3s;
    }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(-4px); } to { opacity: 1; } }

    /* Calendar */
    .cal-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 16px; }
    .cal-nav {
      width: 32px; height: 32px;
      background: var(--bg2);
      border: 0.5px solid var(--border);
      border-radius: 8px;
      cursor: pointer;
      color: var(--text2);
      font-size: 16px;
      display: flex; align-items: center; justify-content: center;
    }
    .cal-title { font-size: 16px; font-weight: 600; color: var(--text); }
    .cal-grid {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 2px;
      margin-bottom: 16px;
    }
    .cal-day-label {
      text-align: center;
      font-size: 11px;
      color: var(--text3);
      padding: 4px 0;
      font-weight: 500;
    }
    .cal-day {
      aspect-ratio: 1;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      border-radius: 8px;
      font-size: 13px;
      cursor: pointer;
      color: var(--text);
      transition: background 0.1s;
      min-height: 38px;
    }
    .cal-day:active { background: var(--bg2); }
    .cal-day.today { background: var(--purple); color: #fff; font-weight: 600; }
    .cal-day.selected:not(.today) { background: var(--purple-light); color: var(--purple); font-weight: 600; }
    .cal-day.other-month { color: var(--text3); }
    .dots { display: flex; gap: 2px; justify-content: center; }
    .dot { width: 5px; height: 5px; border-radius: 50%; }
    .dot.green { background: var(--green); }
    .dot.yellow { background: var(--yellow); }
    .dot.red { background: var(--red); }

    /* Entry list */
    .entries-header {
      font-size: 14px;
      font-weight: 600;
      color: var(--text);
      margin-bottom: 10px;
    }
    .entry-item {
      border: 0.5px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 12px;
      margin-bottom: 8px;
      display: flex;
      gap: 10px;
      align-items: flex-start;
    }
    .entry-indicator {
      width: 10px; height: 10px;
      border-radius: 50%;
      flex-shrink: 0;
      margin-top: 5px;
    }
    .entry-indicator.green { background: var(--green); }
    .entry-indicator.yellow { background: var(--yellow); }
    .entry-indicator.red { background: var(--red); }
    .entry-time { font-size: 11px; color: var(--text3); margin-bottom: 3px; }
    .entry-text { font-size: 14px; color: var(--text); line-height: 1.4; }
    .entry-badge {
      font-size: 11px;
      padding: 2px 8px;
      border-radius: 20px;
      margin-top: 4px;
      display: inline-block;
    }
    .entry-badge.green { background: var(--green-bg); color: var(--green-text); }
    .entry-badge.yellow { background: var(--yellow-bg); color: var(--yellow-text); }
    .entry-badge.red { background: var(--red-bg); color: var(--red-text); }
    .no-entries { font-size: 13px; color: var(--text3); padding: 12px 0; text-align: center; }

    /* Stats */
    .stat-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
      margin-bottom: 16px;
    }
    .stat-card {
      background: var(--bg2);
      border-radius: var(--radius-sm);
      padding: 14px;
      text-align: center;
    }
    .stat-num { font-size: 24px; font-weight: 600; }
    .stat-label { font-size: 11px; color: var(--text2); margin-top: 2px; }
    .chart-card {
      border: 0.5px solid var(--border);
      border-radius: var(--radius);
      padding: 14px;
      margin-bottom: 12px;
    }
    .chart-title { font-size: 13px; font-weight: 600; margin-bottom: 12px; color: var(--text); }
    .legend { display: flex; gap: 14px; flex-wrap: wrap; font-size: 11px; margin-top: 10px; color: var(--text2); }
    .legend-item { display: flex; align-items: center; gap: 4px; }
    .legend-dot { width: 10px; height: 10px; border-radius: 2px; }

    /* Toast notification */
    .toast {
      position: fixed;
      top: calc(20px + env(safe-area-inset-top));
      left: 50%;
      transform: translateX(-50%) translateY(-80px);
      background: var(--purple);
      color: #fff;
      padding: 12px 20px;
      border-radius: 20px;
      font-size: 14px;
      font-weight: 500;
      z-index: 999;
      transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
      white-space: nowrap;
      box-shadow: 0 4px 20px rgba(83,74,183,0.4);
    }
    .toast.show { transform: translateX(-50%) translateY(0); }

    /* Install banner */
    .install-banner {
      display: none;
      background: var(--purple-light);
      border: 0.5px solid var(--border);
      margin: 0 16px 12px;
      border-radius: var(--radius-sm);
      padding: 12px 14px;
      font-size: 13px;
      color: var(--text);
      align-items: center;
      gap: 10px;
    }
    .install-banner.show { display: flex; }
    .install-banner button {
      margin-left: auto;
      flex-shrink: 0;
      background: var(--purple);
      color: #fff;
      border: none;
      border-radius: 6px;
      padding: 6px 12px;
      font-size: 12px;
      cursor: pointer;
    }
  </style>
</head>
<body>
<div class="app" id="app">

  <div class="header">
    <div class="logo" aria-hidden="true">🌱</div>
    <div class="header-text">
      <h1>Stress-Tagebuch</h1>
      <p id="headerDate">Lade…</p>
    </div>
  </div>

  <!-- Notification permission banner -->
  <div class="notif-banner" id="notifBanner">
    <span>🔔 Erinnerungen alle 2 Std. aktivieren?</span>
    <button onclick="requestNotifications()">Ja, aktivieren</button>
  </div>

  <nav role="tablist">
    <button class="nav-btn active" onclick="showTab('checkin',this)" role="tab" aria-selected="true">
      <span class="icon">💚</span><span>Check-up</span>
    </button>
    <button class="nav-btn" onclick="showTab('calendar',this)" role="tab" aria-selected="false">
      <span class="icon">📅</span><span>Kalender</span>
    </button>
    <button class="nav-btn" onclick="showTab('stats',this)" role="tab" aria-selected="false">
      <span class="icon">📊</span><span>Auswertung</span>
    </button>
  </nav>

  <div class="content">

    <!-- ===== CHECK-UP ===== -->
    <div id="tab-checkin" class="section active" role="tabpanel">
      <div class="date-pill">📍 <span id="checkupTime">–</span></div>

      <div class="card">
        <h3>💬 Wie geht es dir gerade?</h3>
        <p style="font-size:13px;color:var(--text2);margin-bottom:10px">
          Nimm dir einen Moment und beobachte, wie du dich jetzt fühlst.
        </p>
        <textarea id="noteText" placeholder="Was beschäftigt dich? Wie fühlt sich dein Körper an? Was denkst du gerade?…" rows="5"></textarea>

        <div class="traffic-light" role="group" aria-label="Stresslevel auswählen">
          <button class="tl-btn green" onclick="selectLevel(this,'green')">
            <span class="tl-icon">🟢</span>Gut
          </button>
          <button class="tl-btn yellow" onclick="selectLevel(this,'yellow')">
            <span class="tl-icon">🟡</span>Mittel
          </button>
          <button class="tl-btn red" onclick="selectLevel(this,'red')">
            <span class="tl-icon">🔴</span>Gestresst
          </button>
        </div>

        <button class="save-btn" onclick="saveEntry()">✓ Eintrag speichern</button>
      </div>

      <div class="success-msg" id="successMsg">🌱 Gut gemacht! Eintrag gespeichert.</div>

      <!-- Today's entries preview -->
      <div class="card" id="todayPreview">
        <h3 id="todayCount">Heutige Einträge</h3>
        <div id="todayList"></div>
      </div>
    </div>

    <!-- ===== KALENDER ===== -->
    <div id="tab-calendar" class="section" role="tabpanel">
      <div class="cal-header">
        <button class="cal-nav" onclick="changeMonth(-1)" aria-label="Vorheriger Monat">◀</button>
        <span class="cal-title" id="calTitle"></span>
        <button class="cal-nav" onclick="changeMonth(1)" aria-label="Nächster Monat">▶</button>
      </div>

      <div class="cal-grid" id="calGrid"></div>

      <div class="entries-header" id="entriesHeader">Einträge</div>
      <div id="entriesList"></div>
    </div>

    <!-- ===== AUSWERTUNG ===== -->
    <div id="tab-stats" class="section" role="tabpanel">
      <div class="stat-grid">
        <div class="stat-card">
          <div class="stat-num" id="statTotal">0</div>
          <div class="stat-label">Einträge gesamt</div>
        </div>
        <div class="stat-card">
          <div class="stat-num" id="statDays">0</div>
          <div class="stat-label">Aktive Tage</div>
        </div>
        <div class="stat-card">
          <div class="stat-num" id="statGreen" style="color:var(--green)">0%</div>
          <div class="stat-label">🟢 Gut-Anteil</div>
        </div>
        <div class="stat-card">
          <div class="stat-num" id="statRed" style="color:var(--red)">0%</div>
          <div class="stat-label">🔴 Stress-Anteil</div>
        </div>
      </div>

      <div class="chart-card">
        <div class="chart-title">Stresslevel – letzte 7 Tage</div>
        <div style="position:relative;height:180px">
          <canvas id="weekChart" role="img" aria-label="Stresslevel der letzten 7 Tage als gestapeltes Balkendiagramm"></canvas>
        </div>
        <div class="legend">
          <span class="legend-item"><span class="legend-dot" style="background:var(--green)"></span>Gut</span>
          <span class="legend-item"><span class="legend-dot" style="background:var(--yellow)"></span>Mittel</span>
          <span class="legend-item"><span class="legend-dot" style="background:var(--red)"></span>Gestresst</span>
        </div>
      </div>

      <div class="chart-card">
        <div class="chart-title">Gesamtverteilung</div>
        <div style="position:relative;height:200px">
          <canvas id="pieChart" role="img" aria-label="Gesamtverteilung der Stresslevel als Ringdiagramm"></canvas>
        </div>
      </div>

      <div class="chart-card">
        <div class="chart-title">Tageszeit-Muster</div>
        <div style="position:relative;height:160px">
          <canvas id="hourChart" role="img" aria-label="Stresslevel nach Tageszeit"></canvas>
        </div>
      </div>
    </div>

  </div><!-- /content -->
</div><!-- /app -->

<div class="toast" id="toast"></div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
// ===================== DATA =====================
const DB_KEY = 'stress_entries_v2';
let entries = JSON.parse(localStorage.getItem(DB_KEY) || '[]');

function saveDB() {
  localStorage.setItem(DB_KEY, JSON.stringify(entries));
}

// ===================== STATE =====================
let selectedLevel = null;
let calViewDate = new Date();
let selectedCalDay = null;
let weekChartInst = null, pieChartInst = null, hourChartInst = null;

// ===================== HELPERS =====================
const MONTHS = ['Januar','Februar','März','April','Mai','Juni','Juli','August','September','Oktober','November','Dezember'];
const WEEKDAYS = ['Mo','Di','Mi','Do','Fr','Sa','So'];
const LEVEL_LABEL = { green: '🟢 Gut', yellow: '🟡 Mittel', red: '🔴 Gestresst' };

function fmtISO(d) {
  return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;
}
function fmtLong(d) {
  return d.toLocaleDateString('de-DE', {weekday:'long', day:'numeric', month:'long', year:'numeric'});
}
function fmtTime(ts) {
  return new Date(ts).toLocaleTimeString('de-DE', {hour:'2-digit', minute:'2-digit'});
}

// ===================== INIT =====================
function init() {
  document.getElementById('headerDate').textContent = fmtLong(new Date());
  document.getElementById('checkupTime').textContent = fmtLong(new Date());
  selectedCalDay = fmtISO(new Date());
  renderToday();
  renderCal();
  checkNotifPermission();
  scheduleReminders();
}

// ===================== CHECK-UP =====================
function selectLevel(btn, level) {
  document.querySelectorAll('.tl-btn').forEach(b => b.classList.remove('selected'));
  btn.classList.add('selected');
  selectedLevel = level;
}

function saveEntry() {
  const text = document.getElementById('noteText').value.trim();
  if (!text) { showToast('Bitte schreib eine kurze Notiz 📝'); return; }
  if (!selectedLevel) { showToast('Bitte wähle dein Stresslevel 🚦'); return; }

  const entry = {
    id: Date.now(),
    ts: Date.now(),
    date: fmtISO(new Date()),
    text,
    level: selectedLevel
  };
  entries.unshift(entry);
  saveDB();

  // Reset form
  document.getElementById('noteText').value = '';
  selectedLevel = null;
  document.querySelectorAll('.tl-btn').forEach(b => b.classList.remove('selected'));

  const msg = document.getElementById('successMsg');
  msg.style.display = 'block';
  setTimeout(() => msg.style.display = 'none', 2500);
  renderToday();
}

function renderToday() {
  const today = fmtISO(new Date());
  const todayEntries = entries.filter(e => e.date === today);
  const count = todayEntries.length;
  document.getElementById('todayCount').textContent = `Heute: ${count} Eintrag${count !== 1 ? 'räge' : ''}`;
  const list = document.getElementById('todayList');
  if (!count) {
    list.innerHTML = '<p class="no-entries">Noch keine Einträge heute. Starte deinen ersten Check-up! 🌱</p>';
    return;
  }
  list.innerHTML = todayEntries.map(e => `
    <div class="entry-item">
      <div class="entry-indicator ${e.level}"></div>
      <div style="flex:1">
        <div class="entry-time">${fmtTime(e.ts)}</div>
        <div class="entry-text">${escHtml(e.text)}</div>
        <span class="entry-badge ${e.level}">${LEVEL_LABEL[e.level]}</span>
      </div>
    </div>`).join('');
}

function escHtml(s) {
  return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

// ===================== CALENDAR =====================
function changeMonth(dir) {
  calViewDate = new Date(calViewDate.getFullYear(), calViewDate.getMonth() + dir, 1);
  renderCal();
}

function renderCal() {
  const y = calViewDate.getFullYear(), m = calViewDate.getMonth();
  document.getElementById('calTitle').textContent = `${MONTHS[m]} ${y}`;

  const grid = document.getElementById('calGrid');
  grid.innerHTML = WEEKDAYS.map(d => `<div class="cal-day-label">${d}</div>`).join('');

  const firstDay = new Date(y, m, 1);
  let dow = firstDay.getDay();
  dow = dow === 0 ? 6 : dow - 1; // Mo=0

  const prevDays = new Date(y, m, 0).getDate();
  for (let i = dow - 1; i >= 0; i--) {
    grid.innerHTML += `<div class="cal-day other-month">${prevDays - i}</div>`;
  }

  const daysInMonth = new Date(y, m + 1, 0).getDate();
  const todayStr = fmtISO(new Date());

  for (let d = 1; d <= daysInMonth; d++) {
    const ds = `${y}-${String(m+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    const dayEntries = entries.filter(e => e.date === ds);
    const isToday = ds === todayStr;
    const isSel = ds === selectedCalDay;

    let cls = 'cal-day';
    if (isToday) cls += ' today';
    else if (isSel) cls += ' selected';

    const uniqueLevels = [...new Set(dayEntries.map(e => e.level))];
    const dots = uniqueLevels.slice(0,3).map(l => `<div class="dot ${l}"></div>`).join('');

    grid.innerHTML += `
      <div class="${cls}" onclick="selectCalDay('${ds}')" role="button" aria-label="${d}. ${MONTHS[m]}">
        ${d}
        <div class="dots">${dots}</div>
      </div>`;
  }

  renderDayEntries(selectedCalDay || todayStr);
}

function selectCalDay(ds) {
  selectedCalDay = ds;
  renderCal();
}

function renderDayEntries(ds) {
  const d = new Date(ds + 'T12:00:00');
  document.getElementById('entriesHeader').textContent =
    d.toLocaleDateString('de-DE', {weekday:'long', day:'numeric', month:'long', year:'numeric'});

  const list = document.getElementById('entriesList');
  const dayEntries = entries.filter(e => e.date === ds);

  if (!dayEntries.length) {
    list.innerHTML = '<p class="no-entries">Keine Einträge für diesen Tag.</p>';
    return;
  }

  list.innerHTML = dayEntries.map(e => `
    <div class="entry-item">
      <div class="entry-indicator ${e.level}"></div>
      <div style="flex:1">
        <div class="entry-time">${fmtTime(e.ts)}</div>
        <div class="entry-text">${escHtml(e.text)}</div>
        <span class="entry-badge ${e.level}">${LEVEL_LABEL[e.level]}</span>
      </div>
    </div>`).join('');
}

// ===================== STATS =====================
function renderStats() {
  const total = entries.length;
  const days = new Set(entries.map(e => e.date)).size;
  const g = entries.filter(e => e.level === 'green').length;
  const y = entries.filter(e => e.level === 'yellow').length;
  const r = entries.filter(e => e.level === 'red').length;

  document.getElementById('statTotal').textContent = total;
  document.getElementById('statDays').textContent = days;
  document.getElementById('statGreen').textContent = total ? Math.round(g / total * 100) + '%' : '0%';
  document.getElementById('statRed').textContent = total ? Math.round(r / total * 100) + '%' : '0%';

  // ---- Week chart ----
  const labels = [], gData = [], yData = [], rData = [];
  for (let i = 6; i >= 0; i--) {
    const d = new Date(); d.setDate(d.getDate() - i);
    const ds = fmtISO(d);
    labels.push(d.toLocaleDateString('de-DE', { weekday: 'short', day: 'numeric' }));
    const de = entries.filter(e => e.date === ds);
    gData.push(de.filter(e => e.level === 'green').length);
    yData.push(de.filter(e => e.level === 'yellow').length);
    rData.push(de.filter(e => e.level === 'red').length);
  }
  if (weekChartInst) weekChartInst.destroy();
  weekChartInst = new Chart(document.getElementById('weekChart'), {
    type: 'bar',
    data: {
      labels,
      datasets: [
        { label: 'Gut', data: gData, backgroundColor: '#639922', stack: 's' },
        { label: 'Mittel', data: yData, backgroundColor: '#BA7517', stack: 's' },
        { label: 'Gestresst', data: rData, backgroundColor: '#A32D2D', stack: 's' }
      ]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { display: false } },
      scales: {
        x: { stacked: true, ticks: { font: { size: 10 }, autoSkip: false, maxRotation: 30 } },
        y: { stacked: true, ticks: { stepSize: 1 } }
      }
    }
  });

  // ---- Pie chart ----
  if (pieChartInst) pieChartInst.destroy();
  pieChartInst = new Chart(document.getElementById('pieChart'), {
    type: 'doughnut',
    data: {
      labels: ['Gut 🟢', 'Mittel 🟡', 'Gestresst 🔴'],
      datasets: [{
        data: [g || 0.01, y || 0.01, r || 0.01],
        backgroundColor: ['#639922', '#BA7517', '#A32D2D'],
        borderWidth: 0, hoverOffset: 4
      }]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { position: 'bottom', labels: { font: { size: 12 }, padding: 16, usePointStyle: true } } }
    }
  });

  // ---- Hourly pattern ----
  const hourBuckets = {};
  for (let h = 7; h <= 22; h += 2) hourBuckets[h] = { green: 0, yellow: 0, red: 0 };
  entries.forEach(e => {
    const h = new Date(e.ts).getHours();
    const bucket = Math.floor(h / 2) * 2;
    if (hourBuckets[bucket] !== undefined) hourBuckets[bucket][e.level]++;
  });
  const hLabels = Object.keys(hourBuckets).map(h => `${h}:00`);
  const hScores = Object.values(hourBuckets).map(b => {
    const t = b.green + b.yellow + b.red;
    return t ? Math.round((b.yellow + b.red * 2) / t * 10) / 10 : null;
  });
  if (hourChartInst) hourChartInst.destroy();
  hourChartInst = new Chart(document.getElementById('hourChart'), {
    type: 'line',
    data: {
      labels: hLabels,
      datasets: [{
        label: 'Stress-Score',
        data: hScores,
        borderColor: '#534AB7',
        backgroundColor: 'rgba(83,74,183,0.1)',
        fill: true,
        tension: 0.4,
        pointRadius: 4,
        pointBackgroundColor: '#534AB7',
        spanGaps: true
      }]
    },
    options: {
      responsive: true, maintainAspectRatio: false,
      plugins: { legend: { display: false }, tooltip: { callbacks: { label: ctx => `Score: ${ctx.raw}` } } },
      scales: {
        y: { min: 0, max: 2, ticks: { callback: v => ['😊','😐','😰'][v] || '' } },
        x: { ticks: { font: { size: 10 } } }
      }
    }
  });
}

// ===================== TABS =====================
function showTab(name, btn) {
  document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => { b.classList.remove('active'); b.setAttribute('aria-selected','false'); });
  document.getElementById('tab-' + name).classList.add('active');
  if (btn) { btn.classList.add('active'); btn.setAttribute('aria-selected','true'); }
  if (name === 'stats') renderStats();
  if (name === 'calendar') renderCal();
}

// ===================== NOTIFICATIONS =====================
function checkNotifPermission() {
  if (!('Notification' in window)) return;
  if (Notification.permission === 'default') {
    document.getElementById('notifBanner').classList.add('show');
  }
}

async function requestNotifications() {
  const perm = await Notification.requestPermission();
  document.getElementById('notifBanner').classList.remove('show');
  if (perm === 'granted') {
    showToast('🔔 Erinnerungen aktiviert!');
    scheduleReminders();
  }
}

function scheduleReminders() {
  if (!('Notification' in window) || Notification.permission !== 'granted') return;
  // Check every minute if it's time for a 2h reminder
  setInterval(() => {
    const h = new Date().getHours();
    const m = new Date().getMinutes();
    // Remind at 8,10,12,14,16,18,20 o'clock, at :00
    const reminderHours = [8,10,12,14,16,18,20];
    if (reminderHours.includes(h) && m === 0) {
      new Notification('🌱 Stress-Tagebuch – Zeit für deinen Check-up!', {
        body: 'Wie geht es dir gerade? Nimm dir 2 Minuten für dich.',
        icon: '/icons/icon-192.png',
        badge: '/icons/badge-72.png',
        vibrate: [200, 100, 200],
        tag: 'checkin-reminder'
      });
    }
  }, 60000);
}

// ===================== TOAST =====================
function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2500);
}

// ===================== SERVICE WORKER =====================
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js').catch(console.error);
}

init();
</script>
</body>
</html>
