# TarotByMilya
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
  <title>TarotByMilya612</title>
  <!-- мягкий дизайнерский шрифт -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600&family=Inter:wght@300;400&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #faf6f2;  /* нежный теплый фон */
      font-family: 'Inter', sans-serif;
      font-weight: 300;
      color: #3e3a37;
      line-height: 1.5;
      padding: 2rem 1.5rem;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .site-wrapper {
      max-width: 1000px;
      width: 100%;
      background: rgba(255, 255, 255, 0.6);
      backdrop-filter: blur(4px);
      -webkit-backdrop-filter: blur(4px);
      border-radius: 28px;
      padding: 2.2rem 2rem;
      box-shadow: 0 10px 30px -10px rgba(0, 0, 0, 0.05);
      border: 1px solid #f1e4db;
    }

    h1, h2, h3 {
      font-family: 'Cormorant Garamond', serif;
      font-weight: 500;
      letter-spacing: 0.02em;
      color: #4a3f38;
    }

    h1 {
      font-size: 2.8rem;
      margin-bottom: 0.25rem;
      font-weight: 500;
    }

    .subhead {
      font-size: 1.1rem;
      color: #7b6e64;
      margin-bottom: 2rem;
      border-bottom: 1px solid #e5d6cc;
      padding-bottom: 1.2rem;
      font-weight: 300;
    }

    /* навигация — вкладки */
    .nav-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      margin-bottom: 2.5rem;
      border-bottom: 1px solid #e2d3c8;
      padding-bottom: 0.7rem;
    }

    .nav-btn {
      background: transparent;
      border: none;
      padding: 0.7rem 1.8rem;
      font-size: 1.2rem;
      font-family: 'Cormorant Garamond', serif;
      font-weight: 500;
      color: #6e5f55;
      cursor: pointer;
      border-radius: 40px;
      transition: all 0.2s ease;
      letter-spacing: 0.5px;
      backdrop-filter: blur(2px);
    }

    .nav-btn:hover {
      background: #f1e7e1;
      color: #3e2f27;
    }

    .nav-btn.active {
      background: #e6d5ca;
      color: #2f241e;
      box-shadow: inset 0 1px 3px rgba(0,0,0,0.02);
    }

    /* секции-вкладки */
    .tab-pane {
      display: none;
      opacity: 0;
      transition: opacity 0.2s;
    }

    .tab-pane.active {
      display: block;
      opacity: 1;
    }

    /* карточки, общий стиль */
    .card {
      background: rgba(255, 255, 255, 0.7);
      backdrop-filter: blur(2px);
      -webkit-backdrop-filter: blur(2px);
      border-radius: 24px;
      padding: 1.8rem 2rem;
      margin-bottom: 2rem;
      border: 1px solid #f3e6de;
      box-shadow: 0 4px 12px rgba(0,0,0,0.02);
    }

    .days-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 1rem;
      margin: 1.8rem 0 0.5rem;
    }

    .day-card {
      background: #fffbf9;
      border-radius: 20px;
      padding: 1.2rem 0.8rem;
      text-align: center;
      border: 1px solid #ecdcd2;
      box-shadow: 0 2px 6px rgba(0,0,0,0.02);
    }

    .day-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.4rem;
      font-weight: 500;
      margin-bottom: 0.5rem;
    }

    .slot-info {
      font-size: 0.95rem;
      color: #5e534b;
      margin: 0.6rem 0;
    }

    .btn {
      background: #dccfc7;
      border: none;
      padding: 0.6rem 1.4rem;
      border-radius: 40px;
      font-family: 'Inter', sans-serif;
      font-weight: 400;
      font-size: 0.9rem;
      color: #2e2824;
      cursor: pointer;
      transition: 0.15s;
      border: 1px solid #cab9ae;
      box-shadow: 0 2px 4px rgba(0,0,0,0.02);
      text-decoration: none;
      display: inline-block;
    }

    .btn:hover {
      background: #cbb7ab;
      border-color: #b7a396;
    }

    .btn-small {
      padding: 0.4rem 1.2rem;
      font-size: 0.85rem;
    }

    /* отзывы */
    .review-list {
      margin: 1.5rem 0;
    }

    .review-item {
      background: #fffcf9;
      border-radius: 18px;
      padding: 1.2rem 1.5rem;
      margin-bottom: 1rem;
      border-left: 4px solid #dcc2b4;
    }

    .review-name {
      font-weight: 500;
      font-size: 1.1rem;
      margin-bottom: 0.4rem;
      color: #4d3e35;
    }

    .review-text {
      color: #4a3f39;
      font-weight: 300;
    }

    .empty-message {
      color: #9b8a7f;
      font-style: italic;
      padding: 1rem 0;
    }

    /* форма отзыва */
    .form-group {
      margin-bottom: 1.2rem;
    }

    input, textarea {
      width: 100%;
      padding: 0.8rem 1.2rem;
      background: #fffdfb;
      border: 1px solid #e1cfc3;
      border-radius: 30px;
      font-family: 'Inter', sans-serif;
      font-weight: 300;
      font-size: 0.95rem;
      outline: none;
      transition: border 0.2s;
    }

    input:focus, textarea:focus {
      border-color: #b7a094;
    }

    textarea {
      min-height: 100px;
      resize: vertical;
    }

    .contact-links {
      display: flex;
      flex-direction: column;
      gap: 1rem;
      margin: 1.8rem 0;
    }

    .contact-btn {
      background: #e7dbd3;
      padding: 0.9rem 1.8rem;
      border-radius: 48px;
      text-align: center;
      font-size: 1.1rem;
      color: #2f241e;
      text-decoration: none;
      border: 1px solid #d1beb2;
      transition: 0.15s;
      display: inline-block;
      width: fit-content;
      min-width: 220px;
    }

    .contact-btn:hover {
      background: #d6c4b8;
    }

    .donate-info {
      background: #f6eee9;
      padding: 1.3rem 1.8rem;
      border-radius: 20px;
      margin: 1.8rem 0;
      font-size: 1rem;
    }

    .footer-note {
      margin-top: 2rem;
      font-size: 0.85rem;
      color: #92857c;
      text-align: center;
    }

    hr {
      border: none;
      border-top: 1px solid #e2d3c8;
      margin: 1.8rem 0;
    }

    /* диалог (мест нет) */
    .dialog-overlay {
      position: fixed;
      top:0; left:0; width:100%; height:100%;
      background: rgba(30,20,15,0.2);
      backdrop-filter: blur(3px);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 1000;
    }

    .dialog-box {
      background: #fcf7f3;
      padding: 2rem 2.2rem;
      border-radius: 32px;
      max-width: 320px;
      text-align: center;
      box-shadow: 0 25px 40px -10px rgba(40,25,10,0.1);
      border: 1px solid #e5cfc2;
    }

    .dialog-box p {
      margin-bottom: 1.5rem;
      font-size: 1.2rem;
      color: #4f3f36;
    }

    .close-dialog {
      background: #dccfc7;
      border: none;
      padding: 0.6rem 1.8rem;
      border-radius: 40px;
      cursor: pointer;
    }
  </style>
