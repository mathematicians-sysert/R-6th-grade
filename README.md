<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Текстовые задачи на пропорцию — 6 класс</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-700-normal.css">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2d3748;
  }
  .container {
    max-width: 820px;
    margin: 0 auto;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
    overflow: hidden;
  }
  .header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #fff;
    padding: 30px 40px;
    text-align: center;
  }
  .header h1 { font-size: 24px; margin-bottom: 8px; }
  .header p { opacity: 0.95; font-size: 15px; }
  .structure-info {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .structure-badge {
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
  }
  .level-base { background: #c6f6d5; color: #22543d; }
  .level-advanced { background: #feebc8; color: #744210; }
  .level-high { background: #fed7d7; color: #742a2a; }
  .progress-wrap {
    padding: 20px 40px 0;
    background: #f7fafc;
  }
  .progress-info {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: #718096;
    margin-bottom: 8px;
    font-weight: 700;
  }
  .progress-bar {
    height: 8px;
    background: #e2e8f0;
    border-radius: 4px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #667eea, #764ba2);
    width: 0%;
    transition: width 0.4s ease;
  }
  .content { padding: 30px 40px 40px; }
  .question { animation: fadeIn 0.4s ease; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .q-number {
    display: inline-block;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 14px;
  }
  .q-level {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-topic {
    display: inline-block;
    background: #edf2ff;
    color: #667eea;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-text {
    font-size: 17px;
    line-height: 1.7;
    margin-bottom: 14px;
    font-weight: 500;
    color: #2d3748;
  }
  .q-task {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 14px 18px;
    border-radius: 8px;
    font-size: 15px;
    margin: 12px 0 18px;
    color: #2d3748;
    font-weight: 600;
  }
  .fraction {
    display: inline-block;
    vertical-align: middle;
    text-align: center;
    margin: 0 4px;
    font-style: normal;
  }
  .fraction .num {
    display: block;
    border-bottom: 2px solid #2d3748;
    padding: 0 8px 4px;
    font-size: 1em;
  }
  .fraction .den {
    display: block;
    padding: 4px 8px 0;
    font-size: 1em;
  }
  .input-answer {
    width: 100%;
    padding: 14px 18px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .input-answer:focus { outline: none; border-color: #667eea; }
  .btn-row {
    display: flex;
    gap: 10px;
    margin-top: 24px;
    justify-content: flex-end;
    flex-wrap: wrap;
  }
  .btn {
    padding: 12px 28px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    font-family: inherit;
  }
  .btn-primary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
  }
  .btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(102,126,234,0.4);
  }
  .btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-secondary { background: #edf2f7; color: #4a5568; }
  .btn-secondary:hover { background: #e2e8f0; }
  .btn-success {
    background: linear-gradient(135deg, #38a169, #2f855a);
    color: #fff;
  }
  .btn-success:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(56,161,105,0.4); }
  .feedback {
    margin-top: 20px;
    padding: 16px 20px;
    border-radius: 12px;
    font-size: 14px;
    line-height: 1.6;
    animation: fadeIn 0.3s;
  }
  .feedback.correct {
    background: #c6f6d5;
    color: #22543d;
    border-left: 4px solid #38a169;
  }
  .feedback.wrong {
    background: #fed7d7;
    color: #742a2a;
    border-left: 4px solid #e53e3e;
  }
  .feedback strong { display: block; margin-bottom: 6px; font-size: 15px; }
  .feedback .formula {
    display: inline-block;
    background: rgba(255,255,255,0.6);
    padding: 6px 12px;
    border-radius: 6px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    margin: 4px 0;
  }
  .result { text-align: center; animation: fadeIn 0.5s; }
  .result-emoji { font-size: 72px; margin-bottom: 10px; }
  .result-title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 10px;
    background: linear-gradient(135deg, #667eea, #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .result-score {
    font-size: 48px;
    font-weight: 700;
    margin: 20px 0;
    color: #2d3748;
  }
  .result-score span { color: #a0aec0; font-size: 24px; }
  .result-message {
    font-size: 16px;
    color: #4a5568;
    margin-bottom: 24px;
    line-height: 1.6;
  }
  .time-info {
    background: #edf2ff;
    padding: 14px 18px;
    border-radius: 12px;
    margin: 16px 0;
    font-size: 14px;
    color: #4a5568;
    text-align: left;
  }
  .time-info div { margin: 4px 0; }
  .time-info strong { color: #2d3748; }
  .result-details {
    background: #f7fafc;
    border-radius: 12px;
    padding: 20px;
    margin: 20px 0;
    text-align: left;
  }
  .result-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #e2e8f0;
    font-size: 14px;
  }
  .result-item:last-child { border-bottom: none; }
  .result-item .status-ok { color: #38a169; font-weight: 700; }
  .result-item .status-no { color: #e53e3e; font-weight: 700; }
  .reg-form { max-width: 500px; margin: 0 auto; }
  .form-group { margin-bottom: 18px; text-align: left; }
  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    margin-bottom: 6px;
    color: #4a5568;
  }
  .form-group input {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .form-group input:focus { outline: none; border-color: #667eea; }
  .form-error {
    color: #e53e3e;
    font-size: 13px;
    margin-top: 6px;
    display: none;
  }
  .form-error.show { display: block; }
  .notice {
    background: #fef5e7;
    border-left: 4px solid #ed8936;
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 13px;
    color: #744210;
    margin-top: 16px;
    text-align: left;
    line-height: 1.5;
  }
  .success-notice {
    background: #c6f6d5;
    border-left: 4px solid #38a169;
    padding: 16px 20px;
    border-radius: 10px;
    font-size: 14px;
    color: #22543d;
    margin-top: 16px;
    text-align: left;
    line-height: 1.6;
  }
  .success-notice strong { display: block; margin-bottom: 6px; }
  .timer {
    display: inline-block;
    background: rgba(255,255,255,0.2);
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 8px;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📐 Текстовые задачи на пропорцию</h1>
      <p>Рабочий лист • 6 класс • 5 заданий</p>
      <div class="structure-info">
        <span class="structure-badge level-base">Базовый: 2</span>
        <span class="structure-badge level-advanced">Повышенный: 2</span>
        <span class="structure-badge level-high">Высокий: 1</span>
      </div>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задание 1 из 5</span>
        <span id="scoreText">Баллы: 0</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    </div>
    <div class="content" id="content"></div>
  </div>

<script>
// ============ УТИЛИТЫ ============
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
function pick(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}
function formatDate(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()}`;
}
function fracHTML(num, den) {
  return `<span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span>`;
}
function fracText(num, den) {
  return `${num}/${den}`;
}
function gcd(a, b) { return b === 0 ? a : gcd(b, a % b); }
function reduceFrac(n, d) {
  if (d < 0) { n = -n; d = -d; }
  const g = gcd(Math.abs(n), Math.abs(d));
  return { n: n / g, d: d / g };
}

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ================= БАЗОВЫЙ УРОВЕНЬ (2 задания) =================

  // ---------- Q1 (Б): Прямая пропорция — цена и количество ----------
  const count1 = randInt(2, 5);
  const pricePerItem1 = randInt(8, 25);
  const total1 = count1 * pricePerItem1;
  const count1b = randInt(5, 12);
  const ans1 = count1b * pricePerItem1;
  questions.push({
    level: 'base',
    topic: 'Прямая пропорция',
    text: `За ${count1} одинаковые тетради заплатили ${total1} рублей.`,
    task: `Сколько рублей нужно заплатить за ${count1b} таких же тетрадей?`,
    correct: String(ans1),
    formulaHTML: `Составим пропорцию: ${fracHTML(total1, count1)} = ${fracHTML('x', count1b)}<br>x = ${fracHTML(`${total1} · ${count1b}`, count1)} = ${ans1}`,
    formulaText: `${total1}/${count1} = x/${count1b}, x = ${ans1}`,
    explanation: `Цена одной тетради: ${total1} ÷ ${count1} = ${pricePerItem1} руб. Стоимость ${count1b} тетрадей: ${pricePerItem1} × ${count1b} = ${ans1} руб.`
  });

  // ---------- Q2 (Б): Обратная пропорция — рабочие и время ----------
  const workers2 = randInt(3, 6);
  const days2 = randInt(6, 15);
  const workers2b = randInt(workers2 + 1, workers2 + 4);
  const totalWork2 = workers2 * days2;
  // Подбираем чтобы делилось
  let days2b = totalWork2 / workers2b;
  let w2 = workers2, d2 = days2, w2b = workers2b, d2b = days2b;
  if (!Number.isInteger(d2b)) {
    w2 = 4; d2 = 12; w2b = 6; d2b = 8;
  }
  questions.push({
    level: 'base',
    topic: 'Обратная пропорция',
    text: `${w2} рабочих выполняют определённую работу за ${d2} дней.`,
    task: `За сколько дней выполнят ту же работу ${w2b} таких же рабочих?`,
    correct: String(d2b),
    formulaHTML: `Обратная пропорция: ${w2} · ${d2} = ${w2b} · x<br>x = ${fracHTML(`${w2} · ${d2}`, w2b)} = ${d2b}`,
    formulaText: `${w2}·${d2} = ${w2b}·x, x = ${d2b}`,
    explanation: `Больше рабочих — меньше дней (обратная пропорция). ${w2} · ${d2} = ${w2b} · x, откуда x = ${w2*d2} ÷ ${w2b} = ${d2b} дней.`
  });

  // ================= ПОВЫШЕННЫЙ УРОВЕНЬ (2 задания) =================

  // ---------- Q3 (П): Пропорциональное деление ----------
  // Разделить число S в отношении a:b. Найти большую часть.
  const a3 = randInt(2, 5);
  const b3 = randInt(a3 + 1, a3 + 4);
  const partMult3 = randInt(5, 15);
  const totalParts3 = a3 + b3;
  const S3 = totalParts3 * partMult3;
  const biggerPart3 = b3 * partMult3;
  questions.push({
    level: 'advanced',
    topic: 'Пропорциональное деление',
    text: `Число ${S3} разделили в отношении ${a3} : ${b3}.`,
    task: `Найди большую из полученных частей.`,
    correct: String(biggerPart3),
    formulaHTML: `Всего частей: ${a3} + ${b3} = ${totalParts3}<br>Одна часть: ${fracHTML(S3, totalParts3)} = ${partMult3}<br>Большая часть: ${b3} · ${partMult3} = ${biggerPart3}`,
    formulaText: `Всего частей: ${totalParts3}, одна часть: ${partMult3}, большая: ${biggerPart3}`,
    explanation: `Всего частей: ${a3} + ${b3} = ${totalParts3}. Масса одной части: ${S3} ÷ ${totalParts3} = ${partMult3}. Большая часть (${b3} частей): ${b3} · ${partMult3} = ${biggerPart3}.`
  });

  // ---------- Q4 (П): Задача на проценты через пропорцию ----------
  // В классе N учеников. P% из них — девочки. Сколько девочек?
  const percent4 = pick([10, 20, 25, 40, 50, 60, 75, 80]);
  const totalStudents4 = randInt(5, 20) * (100 / gcd(percent4, 100));
  let total4 = totalStudents4;
  // Ограничим размер класса
  if (total4 > 50) total4 = 40;
  if ((percent4 * total4) % 100 !== 0) {
    // Подберём подходящее
    total4 = 100;
  }
  const girls4 = (percent4 * total4) / 100;
  questions.push({
    level: 'advanced',
    topic: 'Проценты через пропорцию',
    text: `В классе ${total4} учеников. ${percent4}% из них — девочки.`,
    task: `Сколько девочек в классе?`,
    correct: String(girls4),
    formulaHTML: `Составим пропорцию: ${fracHTML(total4, 100)} = ${fracHTML('x', percent4)}<br>x = ${fracHTML(`${total4} · ${percent4}`, 100)} = ${girls4}`,
    formulaText: `${total4}/100 = x/${percent4}, x = ${girls4}`,
    explanation: `Составим пропорцию: ${total4} учеников — 100%, x учеников — ${percent4}%. x = ${total4} · ${percent4} ÷ 100 = ${girls4}.`
  });

  // ================= ВЫСОКИЙ УРОВЕНЬ (1 задание) =================

  // ---------- Q5 (В): Составная задача — сплав металлов ----------
  // Медь и цинк в отношении a:b. Масса сплава M. Найти массу меди.
  const a5 = randInt(2, 5);
  const b5 = randInt(2, 5);
  const partMult5 = randInt(5, 15);
  const totalParts5 = a5 + b5;
  const M5 = totalParts5 * partMult5;
  const copperMass5 = a5 * partMult5;
  questions.push({
    level: 'high',
    topic: 'Составная задача',
    text: `Медь и цинк берут для изготовления сплава в отношении ${a5} : ${b5}. Масса полученного сплава — ${M5} кг.`,
    task: `Найди массу меди в сплаве (в кг).`,
    correct: String(copperMass5),
    formulaHTML: `Всего частей: ${a5} + ${b5} = ${totalParts5}<br>Масса одной части: ${fracHTML(M5, totalParts5)} = ${partMult5}<br>Масса меди: ${a5} · ${partMult5} = ${copperMass5}`,
    formulaText: `Всего частей: ${totalParts5}, одна часть: ${partMult5}, масса меди: ${copperMass5}`,
    explanation: `Всего частей: ${a5} + ${b5} = ${totalParts5}. Масса одной части: ${M5} ÷ ${totalParts5} = ${partMult5} кг. Масса меди (${a5} частей): ${a5} · ${partMult5} = ${copperMass5} кг.`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let startTime = new Date();
let endTime = null;
let timerInterval = null;

function levelName(level) {
  if (level === 'base') return 'Базовый';
  if (level === 'advanced') return 'Повышенный';
  return 'Высокий';
}
function levelClass(level) {
  if (level === 'base') return 'level-base';
  if (level === 'advanced') return 'level-advanced';
  return 'level-high';
}

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function startGlobalTimer() {
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);
}

function showRegistration() {
  progressWrap.style.display = 'none';
  content.innerHTML = `
    <div class="reg-form">
      <h2 style="margin-bottom:8px; text-align:center;">📝 Задания на урок</h2>
      <p style="text-align:center; color:#718096; margin-bottom:24px; font-size:14px;">
        Укажи фамилию и имя перед началом работы
      </p>
      <div class="form-group">
        <label for="lastName">Фамилия *</label>
        <input type="text" id="lastName" placeholder="Иванов" autocomplete="off">
        <div class="form-error" id="lastNameError">Введи фамилию</div>
      </div>
      <div class="form-group">
        <label for="firstName">Имя *</label>
        <input type="text" id="firstName" placeholder="Иван" autocomplete="off">
        <div class="form-error" id="firstNameError">Введи имя</div>
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-primary" id="startBtn">Начать работу →</button>
      </div>
      <div class="notice">
        ⚠️ Тебе предстоит решить <strong>5 задач</strong> на тему «Текстовые задачи на пропорцию»:<br>
        • <span class="structure-badge level-base">Базовый: 2 задачи</span><br>
        • <span class="structure-badge level-advanced">Повышенный: 2 задачи</span><br>
        • <span class="structure-badge level-high">Высокий: 1 задача</span><br><br>
        📌 Отвечай только числом (без единиц измерения).<br>
        📌 После завершения файл со статистикой будет <strong>автоматически скачан</strong>.<br>
        ⏱ <strong>Время отсчитывается с момента открытия страницы</strong>.
      </div>
    </div>
  `;
  document.getElementById('startBtn').addEventListener('click', startTest);
  document.getElementById('firstName').addEventListener('keypress', (e) => {
    if (e.key === 'Enter') startTest();
  });
}

function startTest() {
  const lastName = document.getElementById('lastName').value.trim();
  const firstName = document.getElementById('firstName').value.trim();

  let valid = true;
  if (lastName.length < 2) {
    document.getElementById('lastNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('lastNameError').classList.remove('show');
  }
  if (firstName.length < 2) {
    document.getElementById('firstNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('firstNameError').classList.remove('show');
  }
  if (!valid) return;

  student = { lastName, firstName };
  questions = generateQuestions();
  current = 0;
  score = 0;
  answers = [];

  progressWrap.style.display = 'block';
  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задача ${current + 1}</span>
      <span class="q-level ${levelClass(q.level)}">${levelName(q.level)}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-task">🎯 ${q.task}</div>
    <input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">
    <div class="btn-row">
      <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
    </div>
    <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  const input = document.getElementById('userInput');
  const checkBtn = document.getElementById('checkBtn');
  input.addEventListener('input', () => {
    checkBtn.disabled = input.value.trim() === '';
  });
  input.addEventListener('keypress', (e) => {
    if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
  });
  input.focus();
  checkBtn.addEventListener('click', checkAnswer);
}

function normalizeAnswer(s) {
  return s.trim().replace(/\s+/g, '').replace(',', '.');
}

function checkAnswer() {
  const q = questions[current];
  const input = document.getElementById('userInput');
  const userAnswer = normalizeAnswer(input.value);
  input.disabled = true;

  const correctNorm = normalizeAnswer(q.correct);
  const userNum = parseFloat(userAnswer);
  const correctNum = parseFloat(correctNorm);

  let isCorrect = false;
  if (userAnswer === correctNorm) {
    isCorrect = true;
  } else if (!isNaN(userNum) && !isNaN(correctNum) && Math.abs(userNum - correctNum) < 1e-6) {
    isCorrect = true;
  }

  if (isCorrect) score++;
  input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
  input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';

  answers.push({
    correct: isCorrect,
    userAnswer: input.value.trim(),
    correctAnswer: q.correct,
    question: `${q.text} ${q.task}`,
    topic: q.topic,
    level: q.level,
    formula: q.formulaText
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect ? `Твой ответ: ${input.value.trim()}. Правильный ответ: <strong>${q.correct}</strong>.<br>` : ''}
    <div class="formula">${q.formulaHTML}</div><br>
    ${q.explanation}`;

  const btnRow = document.querySelector('.btn-row');
  const isLast = current === questions.length - 1;
  btnRow.innerHTML = `<button class="btn btn-primary" id="nextBtn">${isLast ? 'Показать результат' : 'Далее →'}</button>`;
  document.getElementById('nextBtn').addEventListener('click', () => {
    current++;
    if (current < questions.length) renderQuestion();
    else showResult();
  });
}

// ============ ФОРМИРОВАНИЕ И СКАЧИВАНИЕ ФАЙЛА ============
function buildFileContent() {
  const elapsedSec = Math.floor((endTime - startTime) / 1000);
  const percent = (score / questions.length) * 100;

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  let c = `====================================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Тема: Текстовые задачи на пропорцию\n`;
  c += `  Класс: 6\n`;
  c += `====================================================\n\n`;
  c += `УЧЕНИК(ЦА)\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `  Дата:    ${formatDate(endTime)}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Страница открыта: ${formatDateTime(startTime)}\n`;
  c += `  Работа завершена: ${formatDateTime(endTime)}\n`;
  c += `  Общее время:      ${formatTime(elapsedSec)}\n`;
  c += `  (включая время регистрации)\n`;
  c += `\n`;
  c += `ОБЩИЙ РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТЫ ПО УРОВНЯМ\n`;
  c += `  Базовый (2 задачи):         ${byLevel.base.correct} / ${byLevel.base.total}\n`;
  c += `  Повышенный (2 задачи):      ${byLevel.advanced.correct} / ${byLevel.advanced.total}\n`;
  c += `  Высокий (1 задача):         ${byLevel.high.correct} / ${byLevel.high.total}\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадача ${i + 1} [${levelName(a.level)} / ${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Решение: ${a.formula}\n`;
    c += `  Ответ ученика:    ${a.userAnswer}\n`;
    c += `  Правильный ответ: ${a.correctAnswer}\n`;
    c += `  Статус: ${a.correct ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
  });
  c += `\n====================================================\n`;
  c += `Файл сформирован: ${formatDateTime(new Date())}\n`;
  c += `====================================================\n`;
  return c;
}

function downloadResultFile() {
  const fileContent = buildFileContent();
  const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const fileName = `${student.lastName}_${student.firstName}_6класс_пропорция.txt`;
  a.href = url;
  a.download = fileName;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  return fileName;
}

function showResult() {
  clearInterval(timerInterval);
  endTime = new Date();
  const elapsedSec = Math.floor((endTime - startTime) / 1000);

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressText').textContent = 'Работа завершена';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задачи решены верно! Ты отлично умеешь решать задачи на пропорцию.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори задачи повышенного и высокого уровня.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить правила составления пропорций и решение текстовых задач.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о пропорциях и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задача ${i + 1} <span class="q-level ${levelClass(a.level)}" style="margin-left:6px; font-size:11px;">${levelName(a.level)}</span></span>
      <span class="${a.correct ? 'status-ok' : 'status-no'}">${a.correct ? '✓ Верно' : '✗ Неверно'}</span>
    </div>`).join('');

  content.innerHTML = `
    <div class="result">
      <div class="result-emoji">${emoji}</div>
      <div class="result-title">${title}</div>
      <div class="result-score">${score} <span>/ ${questions.length}</span></div>
      <div class="result-message">${message}</div>
      <div class="time-info">
        <div><strong>Ученик(ца):</strong> ${student.lastName} ${student.firstName}</div>
        <div><strong>Дата:</strong> ${formatDate(endTime)}</div>
        <div><strong>Страница открыта:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Работа завершена:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Общее время:</strong> ${formatTime(elapsedSec)} <span style="font-size:12px; color:#718096;">(включая регистрацию)</span></div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>По уровням:</strong><br>
          <span class="q-level level-base">Базовый</span> ${byLevel.base.correct} / ${byLevel.base.total} &nbsp;
          <span class="q-level level-advanced">Повышенный</span> ${byLevel.advanced.correct} / ${byLevel.advanced.total} &nbsp;
          <span class="q-level level-high">Высокий</span> ${byLevel.high.correct} / ${byLevel.high.total}
        </div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br>
        Файл сохранён в папку «Загрузки» на твоём устройстве.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    startTime = new Date();
    startGlobalTimer();
    showRegistration();
  });
}

// ============ СТАРТ ============
startGlobalTimer();
showRegistration();
</script>
</body>
</html>
