<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Мой сайт</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
      line-height: 1.6;
      color: #1f2430;
      background: #f5f6fa;
    }
    header {
      background: #2b3a67;
      color: #fff;
      padding: 1.5rem 2rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
    }
    nav a { color: #cfd8e8; text-decoration: none; margin-left: 1.2rem; }
    nav a:hover { color: #fff; }
    main { max-width: 900px; margin: 2rem auto; padding: 0 1.5rem; }
    section { background: #fff; border-radius: 10px; padding: 1.8rem 2rem; margin-bottom: 1.5rem;
              box-shadow: 0 1px 4px rgba(31,36,48,.08); }
    h1 { font-size: 1.6rem; margin-bottom: .5rem; }
    h2 { font-size: 1.2rem; color: #2b3a67; margin-bottom: .8rem; }
    p { margin-bottom: .8rem; }
    .btn { display: inline-block; background: #2b3a67; color: #fff; padding: .6rem 1.2rem;
           border-radius: 6px; text-decoration: none; }
    .btn:hover { background: #3a4d85; }
    footer { text-align: center; padding: 1.2rem; color: #6b7280; font-size: .9rem; }
    @media (max-width: 560px) {
      header { flex-direction: column; gap: .6rem; }
      nav a { margin-left: .6rem; }
    }
  </style>
</head>
<body>
  <header>
    <strong>Мой сайт</strong>
    <nav>
      <a href="#about">Обо мне</a>
      <a href="#projects">Проекты</a>
      <a href="#contact">Контакты</a>
    </nav>
  </header>

  <main>
    <section>
      <h1>Привет! Это мой сайт</h1>
      <p>Простая страница на чистом HTML и CSS — без сборщиков и фреймворков. Открывается в любом браузере двойным кликом по файлу.</p>
      <a class="btn" href="#projects">Посмотреть проекты</a>
    </section>

    <section id="about">
      <h2>Обо мне</h2>
      <p>Здесь можно написать пару слов о себе, о работе или учёбе. Раздел свёрстан на семантических тегах <code>&lt;header&gt;</code>, <code>&lt;section&gt;</code>, <code>&lt;footer&gt;</code> — так страницу проще читать и поисковикам, и людям.</p>
    </section>

    <section id="projects">
      <h2>Проекты</h2>
      <ul>
        <li><strong>Лендинг</strong> — одностраничник для услуги или продукта.</li>
        <li><strong>Портфолио</strong> — сетка карточек с фото и описанием работ.</li>
        <li><strong>Блог</strong> — список статей с датами и рубриками.</li>
      </ul>
    </section>

    <section id="contact">
      <h2>Контакты</h2>
      <p>Почта: <a href="mailto:you@example.com">you@example.com</a></p>
      <p>Телефон: <a href="tel:+79001234567">+7 900 123-45-67</a></p>
    </section>
  </main>

  <footer>
    © 2026 Мой сайт · Сделано на чистом HTML + CSS
  </footer>
</body>
</html>
