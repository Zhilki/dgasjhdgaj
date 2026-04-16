<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Edit Levels — Онлайн-курс по монтажу</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500&family=Bebas+Neue&display=swap" rel="stylesheet" />
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    :root {
      --burgundy: #6B1A2A;
      --burgundy-dark: #4A1018;
      --burgundy-light: #8B2A3E;
      --gold: #C9A84C;
      --gold-light: #E8C97A;
      --cream: #F5EDD8;
      --cream-dark: #E8D9B8;
      --black: #0D0A08;
      --white: #FAFAF8;
    }

    body { background: var(--cream); font-family: 'DM Sans', sans-serif; color: var(--black); overflow-x: hidden; }

    /* ── HERO ── */
    .hero {
      background: var(--burgundy-dark);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 3rem 2rem 4rem;
      position: relative;
      overflow: hidden;
    }

    .hero::before {
      content: '';
      position: absolute;
      inset: 0;
      background: repeating-linear-gradient(
        45deg,
        transparent,
        transparent 40px,
        rgba(201,168,76,0.04) 40px,
        rgba(201,168,76,0.04) 41px
      );
    }

    .hero-badge {
      display: inline-block;
      background: var(--gold);
      color: var(--burgundy-dark);
      font-family: 'Bebas Neue', sans-serif;
      font-size: 13px;
      letter-spacing: 3px;
      padding: 6px 20px;
      border-radius: 2px;
      margin-bottom: 2rem;
    }

    .hero-avatar {
      width: 160px;
      height: 200px;
      border-radius: 12px;
      border: 3px solid var(--gold);
      object-fit: cover;
      margin-bottom: 2.5rem;
      position: relative;
      z-index: 1;
    }

    .hero-title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(4rem, 12vw, 7rem);
      color: var(--white);
      letter-spacing: 4px;
      line-height: 0.9;
      position: relative;
      z-index: 1;
    }

    .hero-title span {
      color: var(--gold);
      display: block;
    }

    .hero-subtitle {
      color: rgba(245,237,216,0.7);
      font-size: 15px;
      font-weight: 300;
      max-width: 420px;
      line-height: 1.8;
      margin-top: 1.5rem;
      position: relative;
      z-index: 1;
    }

    .hero-cta {
      margin-top: 2.5rem;
      display: inline-flex;
      align-items: center;
      gap: 12px;
      background: var(--gold);
      color: var(--burgundy-dark);
      font-family: 'Bebas Neue', sans-serif;
      font-size: 18px;
      letter-spacing: 3px;
      padding: 14px 40px;
      border-radius: 3px;
      cursor: pointer;
      border: none;
      position: relative;
      z-index: 1;
      transition: transform 0.15s, background 0.15s;
      text-decoration: none;
    }

    .hero-cta:hover { background: var(--gold-light); transform: scale(1.03); }

    .play-icon {
      width: 0; height: 0;
      border-style: solid;
      border-width: 7px 0 7px 14px;
      border-color: transparent transparent transparent var(--burgundy-dark);
      flex-shrink: 0;
    }

    /* ── SECTIONS ── */
    .section-label {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 11px;
      letter-spacing: 4px;
      color: var(--gold);
      margin-bottom: 0.75rem;
    }

    .section-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(1.8rem, 5vw, 2.8rem);
      color: var(--burgundy-dark);
      line-height: 1.15;
      margin-bottom: 1.5rem;
    }

    /* ── GOAL ── */
    .goal-section {
      background: var(--white);
      padding: 5rem 2rem;
      text-align: center;
    }

    .goal-path {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 0;
      margin: 2.5rem auto;
      max-width: 600px;
      flex-wrap: wrap;
      gap: 12px;
    }

    .player-chip {
      background: var(--cream);
      border: 2px solid var(--cream-dark);
      color: var(--black);
      font-size: 13px;
      font-weight: 400;
      padding: 10px 18px;
      border-radius: 40px;
    }

    .player-chip.active {
      background: var(--burgundy-dark);
      border-color: var(--burgundy-dark);
      color: var(--white);
      font-weight: 500;
    }

    .arrow-connector {
      width: 40px;
      height: 2px;
      background: var(--gold);
      flex-shrink: 0;
      position: relative;
    }

    .arrow-connector::after {
      content: '';
      position: absolute;
      right: -1px;
      top: 50%;
      transform: translateY(-50%);
      width: 0; height: 0;
      border-style: solid;
      border-width: 4px 0 4px 8px;
      border-color: transparent transparent transparent var(--gold);
    }

    .goal-text {
      font-size: 15px;
      color: rgba(13,10,8,0.6);
      max-width: 480px;
      margin: 0 auto;
      line-height: 1.8;
    }

    /* ── LEVELS ── */
    .levels-section {
      background: var(--cream);
      padding: 5rem 1.5rem;
    }

    .levels-header { text-align: center; margin-bottom: 3rem; }

    .levels-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1rem;
      max-width: 900px;
      margin: 0 auto;
    }

    .level-card {
      background: var(--white);
      border: 1px solid var(--cream-dark);
      border-radius: 8px;
      padding: 1.5rem;
      display: flex;
      align-items: flex-start;
      gap: 1rem;
      transition: transform 0.15s;
    }

    .level-card:hover { transform: translateY(-2px); }

    .level-card.final {
      background: var(--burgundy-dark);
      border-color: var(--burgundy-dark);
      grid-column: 1 / -1;
    }

    .level-badge {
      flex-shrink: 0;
      width: 48px;
      height: 48px;
      border-radius: 50%;
      background: var(--cream);
      border: 2px solid var(--cream-dark);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Bebas Neue', sans-serif;
      font-size: 15px;
      color: var(--burgundy-dark);
      letter-spacing: 1px;
    }

    .level-card.final .level-badge {
      background: var(--gold);
      border-color: var(--gold);
      font-size: 22px;
    }

    .level-name {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 18px;
      letter-spacing: 2px;
      color: var(--burgundy-dark);
      margin-bottom: 4px;
    }

    .level-card.final .level-name { color: var(--gold); font-size: 22px; }

    .level-desc {
      font-size: 13px;
      color: rgba(13,10,8,0.5);
      font-weight: 300;
    }

    .level-card.final .level-desc { color: rgba(245,237,216,0.6); }

    .stars { display: flex; gap: 3px; margin-bottom: 8px; }
    .star {
      width: 10px; height: 10px;
      background: var(--gold);
      clip-path: polygon(50% 0%,61% 35%,98% 35%,68% 57%,79% 91%,50% 70%,21% 91%,32% 57%,2% 35%,39% 35%);
    }
    .star.empty { background: var(--cream-dark); }

    .bonus-bar {
      max-width: 900px;
      margin: 1rem auto 0;
      background: rgba(201,168,76,0.1);
      border: 1px dashed var(--gold);
      border-radius: 6px;
      padding: 1rem 1.5rem;
      display: flex;
      align-items: center;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .bonus-tag {
      background: var(--gold);
      color: var(--burgundy-dark);
      font-family: 'Bebas Neue', sans-serif;
      font-size: 11px;
      letter-spacing: 2px;
      padding: 4px 10px;
      border-radius: 2px;
      flex-shrink: 0;
    }

    .bonus-text { font-size: 13px; color: var(--burgundy-dark); }

    /* ── PRICING ── */
    .pricing-section {
      background: var(--burgundy-dark);
      padding: 5rem 2rem;
      text-align: center;
    }

    .pricing-section .section-title { color: var(--white); }

    .pricing-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.25rem;
      max-width: 700px;
      margin: 2.5rem auto 0;
    }

    .pricing-card {
      background: rgba(245,237,216,0.06);
      border: 1px solid rgba(201,168,76,0.25);
      border-radius: 10px;
      padding: 2rem 1.75rem;
      text-align: left;
    }

    .pricing-card.featured {
      background: var(--cream);
      border-color: var(--gold);
    }

    .pricing-tier {
      font-family: 'Bebas Neue', sans-serif;
      font-size: 22px;
      letter-spacing: 3px;
      color: var(--gold);
      margin-bottom: 1.25rem;
    }

    .pricing-card.featured .pricing-tier { color: var(--burgundy-dark); }

    .pricing-price {
      font-family: 'Playfair Display', serif;
      font-size: 2.2rem;
      font-weight: 700;
      color: var(--white);
      margin: 1.25rem 0 1rem;
    }

    .pricing-card.featured .pricing-price { color: var(--burgundy-dark); }

    .pricing-currency {
      font-size: 1rem;
      opacity: 0.55;
      font-family: 'DM Sans', sans-serif;
      font-weight: 300;
    }

    .features-list { list-style: none; margin-bottom: 1.75rem; }

    .features-list li {
      font-size: 13.5px;
      font-weight: 300;
      color: rgba(245,237,216,0.75);
      padding: 7px 0;
      border-bottom: 1px solid rgba(245,237,216,0.08);
      display: flex;
      align-items: flex-start;
      gap: 8px;
    }

    .pricing-card.featured .features-list li {
      color: rgba(13,10,8,0.7);
      border-bottom-color: rgba(13,10,8,0.08);
    }

    .check {
      width: 14px; height: 14px;
      flex-shrink: 0;
      margin-top: 2px;
      border-radius: 50%;
      background: var(--gold);
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .check::after {
      content: '';
      width: 5px; height: 3px;
      border-left: 1.5px solid var(--burgundy-dark);
      border-bottom: 1.5px solid var(--burgundy-dark);
      transform: rotate(-45deg) translateY(-1px);
    }

    .buy-btn {
      width: 100%;
      padding: 13px;
      background: transparent;
      border: 1.5px solid rgba(201,168,76,0.5);
      color: var(--gold);
      font-family: 'Bebas Neue', sans-serif;
      font-size: 16px;
      letter-spacing: 3px;
      border-radius: 4px;
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s;
      text-decoration: none;
      display: block;
      text-align: center;
    }

    .buy-btn:hover { background: rgba(201,168,76,0.15); border-color: var(--gold); }

    .pricing-card.featured .buy-btn {
      background: var(--burgundy-dark);
      border-color: var(--burgundy-dark);
      color: var(--gold);
    }

    .pricing-card.featured .buy-btn:hover { background: var(--burgundy-light); }

    /* ── FOOTER ── */
    footer {
      background: var(--black);
      padding: 2.5rem 2rem;
      text-align: center;
      font-size: 13px;
      color: rgba(245,237,216,0.35);
    }

    footer strong {
      display: block;
      font-family: 'Bebas Neue', sans-serif;
      font-size: 18px;
      letter-spacing: 3px;
      color: var(--gold);
      margin-bottom: 6px;
    }

    /* ── SCROLL REVEAL ── */
    .reveal { opacity: 0; transform: translateY(24px); transition: opacity 0.55s ease, transform 0.55s ease; }
    .revealed { opacity: 1; transform: none; }

    /* ── RESPONSIVE ── */
    @media (max-width: 480px) {
      .arrow-connector { display: none; }
      .goal-path { flex-direction: column; align-items: center; gap: 8px; }
    }
  </style>
</head>
<body>

  <!-- ═══ HERO ═══ -->
  <img src="https://drive.google.com/file/d/17TZpY8f2LVfcr9dMaQam4IPRB-3dw1ro/view?usp=sharing">
  <!-- EDIT: Измени текст кнопки, заголовок, подзаголовок по желанию -->
  <section class="hero">
    <div class="hero-badge">ONLINE COURSE · МОНТАЖ</div>
    <img
      class="hero-avatar"
      src="avatar.webp"
      alt="Instructor"
      onerror="this.style.display='none'"
    />
    <h1 class="hero-title">EDIT<span>LEVELS</span></h1>
    <p class="hero-subtitle">
      Онлайн-курс по монтажу в формате игры, где каждый уровень прокачивает твой навык — от базы до видео, за которые платят
    </p>
    <!-- EDIT: Замени # на свою ссылку на оплату или Telegram -->
    <a class="hero-cta" href="#pricing">
      <div class="play-icon"></div>
      START GAME
    </a>
  </section>

  <!-- ═══ GOAL ═══ -->
  <!-- EDIT: Измени текст чипов и описания -->
  <section class="goal-section reveal">
    <p class="section-label">ТВОЙ ПУТЬ</p>
    <h2 class="section-title">Цель курса</h2>
    <div class="goal-path">
      <div class="player-chip">начинающий игрок</div>
      <div class="arrow-connector"></div>
      <div class="player-chip active">уверенный мастер монтажа</div>
    </div>
    <p class="goal-text">
      Монтируй быстро, креативно и зарабатывай на этом.<br/>
      Каждый level — новый шаг в игре, где ты прокачиваешь свои скиллы.
    </p>
  </section>

  <!-- ═══ LEVELS ═══ -->
  <!-- EDIT: Измени названия и описания уровней; добавляй/убирай .level-card блоки -->
  <section class="levels-section reveal">
    <div class="levels-header">
      <p class="section-label">ПРОГРАММА</p>
      <h2 class="section-title">Карта уровней</h2>
    </div>

    <div class="levels-grid">

      <div class="level-card">
        <div class="level-badge">L1</div>
        <div>
          <div class="stars">
            <div class="star"></div><div class="star empty"></div><div class="star empty"></div>
          </div>
          <div class="level-name">БАЗА</div>
          <div class="level-desc">Войти в монтаж — первый старт</div>
        </div>
      </div>

      <div class="level-card">
        <div class="level-badge">L2</div>
        <div>
          <div class="stars">
            <div class="star"></div><div class="star"></div><div class="star empty"></div>
          </div>
          <div class="level-name">ЧИСТЫЙ МОНТАЖ</div>
          <div class="level-desc">Техника и точность</div>
        </div>
      </div>

      <div class="level-card">
        <div class="level-badge">L3</div>
        <div>
          <div class="stars">
            <div class="star"></div><div class="star"></div><div class="star"></div>
          </div>
          <div class="level-name">ДИНАМИКА</div>
          <div class="level-desc">Ритм и движение в видео</div>
        </div>
      </div>

      <div class="level-card">
        <div class="level-badge">L4</div>
        <div>
          <div class="stars">
            <div class="star"></div><div class="star"></div><div class="star"></div>
          </div>
          <div class="level-name">СТИЛЬ</div>
          <div class="level-desc">Визуальный почерк и эстетика</div>
        </div>
      </div>

      <div class="level-card">
        <div class="level-badge">L5</div>
        <div>
          <div class="stars">
            <div class="star"></div><div class="star"></div><div class="star"></div>
          </div>
          <div class="level-name">НЕЙРОСЕТЬ</div>
          <div class="level-desc">AI-инструменты в монтаже</div>
        </div>
      </div>

      <div class="level-card final">
        <div class="level-badge">👑</div>
        <div>
          <div class="level-name">FINAL LEVEL</div>
          <div class="level-desc">Финальный уровень — собери всё воедино</div>
        </div>
      </div>

    </div>

    <div class="bonus-bar">
      <div class="bonus-tag">БОНУС</div>
      <div class="bonus-text">Бонусная неделя (Стандарт) — «Как зарабатывать на монтаже»</div>
    </div>
  </section>

  <!-- ═══ PRICING ═══ -->
  <!-- EDIT: Измени цены, список фич, ссылки на кнопках -->
  <section class="pricing-section reveal" id="pricing">
    <p class="section-label" style="color:var(--gold-light)">ТАРИФЫ</p>
    <h2 class="section-title">Выбери свой уровень</h2>

    <div class="pricing-grid">

      <div class="pricing-card">
        <div class="pricing-tier">💫 ИНДИВИДУАЛЬНЫЙ</div>
        <ul class="features-list">
          <li><div class="check"></div>Доступ ко всем урокам навсегда</li>
          <li><div class="check"></div>Чат с готовыми материалами</li>
          <li><div class="check"></div>Обратная связь лично от меня</li>
          <li><div class="check"></div>Проверка домашних заданий</li>
        </ul>
        <div class="pricing-price">50 000 <span class="pricing-currency">₸</span></div>
        <!-- EDIT: Замени # на ссылку оплаты -->
        <a class="buy-btn" href="#">ВЫБРАТЬ ТАРИФ</a>
      </div>

      <div class="pricing-card featured">
        <div class="pricing-tier">🛰️ СТАНДАРТ</div>
        <ul class="features-list">
          <li><div class="check"></div>Доступ ко всем урокам навсегда</li>
          <li><div class="check"></div>Чат с готовыми материалами</li>
          <li><div class="check"></div>Доступ к бонусной неделе</li>
          <li><div class="check"></div>Проверка домашних заданий</li>
          <li><div class="check"></div>Зум разборы</li>
          <li><div class="check"></div>Помощь с первым заказом</li>
        </ul>
        <div class="pricing-price">80 000 <span class="pricing-currency">₸</span></div>
        <!-- EDIT: Замени # на ссылку оплаты -->
        <a class="buy-btn" href="#">ВЫБРАТЬ ТАРИФ</a>
      </div>

    </div>
  </section>

  <!-- ═══ FOOTER ═══ -->
  <footer>
    <strong>EDIT LEVELS</strong>
    <span>Онлайн-курс по монтажу · 2025</span>
  </footer>

  <script>
    const obs = new IntersectionObserver((entries) => {
      entries.forEach(e => {
        if (e.isIntersecting) {
          e.target.classList.add('revealed');
          obs.unobserve(e.target);
        }
      });
    }, { threshold: 0.08 });
    document.querySelectorAll('.reveal').forEach(el => obs.observe(el));
  </script>
</body>
</html>
