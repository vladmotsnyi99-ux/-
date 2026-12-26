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


startApplication();
</script>
"use strict";

import { createClient } from "https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2/+esm";

/* =========================================
   1. ПІДКЛЮЧЕННЯ ДО SUPABASE
========================================= */

const SUPABASE_URL = "https://oatailgoztsctracyzgl.supabase.co";
const SUPABASE_KEY = "sb_publishable_2fKSm8RCv3y5y9C5Hg9WSQ_nOSyxuup";

const ADMIN_ID = "152a8136-0f3e-40d9-b732-930b780a60da";

const supabase = createClient(SUPABASE_URL, SUPABASE_KEY);

const STORAGE_KEY = "gunp_academy_journal_v5";
const MIGRATION_MAP_KEY = "gunp_supabase_migration_map_v1";
const MIGRATION_DONE_KEY = "gunp_supabase_migration_done_v1";

/* =========================================
   2. НАЛАШТУВАННЯ ЖУРНАЛУ
========================================= */

const MONTHS = [
  "Січень", "Лютий", "Березень", "Квітень",
  "Травень", "Червень", "Липень", "Серпень",
  "Вересень", "Жовтень", "Листопад", "Грудень"
];

const PHASES = {
  phase1: {
    title: "Фаза 1 — Стройова підготовка",
    fields: ["oc", "kr"],
    phaseNumber: 1
  },
  phase2: {
    title: "Фаза 2 — Вогнева підготовка",
    fields: ["oc", "kr"],
    phaseNumber: 2
  },
  phase3: {
    title: "Фаза 3 — Дорожній кодекс",
    fields: ["oc", "kr"],
    phaseNumber: 3
  },
  exam: {
    title: "Іспит",
    fields: ["one", "two", "three"]
  }
};

let data = { students: [] };
let subjects = [];
let subjectIds = {};
let currentJournal = "phase1";
let editingStudentId = null;
let isAdmin = false;
let loading = true;

/* =========================================
   3. ДОПОМІЖНІ ФУНКЦІЇ
========================================= */

