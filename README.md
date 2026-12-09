<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ширшова Анастасия — Персональный сайт</title>
    <meta name="description" content="Персональный сайт-визитка Ширшовой Анастасии: навыки, дипломная работа, контакты.">
    <link rel="stylesheet" href="css/style.css">
</head>
<body>

    <header>
        <div class="avatar">
            <img src="images/avatar.jpg" alt="Фото Ширшовой Анастасии"
                 onerror="this.style.display='none'; this.parentElement.textContent='👩‍🎓';">
        </div>
        <h1>Ширшова Анастасия</h1>
        <p class="subtitle">Студентка • Исследователь • Будущий специалист</p>
    </header>

    <nav>
        <ul>
            <li><a href="#about">О себе</a></li>
            <li><a href="#skills">Навыки</a></li>
            <li><a href="#projects">Дипломная работа</a></li>
            <li><a href="#contacts">Контакты</a></li>
        </ul>
    </nav>

    <main>
        <section id="about" class="about">
            <h2>О себе</h2>
            <p>Привет! Меня зовут Анастасия. Я увлечена наукой и исследованиями, активно работаю над дипломным проектом и постоянно развиваю профессиональные навыки.</p>
            <p>Этот сайт — моя персональная визитка, где можно узнать о моих компетенциях, дипломной работе и связаться со мной.</p>
        </section>

        <section id="skills">
            <h2>Навыки</h2>
            <div class="skills">
                <div class="skill">
                    <strong>Анализ данных</strong>
                    <span>Сбор, обработка и интерпретация результатов исследования</span>
                </div>
                <div class="skill">
                    <strong>Работа с литературой</strong>
                    <span>Обзор научных источников, оформление ссылок и библиографии</span>
                </div>
                <div class="skill">
                    <strong>Презентации</strong>
                    <span>Подготовка докладов и защита проектов</span>
                </div>
                <div class="skill">
                    <strong>Офисные программы</strong>
                    <span>Word, Excel, PowerPoint, Google Docs</span>
                </div>
            </div>
        </section>

        <section id="projects">
            <h2>Дипломная работа</h2>
            <div class="projects">
                <div class="project">
                    <h3>📘 Тема исследования</h3>
                    <p>Здесь можно указать тему вашей дипломной работы. Замените на актуальную тему.</p>
                </div>
                <div class="project">
                    <h3>🎯 Цель и задачи</h3>
                    <p>Кратко опишите цель дипломного проекта и ключевые задачи исследования.</p>
                </div>
                <div class="project">
                    <h3>📊 Результаты</h3>
                    <p>Расскажите о полученных результатах, выводах и практической значимости работы.</p>
                </div>
            </div>
        </section>

        <section id="contacts">
            <h2>Контакты</h2>
            <div class="contacts">
                <a href="mailto:anastasia@example.com" class="contact-btn">✉️ Написать письмо</a>
                <a href="https://t.me/username" class="contact-btn" target="_blank" rel="noopener">📱 Telegram</a>
                <a href="https://github.com/username" class="contact-btn" target="_blank" rel="noopener">💻 GitHub</a>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; <span id="year"></span> Ширшова Анастасия. Персональный сайт.</p>
    </footer>

    <script src="js/script.js"></script>
</body>
</html>