</head>
<body>
<div class="site-wrapper">
  <h1>TarotByMilya612</h1>
  <div class="subhead">Милана · таро более трёх лет · расклады с подробным описанием</div>

  <!-- вкладки -->
  <div class="nav-tabs">
    <button class="nav-btn active" data-tab="home">главная</button>
    <button class="nav-btn" data-tab="booking">запись</button>
    <button class="nav-btn" data-tab="reviews">отзывы</button>
    <button class="nav-btn" data-tab="contacts">контакты</button>
  </div>

  <!-- ГЛАВНАЯ -->
  <div id="home" class="tab-pane active">
    <div class="card">
      <h2 style="margin-bottom: 0.8rem;">Обо мне</h2>
      <p style="margin-bottom: 1rem;">Меня зовут Милана. С таро больше трех лет, каждый расклад стараюсь расписать подробно, с вниманием к контексту.</p>
      <p style="margin-bottom: 1rem;">Всегда открыта вашим рассказам. Не стесняйтесь делиться подробностями в текстовых или голосовых сообщениях.</p>
      <p>Для расклада нужно только ваше имя и, по желанию, фотография.</p>
    </div>
    <div class="card">
      <h2 style="margin-bottom: 0.8rem;">Как проходит работа</h2>
      <p>Сейчас расклады делаю бесплатно, но только по записи, чтобы не перегружать себя. В день беру не более пяти раскладов. Запись открыта на неделю вперёд, счётчик обновляется каждый понедельник.</p>
      <p style="margin-top: 1rem;">Для записи перейдите во вкладку «запись» и выберите день. Если слоты заняты, появится уведомление. Связь через Telegram.</p>
    </div>
  </div>

  <!-- ЗАПИСЬ -->
  <div id="booking" class="tab-pane">
    <div class="card">
      <h2 style="margin-bottom: 0.2rem;">Расписание на неделю</h2>
      <p style="margin-bottom: 1.5rem; color: #6b5d54;">Пять раскладов в день. Счётчик обнуляется каждый понедельник.</p>
      
      <div class="days-grid" id="daysContainer">
        <!-- понедельник - воскресенье динамически (скрываются прошедшие) -->
      </div>
      <p style="margin-top: 1.2rem; font-size: 0.9rem; color: #7b6a5f;">Нажав «записаться», вы перейдёте в Telegram для согласования времени.</p>
    </div>
    <div class="card" style="background: #f9f0ea;">
      <p style="font-style: italic;">«Я всегда рада узнать вашу историю. Голосовые сообщения приветствуются. Для расклада — имя и фото по желанию.»</p>
    </div>
  </div>

  <!-- ОТЗЫВЫ -->
  <div id="reviews" class="tab-pane">
    <div class="card">
      <h2 style="margin-bottom: 1.5rem;">Отзывы</h2>
      <div id="reviewsList" class="review-list">
        <div class="empty-message" id="emptyReviewsMsg">Упс, отзывов пока нет!</div>
      </div>

      <hr>
      <h3 style="margin-bottom: 1.2rem;">Оставить отзыв</h3>
      <form id="reviewForm">
        <div class="form-group">
          <input type="text" id="reviewName" placeholder="Ваше имя" required>
        </div>
        <div class="form-group">
          <textarea id="reviewText" placeholder="Текст отзыва" required></textarea>
        </div>
        <button type="submit" class="btn" style="padding:0.8rem 2.2rem;">Отправить отзыв</button>
      </form>
    </div>
  </div>

  <!-- КОНТАКТЫ -->
  <div id="contacts" class="tab-pane">
    <div class="card">
      <h2 style="margin-bottom: 1.2rem;">Связь со мной</h2>
      <div class="contact-links">
        <a href="https://t.me/m/V44vjRTYYTQ6" target="_blank" class="contact-btn">Telegram</a>
        <a href="mailto:Mguskv@gmail.com" class="contact-btn">Mguskv@gmail.com</a>
      </div>
      <p style="margin: 0.5rem 0 1.5rem;">Для записи и любых вопросов пишите в Telegram.</p>
      
      <h3 style="margin-top: 1rem;">Поддержка (донаты)</h3>
      <div class="donate-info">
        <p style="font-weight: 400;">Т-Банк (Тинькофф)</p>
        <p style="font-size: 1.3rem; font-family: monospace; letter-spacing: 1px;">2200 7019 2698 2411</p>
        <p>Получатель: Милана</p>
      </div>
      <p style="color:#655a52;">Благодарю за доверие.</p>
    </div>
  </div>
  
  <div class="footer-note">
    TarotByMilya612
  </div>
