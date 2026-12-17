<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Виктория Дементьева — Frontend & Design</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800;900&family=Cormorant+Garamond:ital,wght@0,400;0,500;1,400;1,500&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --bg: #f2efe9;
            --surface: #faf8f4;
            --text: #141413;
            --text-dim: #6b6862;
            --accent: #1a4d3a;
            --accent-soft: rgba(26, 77, 58, 0.08);
            --border: #d8d3c7;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Outfit', sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.5;
            overflow-x: hidden;
            cursor: none;
            font-weight: 400;
            letter-spacing: -0.005em;
        }

        /* Кастомный курсор */
        .cursor {
            position: fixed;
            width: 10px;
            height: 10px;
            background: var(--text);
            border-radius: 50%;
            pointer-events: none;
            z-index: 9999;
            transition: transform 0.2s ease, width 0.3s ease, height 0.3s ease, background 0.3s ease;
            mix-blend-mode: difference;
        }

        .cursor.hover {
            width: 50px;
            height: 50px;
            background: var(--accent);
        }

        /* Контейнер */
        .wrap {
            max-width: 1400px;
            margin: 0 auto;
            padding: 0 48px;
        }

        @media (max-width: 768px) {
            .wrap { padding: 0 24px; }
            body { cursor: auto; }
            .cursor { display: none; }
        }

        /* === HERO === */
        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            padding: 120px 0 80px;
            position: relative;
        }

        .hero-meta {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 80px;
            font-size: 0.8rem;
            color: var(--text-dim);
            text-transform: uppercase;
            letter-spacing: 0.12em;
            font-weight: 500;
        }

        .hero-meta span {
            display: block;
        }

        .hero-title {
            font-size: clamp(3.5rem, 13vw, 12rem);
            font-weight: 800;
            line-height: 0.88;
            letter-spacing: -0.05em;
            margin-bottom: 60px;
        }

        .hero-title .line {
            display: block;
            overflow: hidden;
        }

        .hero-title .word {
            display: inline-block;
            transform: translateY(110%);
            animation: slideUp 1.1s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }

        .hero-title .line:nth-child(2) .word {
            animation-delay: 0.18s;
        }

        .hero-title .italic {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-weight: 400;
            color: var(--accent);
            letter-spacing: -0.02em;
        }

        @keyframes slideUp {
            to { transform: translateY(0); }
        }

        .hero-bottom {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: end;
        }

        .hero-desc {
            font-size: 1.15rem;
            line-height: 1.55;
            max-width: 480px;
            color: var(--text-dim);
            font-weight: 400;
        }

        .hero-scroll {
            text-align: right;
            font-size: 0.8rem;
            color: var(--text-dim);
            text-transform: uppercase;
            letter-spacing: 0.15em;
            font-weight: 500;
        }

        .hero-scroll::after {
            content: '';
            display: block;
            width: 1px;
            height: 70px;
            background: var(--text);
            margin: 20px 0 0 auto;
            animation: scrollLine 2.2s ease-in-out infinite;
        }

        @keyframes scrollLine {
            0%, 100% { transform: scaleY(1); transform-origin: top; }
            50% { transform: scaleY(0.3); transform-origin: top; }
        }

        @media (max-width: 768px) {
            .hero { padding: 100px 0 60px; }
            .hero-meta { flex-direction: column; gap: 8px; margin-bottom: 40px; }
            .hero-bottom { grid-template-columns: 1fr; gap: 40px; }
            .hero-scroll { text-align: left; }
        }

        /* === MARQUEE === */
        .marquee {
            overflow: hidden;
            padding: 40px 0;
            border-top: 1px solid var(--border);
            border-bottom: 1px solid var(--border);
            margin: 80px 0;
        }

        .marquee-track {
            display: flex;
            gap: 60px;
            animation: marquee 35s linear infinite;
            white-space: nowrap;
        }

        .marquee-item {
            font-size: clamp(2rem, 5vw, 4rem);
            font-weight: 700;
            letter-spacing: -0.03em;
            display: flex;
            align-items: center;
            gap: 60px;
        }

        .marquee-item::after {
            content: '✦';
            color: var(--accent);
            font-size: 0.5em;
        }

        @keyframes marquee {
            from { transform: translateX(0); }
            to { transform: translateX(-50%); }
        }

        /* === SECTIONS === */
        section {
            padding: 100px 0;
        }

        .section-label {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            color: var(--text-dim);
            margin-bottom: 28px;
            display: flex;
            align-items: center;
            gap: 14px;
            font-weight: 500;
        }

        .section-label::before {
            content: '';
            width: 32px;
            height: 1px;
            background: var(--text);
        }

        .section-title {
            font-size: clamp(2.5rem, 6vw, 5rem);
            font-weight: 700;
            line-height: 1;
            letter-spacing: -0.035em;
            margin-bottom: 60px;
            max-width: 900px;
        }

        .section-title .italic {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-weight: 400;
            color: var(--accent);
        }

        /* === ABOUT === */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 80px;
            align-items: start;
        }

        .about-text {
            font-size: 1.3rem;
            line-height: 1.55;
            color: var(--text);
            font-weight: 400;
        }

        .about-text p {
            margin-bottom: 24px;
        }

        .about-text .highlight {
            color: var(--accent);
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-size: 1.6em;
            line-height: 1.25;
            font-weight: 400;
        }

        @media (max-width: 768px) {
            .about-grid { grid-template-columns: 1fr; gap: 40px; }
            .about-text { font-size: 1.1rem; }
        }

        /* === EXPERIENCE === */
        .exp-list {
            display: flex;
            flex-direction: column;
        }

        .exp-item {
            display: grid;
            grid-template-columns: 150px 1fr auto;
            gap: 40px;
            padding: 40px 0;
            border-top: 1px solid var(--border);
            align-items: baseline;
            transition: all 0.4s ease;
        }

        .exp-item:last-child {
            border-bottom: 1px solid var(--border);
        }

        .exp-item:hover {
            padding-left: 20px;
            background: linear-gradient(90deg, var(--accent-soft) 0%, transparent 100%);
        }

        .exp-year {
            font-size: 0.85rem;
            color: var(--text-dim);
            font-variant-numeric: tabular-nums;
            letter-spacing: 0.02em;
            font-weight: 500;
        }

        .exp-content h3 {
            font-size: 1.5rem;
            font-weight: 600;
            margin-bottom: 8px;
            letter-spacing: -0.015em;
        }

        .exp-content .company {
            color: var(--accent);
            font-size: 0.95rem;
            margin-bottom: 12px;
            display: block;
            font-weight: 500;
        }

        .exp-content p {
            color: var(--text-dim);
            font-size: 1rem;
            max-width: 600px;
            line-height: 1.55;
        }

        .exp-arrow {
            font-size: 1.5rem;
            color: var(--text-dim);
            transition: all 0.3s ease;
        }

        .exp-item:hover .exp-arrow {
            color: var(--accent);
            transform: translateX(8px);
        }

        @media (max-width: 768px) {
            .exp-item { 
                grid-template-columns: 1fr; 
                gap: 12px;
                padding: 30px 0;
            }
            .exp-arrow { display: none; }
        }

        /* === PROJECTS === */
        .projects-list {
            display: flex;
            flex-direction: column;
            gap: 2px;
        }

        .project {
            display: grid;
            grid-template-columns: 80px 1fr auto;
            gap: 40px;
            padding: 40px 0;
            border-top: 1px solid var(--border);
            text-decoration: none;
            color: inherit;
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            position: relative;
            align-items: center;
            overflow: hidden;
        }

        .project:last-child {
            border-bottom: 1px solid var(--border);
        }

        .project::before {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            width: 0;
            height: 100%;
            background: var(--accent);
            transition: width 0.5s cubic-bezier(0.16, 1, 0.3, 1);
            z-index: -1;
        }

        .project:hover {
            color: var(--surface);
            padding-left: 40px;
        }

        .project:hover::before {
            width: 100%;
        }

        .project-num {
            font-size: 0.85rem;
            font-variant-numeric: tabular-nums;
            color: var(--text-dim);
            transition: color 0.3s ease;
            font-weight: 500;
            letter-spacing: 0.02em;
        }

        .project:hover .project-num {
            color: rgba(250, 248, 244, 0.7);
        }

        .project-info h3 {
            font-size: clamp(1.5rem, 3vw, 2.5rem);
            font-weight: 700;
            letter-spacing: -0.025em;
            margin-bottom: 8px;
            line-height: 1.1;
        }

        .project-info .meta {
            display: flex;
            gap: 20px;
            font-size: 0.9rem;
            color: var(--text-dim);
            transition: color 0.3s ease;
        }

        .project:hover .project-info .meta {
            color: rgba(250, 248, 244, 0.8);
        }

        .project-year {
            font-size: 0.9rem;
            color: var(--text-dim);
            font-variant-numeric: tabular-nums;
            transition: color 0.3s ease;
            font-weight: 500;
        }

        .project:hover .project-year {
            color: rgba(250, 248, 244, 0.7);
        }

        @media (max-width: 768px) {
            .project { 
                grid-template-columns: 1fr;
                gap: 12px;
                padding: 30px 0;
            }
            .project:hover { padding-left: 20px; }
            .project-num, .project-year { font-size: 0.8rem; }
        }

        /* === CONTACT === */
        .contact {
            text-align: center;
            padding: 120px 0;
        }

        .contact-title {
            font-size: clamp(3rem, 10vw, 8rem);
            font-weight: 800;
            line-height: 0.95;
            letter-spacing: -0.04em;
            margin-bottom: 60px;
        }

        .contact-title .italic {
            font-family: 'Cormorant Garamond', serif;
            font-style: italic;
            font-weight: 400;
            color: var(--accent);
            letter-spacing: -0.02em;
        }

        .contact-links {
            display: flex;
            justify-content: center;
            gap: 48px;
            flex-wrap: wrap;
            margin-top: 60px;
        }

        .contact-link {
            text-decoration: none;
            color: var(--text);
            font-size: 1.1rem;
            font-weight: 500;
            position: relative;
            padding: 8px 0;
            transition: color 0.3s ease;
        }

        .contact-link::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 1.5px;
            background: var(--accent);
            transform: scaleX(0);
            transform-origin: right;
            transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .contact-link:hover {
            color: var(--accent);
        }

        .contact-link:hover::after {
            transform: scaleX(1);
            transform-origin: left;
        }

        /* === FOOTER === */
        footer {
            padding: 40px 0;
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.85rem;
            color: var(--text-dim);
        }

        @media (max-width: 768px) {
            footer { flex-direction: column; gap: 12px; text-align: center; }
        }

        /* === REVEAL ANIMATIONS === */
        .reveal {
            opacity: 0;
            transform: translateY(40px);
            transition: all 1.1s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* Magnetic */
        .magnetic {
            display: inline-block;
            transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }
    </style>
</head>
<body>

    <div class="cursor"></div>

    <!-- HERO -->
    <section class="hero">
        <div class="wrap">
            <div class="hero-meta">
                <div>
                    <span>Портфолио</span>
                    <span>2021 — 2026</span>
                </div>
                <div style="text-align: right;">
                    <span>Санкт-Петербург</span>
                    <span>Доступна для проектов</span>
                </div>
            </div>

            <h1 class="hero-title">
                <span class="line"><span class="word">Виктория</span></span>
                <span class="line"><span class="word">Дементьева<span class="italic">.</span></span></span>
            </h1>

            <div class="hero-bottom">
                <p class="hero-desc">
                    Frontend-разработчик и UI/UX дизайнер. Создаю веб-интерфейсы, которые работают быстро, выглядят дорого и решают задачи бизнеса. 5 лет в индустрии.
                </p>
                <div class="hero-scroll">
                    <span>Скролл вниз</span>
                </div>
            </div>
        </div>
    </section>

    <!-- MARQUEE -->
    <div class="marquee">
        <div class="marquee-track">
            <span class="marquee-item">React</span>
            <span class="marquee-item">TypeScript</span>
            <span class="marquee-item">Next.js</span>
            <span class="marquee-item">Figma</span>
            <span class="marquee-item">UI/UX Design</span>
            <span class="marquee-item">Animation</span>
            <span class="marquee-item">React</span>
            <span class="marquee-item">TypeScript</span>
            <span class="marquee-item">Next.js</span>
            <span class="marquee-item">Figma</span>
            <span class="marquee-item">UI/UX Design</span>
            <span class="marquee-item">Animation</span>
        </div>
    </div>

    <!-- ABOUT -->
    <section id="about">
        <div class="wrap">
            <div class="section-label reveal">01 — Обо мне</div>
            <div class="about-grid">
                <div class="reveal">
                    <h2 class="section-title">Немного <span class="italic">о себе</span></h2>
                </div>
                <div class="about-text reveal">
                    <p>Делаю сайты и интерфейсы с 2021 года. Начинала с верстки лендингов, сейчас проектирую сложные SPA-приложения и дизайн-системы.</p>
                    <p class="highlight">Мне важно, чтобы продукт был не только красивым, но и быстрым, доступным и понятным пользователю.</p>
                    <p>Работаю на стыке дизайна и разработки. Понимаю и макет в Figma, и код в продакшене. Умею слышать клиента, соблюдать дедлайны и не пропадать после оплаты.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- EXPERIENCE -->
    <section id="experience">
        <div class="wrap">
            <div class="section-label reveal">02 — Опыт</div>
            <h2 class="section-title reveal">Где я <span class="italic">работала</span></h2>
            
            <div class="exp-list">
                <div class="exp-item reveal">
                    <div class="exp-year">2024 — 2026</div>
                    <div class="exp-content">
                        <h3>Senior Frontend Developer</h3>
                        <span class="company">FinTech Solutions · Remote</span>
                        <p>Руковожу frontend-командой из 4 человек. Ускорила загрузку основного продукта на 45%. Внедрила дизайн-систему на Storybook.</p>
                    </div>
                    <div class="exp-arrow">→</div>
                </div>

                <div class="exp-item reveal">
                    <div class="exp-year">2022 — 2024</div>
                    <div class="exp-content">
                        <h3>Middle UI/UX Designer & Developer</h3>
                        <span class="company">Digital Agency "Pixel Perfect"</span>
                        <p>Полный цикл: от макета в Figma до деплоя на React/Next.js. Сдала 15+ коммерческих проектов для e-commerce и edtech.</p>
                    </div>
                    <div class="exp-arrow">→</div>
                </div>

                <div class="exp-item reveal">
                    <div class="exp-year">2021 — 2022</div>
                    <div class="exp-content">
                        <h3>Junior Frontend Developer</h3>
                        <span class="company">StartUp Hub</span>
                        <p>Адаптивная верстка, JavaScript, интеграция с REST API. Научилась работать в Agile, писать чистый код и использовать Git.</p>
                    </div>
                    <div class="exp-arrow">→</div>
                </div>
            </div>
        </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects">
        <div class="wrap">
            <div class="section-label reveal">03 — Проекты</div>
            <h2 class="section-title reveal">Избранные <span class="italic">работы</span></h2>

            <div class="projects-list">
                <a href="https://github.com/nicedebug/crypto-dashboard" target="_blank" class="project reveal">
                    <div class="project-num">01</div>
                    <div class="project-info">
                        <h3>Крипто-дашборд</h3>
                        <div class="meta">
                            <span>React · TypeScript · D3.js</span>
                            <span>2025</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>

                <a href="https://github.com/nicedebug/ecomarket" target="_blank" class="project reveal">
                    <div class="project-num">02</div>
                    <div class="project-info">
                        <h3>EcoMarket</h3>
                        <div class="meta">
                            <span>Next.js · Tailwind · Stripe</span>
                            <span>2024</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>

                <a href="https://github.com/nicedebug/medtech-portal" target="_blank" class="project reveal">
                    <div class="project-num">03</div>
                    <div class="project-info">
                        <h3>Телемедицина</h3>
                        <div class="meta">
                            <span>Vue 3 · WebRTC · Node.js</span>
                            <span>2024</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>

                <a href="https://github.com/nicedebug/premium-real-estate" target="_blank" class="project reveal">
                    <div class="project-num">04</div>
                    <div class="project-info">
                        <h3>Премиальный ЖК</h3>
                        <div class="meta">
                            <span>Three.js · GSAP · React</span>
                            <span>2023</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>

                <a href="https://github.com/nicedebug/lms-platform" target="_blank" class="project reveal">
                    <div class="project-num">05</div>
                    <div class="project-info">
                        <h3>LMS платформа</h3>
                        <div class="meta">
                            <span>React · Redux · Firebase</span>
                            <span>2023</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>

                <a href="https://github.com/nicedebug/logistics-crm" target="_blank" class="project reveal">
                    <div class="project-num">06</div>
                    <div class="project-info">
                        <h3>CRM для логистики</h3>
                        <div class="meta">
                            <span>Vue 3 · Vuetify · TypeScript</span>
                            <span>2022</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>

                <a href="https://github.com/nicedebug/ai-image-generator" target="_blank" class="project reveal">
                    <div class="project-num">07</div>
                    <div class="project-info">
                        <h3>AI Image Generator</h3>
                        <div class="meta">
                            <span>React · Framer Motion · OpenAI</span>
                            <span>2025</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>

                <a href="https://github.com/nicedebug/nft-marketplace" target="_blank" class="project reveal">
                    <div class="project-num">08</div>
                    <div class="project-info">
                        <h3>NFT Маркетплейс</h3>
                        <div class="meta">
                            <span>Figma · Web3.js · SCSS</span>
                            <span>2022</span>
                        </div>
                    </div>
                    <div class="project-year">↗</div>
                </a>
            </div>
        </div>
    </section>

    <!-- CONTACT -->
    <section id="contacts" class="contact">
        <div class="wrap">
            <div class="section-label reveal" style="justify-content: center;">04 — Контакты</div>
            <h2 class="contact-title reveal">
                Давайте<br>
                <span class="italic">работать</span><br>
                вместе
            </h2>

            <div class="contact-links reveal">
                <a href="mailto:vika.dementeva.07@list.ru" class="contact-link magnetic">Email ↗</a>
                <a href="tel:+79114998132" class="contact-link magnetic">Телефон ↗</a>
                <a href="https://t.me/superficial_genius" target="_blank" class="contact-link magnetic">Telegram ↗</a>
                <a href="https://github.com/vika-dementeva" target="_blank" class="contact-link magnetic">GitHub ↗</a>
            </div>
        </div>
    </section>

    <footer>
        <div class="wrap" style="display: flex; justify-content: space-between; width: 100%;">
            <span>© 2026 Виктория Дементьева</span>
            <span>Сделано с вниманием к деталям</span>
        </div>
    </footer>

    <script>
        // Кастомный курсор
        const cursor = document.querySelector('.cursor');
        let mouseX = 0, mouseY = 0;
        let cursorX = 0, cursorY = 0;

        document.addEventListener('mousemove', (e) => {
            mouseX = e.clientX;
            mouseY = e.clientY;
        });

        function animateCursor() {
            cursorX += (mouseX - cursorX) * 0.15;
            cursorY += (mouseY - cursorY) * 0.15;
            cursor.style.left = cursorX - 5 + 'px';
            cursor.style.top = cursorY - 5 + 'px';
            requestAnimationFrame(animateCursor);
        }
        animateCursor();

        // Hover эффект для курсора
        const hoverElements = document.querySelectorAll('a, button, .project, .exp-item');
        hoverElements.forEach(el => {
            el.addEventListener('mouseenter', () => cursor.classList.add('hover'));
            el.addEventListener('mouseleave', () => cursor.classList.remove('hover'));
        });

        // Magnetic эффект
        const magnetics = document.querySelectorAll('.magnetic');
        magnetics.forEach(el => {
            el.addEventListener('mousemove', (e) => {
                const rect = el.getBoundingClientRect();
                const x = e.clientX - rect.left - rect.width / 2;
                const y = e.clientY - rect.top - rect.height / 2;
                el.style.transform = `translate(${x * 0.3}px, ${y * 0.3}px)`;
            });
            el.addEventListener('mouseleave', () => {
                el.style.transform = 'translate(0, 0)';
            });
        });

        // Reveal on scroll
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                    observer.unobserve(entry.target);
                }
            });
        }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

        // Parallax для hero
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const hero = document.querySelector('.hero-title');
            if (hero && scrolled < window.innerHeight) {
                hero.style.transform = `translateY(${scrolled * 0.3}px)`;
                hero.style.opacity = 1 - scrolled / window.innerHeight;
            }
        });
    </script>
</body>
</html>
