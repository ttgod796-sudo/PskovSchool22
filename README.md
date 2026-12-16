# Palmagine Project

Этот репозиторий — проект React Native, созданный в Palmagine.

- `App.tsx` — входной файл приложения
- Редактируйте его в чате приложения Palmagine и просматривайте прямо на телефоне
- Также можно редактировать через GitHub-интеграцию Claude (веб/приложение)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PskovSchool 22</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  body { font-family: Arial, sans-serif; color: #fff; min-height: 100vh; background: #0b1020; overflow-x: hidden; }

  /* Реалистичный закат */
  .bg {
    position: fixed; inset: 0; z-index: -2;
    background:
      radial-gradient(circle at 50% 62%, rgba(255,220,150,0.95) 0%, rgba(255,150,60,0.75) 10%, rgba(255,90,40,0.4) 24%, rgba(120,30,60,0.35) 48%, rgba(20,10,40,0.95) 100%),
      linear-gradient(180deg, #1a1a3a 0%, #3a1f4a 28%, #7a2a4a 48%, #d4552e 64%, #ff9a3d 78%, #ffd27a 88%, #2a1a2a 100%);
  }
  .bg::after {
    content: ""; position: fixed; inset: 0; z-index: -1;
    background:
      radial-gradient(ellipse at 50% 90%, rgba(0,0,0,0.65), transparent 60%),
      radial-gradient(ellipse at 20% 20%, rgba(255,255,255,0.05), transparent 50%);
  }

  /* Заставка */
  #splash {
    position: fixed; inset: 0; z-index: 100; display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    background: linear-gradient(180deg, #1a1a3a, #7a2a4a 50%, #ff9a3d 100%);
    transition: opacity 1.2s ease;
  }
  #splash h2 { font-size: 30px; letter-spacing: 1px; text-shadow: 0 4px 20px rgba(0,0,0,0.6); }
  #splash p { margin-top: 10px; font-size: 14px; opacity: 0.9; }
  #splash .sun {
    width: 90px; height: 90px; border-radius: 50%;
    background: radial-gradient(circle, #fff7d6, #ffb347 60%, #ff5e3a);
    box-shadow: 0 0 60px 20px rgba(255,150,60,0.6);
    margin-bottom: 24px; animation: pulse 2s infinite alternate;
  }
  @keyframes pulse { from { transform: scale(0.95); } to { transform: scale(1.08); } }

  /* Верхняя панель */
  header { display: flex; justify-content: space-between; align-items: center; padding: 14px 16px 6px; }
  .brand { background: rgba(0,0,0,0.35); backdrop-filter: blur(8px); border-radius: 12px; padding: 8px 12px; font-weight: bold; color: #ffd27a; font-size: 14px; }
  .menu-btn { background: rgba(0,0,0,0.35); border: none; color: #fff; font-size: 22px; padding: 8px 12px; border-radius: 12px; cursor: pointer; backdrop-filter: blur(8px); }

  main { padding: 10px 14px 90px; }
  .panel { display: none; animation: fade 0.25s ease; }
  .panel.active { display: block; }
  @keyframes fade { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: none; } }

  .glass { background: rgba(20, 20, 40, 0.55); backdrop-filter: blur(14px); border-radius: 16px; padding: 14px; border: 1px solid rgba(255,255,255,0.12); margin-bottom: 12px; }

  /* ГЛАВНАЯ */
  .big-clock { text-align: center; font-size: 64px; font-weight: 800; letter-spacing: 2px; line-height: 1; margin: 6px 0 2px; text-shadow: 0 4px 24px rgba(0,0,0,0.6); }
  .big-date { text-align: center; font-size: 14px; opacity: 0.8; margin-bottom: 14px; }

  .current-box { text-align: center; padding: 18px 14px; }
  .current-subject { font-size: 24px; font-weight: bold; color: #ffd27a; margin-bottom: 4px; }
  .current-room { font-size: 14px; color: #fbbf24; margin-bottom: 10px; min-height: 18px; }
  .current-label { font-size: 12px; opacity: 0.8; margin-bottom: 4px; text-transform: uppercase; letter-spacing: 1px; }
  .current-timer { font-size: 42px; font-weight: 800; color: #22c55e; letter-spacing: 2px; line-height: 1; }
  .current-timer.break { color: #7dd3fc; }

  .next-box { text-align: center; padding: 14px; }
  .next-caption { font-size: 12px; opacity: 0.75; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 6px; }
  .next-subject { font-size: 20px; font-weight: bold; color: #7dd3fc; }
  .next-time { font-size: 14px; opacity: 0.85; margin-top: 4px; }

  .breaks-box { padding: 14px; }
  .breaks-title { font-size: 13px; opacity: 0.8; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 8px; }
  .break-item { display: flex; justify-content: space-between; padding: 6px 0; border-bottom: 1px solid rgba(255,255,255,0.08); font-size: 14px; }
  .break-item:last-child { border-bottom: none; }
  .break-item .b-time { color: #7dd3fc; font-weight: bold; }

  /* Калькулятор */
  #calcDisplay { width: 100%; padding: 14px; font-size: 26px; text-align: right; background: rgba(0,0,0,0.35); color: #fff; border: none; border-radius: 12px; margin-bottom: 10px; }
  .calc-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 6px; }
  .calc-grid button { padding: 16px; font-size: 18px; border: none; border-radius: 12px; background: rgba(255,255,255,0.12); color: #fff; cursor: pointer; }
  .calc-grid button:active { background: rgba(255,255,255,0.3); }
  .calc-grid .op { background: rgba(255, 154, 61, 0.85); color: #1a1a2f; font-weight: bold; }
  .calc-grid .eq { background: #22c55e; }

  /* Игра */
  #gameArea { text-align: center; }
  #gameScore { font-size: 15px; color: #ffd27a; margin-bottom: 10px; }
  #gameQuestion { font-size: 30px; margin: 18px 0; text-shadow: 0 2px 10px rgba(0,0,0,0.5); }
  #gameInput { width: 100%; padding: 12px; font-size: 20px; text-align: center; border-radius: 12px; border: none; margin-bottom: 10px; background: rgba(255,255,255,0.15); color: #fff; }
  #gameBtn { width: 100%; padding: 12px; font-size: 16px; background: #ff9a3d; color: #1a1a2f; border: none; border-radius: 12px; font-weight: bold; cursor: pointer; }
  #gameResult { margin-top: 10px; font-size: 16px; min-height: 22px; }

  /* Расписание */
  .day-tabs { display: flex; justify-content: space-between; gap: 6px; margin-bottom: 12px; }
  .day-tab { flex: 1; padding: 8px 0; text-align: center; background: rgba(255,255,255,0.08); border: none; color: rgba(255,255,255,0.35); font-size: 15px; font-weight: bold; border-radius: 10px; cursor: pointer; }
  .day-tab.active { background: rgba(255,154,61,0.85); color: #1a1a2f; }

  .lesson { background: rgba(0,0,0,0.35); padding: 12px; border-radius: 12px; margin-bottom: 8px; }
  .lesson-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; }
  .lesson-subject { font-size: 16px; font-weight: bold; }
  .lesson-time { color: #3b82f6; font-weight: bold; font-size: 16px; white-space: nowrap; }
  .lesson-room { font-size: 14px; color: #fbbf24; margin-top: 4px; }
  .lesson-end { font-size: 12px; opacity: 0.7; margin-top: 2px; }
  .homework-row { display: flex; align-items: center; gap: 8px; margin-top: 8px; background: rgba(255,255,255,0.08); padding: 8px; border-radius: 10px; cursor: pointer; user-select: none; }
  .homework-row .check { width: 22px; height: 22px; border-radius: 6px; border: 2px solid #ffd27a; display: flex; align-items: center; justify-content: center; font-size: 14px; color: #1a1a2f; }
  .homework-row.done .check { background: #22c55e; border-color: #22c55e; }
  .homework-row.done .check::after { content: "✓"; }
  .homework-row .hw-text { font-size: 13px; opacity: 0.9; }
  .now-lesson { background: rgba(34, 197, 94, 0.25); border: 1px solid rgba(34, 197, 94, 0.6); }

  /* Нижние иконки */
  nav { position: fixed; left: 0; right: 0; bottom: 0; display: flex; justify-content: space-around; padding: 10px 8px 14px; background: rgba(10, 10, 25, 0.75); backdrop-filter: blur(14px); border-top: 1px solid rgba(255,255,255,0.1); z-index: 50; }
  nav button { background: none; border: none; color: #b9b9d6; display: flex; flex-direction: column; align-items: center; gap: 4px; font-size: 11px; cursor: pointer; }
  nav button .ico { font-size: 22px; }
  nav button.active { color: #ffd27a; }

  /* Настройки */
  #settingsScreen { position: fixed; inset: 0; z-index: 80; background: rgba(10, 10, 25, 0.97); padding: 16px; overflow-y: auto; display: none; }
  #settingsScreen.open { display: block; }
  .settings-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 14px; }
  .settings-header h2 { font-size: 20px; }
  .close-btn { background: rgba(255,255,255,0.12); border: none; color: #fff; font-size: 18px; padding: 6px 12px; border-radius: 10px; }
  .setting-block { margin-bottom: 16px; }
  .setting-block h3 { font-size: 15px; margin-bottom: 8px; color: #ffd27a; }
  .setting-block input, .setting-block select { width: 100%; padding: 10px; border-radius: 10px; border: none; background: rgba(255,255,255,0.12); color: #fff; margin-bottom: 8px; font-size: 14px; }
  .save-btn { width: 100%; padding: 12px; border-radius: 12px; border: none; background: #ff9a3d; color: #1a1a2f; font-weight: bold; font-size: 15px; margin-bottom: 16px; }
  .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
  .edit-lesson-card { background: rgba(0,0,0,0.35); padding: 10px; border-radius: 12px; margin-bottom: 8px; border-left: 4px solid #3b82f6; }
  .delete-btn { width: 100%; padding: 8px; border-radius: 10px; border: none; background: rgba(239,68,68,0.25); color: #fca5a5; font-size: 13px; margin-top: 4px; }
  .break-edit-row { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 8px; }
</style>
</head>
<body>

<div class="bg"></div>

<!-- Заставка -->
<div id="splash">
  <div class="sun"></div>
  <h2>PskovSchool 22</h2>
  <p>Время · Расписание · Калькулятор · Игры</p>
</div>

<!-- Верхняя панель -->
<header>
  <div class="brand">PskovSchool 22</div>
  <button class="menu-btn" onclick="openSettings()">☰</button>
</header>

<main>
  <!-- ГЛАВНАЯ -->
  <section id="home" class="panel active">
    <div class="big-clock" id="bigClock">00:00:00</div>
    <div class="big-date" id="bigDate"></div>

    <!-- Первая рамочка: текущий урок + время до конца -->
    <div class="glass current-box">
      <div class="current-subject" id="curSubject">—</div>
      <div class="current-room" id="curRoom"></div>
      <div class="current-label" id="curLabel">До конца урока</div>
      <div class="current-timer" id="curTimer">00:00:00</div>
    </div>

    <!-- Вторая рамочка: следующий урок -->
    <div class="glass next-box">
      <div class="next-caption">Следующий урок</div>
      <div class="next-subject" id="nextSubject">—</div>
      <div class="next-time" id="nextTime"></div>
    </div>

    <!-- Перемены -->
    <div class="glass breaks-box">
      <div class="breaks-title">Перемены</div>
      <div id="breaksList"></div>
    </div>
  </section>

  <!-- Калькулятор -->
  <section id="calc" class="panel">
    <div class="glass">
      <input id="calcDisplay" readonly value="0">
      <div class="calc-grid">
        <button onclick="calcPress('C')">C</button>
        <button onclick="calcPress('←')">←</button>
        <button onclick="calcPress('%')">%</button>
        <button class="op" onclick="calcPress('÷')">÷</button>
        <button onclick="calcPress('7')">7</button>
        <button onclick="calcPress('8')">8</button>
        <button onclick="calcPress('9')">9</button>
        <button class="op" onclick="calcPress('×')">×</button>
        <button onclick="calcPress('4')">4</button>
        <button onclick="calcPress('5')">5</button>
        <button onclick="calcPress('6')">6</button>
        <button class="op" onclick="calcPress('-')">−</button>
        <button onclick="calcPress('1')">1</button>
        <button onclick="calcPress('2')">2</button>
        <button onclick="calcPress('3')">3</button>
        <button class="op" onclick="calcPress('+')">+</button>
        <button onclick="calcPress('0')">0</button>
        <button onclick="calcPress('.')">.</button>
        <button class="eq" onclick="calcPress('=')">=</button>
      </div>
    </div>
  </section>

  <!-- Игра -->
  <section id="game" class="panel">
    <div class="glass" id="gameArea">
      <div id="gameScore">Очки: 0 | Рекорд: 0</div>
      <div id="gameQuestion">Нажми «Старт»</div>
      <input id="gameInput" type="number" placeholder="Ответ" disabled>
      <button id="gameBtn" onclick="gameStart()">Старт</button>
      <div id="gameResult"></div>
    </div>
  </section>

  <!-- Расписание -->
  <section id="schedule" class="panel">
    <div class="glass">
      <div class="day-tabs">
        <button class="day-tab" data-day="Понедельник" onclick="selectDay('Понедельник', this)">ПН</button>
        <button class="day-tab" data-day="Вторник" onclick="selectDay('Вторник', this)">ВТ</button>
        <button class="day-tab" data-day="Среда" onclick="selectDay('Среда', this)">СР</button>
        <button class="day-tab" data-day="Четверг" onclick="selectDay('Четверг', this)">ЧТ</button>
        <button class="day-tab" data-day="Пятница" onclick="selectDay('Пятница', this)">ПТ</button>
        <button class="day-tab" data-day="Суббота" onclick="selectDay('Суббота', this)">СБ</button>
      </div>
      <div id="scheduleList"></div>
    </div>
  </section>
</main>

<!-- Настройки -->
<div id="settingsScreen">
  <div class="settings-header">
    <h2>⚙ Настройки PskovSchool 22</h2>
    <button class="close-btn" onclick="closeSettings()">✕</button>
  </div>

  <div class="glass">
    <div class="setting-block">
      <h3>Расписание уроков</h3>
      <select id="editDay">
        <option value="Понедельник">Понедельник</option>
        <option value="Вторник">Вторник</option>
        <option value="Среда">Среда</option>
        <option value="Четверг">Четверг</option>
        <option value="Пятница">Пятница</option>
        <option value="Суббота">Суббота</option>
      </select>
      <div id="editList"></div>
      <button class="save-btn" onclick="addLesson()">➕ Добавить урок</button>
    </div>

    <div class="setting-block">
      <h3>Перемены (минуты)</h3>
      <div id="breaksEdit"></div>
      <button class="save-btn" onclick="addBreak()">➕ Добавить перемену</button>
    </div>

    <div class="setting-block">
      <h3>Длина урока (минуты)</h3>
      <input id="lessonMin" type="number" value="45">
    </div>

    <button class="save-btn" onclick="saveSettings()">💾 Сохранить всё</button>
  </div>
</div>

<!-- Нижние иконки -->
<nav>
  <button class="active" onclick="showTab('home', this)"><span class="ico">🏠</span>Главная</button>
  <button onclick="showTab('schedule', this)"><span class="ico">📅</span>Расписание</button>
  <button onclick="showTab('calc', this)"><span class="ico">🧮</span>Калькулятор</button>
  <button onclick="showTab('game', this)"><span class="ico">🎮</span>Игра</button>
</nav>

<script>
setTimeout(() => {
  const s = document.getElementById('splash');
  s.style.opacity = '0';
  setTimeout(() => s.remove(), 1200);
}, 1800);

const defaultSchedule = {
  "Понедельник": [
    { time: "8:30", subject: "Математика", room: "каб. 205", hw: "", done: false },
    { time: "9:25", subject: "Русский", room: "каб. 112", hw: "", done: false },
    { time: "10:30", subject: "Физика", room: "каб. 301", hw: "", done: false },
  ],
  "Вторник": [
    { time: "8:30", subject: "История", room: "каб. 118", hw: "", done: false },
    { time: "9:25", subject: "Химия", room: "каб. 210", hw: "", done: false },
  ],
  "Среда": [
    { time: "8:30", subject: "Английский", room: "каб. 105", hw: "", done: false },
    { time: "9:25", subject: "Биология", room: "каб. 208", hw: "", done: false },
  ],
  "Четверг": [
    { time: "8:30", subject: "География", room: "каб. 114", hw: "", done: false },
    { time: "9:25", subject: "Литература", room: "каб. 112", hw: "", done: false },
  ],
  "Пятница": [
    { time: "8:30", subject: "Информатика", room: "каб. 305", hw: "", done: false },
    { time: "9:25", subject: "Физкультура", room: "спортзал", hw: "", done: false },
  ],
  "Суббота": []
};

const defaultBreaks = [
  { after: 1, min: 5 },
  { after: 2, min: 10 },
  { after: 3, min: 20 },
  { after: 4, min: 10 },
];

let schedule = JSON.parse(localStorage.getItem('schedule22') || 'null') || defaultSchedule;
let breaks = JSON.parse(localStorage.getItem('breaks22') || 'null') || defaultBreaks;
let lessonMin = parseInt(localStorage.getItem('lessonMin22') || '45');
let selectedDay = "Понедельник";

function showTab(name, btn) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('nav button').forEach(b => b.classList.remove('active'));
  document.getElementById(name).classList.add('active');
  btn.classList.add('active');
  if (name === 'schedule') renderSchedule();
  if (name === 'game') resetGame();
}

// Калькулятор
let calcValue = '0';
const display = document.getElementById('calcDisplay');
function calcPress(key) {
  if (key === 'C') calcValue = '0';
  else if (key === '←') calcValue = calcValue.length > 1 ? calcValue.slice(0, -1) : '0';
  else if (key === '=') {
    try {
      let expr = calcValue.replace(/×/g, '*').replace(/÷/g, '/').replace(/%/g, '/100');
      calcValue = String(eval(expr));
    } catch { calcValue = 'Ошибка'; }
  } else {
    if (calcValue === '0' && !isNaN(key)) calcValue = key;
    else if (calcValue === 'Ошибка') calcValue = key;
    else calcValue += key;
  }
  display.value = calcValue;
}

// Игра
let score = 0, best = 0, correct = 0, gameActive = false;
const gameScore = document.getElementById('gameScore');
const gameQuestion = document.getElementById('gameQuestion');
const gameInput = document.getElementById('gameInput');
const gameBtn = document.getElementById('gameBtn');
const gameResult = document.getElementById('gameResult');

function resetGame() {
  gameActive = false;
  gameQuestion.textContent = 'Нажми «Старт»';
  gameInput.disabled = true; gameInput.value = '';
  gameBtn.textContent = 'Старт'; gameResult.textContent = '';
  gameScore.textContent = `Очки: ${score} | Рекорд: ${best}`;
}
function gameStart() {
  if (gameActive) { gameActive = false; resetGame(); return; }
  gameActive = true; score = 0; gameBtn.textContent = 'Стоп';
  gameInput.disabled = false; gameInput.focus(); nextQuestion();
  gameInput.onkeydown = (e) => { if (e.key === 'Enter') checkAnswer(); };
  gameInput.oninput = () => checkAnswer();
}
function nextQuestion() {
  if (!gameActive) return;
  const a = Math.floor(Math.random() * 10) + 1;
  const b = Math.floor(Math.random() * 10) + 1;
  const op = Math.random() < 0.5 ? '+' : '×';
  correct = op === '+' ? a + b : a * b;
  gameQuestion.textContent = `${a} ${op} ${b} = ?`;
  gameInput.value = '';
  gameScore.textContent = `Очки: ${score} | Рекорд: ${best}`;
}
function checkAnswer() {
  if (!gameActive) return;
  if (parseInt(gameInput.value) === correct) {
    score++; if (score > best) best = score;
    gameResult.textContent = '✅ Верно!'; gameResult.style.color = '#22c55e';
    nextQuestion();
  } else if (gameInput.value.length >= String(correct).length) {
    gameResult.textContent = `❌ Неверно (правильно: ${correct})`;
    gameResult.style.color = '#ef4444'; nextQuestion();
  }
}

// Время
function toMinutes(t) { const [h, m] = t.split(':').map(Number); return h * 60 + m; }
function toTime(mins) { const h = String(Math.floor(mins / 60)).padStart(2, '0'); const m = String(mins % 60).padStart(2, '0'); return `${h}:${m}`; }
function fmtHMS(totalSec) {
  totalSec = Math.max(0, Math.floor(totalSec));
  const h = String(Math.floor(totalSec / 3600)).padStart(2, '0');
  const m = String(Math.floor((totalSec % 3600) / 60)).padStart(2, '0');
  const s = String(totalSec % 60).padStart(2, '0');
  return `${h}:${m}:${s}`;
}

// Фактические границы урока: время начала + длительность
function lessonStartMin(l) { return toMinutes(l.time); }
function lessonEndMin(l) { return toMinutes(l.time) + lessonMin; }

// Расписание (вкладка)
function selectDay(day, btn) {
  selectedDay = day;
  document.querySelectorAll('.day-tab').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  renderSchedule();
}

function renderSchedule() {
  const list = document.getElementById('scheduleList');
  const lessons = schedule[selectedDay] || [];
  if (lessons.length === 0) {
    list.innerHTML = '<div class="lesson">Уроков нет 🎉</div>';
    return;
  }

  const now = new Date();
  const daysRu = ["Воскресенье","Понедельник","Вторник","Среда","Четверг","Пятница","Суббота"];
  const today = daysRu[now.getDay()];
  const nowSec = now.getHours() * 3600 + now.getMinutes() * 60 + now.getSeconds();

  list.innerHTML = lessons.map((l, i) => {
    const startSec = lessonStartMin(l) * 60;
    const endSec = lessonEndMin(l) * 60;
    const isNow = selectedDay === today && nowSec >= startSec && nowSec < endSec;
    return `<div class="lesson ${isNow ? 'now-lesson' : ''}">
      <div class="lesson-head">
        <span class="lesson-subject">${l.subject}</span>
        <span class="lesson-time">${l.time}</span>
      </div>
      <div class="lesson-room">${l.room || 'кабинет не указан'}</div>
      <div class="lesson-end">До ${toTime(lessonEndMin(l))}</div>
      <div class="homework-row ${l.done ? 'done' : ''}" onclick="toggleHW('${selectedDay}', ${i})">
        <div class="check"></div>
        <div class="hw-text">Домашнее задание${l.hw ? ': ' + l.hw : ''}</div>
      </div>
    </div>`;
  }).join('');
}

function toggleHW(day, index) {
  schedule[day][index].done = !schedule[day][index].done;
  localStorage.setItem('schedule22', JSON.stringify(schedule));
  renderSchedule();
}

// Перемены: вычисляем, когда они идут
function getBreaksForDay(lessons) {
  const result = [];
  if (!lessons || lessons.length === 0) return result;
  for (let i = 0; i < lessons.length - 1; i++) {
    const startNext = lessonStartMin(lessons[i + 1]);
    const endCurr = lessonEndMin(lessons[i]);
    if (startNext > endCurr) {
      result.push({
        afterLesson: i + 1,
        fromMin: endCurr,
        toMin: startNext,
        durationMin: startNext - endCurr,
        nextSubject: lessons[i + 1].subject,
        nextTime: lessons[i + 1].time
      });
    }
  }
  return result;
}

function renderBreaksList(lessons) {
  const box = document.getElementById('breaksList');
  const dayBreaks = getBreaksForDay(lessons);
  if (dayBreaks.length === 0) {
    box.innerHTML = '<div class="break-item"><span>Перемен не задано</span></div>';
    return;
  }
  box.innerHTML = dayBreaks.map(b => `
    <div class="break-item">
      <span>После ${b.afterLesson}-го урока</span>
      <span class="b-time">${toTime(b.fromMin)} – ${toTime(b.toMin)} (${b.durationMin} мин)</span>
    </div>
  `).join('');
}

// Главный экран + часы
function tick() {
  const now = new Date();
  const hh = String(now.getHours()).padStart(2, '0');
  const mm = String(now.getMinutes()).padStart(2, '0');
  const ss = String(now.getSeconds()).padStart(2, '0');
  document.getElementById('bigClock').textContent = `${hh}:${mm}:${ss}`;

  const daysFull = ["Воскресенье","Понедельник","Вторник","Среда","Четверг","Пятница","Суббота"];
  const months = ["января","февраля","марта","апреля","мая","июня","июля","августа","сентября","октября","ноября","декабря"];
  document.getElementById('bigDate').textContent =
    `${daysFull[now.getDay()]}, ${now.getDate()} ${months[now.getMonth()]} ${now.getFullYear()}`;

  const today = daysFull[now.getDay()];
  const lessons = schedule[today] || [];
  const nowSec = now.getHours() * 3600 + now.getMinutes() * 60 + now.getSeconds();

  const curSubject = document.getElementById('curSubject');
  const curRoom = document.getElementById('curRoom');
  const curLabel = document.getElementById('curLabel');
  const curTimer = document.getElementById('curTimer');
  const nextSubject = document.getElementById('nextSubject');
  const nextTime = document.getElementById('nextTime');

  // Ищем текущий урок
  let currentIndex = -1;
  for (let i = 0; i < lessons.length; i++) {
    const startSec = lessonStartMin(lessons[i]) * 60;
    const endSec = lessonEndMin(lessons[i]) * 60;
    if (nowSec >= startSec && nowSec < endSec) { currentIndex = i; break; }
  }

  if (currentIndex !== -1) {
    const l = lessons[currentIndex];
    const endSec = lessonEndMin(l) * 60;
    const remain = endSec - nowSec;
    curSubject.textContent = l.subject;
    curRoom.textContent = l.room || '';
    curLabel.textContent = 'До конца урока';
    curTimer.textContent = fmtHMS(remain);
    curTimer.className = 'current-timer';
  } else {
    // Не урок — ищем, какая сейчас перемена
    const dayBreaks = getBreaksForDay(lessons);
    let curBreak = null;
    for (const b of dayBreaks) {
      if (nowSec >= b.fromMin * 60 && nowSec < b.toMin * 60) { curBreak = b; break; }
    }
    if (curBreak) {
      curSubject.textContent = 'Перемена';
      curRoom.textContent = '';
      curLabel.textContent = 'До конца перемены';
      curTimer.textContent = fmtHMS(curBreak.toMin * 60 - nowSec);
      curTimer.className = 'current-timer break';
    } else {
      curSubject.textContent = lessons.length === 0 ? 'Сегодня уроков нет 🎉' : 'Свободное время';
      curRoom.textContent = '';
      curLabel.textContent = '';
      curTimer.textContent = '--:--:--';
      curTimer.className = 'current-timer';
    }
  }

  // Следующий урок
  let next = null;
  if (currentIndex !== -1) {
    next = lessons[currentIndex + 1] || null;
  } else {
    for (let i = 0; i < lessons.length; i++) {
      if (lessonStartMin(lessons[i]) * 60 > nowSec) { next = lessons[i]; break; }
    }
  }

  if (next) {
    nextSubject.textContent = next.subject;
    nextTime.textContent = `${next.time} · ${next.room || 'каб. не указан'}`;
  } else {
    nextSubject.textContent = lessons.length === 0 ? '—' : 'Уроков больше нет';
    nextTime.textContent = '';
  }

  renderBreaksList(lessons);

  // Автообновление расписания, если открыта вкладка
  if (document.getElementById('schedule').classList.contains('active')) {
    if (selectedDay === today) renderSchedule();
  }
}
setInterval(tick, 1000);
tick();

// Настройки
function openSettings() {
  document.getElementById('settingsScreen').classList.add('open');
  document.getElementById('lessonMin').value = lessonMin;
  renderEditList();
  renderBreaksEdit();
}
function closeSettings() {
  document.getElementById('settingsScreen').classList.remove('open');
}
document.getElementById('editDay').addEventListener('change', renderEditList);

function renderEditList() {
  const day = document.getElementById('editDay').value;
  const box = document.getElementById('editList');
  const lessons = schedule[day] || [];
  if (lessons.length === 0) {
    box.innerHTML = '<div class="lesson">Нет уроков. Нажми «Добавить урок».</div>';
    return;
  }
  box.innerHTML = lessons.map((l, i) => `
    <div class="edit-lesson-card">
      <input type="text" value="${l.subject}" placeholder="Название урока" onchange="updateLesson('${day}', ${i}, 'subject', this.value)">
      <div class="row-2">
        <input type="time" value="${l.time}" onchange="updateLesson('${day}', ${i}, 'time', this.value)">
        <input type="text" value="${l.room}" placeholder="Кабинет" onchange="updateLesson('${day}', ${i}, 'room', this.value)">
      </div>
      <input type="text" value="${l.hw}" placeholder="Домашнее задание" onchange="updateLesson('${day}', ${i}, 'hw', this.value)">
      <button class="delete-btn" onclick="deleteLesson('${day}', ${i})">🗑 Удалить урок</button>
    </div>
  `).join('');
}
function updateLesson(day, i, field, value) { schedule[day][i][field] = value; }
function addLesson() {
  const day = document.getElementById('editDay').value;
  if (!schedule[day]) schedule[day] = [];
  schedule[day].push({ time: "8:30", subject: "Новый урок", room: "", hw: "", done: false });
  renderEditList();
}
function deleteLesson(day, i) {
  schedule[day].splice(i, 1);
  renderEditList();
}

function renderBreaksEdit() {
  const box = document.getElementById('breaksEdit');
  if (breaks.length === 0) {
    box.innerHTML = '<div class="lesson">Перемен нет. Нажми «Добавить перемену».</div>';
    return;
  }
  box.innerHTML = breaks.map((b, i) => `
    <div class="break-edit-row">
      <input type="number" value="${b.after}" placeholder="После урока №" onchange="updateBreak(${i}, 'after', this.value)">
      <input type="number" value="${b.min}" placeholder="Минут" onchange="updateBreak(${i}, 'min', this.value)">
      <button class="delete-btn" style="grid-column:1/-1" onclick="deleteBreak(${i})">🗑 Удалить</button>
    </div>
  `).join('');
}
function updateBreak(i, field, value) { breaks[i][field] = parseInt(value) || 0; }
function addBreak() { breaks.push({ after: 1, min: 5 }); renderBreaksEdit(); }
function deleteBreak(i) { breaks.splice(i, 1); renderBreaksEdit(); }

function saveSettings() {
  lessonMin = parseInt(document.getElementById('lessonMin').value) || 45;
  localStorage.setItem('schedule22', JSON.stringify(schedule));
  localStorage.setItem('breaks22', JSON.stringify(breaks));
  localStorage.setItem('lessonMin22', lessonMin);
  renderSchedule();
  closeSettings();
  tick();
}

// Инициализация
(function init() {
  const daysRu = ["Воскресенье","Понедельник","Вторник","Среда","Четверг","Пятница","Суббота"];
  const today = daysRu[new Date().getDay()];
  if (schedule[today]) {
    selectedDay = today;
    document.querySelectorAll('.day-tab').forEach(t => {
      if (t.dataset.day === today) t.classList.add('active');
    });
  } else {
    document.querySelector('.day-tab[data-day="Понедельник"]').classList.add('active');
  }
  renderSchedule();
  resetGame();
})();
</script>

</body>
</html>