</div>

<!-- диалог "мест нет" -->
<div class="dialog-overlay" id="noSlotsDialog">
  <div class="dialog-box">
    <p>упс, мест нет!</p>
    <button class="close-dialog" id="closeDialogBtn">понятно</button>
  </div>
</div>

<script>
  (function() {
    "use strict";

    // ---------- НАСТРОЙКИ НЕДЕЛИ ----------
    const DAYS = ['Понедельник', 'Вторник', 'Среда', 'Четверг', 'Пятница', 'Суббота', 'Воскресенье'];
    const MAX_SLOTS = 5;

    const STORAGE_KEY = 'tarotBookingCounters';
    const REVIEWS_KEY = 'tarotReviewsMilya';

    // ---------- РАБОТА С ДАТАМИ ----------
    function getMondayDate() {
      const now = new Date();
      const day = now.getDay(); // 0 вс, 1 пн ...
      const diff = (day === 0 ? 6 : day - 1);
      const monday = new Date(now);
      monday.setDate(now.getDate() - diff);
      monday.setHours(0,0,0,0);
      return monday;
    }

    function getWeekKey() {
      const monday = getMondayDate();
      return `week-${monday.getFullYear()}-${monday.getMonth()+1}-${monday.getDate()}`;
    }

    // получаем индекс текущего дня (0 = пн, 6 = вс)
    function getTodayIndex() {
      const now = new Date();
      let day = now.getDay(); // 0 вс -> 6
      return day === 0 ? 6 : day - 1;
    }

    function loadCounters() {
      const currentWeek = getWeekKey();
      const saved = localStorage.getItem(STORAGE_KEY);
      let counters = Array(7).fill(0);
      
      if (saved) {
        try {
          const parsed = JSON.parse(saved);
          if (parsed.week === currentWeek) {
            counters = parsed.counters || Array(7).fill(0);
          } else {
            counters = Array(7).fill(0);
          }
        } catch (e) {
          counters = Array(7).fill(0);
        }
      }
      return { week: currentWeek, counters };
    }

    function saveCounters(countersArray) {
      const week = getWeekKey();
      const data = { week, counters: countersArray };
      localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    }

    // отрисовка дней — теперь показываем только начиная с сегодня
    function renderDays() {
      const container = document.getElementById('daysContainer');
      if (!container) return;
      const { counters } = loadCounters();
      const todayIndex = getTodayIndex();
      
      let html = '';
      for (let i = 0; i < DAYS.length; i++) {
        // скрываем прошедшие дни (i < todayIndex)
        if (i < todayIndex) continue;
        
        const day = DAYS[i];
        const booked = counters[i] || 0;
        const isFull = (booked >= MAX_SLOTS);
        
        html += `
          <div class="day-card">
            <div class="day-name">${day}</div>
            <div class="slot-info">Записи ${booked}/${MAX_SLOTS}</div>
            <button class="btn btn-small book-btn" data-day-index="${i}" ${isFull ? 'disabled style="opacity:0.5;"' : ''}>
              Записаться на расклад
            </button>
          </div>
        `;
      }
      
      // если после фильтрации ничего нет (например, воскресенье вечер)
      if (html === '') {
        html = '<p style="grid-column:1/-1; text-align:center; padding:1.5rem; color:#7f6e63;">На этой неделе свободных дней не осталось. Новые слоты появятся в понедельник.</p>';
      }
      
      container.innerHTML = html;
      
      document.querySelectorAll('.book-btn').forEach(btn => {
        btn.addEventListener('click', function(e) {
          const dayIndex = parseInt(this.dataset.dayIndex);
          handleBooking(dayIndex);
        });
      });
    }

    function handleBooking(dayIndex) {
      const { counters } = loadCounters();
      const currentBooked = counters[dayIndex] || 0;
      
      if (currentBooked >= MAX_SLOTS) {
        showNoSlotsDialog();
        return;
      }
      
      counters[dayIndex] = currentBooked + 1;
      saveCounters(counters);
      renderDays();
      window.open('https://t.me/m/V44vjRTYYTQ6', '_blank');
    }

    function showNoSlotsDialog() {
      const overlay = document.getElementById('noSlotsDialog');
      if (overlay) overlay.style.display = 'flex';
    }

    // ---------- ОТЗЫВЫ ----------
    function loadReviews() {
      const saved = localStorage.getItem(REVIEWS_KEY);
      if (saved) {
        try {
          return JSON.parse(saved);
        } catch (e) {
          return [];
        }
      }
      return [];
    }

    function saveReviews(reviews) {
      localStorage.setItem(REVIEWS_KEY, JSON.stringify(reviews));
    }

    function renderReviews() {
      const container = document.getElementById('reviewsList');
      const reviews = loadReviews();
      
      if (!container) return;
      
      if (reviews.length === 0) {
        container.innerHTML = '<div class="empty-message" id="emptyReviewsMsg">Упс, отзывов пока нет!</div>';
        return;
      }
      
      let html = '';
      reviews.forEach(r => {
        html += `
          <div class="review-item">
            <div class="review-name">${escapeHTML(r.name) || 'Аноним'}</div>
            <div class="review-text">${escapeHTML(r.text)}</div>
          </div>
        `;
      });
      container.innerHTML = html;
    }

    function escapeHTML(str) {
      return String(str).replace(/[&<>"]/g, function(c) {
        if (c === '&') return '&amp;';
        if (c === '<') return '&lt;';
        if (c === '>') return '&gt;';
        if (c === '"') return '&quot;';
        return c;
      });
    }

    function initReviewForm() {
      const form = document.getElementById('reviewForm');
      if (!form) return;
      
      form.addEventListener('submit', function(e) {
        e.preventDefault();
        const nameInput = document.getElementById('reviewName');
        const textInput = document.getElementById('reviewText');
        const name = nameInput.value.trim();
        const text = textInput.value.trim();
        
        if (!name || !text) return;
        
        const reviews = loadReviews();
        reviews.push({ name, text });
        saveReviews(reviews);
        
        nameInput.value = '';
        textInput.value = '';
        renderReviews();
      });
    }

    // ---------- ВКЛАДКИ ----------
    function initTabs() {
      const navBtns = document.querySelectorAll('.nav-btn');
      const panes = {
        home: document.getElementById('home'),
        booking: document.getElementById('booking'),
        reviews: document.getElementById('reviews'),
        contacts: document.getElementById('contacts')
      };
      
      function activateTab(tabId) {
        navBtns.forEach(btn => {
          btn.classList.toggle('active', btn.dataset.tab === tabId);
        });
        
        Object.keys(panes).forEach(id => {
          const pane = panes[id];
          if (pane) pane.classList.toggle('active', id === tabId);
        });
        
        if (tabId === 'booking') renderDays();
        if (tabId === 'reviews') renderReviews();
      }
      
      navBtns.forEach(btn => {
        btn.addEventListener('click', () => {
          const tab = btn.dataset.tab;
          if (tab) activateTab(tab);
        });
      });
      
      activateTab('home');
    }

    function initDialog() {
      const overlay = document.getElementById('noSlotsDialog');
      const closeBtn = document.getElementById('closeDialogBtn');
      if (overlay && closeBtn) {
        closeBtn.addEventListener('click', () => overlay.style.display = 'none');
        overlay.addEventListener('click', (e) => {
          if (e.target === overlay) overlay.style.display = 'none';
        });
      }
    }

    function initialSetup() {
      const { counters } = loadCounters();
      saveCounters(counters);
      renderDays();
      renderReviews();
    }

    window.addEventListener('DOMContentLoaded', () => {
      initialSetup();
      initTabs();
      initReviewForm();
      initDialog();
    });
  })();
</script>
</body>
</html>
