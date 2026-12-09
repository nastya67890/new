<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ширшова Анастасия — Персональный сайт</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: #faf8ff;
        }

        /* Шапка */
        header {
            background: linear-gradient(135deg, #a18cd1 0%, #fbc2eb 100%);
            color: white;
            padding: 3rem 1rem;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        header::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.15) 1px, transparent 1px);
            background-size: 20px 20px;
            opacity: 0.4;
        }

        .avatar {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3.5rem;
            margin: 0 auto 1.2rem;
            box-shadow: 0 8px 25px rgba(0,0,0,0.15);
            position: relative;
            z-index: 1;
        }

        header h1 {
            font-size: 2.4rem;
            margin-bottom: 0.4rem;
            position: relative;
            z-index: 1;
        }

        header .subtitle {
            font-size: 1.1rem;
            opacity: 0.95;
            position: relative;
            z-index: 1;
        }

        /* Навигация */
        nav {
            background: white;
            box-shadow: 0 2px 12px rgba(0,0,0,0.06);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        nav ul {
            max-width: 1000px;
            margin: 0 auto;
            list-style: none;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
        }

        nav a {
            display: block;
            padding: 1rem 1.5rem;
            color: #764ba2;
            text-decoration: none;
            font-weight: 600;
            transition: background 0.3s;
        }

        nav a:hover {
            background: #f5f0ff;
        }

        /* Основной контент */
        main {
            max-width: 1000px;
            margin: 0 auto;
            padding: 2.5rem 1.5rem;
        }

        section {
            background: white;
            border-radius: 18px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 4px 18px rgba(118, 75, 162, 0.08);
        }

        section h2 {
            font-size: 1.6rem;
            margin-bottom: 1.2rem;
            color: #764ba2;
            display: flex;
            align-items: center;
            gap: 0.6rem;
        }

        section h2::before {
            content: '';
            width: 5px;
            height: 28px;
            background: linear-gradient(135deg, #a18cd1, #fbc2eb);
            border-radius: 3px;
        }

        /* О себе */
        .about p {
            margin-bottom: 0.8rem;
            color: #555;
        }

        /* Навыки */
        .skills {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1rem;
        }

        .skill {
            background: #f7f3ff;
            padding: 1rem 1.2rem;
            border-radius: 12px;
            border-left: 4px solid #a18cd1;
        }

        .skill strong {
            display: block;
            margin-bottom: 0.4rem;
            color: #5a3d8a;
        }

        .skill span {
            font-size: 0.9rem;
            color: #777;
        }

        /* Проекты / карточки */
        .projects {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 1.2rem;
        }

        .project {
            border: 1px solid #efe8fa;
            border-radius: 14px;
            padding: 1.3rem;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .project:hover {
            transform: translateY(-4px);
            box-shadow: 0 10px 22px rgba(118, 75, 162, 0.15);
        }

        .project h3 {
            color: #5a3d8a;
            margin-bottom: 0.5rem;
            font-size: 1.1rem;
        }

        .project p {
            font-size: 0.92rem;
            color: #666;
        }

        /* Контакты */
        .contacts {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .contact-btn {
            display: inline-block;
            padding: 0.8rem 1.6rem;
            background: linear-gradient(135deg, #a18cd1, #764ba2);
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .contact-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(118, 75, 162, 0.35);
        }

        /* Подвал */
        footer {
            text-align: center;
            padding: 2rem 1rem;
            color: #999;
            font-size: 0.9rem;
        }

        /* Адаптивность */
        @media (max-width: 600px) {
            header h1 { font-size: 1.7rem; }
            .avatar { width: 100px; height: 100px; font-size: 2.6rem; }
            section { padding: 1.5rem; }
            nav a { padding: 0.8rem 1rem; font-size: 0.9rem; }
        }
    </style>
</head>
<body>

    <header>
        <div class="avatar">👩‍🎓</div>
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
                    <p>Здесь можно указать тему вашей дипломной работы. Например: «Анализ и оптимизация процессов...» — замените на актуальную тему.</p>
                </div>
                <div class="project">
                    <h3>🎯 Цель и задачи</h3>
                    <p>Кратко опишите цель дипломного проекта и ключевые задачи, которые были поставлены в ходе исследования.</p>
                </div>
                <div class="project">
                    <h3>📊 Результаты</h3>
                    <p>Расскажите о полученных результатах, выводах и практической значимости вашей работы.</p>
                </div>
            </div>
        </section>

        <section id="contacts">
            <h2>Контакты</h2>
            <div class="contacts">
                <a href="mailto:anastasia@example.com" class="contact-btn">✉️ Написать письмо</a>
                <a href="#" class="contact-btn">📱 Telegram</a>
                <a href="#" class="contact-btn">💼 LinkedIn</a>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Ширшова Анастасия. Персональный сайт.</p>
    </footer>

    <script>
        // Плавная прокрутка
        document.querySelectorAll('nav a').forEach(link => {
            link.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            });
        });
    </script>
</body>
</html>