function showMessage(message) {
  alert(message);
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

function validGrade(value) {
  return ["1", "2", "3", "4", "5"_,__"н"].includes(String(value));
}

function blankStudent() {
  return {
    id: "",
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

function dateToISO(date) {
  if (!date || !date.day || !date.month || !date.year) {
    return null;
  }

  return [
    String(date.year).padStart(4, "0"),
    String(date.month).padStart(2, "0"),
    String(date.day).padStart(2, "0")
  ].join("-");
}

function isoToDate(value) {
  if (!value) return { day: "", month: "", year: "" };

  const parts = String(value).split("-");

  if (parts.length !== 3) {
    return { day: "", month: "", year: "" };
  }

  return {
    year: parts[0],
    month: String(Number(parts[1])),
    day: String(Number(parts[2]))
  };
}

function formatDate(date) {
  if (!date || !date.day || !date.month || !date.year) {
    return "—";
  }

  return String(date.day).padStart(2, "0") + "." +
    String(date.month).padStart(2, "0") + "." +
    date.year;
}

function validDate(date) {
  if (!date.day && !date.month && !date.year) return true;

  if (!date.day || !date.month || !date.year) return false;

  const day = Number(date.day);
  const month = Number(date.month);
  const year = Number(date.year);

  if (
    !Number.isInteger(day) ||
    !Number.isInteger(month) ||
    !Number.isInteger(year) ||
    year < 1900 ||
    year > 2200
  ) return false;

  const daysInMonth = new Date(year, month, 0).getDate();

  return day >= 1 && day <= daysInMonth &&
    month >= 1 && month <= 12;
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

/* =========================================
   4. РОБОТА З ОЦІНКАМИ
========================================= */

function mean(values) {
  const numbers = values
    .filter(value => value !== "" && value !== null && value !== undefined)
    .map(Number)
    .filter(value => Number.isFinite(value) && value >= 1 && value <= 5);

  if (!numbers.length) return null;

  return numbers.reduce((sum, value) => sum + value, 0) /
    numbers.length;
}

function rounded(value) {
  return value === null ? null : Math.floor(value + 0.5);
}

function resultText(value) {
  if (value === null) return "—";

  return value.toFixed(2).replace(".", ",") +
    " (" + rounded(value) + ")";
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
  return validGrade(value)
    ? "grade-" + value
    : "grade-empty";
}

/* =========================================
   5. ПІДКЛЮЧЕННЯ ПРЕДМЕТІВ
========================================= */

async function loadSubjects() {
  const { data: rows, error } = await supabase
    .from("subjects")
    .select("*");

  if (error) throw error;

  subjects = rows || [];

  subjectIds = {};

  for (const [group, config] of Object.entries(PHASES)) {
    let subject;

    if (group === "exam") {
      subject = subjects.find(item =>
        item.subject_type === "exam"
      );
    } else {
      subject = subjects.find(item =>
        item.subject_type === "phase" &&
        Number(item.phase_number) === config.phaseNumber
      );
    }

    if (!subject) {
      throw new Error("Не знайдено предмет: " + config.title);
    }

    subjectIds[group] = subject.id;
  }
}

/* =========================================
   6. ЗАВАНТАЖЕННЯ ЖУРНАЛУ
========================================= */

async function loadJournal() {
  const [studentsResult, gradesResult] = await Promise.all([
    supabase.from("students").select("*").order("created_at"),
    supabase.from("grades").select("*")
  ]);

  if (studentsResult.error) throw studentsResult.error;
  if (gradesResult.error) throw gradesResult.error;

  const students = studentsResult.data || [];
  const grades = gradesResult.data || [];

  data.students = students.map(row => {
    const student = blankStudent();

    student.id = row.id;
    student.firstName = row.first_name;
    student.lastName = row.last_name;
    student.entry = isoToDate(row.admission_date);
    student.exit = isoToDate(row.graduation_date);

    return student;
  });

  for (const grade of grades) {
    const student = data.students.find(item =>
      item.id === grade.student_id
    );

    if (!student) continue;

    let group = Object.keys(subjectIds).find(key =>
      subjectIds[key] === grade.subject_id
    );

    if (!group) continue;

    let field;

    if (group === "exam") {
      if (grade.assessment_type !== "exam") continue;

      field = {
        1: "one",
        2: "two",
        3: "three"
      }[Number(grade.assessment_number)];
    } else {
      field = grade.assessment_type;
    }

    if (
      !field ||
      !PHASES[group].fields.includes(field) ||
      !validGrade(grade.grade)
    ) continue;

    student.grades[group][field] = String(grade.grade);
  }

  renderAll();
}

/* =========================================
   7. АДМІНІСТРАТОР
========================================= */

function createAdminInterface() {
  if (document.getElementById("gunpAdminButton")) return;

  const header = document.querySelector("header");

  if (!header) return;

  const panel = document.createElement("div");

  panel.id = "gunpAdminPanel";
  panel.style.cssText = `
    display:flex;
    align-items:center;
    justify-content:center;
    flex-wrap:wrap;
    gap:10px;
    padding:12px;
  `;

  panel.innerHTML = `
    <span id="gunpAdminStatus"
      style="font-size:13px;color:inherit">
      Режим перегляду
    </span>

    <button id="gunpAdminButton" type="button">
      Вхід адміністратора
    </button>
  `;

  header.appendChild(panel);

  document.getElementById("gunpAdminButton")
    .addEventListener("click", () => {
      if (isAdmin) {
        logoutAdmin();
      } else {
        openLogin();
      }
    });

  createLoginWindow();
}

function createLoginWindow() {
  if (document.getElementById("gunpLoginWindow")) return;

  const overlay = document.createElement("div");

  overlay.id = "gunpLoginWindow";

  overlay.style.cssText = `
    display:none;
    position:fixed;
    inset:0;
    z-index:99999;
    background:rgba(0,0,0,.65);
    align-items:center;
    justify-content:center;
    padding:20px;
  `;

  overlay.innerHTML = `
    <div style="
      background:white;
      color:#173b70;
      width:100%;
      max-width:380px;
      padding:25px;
      border-radius:16px;
      box-shadow:0 10px 40px rgba(0,0,0,.25);
    ">
      <h2 style="margin-top:0">Вхід адміністратора</h2>

      <form id="gunpLoginForm">
        <label for="gunpEmail">Електронна пошта</label>

        <input id="gunpEmail"
          type="email"
          required
          autocomplete="username"
          style="width:100%;box-sizing:border-box;padding:12px;margin:8px 0 16px">

        <label for="gunpPassword">Пароль</label>

        <input id="gunpPassword"
          type="password"
          required
          autocomplete="current-password"
          style="width:100%;box-sizing:border-box;padding:12px;margin:8px 0 20px">

        <button type="submit" style="width:100%">
          Увійти
        </button>

        <button type="button" id="gunpLoginCancel"
          style="width:100%;margin-top:10px">
          Скасувати
        </button>
      </form>
    </div>
  `;

  document.body.appendChild(overlay);

  document.getElementById("gunpLoginCancel")
    .addEventListener("click", closeLogin);

  document.getElementById("gunpLoginForm")
    .addEventListener("submit", loginAdmin);
}

function openLogin() {
  document.getElementById("gunpLoginWindow").style.display = "flex";
}

function closeLogin() {
  document.getElementById("gunpLoginWindow").style.display = "none";
  document.getElementById("gunpLoginForm").reset();
}

function updateAdminInterface() {
  const button = document.getElementById("gunpAdminButton");
  const status = document.getElementById("gunpAdminStatus");
  const form = document.getElementById("studentForm");

  if (button) {
    button.textContent = isAdmin
      ? "Вийти з адміністратора"
      : "Вхід адміністратора";
  }

  if (status) {
    status.textContent = isAdmin
      ? "Ви увійшли як адміністратор"
      : "Режим перегляду";
  }

  if (form) {
    form.hidden = !isAdmin;
  }

  renderAll();
}

async function loginAdmin(event) {
  event.preventDefault();

  const email = document.getElementById("gunpEmail").value.trim();
  const password = document.getElementById("gunpPassword").value;

  const submitButton = document.querySelector(
    "#gunpLoginForm button[type='submit']"
  );

  submitButton.disabled = true;
  submitButton.textContent = "Перевірка...";

  try {
    const { data: result, error } = await supabase.auth
      .signInWithPassword({ email, password });

    if (error) throw error;

    if (result.user.id !== ADMIN_ID) {
      await supabase.auth.signOut();

      throw new Error(
        "Цей обліковий запис не має прав адміністратора."
      );
    }

    isAdmin = true;

    closeLogin();

    await loadJournal();

    updateAdminInterface();

    await migrateLegacyData();

    showMessage("Ви успішно увійшли як адміністратор!");

  } catch (error) {
    showMessage("Помилка входу: " + error.message);
  } finally {
    submitButton.disabled = false;
    submitButton.textContent = "Увійти";
  }
}

async function logoutAdmin() {
  const { error } = await supabase.auth.signOut();

  if (error) {
    showMessage("Не вдалося вийти: " + error.message);
    return;
  }

  isAdmin = false;

  resetStudentForm();
  updateAdminInterface();

  showMessage("Ви вийшли з облікового запису адміністратора.");
}

async function checkSession() {
  const { data: result, error } = await supabase.auth.getSession();

  if (error) throw error;

  const user = result.session?.user;

  if (user && user.id === ADMIN_ID) {
    isAdmin = true;
  } else {
    isAdmin = false;

    if (user) {
      await supabase.auth.signOut();
    }
  }

  updateAdminInterface();
}

/* =========================================
   8. ПЕРЕНЕСЕННЯ СТАРОГО ЖУРНАЛУ
========================================= */

async function migrateLegacyData() {
  if (!isAdmin) return;

  if (localStorage.getItem(MIGRATION_DONE_KEY) === "yes") {
    return;
  }

  const saved = localStorage.getItem(STORAGE_KEY);

  if (!saved) return;

  let legacy;

  try {
    legacy = JSON.parse(saved);
  } catch {
    showMessage("Старий журнал не вдалося прочитати.");
    return;
  }

  if (!Array.isArray(legacy.students) || !legacy.students.length) {
    return;
  }

  if (data.students.length) {
    return;
  }

  const approved = confirm(
    "У браузері знайдено старий журнал із " +
    legacy.students.length +
    " учнями.\n\nПеренести старих учнів та їхні оцінки в Supabase?"
  );

  if (!approved) return;

  let mapping = {};

  try {
    mapping = JSON.parse(
      localStorage.getItem(MIGRATION_MAP_KEY) || "{}"
    );
  } catch {
    mapping = {};
  }

  try {
    for (const oldStudent of legacy.students) {
      let newId = mapping[oldStudent.id];

      if (!newId) {
        const { data: inserted, error } = await supabase
          .from("students")
          .insert({
            first_name: oldStudent.firstName || "",
            last_name: oldStudent.lastName || "",
            admission_date: dateToISO(oldStudent.entry),
            graduation_date: dateToISO(oldStudent.exit)
          })
          .select()
          .single();

        if (error) throw error;

        newId = inserted.id;

        mapping[oldStudent.id] = newId;

        localStorage.setItem(
          MIGRATION_MAP_KEY,
          JSON.stringify(mapping)
        );
      }

      for (const [group, config] of Object.entries(PHASES)) {
        const subjectId = subjectIds[group];

        for (const field of config.fields) {
          const value = oldStudent.grades?.[group]?.[field];

          if (!validGrade(value)) continue;

          const assessmentType =
            group === "exam" ? "exam" : field;

          const assessmentNumber =
            group === "exam"
              ? { one: 1, two: 2, three: 3 }[field]
              : 1;

          const { error } = await supabase
            .from("grades")
            .upsert({
              student_id: newId,
              subject_id: subjectId,
              assessment_type: assessmentType,
              assessment_number: assessmentNumber,
              grade: Number(value)
            }, {
              onConflict:
                "student_id,subject_id,assessment_type,assessment_number"
            });

          if (error) throw error;
        }
      }
    }

    localStorage.setItem(MIGRATION_DONE_KEY, "yes");

    await loadJournal();

    showMessage(
      "Перенесення завершено! Старий журнал залишився в резервній копії браузера."
    );

  } catch (error) {
    showMessage(
      "Помилка перенесення. Частина даних могла вже перенестися. " +
      "Не видаляйте старий журнал. Деталі: " + error.message
    );
  }
}

/* =========================================
   9. УЧНІ
========================================= */

async function addStudent(event) {
  event.preventDefault();

  if (!isAdmin) {
    showMessage("Додавати учнів може лише адміністратор.");
    return;
  }

  const firstName = document.getElementById("firstName").value.trim();
  const lastName = document.getElementById("lastName").value.trim();

  const entry = getDate("entry");
  const exit = getDate("exit");

  if (!firstName || !lastName) {
    showMessage("Введіть ім'я та прізвище учня.");
    return;
  }

  if (!validDate(entry) || !validDate(exit)) {
    showMessage("Перевірте правильність дат.");
    return;
  }

  if (entry.day && exit.day) {
    const entryTime = new Date(
      Number(entry.year),
      Number(entry.month) - 1,
      Number(entry.day)
    ).getTime();

    const exitTime = new Date(
      Number(exit.year),
      Number(exit.month) - 1,
      Number(exit.day)
    ).getTime();

    if (exitTime < entryTime) {
      showMessage("Дата випуску не може бути раніше дати вступу.");
      return;
    }
  }

  const record = {
    first_name: firstName,
    last_name: lastName,
    admission_date: dateToISO(entry),
    graduation_date: dateToISO(exit)
  };

  try {
    if (editingStudentId) {
      const { error } = await supabase
        .from("students")
        .update(record)
        .eq("id", editingStudentId);

      if (error) throw error;

    } else {
      const { error } = await supabase
        .from("students")
        .insert(record);

      if (error) throw error;
    }

    await loadJournal();
    resetStudentForm();

  } catch (error) {
    showMessage("Помилка збереження учня: " + error.message);
  }
}

function resetStudentForm() {
  editingStudentId = null;

  const form = document.getElementById("studentForm");

  if (form) form.reset();

  document.getElementById("studentFormTitle").textContent =
    "Додати учня";

  document.getElementById("saveStudentButton").textContent =
    "Додати учня";

  document.getElementById("cancelEdit").hidden = true;
}

function editStudent(id) {
  if (!isAdmin) return;

  const student = data.students.find(item => item.id === id);

  if (!student) return;

  editingStudentId = id;

  document.getElementById("firstName").value = student.firstName;
  document.getElementById("lastName").value = student.lastName;

  setDate("entry", student.entry);
  setDate("exit", student.exit);

  document.getElementById("studentFormTitle").textContent =
    "Редагувати учня";

  document.getElementById("saveStudentButton").textContent =
    "Зберегти зміни";

  document.getElementById("cancelEdit").hidden = false;

  document.getElementById("studentForm").scrollIntoView({
    behavior: "smooth"
  });
}

async function deleteStudent(id) {
  if (!isAdmin) return;

  const student = data.students.find(item => item.id === id);

  if (!student) return;

  if (!confirm(
    "Видалити учня " +
    student.firstName + " " + student.lastName + "?"
  )) return;

  try {
    const { error } = await supabase
      .from("students")
      .delete()
      .eq("id", id);

    if (error) throw error;

    if (editingStudentId === id) {
      resetStudentForm();
    }

    await loadJournal();

  } catch (error) {
    showMessage("Помилка видалення: " + error.message);
  }
}

/* =========================================
   10. ЗБЕРЕЖЕННЯ ОЦІНОК
========================================= */

function gradeSelect(studentId, group, field, value, student, studentNumber) {
  const fieldLabels = {
    oc: "оцінка",
    kr: "контрольна робота",
    one: "оцінка 1",
    two: "оцінка 2",
    three: "оцінка 3"
  };

  const studentName =
    (student.lastName + " " + student.firstName).trim();

  const accessibleLabel =
    `Оцінка ${fieldLabels[field]}, учень ${studentNumber}: ` +
    `${studentName}, ${PHASES[group].title}`;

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
    ' aria-label="' + escapeHTML(accessibleLabel) + '"' +
    (isAdmin ? "" : " disabled") +
    '>' + options + '</select>';
}

async function changeGrade(select) {
  if (!isAdmin) return;

  const student = data.students.find(item =>
    item.id === select.dataset.student
  );

  if (!student) return;

  const group = select.dataset.group;
  const field = select.dataset.field;
  const value = select.value;

  if (
    !PHASES[group] ||
    !PHASES[group].fields.includes(field) ||
    (value !== "" && !validGrade(value))
  ) return;

  const subjectId = subjectIds[group];

  const assessmentType =
    group === "exam" ? "exam" : field;

  const assessmentNumber =
    group === "exam"
      ? { one: 1, two: 2, three: 3 }[field]
      : 1;

  select.disabled = true;

  try {
    if (value === "") {
      const { error } = await supabase
        .from("grades")
        .delete()
        .eq("student_id", student.id)
        .eq("subject_id", subjectId)
        .eq("assessment_type", assessmentType)
        .eq("assessment_number", assessmentNumber);

      if (error) throw error;

    } else {
      const { error } = await supabase
        .from("grades")
        .upsert({
          student_id: student.id,
          subject_id: subjectId,
          assessment_type: assessmentType,
          assessment_number: assessmentNumber,
          grade: Number(value)
        }, {
          onConflict:
            "student_id,subject_id,assessment_type,assessment_number"
        });

      if (error) throw error;
    }

    student.grades[group][field] = value;

    renderAll();

  } catch (error) {
    showMessage("Не вдалося зберегти оцінку: " + error.message);

    await loadJournal();

  } finally {
    if (select.isConnected) {
      select.disabled = !isAdmin;
    }
  }
}

/* =========================================
   11. ВІДОБРАЖЕННЯ ЖУРНАЛУ
========================================= */

function renderJournal() {
  const config = PHASES[currentJournal];

  document.getElementById("journalTitle").textContent =
    config.title;

  if (!data.students.length) {
    document.getElementById("journalTable").innerHTML =
      '<div class="empty">Спочатку додайте учнів у розділі «Учні».</div>';
    return;
  }

  const labels = {
    oc: "Оц.",
    kr: "К.Р.",
    one: "Оцінка 1",
    two: "Оцінка 2",
    three: "Оцінка 3"
  };

  const headings = config.fields.map(field =>
    "<th>" + labels[field] + "</th>"
  ).join("");

  const rows = data.students.map((student, index) => {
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
      "</td>" + grades +
      '<td class="average">' + resultText(average) +
      "</td></tr>";
  }).join("");

  document.getElementById("journalTable").innerHTML =
    "<table><thead><tr><th>Учень</th>" +
    headings +
    "<th>С.Р.</th></tr></thead><tbody>" +
    rows +
    "</tbody></table>";
}

function renderStudents() {
  const container = document.getElementById("studentsList");

  if (!data.students.length) {
    container.innerHTML =
      '<div class="empty">Поки що учнів немає.</div>';
    return;
  }

  container.innerHTML = data.students.map((student, index) => `
    <div class="student-row">
      <div>
        <div class="student-name">
          ${index + 1}. ${escapeHTML(student.lastName)}
          ${escapeHTML(student.firstName)}
        </div>

        <div class="small">
          Вступ: ${formatDate(student.entry)}
          · Випуск: ${formatDate(student.exit)}
        </div>
      </div>

      ${isAdmin ? `
        <div class="actions" style="margin:0">
          <button class="secondary"
            data-edit="${escapeHTML(student.id)}">
            Редагувати
          </button>

          <button class="danger"
            data-delete="${escapeHTML(student.id)}">
            Видалити
          </button>
        </div>
      ` : ""}
    </div>
  `).join("");
}

/* =========================================
   12. ЗАГАЛЬНА ОЦІНКА
========================================= */

function renderOverall() {
  const container = document.getElementById("overallTable");

  if (!data.students.length) {
    container.innerHTML =
      '<div class="empty">Немає учнів для відображення.</div>';
    return;
  }

  const rows = data.students.map((student, index) => `
    <tr>
      <td>${index + 1}. ${escapeHTML(student.lastName)}
        ${escapeHTML(student.firstName)}</td>

      <td>${resultText(phaseMean(student, "phase1"))}</td>
      <td>${resultText(phaseMean(student, "phase2"))}</td>
      <td>${resultText(phaseMean(student, "phase3"))}</td>
      <td>${resultText(examMean(student))}</td>

      <td class="average">${resultText(finalMean(student))}</td>
    </tr>
  `).join("");

  container.innerHTML = `
    <table>
      <thead>
        <tr>
          <th>Учень</th>
          <th>Фаза 1</th>
          <th>Фаза 2</th>
          <th>Фаза 3</th>
          <th>Іспит</th>
          <th>Загальна оцінка</th>
        </tr>
      </thead>
      <tbody>${rows}</tbody>
    </table>
  `;
}

/* =========================================
   13. РЕЙТИНГ
========================================= */

function renderRating() {
  const container = document.getElementById("ratingTable");

  if (!data.students.length) {
    container.innerHTML =
      '<div class="empty">Немає учнів для рейтингу.</div>';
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
      <thead>
        <tr>
          <th>Місце</th>
          <th>Учень</th>
          <th>Середній бал</th>
        </tr>
      </thead>

      <tbody>
        ${sorted.map((student, index) => `
          <tr>
            <td>${finalMean(student) === null ? "—" : index + 1}</td>
            <td>${escapeHTML(student.lastName)}
              ${escapeHTML(student.firstName)}</td>
            <td class="average">${resultText(finalMean(student))}</td>
          </tr>
        `).join("")}
      </tbody>
    </table>
  `;
}

/* =========================================
   14. ГОЛОВНА СТОРІНКА
========================================= */

function renderHome() {
  document.getElementById("statStudents").textContent =
    data.students.length;

  const averages = data.students
    .map(finalMean)
    .filter(value => value !== null);

  const academyAverage = mean(averages);

  document.getElementById("statAverage").textContent =
    academyAverage === null
      ? "—"
      : academyAverage.toFixed(2).replace(".", ",");

  const today = new Date();
  today.setHours(23, 59, 59, 999);

  const graduated = data.students.filter(student => {
    const exit = student.exit;

    if (!exit.day || !exit.month || !exit.year || !validDate(exit)) {
      return false;
    }

    const exitDate = new Date(
      Number(exit.year),
      Number(exit.month) - 1,
      Number(exit.day)
    );

    return exitDate <= today;
  }).length;

  document.getElementById("statGraduated").textContent =
    graduated;
}

function renderAll() {
  renderHome();

  if (document.getElementById("students").classList.contains("active")) {
    renderStudents();
  }

  if (document.getElementById("journal").classList.contains("active")) {
    renderJournal();
  }

  if (document.getElementById("overall").classList.contains("active")) {
    renderOverall();
  }

  if (document.getElementById("rating").classList.contains("active")) {
    renderRating();
  }
}

/* =========================================
   15. ПЕРЕМИКАННЯ ВКЛАДОК
========================================= */

function playTabBubbles(page, trigger) {
  if (
    !trigger ||
    window.matchMedia("(prefers-reduced-motion: reduce)").matches
  ) return;

  const pageRect = page.getBoundingClientRect();
  const triggerRect = trigger.getBoundingClientRect();

  const x = triggerRect.left + triggerRect.width / 2 - pageRect.left;
  const y = triggerRect.top + triggerRect.height / 2 - pageRect.top;

  const farthestX = Math.max(
    Math.abs(x),
    Math.abs(pageRect.width - x)
  );

  const farthestY = Math.max(
    Math.abs(y),
    Math.abs(pageRect.height - y)
  );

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
    button.classList.toggle(
      "active",
      button.dataset.page === pageId
    );
  });

  renderAll();

  if (changedPage) {
    playTabBubbles(targetPage, trigger);
  }
}

function openJournal(group, trigger) {
  if (!PHASES[group]) return;

  currentJournal = group;

  showPage("journal", trigger);

  document.querySelectorAll("#navigation button").forEach(button => {
    button.classList.remove("active");
  });
}

/* =========================================
   16. ДАТИ
========================================= */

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

/* =========================================
   17. ПОДІЇ
========================================= */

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

document.getElementById("studentForm")
  .addEventListener("submit", addStudent);

document.getElementById("cancelEdit")
  .addEventListener("click", resetStudentForm);

document.getElementById("backToSubjects")
  .addEventListener("click", event => {
    showPage("subjects", event.currentTarget);
  });

/* =========================================
   18. ЗАСТАВКА
========================================= */

function startIntro() {
  const introScreen = document.getElementById("introScreen");

  if (!introScreen) return;

  const pageContent = document.querySelectorAll(
    "header, nav, main, footer"
  );

  const prefersReducedMotion =
    window.matchMedia("(prefers-reduced-motion: reduce)").matches;

  if (prefersReducedMotion) {
    introScreen.remove();
    return;
  }

  pageContent.forEach(element => {
    element.inert = true;
  });

  setTimeout(() => {
    introScreen.classList.add("introHide");
  }, 3200);

  setTimeout(() => {
    pageContent.forEach(element => {
      element.inert = false;
    });

    introScreen.remove();
  }, 4200);
}

/* =========================================
   19. ЗАПУСК ПРОГРАМИ
========================================= */

async function startApplication() {
  try {
    setupDates();

    createAdminInterface();

    await loadSubjects();

    await checkSession();

    await loadJournal();

    updateAdminInterface();

    if (isAdmin) {
      await migrateLegacyData();
    }

    startIntro();

    loading = false;

    console.log("АКАДЕМІЯ ГУНП: журнал успішно запущено.");

  } catch (error) {
    loading = false;

    console.error("Помилка запуску журналу:", error);

    showMessage(
      "Не вдалося завантажити журнал із Supabase.\n\n" +
      error.message +
      "\n\nДані не були видалені. Перевірте підключення та налаштування."
    );
  }
}

supabase.auth.onAuthStateChange((event, session) => {
  if (event === "SIGNED_OUT") {
    isAdmin = false;
    updateAdminInterface();
  }
});

startApplication();
</script>
