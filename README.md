# -<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Академія ГУНП — Електронний журнал</title>
<style>
:root {
  --blue:#173b70;
  --blue2:#24569a;
  --light:#edf3fb;
  --line:#dce5f0;
  --text:#1d2b3d;
  --muted:#718096;
}
* { box-sizing:border-box; }
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:#f3f6fb;
  color:var(--text);
}
header {
  background:linear-gradient(120deg,#122f59,#2862a6);
  color:white;
  padding:24px 28px;
}
header h1 { margin:0 0 6px; font-size:25px; }
header p { margin:0; opacity:.8; }
nav {
  display:flex;
  flex-wrap:wrap;
  gap:8px;
  padding:12px 20px;
  background:white;
  border-bottom:1px solid var(--line);
  position:sticky;
  top:0;
  z-index:5;
}
nav button {
  border:0;
  background:transparent;
  color:#43536a;
  padding:12px 15px;
  border-radius:9px;
  font-size:14px;
  font-weight:700;
  cursor:pointer;
}
nav button:hover { background:var(--light); }
nav button.active { background:var(--blue); color:white; }
main { max-width:1200px; margin:25px auto; padding:0 18px 40px; }
.page { display:none; }
.page.active { display:block; }
h2 { color:var(--blue); margin:0 0 18px; }
h3 { color:var(--blue); margin-top:0; }
.card {
  background:white;
  border:1px solid var(--line);
  border-radius:14px;
  padding:20px;
  margin-bottom:18px;
  box-shadow:0 3px 12px rgba(20,50,90,.04);
}
.stats {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
  gap:14px;
  margin-bottom:20px;
}
.stat {
  background:white;
  border:1px solid var(--line);
  border-radius:13px;
  padding:18px;
}
.stat strong { display:block; font-size:28px; color:var(--blue); }
.stat span { color:var(--muted); font-size:13px; }
.grid {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:15px;
}
.subject {
  text-align:left;
  padding:22px;
  border:1px solid var(--line);
  background:white;
  border-radius:14px;
  cursor:pointer;
  transition:.15s;
}
.subject:hover { border-color:var(--blue2); transform:translateY(-2px); }
.subject strong { display:block; color:var(--blue); font-size:17px; margin-bottom:7px; }
.subject span { color:var(--muted); font-size:13px; }
button.primary, button.secondary, button.danger {
  border:0;
  padding:10px 15px;
  border-radius:8px;
  cursor:pointer;
  font-weight:700;
}
button.primary { background:var(--blue); color:white; }
button.primary:hover { background:var(--blue2); }
button.secondary { background:#e9f0fa; color:var(--blue); }
button.danger { background:#fde8e8; color:#a32626; }
button:disabled { opacity:.5; cursor:not-allowed; }
.form-grid {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(160px,1fr));
  gap:13px;
}
.field label { display:block; font-size:13px; font-weight:700; margin-bottom:6px; }
input, select {
  width:100%;
  padding:10px;
  border:1px solid #cbd6e4;
  border-radius:8px;
  background:white;
  font-size:14px;
  color:var(--text);
}
input:focus, select:focus { outline:2px solid #b8d1f2; border-color:var(--blue2); }
.actions { display:flex; flex-wrap:wrap; gap:8px; margin-top:15px; }
.table-wrap { overflow-x:auto; }
table { width:100%; border-collapse:collapse; min-width:650px; }
th, td {
  padding:11px 9px;
  border-bottom:1px solid var(--line);
  text-align:center;
  font-size:13px;
}
th { background:#f0f4fa; color:#354c6b; font-weight:700; }
td:first-child, th:first-child { text-align:left; }
.grade-select {
  width:62px;
  height:38px;
  padding:3px;
  text-align:center;
  font-weight:700;
  border:2px solid rgba(0,0,0,.08);
  cursor:pointer;
}
.grade-1 { background:#8d1717; color:white; }
.grade-2 { background:#e64a4a; color:white; }
.grade-3 { background:#f08b36; color:#321900; }
.grade-4 { background:#a9b83d; color:#172000; }
.grade-5 { background:#269653; color:white; }
.grade-empty { background:#f0f2f5; color:#667085; }
.average { font-weight:700; color:var(--blue); white-space:nowrap; }
.muted { color:var(--muted); }
.back { margin-bottom:15px; }
.notice {
  padding:13px 15px;
  background:#edf4ff;
  border-radius:9px;
  color:#31527e;
  font-size:13px;
  margin-bottom:15px;
}
.student-row { display:flex; justify-content:space-between; gap:10px; align-items:center; }
.student-row + .student-row { border-top:1px solid var(--line); padding-top:12px; margin-top:12px; }
.student-name { font-weight:700; }
.small { font-size:12px; color:var(--muted); }
.empty { padding:25px; text-align:center; color:var(--muted); }
footer { text-align:center; color:#8290a3; font-size:12px; padding:20px; }
@media(max-width:600px) {
  header { padding:20px 16px; }
  header h1 { font-size:21px; }
  nav { padding:8px; gap:4px; }
  nav button { padding:10px; font-size:12px; }
  main { margin-top:18px; padding:0 10px 30px; }
  .card { padding:14px; }
}
nav button,
.subject,
.grade-select {
  transition: all 0.25s ease;
}

nav button:hover {
  transform: scale(1.08);
}

.subject:hover {
  transform: scale(1.04);
}

.grade-select:hover {
  transform: scale(1.2);
  box-shadow: 0 4px 12px #0003;
  position: relative;
  z-index: 5;
}/* ЗАСТАВКА */
#introScreen {
  position: fixed;
  inset: 0;
  z-index: 99999;
  display: flex;
  align-items: center;
  justify-content: center;
  background: radial-gradient(circle, #2865aa, #173b70 65%, #071a35);
  opacity: 1;
  visibility: visible;
  transition: opacity .9s ease, visibility .9s ease;
}

#introScreen.introHide {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
}

.introContent {
  text-align: center;
  color: white;
}

.introText {
  display: flex;
  justify-content: center;
  gap: 5px;
  font-size: clamp(55px, 12vw, 110px);
  font-weight: 800;
  text-shadow: 0 0 25px #9bcaff;
}

.introText span {
  display: inline-block;
  opacity: 0;
  transform: translateY(40px) scale(.6);
  animation: introLetter .65s cubic-bezier(.2,.8,.2,1) forwards;
}

.introText span:nth-child(1) { animation-delay: .25s; }
.introText span:nth-child(2) { animation-delay: .45s; }
.introText span:nth-child(3) { animation-delay: .65s; }
.introText span:nth-child(4) { animation-delay: .85s; }
.introText span:nth-child(5) { animation-delay: 1.05s; }
.introText span:nth-child(6) { animation-delay: 1.25s; }

@keyframes introLetter {
  0% {
    opacity: 0;
    transform: translateY(40px) scale(.6);
  }
  70% {
    opacity: 1;
    transform: translateY(-7px) scale(1.12);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.introSubtitle {
  margin-top: 22px;
  font-size: 14px;
  letter-spacing: 6px;
  color: #c9e0ff;
  opacity: 0;
  animation: subtitleAppear .8s ease 1.65s forwards;
}

@keyframes subtitleAppear {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Сама сторінка вкладки розкривається колом від натиснутої кнопки */
.page.active.bubble-opening {
  animation: bubblePageReveal .72s cubic-bezier(.2,.72,.25,1) both;
  transform-origin: top center;
}

@keyframes bubblePageReveal {
  0% {
    clip-path: circle(0 at var(--bubble-x) var(--bubble-y));
    opacity:.72;
    transform:scale(.985);
  }
  55% { opacity:1; }
  100% {
    clip-path: circle(var(--bubble-radius) at var(--bubble-x) var(--bubble-y));
    opacity:1;
    transform:scale(1);
  }
}

/* АНІМАЦІЯ МЕНЮ */
nav button {
  transition: transform .22s ease, box-shadow .22s ease, background .22s ease;
}

nav button:hover {
  transform: scale(1.08);
  box-shadow: 0 5px 14px rgba(23,59,112,.18);
}

nav button.active {
  transform: scale(1.04);
}

/* АНІМАЦІЯ КАРТОК */
.subject {
  transition: transform .25s ease, box-shadow .25s ease;
}

.subject:hover {
  transform: translateY(-5px) scale(1.035);
  box-shadow: 0 9px 22px rgba(23,59,112,.15);
}

/* АНІМАЦІЯ ОЦІНОК */
.grade-select {
  transition: transform .2s ease, box-shadow .2s ease;
  cursor: pointer;
  transform-origin: center;
}

.grade-select:hover {
  transform: scale(1.22);
  box-shadow: 0 5px 14px rgba(0,0,0,.22);
  position: relative;
  z-index: 10;
}

.grade-select:focus {
  transform: scale(1.15);
  outline: 2px solid #173b70;
}

/* АНІМАЦІЯ КНОПОК */
button.primary,
button.secondary,
button.danger {
  transition: transform .2s ease, box-shadow .2s ease;
}

button.primary:hover,
button.secondary:hover,
button.danger:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 12px rgba(0,0,0,.13);
}

/* ДОСТУПНІСТЬ */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
  }
}
</style>
</head>
<body>
<div id="introScreen" aria-hidden="true">
  <div class="introContent">
    <div class="introText" aria-label="Вітаю">
      <span>В</span><span>і</span><span>т</span><span>а</span><span>ю</span><span>!</span>
    </div>
    <div class="introSubtitle">АКАДЕМІЯ ГУНП</div>
  </div>
</div>
<header>
  <h1>АКАДЕМІЯ ГУНП</h1>
  <p>Електронний навчальний журнал</p>
</header>

<nav id="navigation">
  <button class="active" data-page="home">Головна</button>
  <button data-page="subjects">Предмети</button>
  <button data-page="students">Учні</button>
  <button data-page="overall">Оцінка за весь н.с.</button>
  <button data-page="rating">Успішність і рейтинг</button>
</nav>

<main>
  <section class="page active" id="home">
    <h2>Головна</h2>
    <div class="stats">
      <div class="stat"><strong id="statStudents">0</strong><span>Кількість учнів</span></div>
      <div class="stat"><strong id="statAverage">—</strong><span>Середній бал академії</span></div>
      <div class="stat"><strong id="statGraduated">0</strong><span>Випускників</span></div>
    </div>
    <div class="card">
      <h3>Вітаємо в електронному журналі!</h3>
      <p>Тут можна вести облік учнів, виставляти оцінки за навчальними фазами, контролювати успішність та переглядати рейтинг.</p>
      <div class="notice">Система оцінювання академії — п'ятибальна.</div>
    </div>
    <div class="card">
      <h3>Навчальні фази</h3>
      <div class="grid">
        <button class="subject" data-open-journal="phase1">
          <strong>Фаза 1</strong><span>Стройова підготовка</span>
        </button>
        <button class="subject" data-open-journal="phase2">
          <strong>Фаза 2</strong><span>Вогнева підготовка</span>
        </button>
        <button class="subject" data-open-journal="phase3">
          <strong>Фаза 3</strong><span>Дорожній кодекс</span>
        

</button>
        <button class="subject" data-open-journal="exam">
          <strong>Іспит</strong><span>Підсумкове оцінювання</span>
        </button>
      </div>
    </div>
  </section>

  <section class="page" id="subjects">
    <h2>Предмети</h2>
    <div class="grid">
      <button class="subject" data-open-journal="phase1">
        <strong>Фаза 1</strong><span>Стройова підготовка</span>
      </button>
      <button class="subject" data-open-journal="phase2">
        <strong>Фаза 2</strong><span>Вогнева підготовка</span>
      </button>
      <button class="subject" data-open-journal="phase3">
        <strong>Фаза 3</strong><span>Дорожній кодекс</span>
      </button>
      <button class="subject" data-open-journal="exam">
        <strong>Іспит</strong><span>Підсумкове оцінювання</span>
      </button>
    </div>
  </section>

  <section class="page" id="students">
    <h2>Учні</h2>
    <div class="card">
      <h3 id="studentFormTitle">Додати учня</h3>
      <form id="studentForm">
        <div class="form-grid">
          <div class="field">
            <label for="firstName">Ім'я</label>
            <input id="firstName" required placeholder="Введіть ім'я">
          </div>
          <div class="field">
            <label for="lastName">Прізвище</label>
            <input id="lastName" required placeholder="Введіть прізвище">
          </div>
        </div>
        <h3 style="margin-top:20px">Дата вступу</h3>
        <div class="form-grid">
          <div class="field"><label for="entryDay">День</label><select id="entryDay"></select></div>
          <div class="field"><label for="entryMonth">Місяць</label><select id="entryMonth"></select></div>
          <div class="field"><label for="entryYear">Рік</label><input id="entryYear" type="number" min="1900" max="2200" placeholder="2026"></div>
        </div>
        <h3 style="margin-top:20px">Дата випуску</h3>
        <div class="form-grid">
          <div class="field"><label for="exitDay">День</label><select id="exitDay"></select></div>
          <div class="field"><label for="exitMonth">Місяць</label><select id="exitMonth"></select></div>
          <div class="field"><label for="exitYear">Рік</label><input id="exitYear" type="number" min="1900" max="2200" placeholder="2027"></div>
        </div>
        <div class="actions">
          <button class="primary" type="submit" id="saveStudentButton">Додати учня</button>
          <button class="secondary" type="button" id="cancelEdit" hidden>Скасувати редагування</button>
        </div>
      </form>
    </div>
    <div class="card">
      <h3>Список учнів</h3>
      <div id="studentsList"></div>
    </div>
  </section>

  <section class="page" id="journal">
    <button class="secondary back" id="backToSubjects">← Назад до предметів</button>
    <h2 id="journalTitle">Журнал</h2>
    <div class="notice">Обирай оцінку в кожному квадратику. Середній бал розраховується автоматично.</div>
    <div class="card">
      <div class="table-wrap" id="journalTable"></div>
    </div>
  </section>

  <section class="page" id="overall">
    <h2>Оцінка за весь н.с.</h2>
    <div class="notice">Загальна оцінка — середнє арифметичне середніх балів трьох фаз та іспиту. Незаповнені розділи не враховуються.</div>
    <div class="card">
      <div class="table-wrap" id="overallTable"></div>
    </div>
  </section>

  <section class="page" id="rating">
    <h2>Успішність і рейтинг</h2>
    <div class="card">
      <h3>Рейтинг учнів</h3>
      <div class="table-wrap" id="ratingTable"></div>
    </div>
  </section>
</main>

<footer>АКАДЕМІЯ ГУНП · Електронний навчальний журнал</footer>

<script type="module">
"use strict";

const STORAGE_KEY = "gunp_academy_journal_v5";

const MONTHS = [
  "Січень", "Лютий", "Березень", "Квітень",
  "Травень", "Червень", "Липень", "Серпень",
  "Вересень", "Жовтень", "Листопад", "Грудень"
];

const PHASES = {
  phase1: { title: "Фаза 1 — Стройова підготовка", fields: ["oc", "kr"] },
  phase2: { title: "Фаза 2 — Вогнева підготовка", fields: ["oc", "kr"] },
  phase3: { title: "Фаза 3 — Дорожній кодекс", fields: ["oc", "kr"] },
  exam: { title: "Іспит", fields: ["one", "two", "three"] }
};

let storageReadFailed = false;
let data = loadData();
let lastSavedData = JSON.stringify(data);
let currentJournal = "phase1";
let editingStudentId = null;

function blankStudent() {
  return {
    id: String(Date.now()) + Math.random().toString(16).slice(2),
    firstName: "",
    lastName: "",
    entry: { day: "", month: "", year: "" },
    exit: { day: "", month: "", year: "" },
    grades: {
      phase1: { oc: "", kr: "" },
      phase2: { oc: "", kr: "" },
      phase3: { oc: "", kr: "" },
      exam: { one: "", two: "", three: "" }
    }
  };
}

function loadData() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (!saved) return { students: [] };
    const parsed = JSON.parse(saved);
    const usedIds = new Set();
    const savedStudents = Array.isArray(parsed?.students) ? parsed.students : [];
    return {
      students: savedStudents.map(student => normalizeStudent(student, usedIds))
    };
  } catch (error) {
    storageReadFailed = true;
    console.error("Помилка читання журналу:", error);
    return { students: [] };
  }
}

function normalizeStudent(student, usedIds) {
  const base = blankStudent();
  const result = { ...base, ...student };
  let id = typeof student?.id === "string" && student.id.trim().length <= 100
    ? student.id.trim()
    : "";
  if (!id || usedIds.has(id)) {
    const generatedId = base.id;
    let suffix = 0;
    id = generatedId;
    while (usedIds.has(id)) id = generatedId + "-" + (++suffix);
  }
  usedIds.add(id);
  result.id = id;
  result.entry = { ...base.entry, ...(student.entry || {}) };
  result.exit = { ...base.exit, ...(student.exit || {}) };
  result.grades = {};

  const allowedGrades = new Set(["1", "2", "3", "4", "5"]);
  for (const [group, config] of Object.entries(PHASES)) {
    const savedGrades = student.grades?.[group] || {};
    result.grades[group] = {};
    for (const field of config.fields) {
      const value = String(savedGrades[field] ?? "");
      result.grades[group][field] = allowedGrades.has(value) ? value : "";
    }
  }
  return result;
}

function save() {
  if (storageReadFailed) {
    alert("Не вдалося прочитати збережений журнал. Зміни не записані, щоб не втратити наявні дані.");
    return false;
  }

  try {
    const serialized = JSON.stringify(data);
    localStorage.setItem(STORAGE_KEY, serialized);
    lastSavedData = serialized;
    renderAll();
    return true;
  } catch (error) {
    console.error("Помилка збереження журналу:", error);
    data = JSON.parse(lastSavedData);
    renderAll();
    alert("Не вдалося зберегти журнал у цьому браузері. Перевірте вільне місце та спробуйте ще раз.");
    return false;
  }
}

function playTabBubbles(page, trigger) {
  if (!trigger || window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;

  const pageRect = page.getBoundingClientRect();
  const triggerRect = trigger.getBoundingClientRect();
  const x = triggerRect.left + triggerRect.width / 2 - pageRect.left;
  const y = triggerRect.top + triggerRect.height / 2 - pageRect.top;
  const farthestX = Math.max(Math.abs(x), Math.abs(pageRect.width - x));
  const farthestY = Math.max(Math.abs(y), Math.abs(pageRect.height - y));
  const radius = Math.ceil(Math.hypot(farthestX, farthestY) + 24);

  page.style.setProperty("--bubble-x", x + "px");
  page.style.setProperty("--bubble-y", y + "px");
  page.style.setProperty("--bubble-radius", radius + "px");
  page.classList.add("bubble-opening");
  window.setTimeout(() => {
    page.classList.remove("bubble-opening");
    page.style.removeProperty("--bubble-x");
    page.style.removeProperty("--bubble-y");
    page.style.removeProperty("--bubble-radius");
  }, 760);
}

function showPage(pageId, trigger) {
  const targetPage = document.getElementById(pageId);
  if (!targetPage) return;
  const changedPage = !targetPage.classList.contains("active");

  document.querySelectorAll(".page").forEach(page => {
    page.classList.toggle("active", page === targetPage);
  });

  document.querySelectorAll("#navigation button").forEach(button => {
    button.classList.toggle("active", button.dataset.page === pageId);
  });

  renderAll();
  if (changedPage) playTabBubbles(targetPage, trigger);
}

function setupDates() {
  ["entryDay", "exitDay"].forEach(id => {
    const select = document.getElementById(id);
    select.innerHTML = '<option value="">День</option>';
    for (let day = 1; day <= 31; day++) {
      select.add(new Option(String(day), String(day)));
    }
  });

  ["entryMonth", "exitMonth"].forEach(id => {
    const select = document.getElementById(id);
    select.innerHTML = '<option value="">Місяць</option>';
    MONTHS.forEach((month, index) => {
      select.add(new Option(month, String(index + 1)));
    });
  });
}

function getDate(prefix) {
  return {
    day: document.getElementById(prefix + "Day").value,
    month: document.getElementById(prefix + "Month").value,
    year: document.getElementById(prefix + "Year").value.trim()
  };
}

function setDate(prefix, date) {
  document.getElementById(prefix + "Day").value = date?.day || "";
  document.getElementById(prefix + "Month").value = date?.month || "";
  document.getElementById(prefix + "Year").value = date?.year || "";
}

function formatDate(date) {
  if (!date || !date.day || !date.month || !date.year) return "—";
  return String(date.day).padStart(2, "0") + "." +
    String(date.month).padStart(2, "0") + "." + date.year;
}

function validDate(date) {
  if (!date.day && !date.month && !date.year) return true;
  if (!date.day || !date.month || !date.year) return false;

  const day = Number(date.day);
  const month = Number(date.month);
  const year = Number(date.year);

  if (!Number.isInteger(day) || !Number.isInteger(month) ||
      !Number.isInteger(year) || year < 1900 || year > 2200) return false;

  const daysInMonth = new Date(year, month, 0).getDate();
  return day >= 1 && day <= daysInMonth && month >= 1 && month <= 12;
}

function addStudent(event) {
  event.preventDefault();

  const firstName = document.getElementById("firstName").value.trim();
  const lastName = document.getElementById("lastName").value.trim();
  const entry = getDate("entry");
  const exit = getDate("exit");

  if (!firstName || !lastName) {
    alert("Введіть ім'я та прізвище учня.");
    return;
  }

  if (!validDate(entry) || !validDate(exit)) {
    alert("Перевірте правильність дат. Можливо, такого дня в цьому місяці немає.");
    return;
  }

  if (entry.day && exit.day) {
    const entryTime = new Date(Number(entry.year), Number(entry.month) - 1, Number(entry.day)).getTime();
    const exitTime = new Date(Number(exit.year), Number(exit.month) - 1, Number(exit.day)).getTime();
    if (exitTime < entryTime) {
      alert("Дата закінчення не може бути раніше за дату вступу.");
      return;
    }
  }

  if (editingStudentId) {
    const student = data.students.find(s => s.id === editingStudentId);
    if (student) {
      student.firstName = firstName;
      student.lastName = lastName;
      student.entry = entry;
      student.exit = exit;
    }
  } else {
    const student = blankStudent();
    student.firstName = firstName;
    student.lastName = lastName;
    student.entry = entry;
    student.exit = exit;
    data.students.push(student);
  }

  if (!save()) return;
  resetStudentForm();
}

function resetStudentForm() {
  editingStudentId = null;
  document.getElementById("studentForm").reset();
  document.getElementById("studentFormTitle").textContent = "Додати учня";
  document.getElementById("saveStudentButton").textContent = "Додати учня";
  document.getElementById("cancelEdit").hidden = true;
}

function editStudent(id) {
  const student = data.students.find(s => s.id === id);
  if (!student) return;

  editingStudentId = id;
  document.getElementById("firstName").value = student.firstName;
  document.getElementById("lastName").value = student.lastName;
  setDate("entry", student.entry);
  setDate("exit", student.exit);

  document.getElementById("studentFormTitle").textContent = "Редагувати учня";
  document.getElementById("saveStudentButton").textContent = "Зберегти зміни";
  document.getElementById("cancelEdit").hidden = false;
  document.getElementById("studentForm").scrollIntoView({ behavior: "smooth" });
}

function deleteStudent(id) {
  const student = data.students.find(s => s.id === id);
  if (!student) return;

  if (!confirm("Видалити учня " + student.firstName + " " + student.lastName + "?")) return;

  data.students = data.students.filter(s => s.id !== id);
  if (editingStudentId === id) resetStudentForm();
  save();
}

function mean(values) {
  const numbers = values
    .filter(value => value !== "" && value !== null && value !== undefined)
    .map(Number)
    .filter(value => Number.isFinite(value) && value >= 1 && value <= 5);

  if (!numbers.length) return null;
  return numbers.reduce((sum, value) => sum + value, 0) / numbers.length;
}

function rounded(value) {
  return value === null ? null : Math.floor(value + 0.5);
}

function resultText(value) {
  if (value === null) return "—";
  return value.toFixed(2).replace(".", ",") + " (" + rounded(value) + ")";
}

function phaseMean(student, phase) {
  return mean(Object.values(student.grades[phase]));
}

function examMean(student) {
  return mean(Object.values(student.grades.exam));
}

function finalMean(student) {
  return mean([
    phaseMean(student, "phase1"),
    phaseMean(student, "phase2"),
    phaseMean(student, "phase3"),
    examMean(student)
  ].filter(value => value !== null));
}

function gradeClass(value) {
  const allowedGrades = ["1", "2", "3", "4", "5"];
  const safeValue = String(value ?? "");
  return allowedGrades.includes(safeValue) ? "grade-" + safeValue : "grade-empty";
}

function gradeSelect(studentId, group, field, value, student, studentNumber) {
  const fieldLabels = {
    oc: "оцінка",
    kr: "контрольна робота",
    one: "оцінка 1",
    two: "оцінка 2",
    three: "оцінка 3"
  };
  const studentName = (student.lastName + " " + student.firstName).trim();
  const accessibleLabel = `Оцінка ${fieldLabels[field] || field}, учень ${studentNumber}: ${studentName}, ${PHASES[group].title}`;
  const options = [
    '<option value="">—</option>',
    ...[1, 2, 3, 4, 5].map(number =>
      '<option value="' + number + '"' +
      (String(value) === String(number) ? " selected" : "") +
      '>' + number + '</option>'
    )
  ].join("");

  return '<select class="grade-select ' + gradeClass(value) + '"' +
    ' data-student="' + escapeHTML(studentId) + '"' +
    ' data-group="' + group + '"' +
    ' data-field="' + field + '"' +
    ' aria-label="' + escapeHTML(accessibleLabel) + '">' + options + '</select>';
}

function changeGrade(select) {
  const student = data.students.find(s => s.id === select.dataset.student);
  if (!student) return;

  const group = select.dataset.group;
  const field = select.dataset.field;
  const value = select.value;

  if (!PHASES[group] || !PHASES[group].fields.includes(field)) return;
  if (value !== "" && !["1", "2", "3", "4", "5"].includes(value)) return;
  student.grades[group][field] = value;
  save();
}

function openJournal(group, trigger) {
  if (!PHASES[group]) return;
  currentJournal = group;
  showPage("journal", trigger);
  document.querySelectorAll("#navigation button").forEach(button => {
    button.classList.remove("active");
  });
}

function renderJournal() {
  const config = PHASES[currentJournal];
  document.getElementById("journalTitle").textContent = config.title;

  if (!data.students.length) {
    document.getElementById("journalTable").innerHTML =
      '<div class="empty">Спочатку додайте учнів у розділі «Учні».</div>';
    return;
  }

  let headings = config.fields.map(field => {
    const labels = {
      oc: "Оц.",
      kr: "К.Р.",
      one: "Оцінка 1",
      two: "Оцінка 2",
      three: "Оцінка 3"
    };
    return "<th>" + labels[field] + "</th>";
  }).join("");

  let rows = data.students.map((student, index) => {
    const grades = config.fields.map(field =>
      "<td>" + gradeSelect(
        student.id,
        currentJournal,
        field,
        student.grades[currentJournal][field],
        student,
        index + 1
      ) + "</td>"
    ).join("");

    const average = currentJournal === "exam"
      ? examMean(student)
      : phaseMean(student, currentJournal);

    return "<tr><td>" + (index + 1) + ". " +
      escapeHTML(student.lastName + " " + student.firstName) +
      "</td>" + grades + '<td class="average">' + resultText(average) + "</td></tr>";
  }).join("");

  document.getElementById("journalTable").innerHTML =
    "<table><thead><tr><th>Учень</th>" + headings +
    "<th>С.Р.</th></tr></thead><tbody>" + rows + "</tbody></table>";
}

function renderStudents() {
  const container = document.getElementById("studentsList");

  if (!data.students.length) {
    container.innerHTML = '<div class="empty">Поки що учнів немає.</div>';
    return;
  }

  container.innerHTML = data.students.map((student, index) => `
    <div class="student-row">
      <div>
        <div class="student-name">${index + 1}. ${escapeHTML(student.lastName)} ${escapeHTML(student.firstName)}</div>
        <div class="small">Вступ: ${formatDate(student.entry)} · Випуск: ${formatDate(student.exit)}</div>
      </div>
      <div class="actions" style="margin:0">
        <button class="secondary" data-edit="${escapeHTML(student.id)}">Редагувати</button>
        <button class="danger" data-delete="${escapeHTML(student.id)}">Видалити</button>
      </div>
    </div>
  `).join("");
}

function renderOverall() {
  const container = document.getElementById("overallTable");

  if (!data.students.length) {
    container.innerHTML = '<div class="empty">Немає учнів для відображення.</div>';
    return;
  }

  const rows = data.students.map((student, index) => `
    <tr>
      <td>${index + 1}. ${escapeHTML(student.lastName)} ${escapeHTML(student.firstName)}</td>
      <td>${resultText(phaseMean(student, "phase1"))}</td>
      <td>${resultText(phaseMean(student, "phase2"))}</td>
      <td>${resultText(phaseMean(student, "phase3"))}</td>
      <td>${resultText(examMean(student))}</td>
      <td class="average">${resultText(finalMean(student))}</td>
    </tr>
  `).join("");

  container.innerHTML = `
    <table>
      <thead><tr>
        <th>Учень</th><th>Фаза 1</th><th>Фаза 2</th>
        <th>Фаза 3</th><th>Іспит</th><th>Загальна оцінка</th>
      </tr></thead>
      <tbody>${rows}</tbody>
    </table>`;
}

function renderRating() {
  const container = document.getElementById("ratingTable");

  if (!data.students.length) {
    container.innerHTML = '<div class="empty">Немає учнів для рейтингу.</div>';
    return;
  }

  const sorted = [...data.students].sort((a, b) => {
    const av = finalMean(a);
    const bv = finalMean(b);
    if (av === null && bv === null) return 0;
    if (av === null) return 1;
    if (bv === null) return -1;
    return bv - av;
  });

  container.innerHTML = `
    <table>
      <thead><tr><th>Місце</th><th>Учень</th><th>Середній бал</th></tr></thead>
      <tbody>
        ${sorted.map((student, index) => `
          <tr>
            <td>${finalMean(student) === null ? "—" : index + 1}</td>
            <td>${escapeHTML(student.lastName)} ${escapeHTML(student.firstName)}</td>
            <td class="average">${resultText(finalMean(student))}</td>
          </tr>
        `).join("")}
      </tbody>
    </table>`;
}

function renderHome() {
  document.getElementById("statStudents").textContent = data.students.length;

  const averages = data.students
    .map(finalMean)
    .filter(value => value !== null);

  const academyAverage = mean(averages);
  document.getElementById("statAverage").textContent =
    academyAverage === null ? "—" : academyAverage.toFixed(2).replace(".", ",");

  const today = new Date();
  today.setHours(23, 59, 59, 999);
  const graduated = data.students.filter(student => {
    const exit = student.exit;
    if (!exit.day || !exit.month || !exit.year || !validDate(exit)) return false;
    const exitDate = new Date(Number(exit.year), Number(exit.month) - 1, Number(exit.day));
    return exitDate <= today;
  }).length;

  document.getElementById("statGraduated").textContent = graduated;
}

function renderAll() {
  renderHome();

  if (document.getElementById("students").classList.contains("active")) renderStudents();
  if (document.getElementById("journal").classList.contains("active")) renderJournal();
  if (document.getElementById("overall").classList.contains("active")) renderOverall();
  if (document.getElementById("rating").classList.contains("active")) renderRating();
}

function escapeHTML(value) {
  return String(value ?? "").replace(/[&<>"']/g, char => ({
    "&": "&amp;",
    "<": "&lt;",
    ">": "&gt;",
    '"': "&quot;",
    "'": "&#39;"
  })[char]);
}

/* Обробники подій */
document.getElementById("navigation").addEventListener("click", event => {
  const button = event.target.closest("button[data-page]");
  if (!button) return;
  showPage(button.dataset.page, button);
});

document.addEventListener("click", event => {
  const journalButton = event.target.closest("[data-open-journal]");
  if (journalButton) {
    openJournal(journalButton.dataset.openJournal, journalButton);
    return;
  }

  const editButton = event.target.closest("[data-edit]");
  if (editButton) {
    editStudent(editButton.dataset.edit);
    return;
  }

  const deleteButton = event.target.closest("[data-delete]");
  if (deleteButton) {
    deleteStudent(deleteButton.dataset.delete);
  }
});

document.addEventListener("change", event => {
  if (event.target.matches(".grade-select")) {
    changeGrade(event.target);
  }
});

document.getElementById("studentForm").addEventListener("submit", addStudent);
document.getElementById("cancelEdit").addEventListener("click", resetStudentForm);

document.getElementById("backToSubjects").addEventListener("click", event => {
  showPage("subjects", event.currentTarget);
});

/* Запуск журналу */
setupDates();
renderAll();// ЗАПУСК ЗАСТАВКИ
const introScreen = document.getElementById("introScreen");

if (introScreen) {
  const pageContent = document.querySelectorAll("header, nav, main, footer");
  const prefersReducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  if (prefersReducedMotion) {
    introScreen.remove();
  } else {
    pageContent.forEach(element => { element.inert = true; });
    setTimeout(() => introScreen.classList.add("introHide"), 3200);
    setTimeout(() => {
      pageContent.forEach(element => { element.inert = false; });
      introScreen.remove();
    }, 4200);
  }
}
</script>
</body>
</html>
