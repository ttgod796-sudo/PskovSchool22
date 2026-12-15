<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Pskov School</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  html, body { height: 100%; }
  body {
    font-family: -apple-system, 'Segoe UI', Roboto, sans-serif;
    color: #fff; overflow-x: hidden;
    padding: 16px 14px 96px;
    background: #0f1e3d;
  }

  /* ===== РЕАЛИСТИЧНЫЙ ФОН ===== */
  .bg { position: fixed; inset: 0; z-index: 0; overflow: hidden;
    background: linear-gradient(180deg, #1a2a4a 0%, #2b5876 35%, #4a7fa5 60%, #8fb8c9 80%, #c9a86a 100%); }
  .bg .sun { position: absolute; top: 12%; right: 12%; width: 90px; height: 90px; border-radius: 50%;
    background: radial-gradient(circle, #fff3c4 0%, #ffd166 45%, #f4a261 75%, transparent 100%);
    box-shadow: 0 0 60px 20px rgba(255,209,102,0.45); animation: sunPulse 6s ease-in-out infinite; }
  @keyframes sunPulse { 50% { box-shadow: 0 0 90px 30px rgba(255,209,102,0.6); } }
  .cloud { position: absolute; background: rgba(255,255,255,0.75); border-radius: 50%;
    filter: blur(2px); opacity: 0.7; animation: drift linear infinite; }
  .cloud::before, .cloud::after { content: ""; position: absolute; background: inherit; border-radius: 50%; }
  .cloud.c1 { width: 110px; height: 40px; top: 18%; left: -140px; animation-duration: 45s; }
  .cloud.c1::before { width: 60px; height: 60px; top: -28px; left: 18px; }
  .cloud.c1::after  { width: 45px; height: 45px; top: -20px; left: 58px; }
  .cloud.c2 { width: 80px; height: 30px; top: 30%; left: -120px; animation-duration: 60s; animation-delay: -20s; opacity: 0.55; }
  .cloud.c2::before { width: 45px; height: 45px; top: -22px; left: 12px; }
  .cloud.c2::after  { width: 35px; height: 35px; top: -16px; left: 42px; }
  .cloud.c3 { width: 140px; height: 45px; top: 10%; left: -180px; animation-duration: 75s; animation-delay: -40s; opacity: 0.5; }
  .cloud.c3::before { width: 70px; height: 70px; top: -34px; left: 22px; }
  .cloud.c3::after  { width: 55px; height: 55px; top: -26px; left: 72px; }
  @keyframes drift { from { transform: translateX(0); } to { transform: translateX(115vw); } }
  .bg .school { position: absolute; bottom: 0; left: 50%; transform: translateX(-50%);
    width: 100%; max-width: 520px; height: 150px;
    background: linear-gradient(180deg, #2a3550, #151d33);
    clip-path: polygon(0% 100%, 0% 45%, 8% 45%, 8% 30%, 22% 30%, 22% 45%, 30% 45%, 30% 20%,
      42% 20%, 42% 45%, 58% 45%, 58% 20%, 70% 20%, 70% 45%, 78% 45%, 78% 30%,
      92% 30%, 92% 45%, 100% 45%, 100% 100%); opacity: 0.9; }
  .bg .windows { position: absolute; bottom: 18px; left: 50%; transform: translateX(-50%);
    display: flex; gap: 14px; opacity: 0.8; }
  .bg .windows span { width: 10px; height: 14px; border-radius: 2px;
    background: #ffd166; box-shadow: 0 0 8px #ffd166; }
  .bg .tree { position: absolute; bottom: 0; width: 60px; height: 100px;
    background: linear-gradient(180deg, #1e3a2a, #0c1f16);
    clip-path: polygon(50% 0%, 65% 30%, 55% 30%, 75% 60%, 60% 60%, 85% 100%, 15% 100%, 40% 60%, 25% 60%, 45% 30%, 35% 30%); }
  .bg .tree.t1 { left: 4%; height: 120px; }
  .bg .tree.t2 { right: 6%; height: 95px; }
  .bg .tree.t3 { left: 18%; height: 70px; opacity: 0.8; }
  .bg .haze { position: absolute; inset: 0;
    background: linear-gradient(180deg, transparent 55%, rgba(201,168,106,0.25) 100%); }

  .wrap { position: relative; z-index: 1; max-width: 480px; margin: 0 auto; }

  .header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; }
  .header h1 { font-size: 22px; font-weight: 800; letter-spacing: 1px;
    background: linear-gradient(90deg, #ffd166, #06d6a0);
    -webkit-background-clip: text; background-clip: text; color: transparent; }
  .menuBtn { position: relative; z-index: 10;
    width: 44px; height: 44px; border-radius: 14px; border: none; cursor: pointer;
    background: rgba(255,255,255,0.16);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    gap: 5px; transition: 0.2s; }
  .menuBtn:active { transform: scale(0.92); }
  .menuBtn span { width: 20px; height: 2.5px; border-radius: 2px; background: #fff; transition: 0.3s; }

  .panel { display: none; animation: fade 0.35s ease; }
  .panel.active { display: block; }
  @keyframes fade { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }

  .card { background: rgba(10,18,35,0.55); border: 1px solid rgba(255,255,255,0.18);
    border-radius: 20px; padding: 16px; backdrop-filter: blur(16px);
    box-shadow: 0 10px 30px rgba(0,0,0,0.35); margin-bottom: 14px; }

  #calcDisplay { width: 100%; height: 68px; font-size: 30px; text-align: right; padding: 10px 18px;
    border-radius: 16px; border: none; background: rgba(0,0,0,0.45); color: #fff;
    margin-bottom: 14px; font-weight: 600; }
  .calc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 9px; }
  .calc-grid button { padding: 18px 0; font-size: 21px; border-radius: 16px; border: none; cursor: pointer;
    background: rgba(255,255,255,0.16); color: #fff; font-weight: 600; transition: 0.15s; }
  .calc-grid button:active { transform: scale(0.92); background: rgba(255,255,255,0.3); }
  .calc-grid button.op { background: rgba(255,209,102,0.9); color: #1e3c72; }
  .calc-grid button.eq { background: linear-gradient(135deg,#06d6a0,#04b184); color: #003; }
  .calc-grid button.clr { background: linear-gradient(135deg,#ef476f,#d63d62); }

  #question { font-size: 34px; margin: 24px 0; font-weight: 800; text-align: center; }
  .game-row { display: flex; gap: 10px; justify-content: center; align-items: center; }
  #answer { width: 130px; height: 52px; font-size: 23px; text-align: center;
    border-radius: 14px; border: none; background: rgba(0,0,0,0.45); color: #fff; font-weight: 700; }
  #gameBtn { padding: 14px 24px; font-size: 16px; border-radius: 14px; border: none;
    background: linear-gradient(135deg,#06d6a0,#04b184); color:#003;
    font-weight: 800; cursor: pointer; transition: 0.15s; }
  #gameBtn:active { transform: scale(0.94); }
  #score { margin-top: 16px; font-size: 18px; text-align: center; font-weight: 600; }

  #nowBar { display: flex; justify-content: space-between; align-items: center;
    background: rgba(0,0,0,0.35); border-radius: 14px; padding: 12px 16px;
    margin-bottom: 12px; font-weight: 700; }
  #nowTime { font-size: 22px; color: #ffd166; font-variant-numeric: tabular-nums; }
  #nowDate { font-size: 11px; opacity: 0.8; text-align: right; line-height: 1.4; }

  .statsRow { display: grid; grid-template-columns: repeat(3, 1fr); gap: 9px; margin-bottom: 12px; }
  .stat { background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.15);
    border-radius: 14px; padding: 10px 8px; text-align: center; backdrop-filter: blur(10px); }
  .stat .statIcon { font-size: 22px; }
  .stat .statNum { font-size: 18px; font-weight: 800; color: #ffd166; margin-top: 2px; }
  .stat .statLabel { font-size: 10px; opacity: 0.8; margin-top: 2px; line-height: 1.2; }

  #currentLesson { background: linear-gradient(135deg, rgba(6,214,160,0.28), rgba(4,177,132,0.12));
    border: 1px solid rgba(6,214,160,0.55); border-radius: 16px; padding: 14px; margin-bottom: 12px; }
  #currentLesson .cl-title { font-size: 12px; opacity: 0.9; margin-bottom: 6px; }
  #currentLesson .cl-subject { font-size: 20px; font-weight: 800; color: #06d6a0; }
  #currentLesson .cl-meta { font-size: 12px; opacity: 0.85; margin-top: 4px; }
  #currentLesson .cl-timer { margin-top: 8px; font-size: 16px; font-weight: 800; color: #ffd166;
    font-variant-numeric: tabular-nums; }
  #currentLesson .bar { height: 8px; background: rgba(0,0,0,0.4); border-radius: 8px;
    margin-top: 8px; overflow: hidden; }
  #currentLesson .bar-fill { height: 100%; background: linear-gradient(90deg,#06d6a0,#ffd166);
    border-radius: 8px; transition: width 0.5s; }
  #breakInfo { margin-top: 6px; font-size: 12px; opacity: 0.85; color: #9be7d0; }

  /* ===== НАСТРОЙКИ (полноэкранная панель) ===== */
  .settingsPanel { position: fixed; inset: 0; z-index: 250;
    background: rgba(10,18,35,0.97); backdrop-filter: blur(20px);
    padding: 18px 14px 90px; overflow-y: auto;
    transform: translateX(100%); transition: transform 0.35s cubic-bezier(.2,.9,.3,1); }
  .settingsPanel.open { transform: translateX(0); }
  .settingsHeader { display: flex; align-items: center; justify-content: space-between;
    margin-bottom: 16px; }
  .settingsHeader h2 { font-size: 20px; font-weight: 800; }
  .closeBtn { width: 40px; height: 40px; border-radius: 12px; border: none; cursor: pointer;
    background: rgba(255,255,255,0.16); color: #fff; font-size: 22px; font-weight: 700; }
  .closeBtn:active { transform: scale(0.92); }

  .settingsSection { margin-bottom: 18px; }
  .settingsSection h3 { font-size: 14px; opacity: 0.7; margin-bottom: 8px; text-transform: uppercase; letter-spacing: 1px; }

  .setting-row { display: flex; justify-content: space-between; align-items: center;
    padding: 12px 0; border-bottom: 1px solid rgba(255,255,255,0.1); font-size: 14px; }
  .setting-row:last-child { border-bottom: none; }
  .switch { width: 46px; height: 26px; border-radius: 26px; background: rgba(255,255,255,0.2);
    position: relative; cursor: pointer; transition: 0.3s; border: none; }
  .switch.on { background: #06d6a0; }
  .switch::after { content: ""; position: absolute; top: 3px; left: 3px; width: 20px; height: 20px;
    border-radius: 50%; background: #fff; transition: 0.3s; }
  .switch.on::after { left: 23px; }

  .days { display: flex; gap: 6px; flex-wrap: wrap; justify-content: center; margin-bottom: 12px; }
  .day-btn { padding: 9px 14px; border-radius: 12px; border: none; cursor: pointer;
    background: rgba(255,255,255,0.16); color: #fff; font-size: 13px; font-weight: 600; transition: 0.2s; }
  .day-btn.active { background: linear-gradient(135deg,#ffd166,#f4a261); color:#1e3c72; }

  .lesson { display: flex; align-items: center; justify-content: space-between; gap: 8px;
    padding: 12px 14px; background: rgba(255,255,255,0.1);
    border-left: 4px solid #ffd166; border-radius: 12px; margin-top: 8px; transition: 0.2s; }
  .lesson .time { font-weight: 800; color: #ffd166; font-size: 14px; min-width: 48px; }
  .lesson .subject { flex: 1; font-size: 14px; }
  .lesson .room { font-size: 11px; opacity: 0.85; background: rgba(0,0,0,0.35);
                  padding: 4px 9px; border-radius: 8px; }
  .lesson .del { font-size: 15px; opacity: 0.7; padding: 0 3px; cursor: pointer; }
  .addBtn { width: 100%; padding: 14px; margin-top: 12px; border-radius: 14px; border: none;
    background: linear-gradient(135deg,#06d6a0,#04b184); color:#003;
    font-weight: 800; font-size: 15px; cursor: pointer; }
  .addBtn:active { transform: scale(0.97); }
  .empty { text-align: center; opacity: 0.65; padding: 24px 10px; font-size: 13px; }

  .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.78);
    display: none; align-items: center; justify-content: center; z-index: 300; padding: 20px; }
  .overlay.show { display: flex; }
  .modal { background: #1e3c72; border-radius: 20px; padding: 20px; width: 100%; max-width: 360px;
    box-shadow: 0 20px 50px rgba(0,0,0,0.6); max-height: 85vh; overflow-y: auto; }
  .modal h3 { font-size: 18px; margin-bottom: 14px; text-align: center; }
  .modal label { font-size: 12px; opacity: 0.85; display: block; margin-top: 10px; }
  .modal input { width: 100%; padding: 12px; font-size: 16px; border-radius: 12px; border: none;
    margin-top: 4px; background: rgba(0,0,0,0.4); color: #fff; }
  .modal-btns { display: flex; gap: 10px; margin-top: 18px; }
  .modal-btns button { flex: 1; padding: 13px; border-radius: 12px; border: none; font-weight: 700;
    font-size: 15px; cursor: pointer; }
  .btn-save { background: linear-gradient(135deg,#06d6a0,#04b184); color:#003; }
  .btn-cancel { background: rgba(255,255,255,0.16); color:#fff; }

  .achList { display: flex; flex-direction: column; gap: 8px; }
  .ach { display: flex; align-items: center; gap: 12px; background: rgba(255,255,255,0.08);
    border-radius: 14px; padding: 12px; transition: 0.3s; }
  .ach.unlocked { background: linear-gradient(135deg, rgba(6,214,160,0.28), rgba(4,177,132,0.12));
    border: 1px solid rgba(6,214,160,0.55); }
  .ach .achIcon { font-size: 26px; }
  .ach .achText { flex: 1; }
  .ach .achTitle { font-size: 14px; font-weight: 800; }
  .ach .achDesc { font-size: 11px; opacity: 0.75; margin-top: 2px; }
  .ach .achCheck { font-size: 18px; opacity: 0; }
  .ach.unlocked .achCheck { opacity: 1; color: #06d6a0; }

  #praiseToast { pointer-events: none; position: fixed; top: 16px; left: 50%;
    transform: translate(-50%, -140%);
    background: linear-gradient(135deg,#ffd166,#f4a261); color: #1e3c72;
    padding: 14px 20px; border-radius: 16px; font-weight: 800; font-size: 14px;
    box-shadow: 0 10px 30px rgba(255,209,102,0.5); z-index: 400;
    transition: transform 0.4s cubic-bezier(.2,1.4,.4,1); text-align: center; max-width: 90vw; }
  #praiseToast.show { transform: translate(-50%, 0); }

  .bottomNav { position: fixed; bottom: 0; left: 0; right: 0; z-index: 100;
    background: rgba(10,18,35,0.9); backdrop-filter: blur(20px);
    border-top: 1px solid rgba(255,255,255,0.14);
    display: flex; justify-content: space-around; padding: 8px 0 12px; }
  .navBtn { flex: 1; display: flex; flex-direction: column; align-items: center; gap: 3px;
    background: none; border: none; color: #fff; opacity: 0.55;
    font-size: 11px; font-weight: 600; cursor: pointer; padding: 6px 0; transition: 0.25s; }
  .navBtn .navIcon { font-size: 22px; }
  .navBtn.active { opacity: 1; color: #ffd166; }
  .navBtn.active .navIcon { transform: translateY(-2px) scale(1.1); }
</style>
</head>
<body>

<div class="bg">
  <div class="sun"></div>
  <div class="cloud c1"></div>
  <div class="cloud c2"></div>
  <div class="cloud c3"></div>
  <div class="tree t1"></div>
  <div class="tree t2"></div>
  <div class="tree t3"></div>
  <div class="school"></div>
  <div class="windows">
    <span></span><span></span><span></span><span></span><span></span>
    <span></span><span></span><span></span><span></span><span></span>
  </div>
  <div class="haze"></div>
</div>

<div id="praiseToast"></div>

<div class="wrap">
  <div class="header">
    <h1>🏫 Pskov School</h1>
    <button class="menuBtn" onclick="openSettings()" title="Настройки">
      <span></span><span></span><span></span>
    </button>
  </div>

  <!-- КАЛЬКУЛЯТОР -->
  <div id="calc" class="panel active">
    <div class="card">
      <input id="calcDisplay" readonly value="0">
      <div class="calc-grid">
        <button onclick="press('7')">7</button>
        <button onclick="press('8')">8</button>
        <button onclick="press('9')">9</button>
        <button class="op" onclick="press('/')">÷</button>
        <button onclick="press('4')">4</button>
        <button onclick="press('5')">5</button>
        <button onclick="press('6')">6</button>
        <button class="op" onclick="press('*')">×</button>
        <button onclick="press('1')">1</button>
        <button onclick="press('2')">2</button>
        <button onclick="press('3')">3</button>
        <button class="op" onclick="press('-')">−</button>
        <button onclick="press('0')">0</button>
        <button onclick="press('.')">.</button>
        <button class="eq" onclick="calculate()">=</button>
        <button class="op" onclick="press('+')">+</button>
        <button class="clr" style="grid-column: span 4;" onclick="clearCalc()">Очистить (C)</button>
      </div>
    </div>
  </div>

  <!-- ИГРА -->
  <div id="game" class="panel">
    <div class="card">
      <div id="question">Нажми «Начать»</div>
      <div class="game-row">
        <input id="answer" type="number" placeholder="?">
        <button id="gameBtn" onclick="gameAction()">Начать</button>
      </div>
      <div id="score">Счёт: 0</div>
    </div>
  </div>

  <!-- УРОКИ (главный экран — только просмотр) -->
  <div id="schedule" class="panel">
    <div class="card">
      <div id="nowBar">
        <div id="nowTime">--:--:--</div>
        <div id="nowDate"></div>
      </div>
      <div class="statsRow">
        <div class="stat">
          <div class="statIcon">📚</div>
          <div class="statNum" id="statLessons">0</div>
          <div class="statLabel">Всего уроков сегодня</div>
        </div>
        <div class="stat">
          <div class="statIcon">⏱</div>
          <div class="statNum" id="statTime">0м</div>
          <div class="statLabel">Учебное время</div>
        </div>
        <div class="stat">
          <div class="statIcon">☕</div>
          <div class="statNum" id="statBreaks">0м</div>
          <div class="statLabel">Перемены</div>
        </div>
      </div>
      <div id="currentLesson"></div>
      <div id="todayList"></div>
      <div style="text-align:center; font-size:12px; opacity:0.65; margin-top:12px;">
        ✏️ Уроки редактируются в настройках (☰)
      </div>
    </div>
  </div>

  <!-- ДОСТИЖЕНИЯ -->
  <div id="ach" class="panel">
    <div class="card">
      <div class="achList" id="achList"></div>
    </div>
  </div>
</div>

<!-- ===== НАСТРОЙКИ (полноэкранная панель) ===== -->
<div class="settingsPanel" id="settingsPanel">
  <div class="settingsHeader">
    <h2>⚙️ Настройки</h2>
    <button class="closeBtn" onclick="closeSettings()">✕</button>
  </div>

  <!-- Общие -->
  <div class="settingsSection">
    <h3>Общие</h3>
    <div class="setting-row">
      <span>Показывать секунды</span>
      <button class="switch on" id="swSeconds" onclick="toggleSetting('seconds', this)"></button>
    </div>
    <div class="setting-row">
      <span>Показывать перемены</span>
      <button class="switch on" id="swBreaks" onclick="toggleSetting('breaks', this)"></button>
    </div>
    <div class="setting-row">
      <span>Показывать статистику</span>
      <button class="switch on" id="swStats" onclick="toggleSetting('stats', this)"></button>
    </div>
    <div class="setting-row">
      <span>Достижения и похвала</span>
      <button class="switch on" id="swAch" onclick="toggleSetting('ach', this)"></button>
    </div>
    <div class="setting-row">
      <span>Длительность урока (мин)</span>
      <input id="inLessonDur" type="number" value="45" min="1" max="180"
             style="width:70px; padding:6px; border-radius:8px; border:none; background:rgba(0,0,0,0.4); color:#fff; text-align:center;"
             onchange="setLessonDuration(this.value)">
    </div>
  </div>

  <!-- РАСПИСАНИЕ -->
  <div class="settingsSection">
    <h3>📅 Расписание уроков</h3>
    <div class="days" id="days"></div>
    <div id="lessonsEditor"></div>
    <button class="addBtn" onclick="openEditor()">＋ Добавить урок</button>
    <div class="setting-row" style="margin-top:14px;">
      <span>Сбросить всё расписание</span>
      <button onclick="resetSchedule()"
              style="padding:8px 12px; border-radius:10px; border:none; background:#ef476f; color:#fff; font-weight:700; cursor:pointer;">
        Сброс
      </button>
    </div>
  </div>
</div>

<!-- РЕДАКТОР УРОКА -->
<div class="overlay" id="overlay">
  <div class="modal">
    <h3 id="modalTitle">Добавить урок</h3>
    <label>Предмет</label>
    <input id="inSubject" placeholder="Математика">
    <label>Время начала</label>
    <input id="inTime" type="time" value="08:30">
    <label>Кабинет</label>
    <input id="inRoom" placeholder="каб. 205">
    <div class="modal-btns">
      <button class="btn-cancel" onclick="closeEditor()">Отмена</button>
      <button class="btn-save" onclick="saveLesson()">Сохранить</button>
    </div>
  </div>
</div>

<!-- НИЖНЯЯ НАВИГАЦИЯ -->
<div class="bottomNav">
  <button class="navBtn active" data-tab="calc" onclick="showTab('calc', this)">
    <span class="navIcon">🧮</span><span>Счёт</span>
  </button>
  <button class="navBtn" data-tab="game" onclick="showTab('game', this)">
    <span class="navIcon">🎮</span><span>Игра</span>
  </button>
  <button class="navBtn" data-tab="schedule" onclick="showTab('schedule', this)">
    <span class="navIcon">📅</span><span>Уроки</span>
  </button>
  <button class="navBtn" data-tab="ach" onclick="showTab('ach', this)">
    <span class="navIcon">🏆</span><span>Награды</span>
  </button>
</div>

<script>
// ================== НАСТРОЙКИ ==================
let settings = JSON.parse(localStorage.getItem('psk_settings') || 'null') || {
  seconds: true, breaks: true, stats: true, ach: true, lessonDur: 45
};
function saveSettings() { localStorage.setItem('psk_settings', JSON.stringify(settings)); }

function toggleSetting(key, btn) {
  settings[key] = !settings[key];
  btn.classList.toggle('on', settings[key]);
  saveSettings();
  renderLessons();
}
function setLessonDuration(v) {
  settings.lessonDur = Math.max(1, Math.min(180, Number(v) || 45));
  saveSettings(); renderLessons();
}
function openSettings() {
  document.getElementById('swSeconds').classList.toggle('on', settings.seconds);
  document.getElementById('swBreaks').classList.toggle('on', settings.breaks);
  document.getElementById('swStats').classList.toggle('on', settings.stats);
  document.getElementById('swAch').classList.toggle('on', settings.ach);
  document.getElementById('inLessonDur').value = settings.lessonDur;
  document.getElementById('settingsPanel').classList.add('open');
  renderDays(); renderLessonsEditor();
}
function closeSettings() {
  document.getElementById('settingsPanel').classList.remove('open');
}
function resetSchedule() {
  if (!confirm('Удалить всё расписание?')) return;
  schedule = {"Понедельник":[],"Вторник":[],"Среда":[],"Четверг":[],"Пятница":[],"Суббота":[]};
  saveSchedule(); renderLessonsEditor(); renderLessons();
}

// ================== ВКЛАДКИ ==================
function showTab(id, btn) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.navBtn').forEach(b => b.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  btn.classList.add('active');
  if (id === 'schedule') renderLessons();
  if (id === 'ach') renderAchievements();
}

// ================== КАЛЬКУЛЯТОР ==================
let calcValue = '';
function press(v) {
  if (calcValue === '0') calcValue = '';
  calcValue += v;
  document.getElementById('calcDisplay').value = calcValue || '0';
}
function clearCalc() { calcValue = ''; document.getElementById('calcDisplay').value = '0'; }
function calculate() {
  try {
    const r = Function('"use strict";return (' + calcValue + ')')();
    calcValue = String(r); document.getElementById('calcDisplay').value = calcValue;
    unlock('calc_use');
  } catch (e) { document.getElementById('calcDisplay').value = 'Ошибка'; calcValue = ''; }
}

// ================== ИГРА ==================
let score = 0, a, b, answer, gameRunning = false;
function newQuestion() {
  a = Math.floor(Math.random() * 10) + 1;
  b = Math.floor(Math.random() * 10) + 1;
  if (Math.random() < 0.5) { answer = a + b; document.getElementById('question').textContent = `${a} + ${b} = ?`; }
  else { if (a < b) [a, b] = [b, a]; answer = a - b; document.getElementById('question').textContent = `${a} − ${b} = ?`; }
}
function gameAction() {
  const btn = document.getElementById('gameBtn'), input = document.getElementById('answer');
  if (!gameRunning) {
    gameRunning = true; score = 0;
    document.getElementById('score').textContent = 'Счёт: 0';
    btn.textContent = 'Проверить'; input.value = ''; newQuestion(); return;
  }
  if (Number(input.value) === answer) {
    score++; document.getElementById('score').textContent = 'Счёт: ' + score;
    input.value = ''; newQuestion();
    if (score >= 5) unlock('game_score');
  } else { document.getElementById('score').textContent = 'Счёт: ' + score + ' ❌'; input.value = ''; }
}

// ================== РАСПИСАНИЕ ==================
const DAYS = ["Понедельник","Вторник","Среда","Четверг","Пятница","Суббота"];
let schedule = JSON.parse(localStorage.getItem('psk_schedule') || 'null') || {
  "Понедельник": [], "Вторник": [], "Среда": [],
  "Четверг": [], "Пятница": [], "Суббота": []
};
let currentDay = DAYS[new Date().getDay() - 1] || "Понедельник";
if (!schedule[currentDay]) currentDay = "Понедельник";
function saveSchedule() { localStorage.setItem('psk_schedule', JSON.stringify(schedule)); }

function parseTime(t) { const [h, m] = t.split(':').map(Number); const d = new Date(); d.setHours(h, m, 0, 0); return d; }
function lessonEnd(l) { return new Date(parseTime(l.time).getTime() + settings.lessonDur * 60000); }
function isDone(l) { return new Date() > lessonEnd(l); }
function isCurrent(l) { const now = new Date(); return now >= parseTime(l.time) && now < lessonEnd(l); }
function fmt(ms) {
  if (ms < 0) ms = 0;
  const h = Math.floor(ms / 3600000), m = Math.floor((ms % 3600000) / 60000), s = Math.floor((ms % 60000) / 1000);
  if (settings.seconds) { return h > 0 ? `${h}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}` : `${m}:${String(s).padStart(2,'0')}`; }
  return h > 0 ? `${h}:${String(m).padStart(2,'0')}` : `${m}м`;
}

// ================== ГЛАВНЫЙ ЭКРАН УРОКОВ ==================
function renderNow() {
  const now = new Date();
  document.getElementById('nowTime').textContent = now.toLocaleTimeString('ru-RU', {
    hour:'2-digit', minute:'2-digit', second: settings.seconds ? '2-digit' : undefined
  });
  document.getElementById('nowDate').textContent =
    now.toLocaleDateString('ru-RU', {weekday:'long', day:'numeric', month:'long'});
}

function renderStats() {
  const today = DAYS[new Date().getDay() - 1];
  const lessons = (schedule[today] || []).slice().sort((x,y) => x.time.localeCompare(y.time));
  document.getElementById('statLessons').textContent = lessons.length;
  const totalMinutes = lessons.length * settings.lessonDur;
  const h = Math.floor(totalMinutes / 60), m = totalMinutes % 60;
  document.getElementById('statTime').textContent = h > 0 ? `${h}ч ${m}м` : `${m}м`;
  let breaksMin = 0;
  for (let i = 0; i < lessons.length - 1; i++) {
    const diff = (parseTime(lessons[i+1].time) - lessonEnd(lessons[i])) / 60000;
    if (diff > 0) breaksMin += diff;
  }
  document.getElementById('statBreaks').textContent = `${Math.round(breaksMin)}м`;
  document.querySelector('.statsRow').style.display = settings.stats ? 'grid' : 'none';
}

function renderCurrentLesson() {
  const box = document.getElementById('currentLesson');
  const today = DAYS[new Date().getDay() - 1];
  const lessons = (schedule[today] || []).slice().sort((x,y) => x.time.localeCompare(y.time));
  const cur = lessons.find(isCurrent);
  const now = new Date();

  if (cur) {
    const start = parseTime(cur.time), end = lessonEnd(cur);
    const pct = Math.min(100, Math.max(0, ((now - start) / (end - start)) * 100));
    const idx = lessons.indexOf(cur);
    const next = lessons[idx + 1];
    let breakHtml = '';
    if (next && settings.breaks) {
      const breakMs = parseTime(next.time) - end;
      if (breakMs > 0) breakHtml = `<div id="breakInfo">☕ Перемена: ${fmt(breakMs)}</div>`;
    }
    box.innerHTML = `
      <div class="cl-title">▶ Сейчас идёт урок</div>
      <div class="cl-subject">${cur.subject}</div>
      <div class="cl-meta">${cur.time} – ${end.toLocaleTimeString('ru-RU',{hour:'2-digit',minute:'2-digit'})} · ${cur.room}</div>
      <div class="cl-timer">⏳ До конца урока: ${fmt(end - now)}</div>
      <div class="bar"><div class="bar-fill" style="width:${pct}%"></div></div>
      ${breakHtml}`;
  } else {
    const next = lessons.find(l => parseTime(l.time) > now);
    if (next) {
      box.innerHTML = `
        <div class="cl-title">⏭ Следующий урок</div>
        <div class="cl-subject">${next.subject}</div>
        <div class="cl-meta">${next.time} · ${next.room}</div>
        <div class="cl-timer">⏰ Начало через: ${fmt(parseTime(next.time) - now)}</div>`;
    } else if (lessons.length === 0) {
      box.innerHTML = '<div class="cl-title" style="opacity:0.6">Уроков на сегодня нет</div>';
    } else {
      box.innerHTML = '<div class="cl-title" style="color:#06d6a0">✅ Учебный день завершён!</div>';
    }
  }
}

function renderTodayList() {
  const c = document.getElementById('todayList'); c.innerHTML = '';
  const today = DAYS[new Date().getDay() - 1];
  const lessons = (schedule[today] || []).slice().sort((x,y) => x.time.localeCompare(y.time));
  if (lessons.length === 0) { c.innerHTML = ''; return; }
  lessons.forEach(l => {
    const done = isDone(l), cur = isCurrent(l);
    const div = document.createElement('div');
    div.className = 'lesson' + (done ? ' done' : '') + (cur ? ' current' : '');
    div.innerHTML = `<span class="time">${l.time}</span>
                     <span class="subject">${l.subject}</span>
                     <span class="room">${l.room}</span>`;
    c.appendChild(div);
  });
}

function renderLessons() {
  renderNow(); renderStats(); renderCurrentLesson(); renderTodayList();
  const today = DAYS[new Date().getDay() - 1];
  const lessons = (schedule[today] || []);
  if (settings.ach && lessons.length) {
    const doneCount = lessons.filter(isDone).length;
    if (doneCount >= 1) unlock('first_lesson');
    if (doneCount === lessons.length) unlock('all_lessons');
    if (doneCount === lessons.length && new Date() > lessonEnd(lessons[lessons.length-1])) unlock('day_done');
  }
}

// ================== РЕДАКТОР В НАСТРОЙКАХ ==================
function renderDays() {
  const c = document.getElementById('days'); if (!c) return;
  c.innerHTML = '';
  DAYS.forEach(day => {
    const b = document.createElement('button');
    b.className = 'day-btn' + (day === currentDay ? ' active' : '');
    b.textContent = day.slice(0, 3);
    b.onclick = () => { currentDay = day; renderDays(); renderLessonsEditor(); };
    c.appendChild(b);
  });
}

function renderLessonsEditor() {
  const c = document.getElementById('lessonsEditor'); if (!c) return;
  c.innerHTML = '';
  const lessons = (schedule[currentDay] || []).slice().sort((x,y) => x.time.localeCompare(y.time));
  if (lessons.length === 0) {
    c.innerHTML = '<div class="empty">На этот день уроков нет.<br>Нажми «Добавить урок».</div>';
    return;
  }
  lessons.forEach((l, i) => {
    const div = document.createElement('div');
    div.className = 'lesson';
    div.innerHTML = `
      <span class="time">${l.time}</span>
      <span class="subject">${l.subject}</span>
      <span class="room">${l.room}</span>
      <span class="del" onclick="event.stopPropagation(); editLesson(${i})">✏️</span>
      <span class="del" onclick="event.stopPropagation(); deleteLesson(${i})">🗑</span>`;
    c.appendChild(div);
  });
}

let editIndex = -1;
function openEditor() {
  editIndex = -1;
  document.getElementById('modalTitle').textContent = 'Добавить урок';
  document.getElementById('inSubject').value = '';
  document.getElementById('inTime').value = '08:30';
  document.getElementById('inRoom').value = '';
  document.getElementById('overlay').classList.add('show');
}
function editLesson(i) {
  editIndex = i;
  const l = schedule[currentDay][i];
  document.getElementById('modalTitle').textContent = 'Изменить урок';
  document.getElementById('inSubject').value = l.subject;
  document.getElementById('inTime').value = l.time;
  document.getElementById('inRoom').value = l.room;
  document.getElementById('overlay').classList.add('show');
}
function closeEditor() { document.getElementById('overlay').classList.remove('show'); }
function saveLesson() {
  const subject = document.getElementById('inSubject').value.trim();
  const time = document.getElementById('inTime').value;
  const room = document.getElementById('inRoom').value.trim() || '—';
  if (!subject || !time) { alert('Введите предмет и время'); return; }
  if (!schedule[currentDay]) schedule[currentDay] = [];
  if (editIndex === -1) schedule[currentDay].push({ subject, time, room });
  else schedule[currentDay][editIndex] = { subject, time, room };
  saveSchedule(); closeEditor(); renderLessonsEditor(); renderLessons();
}
function deleteLesson(i) {
  if (!confirm('Удалить урок?')) return;
  schedule[currentDay].splice(i, 1); saveSchedule(); renderLessonsEditor(); renderLessons();
}

// ================== ДОСТИЖЕНИЯ ==================
const achievements = {
  first_lesson: { icon:'🎯', title:'Первый урок позади!', desc:'Молодец, ты пережил первый урок!' },
  all_lessons:  { icon:'📚', title:'Все уроки окончены!', desc:'Ты молодец, весь день выдержал!' },
  day_done:     { icon:'🏁', title:'Учебный день завершён!', desc:'Отдыхай, ты это заслужил!' },
  early:        { icon:'🌅', title:'Готов заранее!', desc:'Ты большой молодец — подготовился с вечера!' },
  calc_use:     { icon:'🧮', title:'Мастер счёта', desc:'Посчитал пример в калькуляторе!' },
  game_score:   { icon:'🎮', title:'Геймер-математик', desc:'Набрал 5 очков в игре!' }
};
const unlocked = JSON.parse(localStorage.getItem('psk_ach') || '{}');
function unlock(key) {
  if (!settings.ach) return;
  if (unlocked[key]) return;
  unlocked[key] = true;
  localStorage.setItem('psk_ach', JSON.stringify(unlocked));
  const a = achievements[key];
  const t = document.getElementById('praiseToast');
  t.innerHTML = `${a.icon} <b>${a.title}</b><br><span style="font-size:12px;font-weight:600">${a.desc}</span>`;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
  renderAchievements();
}
function renderAchievements() {
  const box = document.getElementById('achList'); if (!box) return;
  box.innerHTML = '';
  Object.entries(achievements).forEach(([k, a]) => {
    const d = document.createElement('div');
    d.className = 'ach' + (unlocked[k] ? ' unlocked' : '');
    d.innerHTML = `<div class="achIcon">${a.icon}</div>
      <div class="achText"><div class="achTitle">${a.title}</div><div class="achDesc">${a.desc}</div></div>
      <div class="achCheck">✓</div>`;
    box.appendChild(d);
  });
}

// ================== ЗАПУСК ==================
renderLessons();
renderAchievements();

setInterval(() => {
  if (document.getElementById('schedule').classList.contains('active')) {
    renderCurrentLesson(); renderNow();
  }
}, 1000);
setInterval(() => {
  if (document.getElementById('schedule').classList.contains('active')) renderLessons();
}, 30000);
</script>
</body>
</html>