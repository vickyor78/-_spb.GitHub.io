<!DOCTYPE html>  
<html lang="ru">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">  
  <title>Ремонт телефонов и техники в СПб | Скупка устройств</title>  
  <!-- Подключение шрифта Montserrat для современного вида -->  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800&display=swap" rel="stylesheet">  
  <style>  
    * {  
      margin: 0;  
      padding: 0;  
      box-sizing: border-box;  
    }  
  
    body {  
      font-family: 'Montserrat', sans-serif;  
      background-color: #0d1117;  
      color: #e6edf3;  
      line-height: 1.5;  
      -webkit-font-smoothing: antialiased;  
    }  
  
    .container {  
      max-width: 1100px;  
      margin: 0 auto;  
      padding: 0 20px;  
    }  
  
    /* Шапка */  
    header {  
      background-color: #161b22;  
      border-bottom: 1px solid #30363d;  
      padding: 20px 0;  
      position: sticky;  
      top: 0;  
      z-index: 10;  
      backdrop-filter: blur(10px);  
      background-color: rgba(22, 27, 34, 0.9);  
    }  
  
    .header-inner {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      flex-wrap: wrap;  
      gap: 15px;  
    }  
  
    .logo {  
      font-size: 1.8rem;  
      font-weight: 700;  
      letter-spacing: 1px;  
      color: #ffffff;  
    }  
    .logo span {  
      color: #58a6ff;  
    }  
  
    .phone-header {  
      font-size: 1.4rem;  
      font-weight: 600;  
      color: #58a6ff;  
      text-decoration: none;  
      border-bottom: 1px dashed #58a6ff;  
      transition: opacity 0.2s;  
    }  
    .phone-header:hover {  
      opacity: 0.8;  
    }  
  
    /* Герой блок */  
    .hero {  
      padding: 60px 0 50px;  
      text-align: center;  
      background: radial-gradient(ellipse at 20% 50%, #1a2332 0%, #0d1117 70%);  
    }  
  
    .hero h1 {  
      font-size: 2.8rem;  
      font-weight: 800;  
      margin-bottom: 20px;  
      line-height: 1.2;  
      background: linear-gradient(to right, #ffffff, #a0c0f0);  
      -webkit-background-clip: text;  
      -webkit-text-fill-color: transparent;  
      background-clip: text;  
    }  
  
    .hero p {  
      font-size: 1.2rem;  
      color: #8b949e;  
      max-width: 700px;  
      margin: 0 auto 30px;  
    }  
  
    .hero-buttons {  
      display: flex;  
      justify-content: center;  
      gap: 20px;  
      flex-wrap: wrap;  
    }  
  
    .btn {  
      display: inline-block;  
      padding: 14px 32px;  
      border-radius: 8px;  
      font-weight: 600;  
      font-size: 1.1rem;  
      text-decoration: none;  
      transition: all 0.25s;  
      border: 2px solid transparent;  
      cursor: pointer;  
    }  
  
    .btn-primary {  
      background-color: #238636;  
      color: white;  
      border-color: #238636;  
      box-shadow: 0 4px 14px rgba(35, 134, 54, 0.4);  
    }  
    .btn-primary:hover {  
      background-color: #2ea043;  
      border-color: #2ea043;  
    }  
  
    .btn-outline {  
      background-color: transparent;  
      color: #58a6ff;  
      border-color: #58a6ff;  
    }  
    .btn-outline:hover {  
      background-color: rgba(88, 166, 255, 0.1);  
    }  
  
    /* Секции */  
    section {  
      padding: 70px 0;  
    }  
  
    .section-title {  
      font-size: 2rem;  
      font-weight: 700;  
      margin-bottom: 15px;  
      position: relative;  
      display: inline-block;  
    }  
    .section-title::after {  
      content: '';  
      position: absolute;  
      bottom: -8px;  
      left: 0;  
      width: 60px;  
      height: 4px;  
      background-color: #58a6ff;  
      border-radius: 2px;  
    }  
  
    .services-grid {  
      display: grid;  
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));  
      gap: 25px;  
      margin-top: 40px;  
    }  
  
    .service-card {  
      background-color: #161b22;  
      border: 1px solid #30363d;  
      border-radius: 12px;  
      padding: 30px 20px;  
      text-align: center;  
      transition: transform 0.2s, border-color 0.2s;  
    }  
    .service-card:hover {  
      transform: translateY(-5px);  
      border-color: #58a6ff;  
    }  
  
    .service-icon {  
      font-size: 2.5rem;  
      margin-bottom: 15px;  
    }  
  
    .service-card h3 {  
      font-size: 1.2rem;  
      margin-bottom: 8px;  
      color: #f0f6fc;  
    }  
  
    .service-card p {  
      font-size: 0.9rem;  
      color: #8b949e;  
    }  
  
    .buyback-block {  
      background: linear-gradient(135deg, #1b2431, #0f1722);  
      border: 1px solid #30363d;  
      border-radius: 16px;  
      padding: 40px;  
      margin-top: 30px;  
      display: flex;  
      flex-wrap: wrap;  
      align-items: center;  
      justify-content: space-between;  
      gap: 30px;  
    }  
  
    .buyback-text h3 {  
      font-size: 1.8rem;  
      font-weight: 700;  
      margin-bottom: 10px;  
      color: #fff;  
    }  
    .buyback-text p {  
      color: #b0b8c4;  
      font-size: 1.1rem;  
    }  
  
    .contact-block {  
      background-color: #161b22;  
      border: 1px solid #30363d;  
      border-radius: 16px;  
      padding: 40px;  
      text-align: center;  
      margin-top: 20px;  
    }  
  
    .big-phone {  
      font-size: 2.5rem;  
      font-weight: 800;  
      color: #58a6ff;  
      text-decoration: none;  
      display: block;  
      margin: 15px 0;  
      letter-spacing: 1px;  
    }  
    .big-phone:hover {  
      text-decoration: underline;  
    }  
  
    .address {  
      color: #8b949e;  
      font-size: 1.2rem;  
      margin: 10px 0;  
    }  
  
    footer {  
      text-align: center;  
      padding: 30px 0;  
      border-top: 1px solid #30363d;  
      color: #484f58;  
      font-size: 0.9rem;  
    }  
  
    @media (max-width: 600px) {  
      .hero h1 {  
        font-size: 2rem;  
      }  
      .big-phone {  
        font-size: 1.8rem;  
      }  
      .buyback-block {  
        flex-direction: column;  
        text-align: center;  
      }  
      .header-inner {  
        flex-direction: column;  
        text-align: center;  
      }  
    }  
  </style>  
</head>  
<body>  
  <header>  
    <div class="container header-inner">  
      <div class="logo">📱 <span>Mobi</span>Мастер</div>  
      <a href="tel:+79119187446" class="phone-header">📞 8 (911) 918-74-46</a>  
    </div>  
  </header>  
  
  <section class="hero">  
    <div class="container">  
      <h1>Ремонт телефонов и любой техники в Санкт-Петербурге</h1>  
      <p>Возвращаем устройства к жизни быстро и качественно. Работаем с телефонами, планшетами, ноутбуками и другой электроникой. Также скупаем технику дорого.</p>  
      <div class="hero-buttons">  
        <a href="#contact" class="btn btn-primary">Оставить заявку</a>  
        <a href="tel:+79119187446" class="btn btn-outline">Позвонить сейчас</a>  
      </div>  
    </div>  
  </section>  
  
  <section id="services">  
    <div class="container">  
      <h2 class="section-title">Что мы чиним</h2>  
      <p style="color: #8b949e; margin-top: 20px;">Занимаемся любым ремонтом любой техники. Вот основные направления:</p>  
      <div class="services-grid">  
        <div class="service-card">  
          <div class="service-icon">📱</div>  
          <h3>Телефоны</h3>  
          <p>Замена экрана, аккумулятора, динамиков, микрофонов, чистка после воды.</p>  
        </div>  
        <div class="service-card">  
          <div class="service-icon">💻</div>  
          <h3>Ноутбуки</h3>  
          <p>Чистка, замена матрицы, клавиатуры, термопасты, апгрейд компонентов.</p>  
        </div>  
        <div class="service-card">  
          <div class="service-icon">⌚</div>  
          <h3>Смарт-часы</h3>  
          <p>Ремонт дисплея, замена аккумулятора, восстановление после ударов.</p>  
        </div>  
        <div class="service-card">  
          <div class="service-icon">🎧</div>  
          <h3>Аудиотехника</h3>  
          <p>Наушники, колонки, саундбары — пайка разъёмов, замена динамиков.</p>  
        </div>  
        <div class="service-card">  
          <div class="service-icon">🎮</div>  
          <h3>Игровые приставки</h3>  
          <p>Ремонт PlayStation, Xbox, Nintendo Switch, замена стиков и чипов.</p>  
        </div>  
        <div class="service-card">  
          <div class="service-icon">🖨️</div>  
          <h3>Периферия</h3>  
          <p>Принтеры, МФУ, мониторы, клавиатуры — диагностика и восстановление.</p>  
        </div>  
      </div>  
    </div>  
  </section>  
  
  <section id="buyback">  
    <div class="container">  
      <h2 class="section-title">Скупка техники</h2>  
      <div class="buyback-block">  
        <div class="buyback-text">  
          <h3>💰 Выкупим вашу технику</h3>  
          <p>Скупаем телефоны, планшеты, ноутбуки и другую электронику в любом состоянии. Быстрая оценка и выплата сразу на месте. Привозите или вызывайте курьера.</p>  
        </div>  
        <a href="tel:+79119187446" class="btn btn-primary" style="white-space: nowrap;">Оценить по телефону</a>  
      </div>  
    </div>  
  </section>  
  
  <section id="contact">  
    <div class="container">  
      <h2 class="section-title">Контакты</h2>  
      <div class="contact-block">  
        <p style="font-size: 1.3rem; color: #c9d1d9;">Санкт-Петербург, работаем по всему городу</p>  
        <a href="tel:+79119187446" class="big-phone">8 (911) 918-74-46</a>  
        <p class="address">📍 Центральный район, ул. Примерная, д. 10 (уточняйте по звонку)</p>  
        <p style="margin-top: 25px; color: #8b949e;">Пн–Вс: 10:00 – 20:00 (без выходных)</p>  
        <a href="tel:+79119187446" class="btn btn-primary" style="margin-top: 20px;">📲 Связаться с мастером</a>  
      </div>  
    </div>  
  </section>  
  
  <footer>  
    <div class="container">  
      <p>© 2026 MobiМастер — ремонт и скупка техники в Санкт-Петербурге. ИП Иванов И.И.</p>  
      <p style="margin-top: 5px;">Все виды услуг. Звоните: 8 (911) 918-74-46</p>  
    </div>  
  </footer>  
</body>  
</html>  
