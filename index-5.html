<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Виктория Дементьева — Senior Frontend & UI/UX</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --bg: #0a0a0a;
            --surface: #111111;
            --surface-hover: #161616;
            --text: #f4f4f0;
            --text-dim: #888888;
            --accent: #c9a961; /* Премиальное золото */
            --accent-glow: rgba(201, 169, 97, 0.12);
            --border: #262626;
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
            font-family: 'Inter', sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.6;
            overflow-x: hidden;
            cursor: none;
            -webkit-font-smoothing: antialiased;
        }

        /* === ЗЕРНИСТОСТЬ (GRAIN) === */
        .grain {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9998;
            opacity: 0.035;
            background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
        }

        /* === КАСТОМНЫЙ КУРСОР === */
        .cursor-dot, .cursor-ring {
            position: fixed;
            top: 0;
            left: 0;
            transform: translate(-50%, -50%);
            border-radius: 50%;
            z-index: 9999;
            pointer-events: none;
        }
        .cursor-dot {
            width: 6px;
            height: 6px;
            background: var(--text);
        }
        .cursor-ring {
            width: 36px;
            height: 36px;
            border: 1px solid rgba(244, 244, 240, 0.3);
            transition: width 0.4s cubic-bezier(0.16, 1, 0.3, 1), 
                        height 0.4s cubic-bezier(0.16, 1, 0.3, 1), 
                        border-color 0.4s ease, 
                        background 0.4s ease;
        }
        .cursor-ring.hover {
            width: 56px;
            height: 56px;
            border-color: var(--accent);
            background: var(--accent-glow);
        }

        @media (max-width: 768px) {
            body { cursor: auto; }
            .cursor-dot, .cursor-ring, .grain { display: none; }
        }

        .wrap {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 40px;
        }
        @media (max-width: 768px) { .wrap { padding: 0 24px; } }

        /* === HERO (ПОЛНОСТЬЮ ПО ЦЕНТРУ) === */
        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 120px 0 80px;
            position: relative;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 60vw;
            height: 60vw;
            background: radial-gradient(circle, var(--accent-glow) 0%, transparent 60%);
            filter: blur(120px);
            z-index: -1;
            animation: pulseGlow 10s ease-in-out infinite alternate;
        }
        @keyframes pulseGlow {
            0% { opacity: 0.3; transform: translate(-50%, -50%) scale(1); }
            100% { opacity: 0.5; transform: translate(-50%, -50%) scale(1.1); }
        }

        .hero-meta {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 16px;
            margin-bottom: 32px;
            font-size: 0.8rem;
            color: var(--text-dim);
            text-transform: uppercase;
            letter-spacing: 0.15em;
            font-weight: 500;
        }
        .hero-meta .divider {
            width: 4px;
            height: 4px;
            background: var(--accent);
            border-radius: 50%;
        }

        .hero-title {
            font-family: 'Space Grotesk', sans-serif;
            font-size: clamp(3.5rem, 9vw, 8.5rem);
            font-weight: 700;
            line-height: 0.95;
            letter-spacing: -0.03em;
            margin-bottom: 40px;
        }

        .hero-title .line {
            display: block;
            overflow: hidden;
        }

        .hero-title .word {
            display: inline-block;
            transform: translateY(110%);
            animation: slideUp 1.2s cubic-bezier(0.16, 1, 0.3, 1) forwards;
        }
        .hero-title .line:nth-child(2) .word { animation-delay: 0.15s; }

        .hero-title .accent {
            color: var(--accent);
            font-weight: 600; /* Убран курсив, сделан жирный акцент */
        }

        @keyframes slideUp { to { transform: translateY(0); } }

        .hero-desc {
            font-size: 1.25rem;
            line-height: 1.6;
            max-width: 600px;
            color: var(--text-dim);
            margin: 0 auto 48px;
        }

        .hero-desc strong {
            color: var(--text);
            font-weight: 500;
        }

        .scroll-indicator {
            font-size: 0.8rem;
            color: var(--text-dim);
            text-transform: uppercase;
            letter-spacing: 0.15em;
        }
        .scroll-indicator::after {
            content: '';
            display: block;
            width: 1px;
            height: 64px;
            background: linear-gradient(to bottom, var(--accent), transparent);
            margin: 20px auto 0;
            animation: scrollLine 2.5s ease-in-out infinite;
        }
        @keyframes scrollLine {
            0%, 100% { transform: scaleY(1); transform-origin: top; }
            50% { transform: scaleY(0.4); transform-origin: top; }
        }

        /* === MARQUEE === */
        .marquee {
            overflow: hidden;
            padding: 32px 0;
            border-top: 1px solid var(--border);
            border-bottom: 1px solid var(--border);
            background: var(--surface);
        }
        .marquee-track {
            display: flex;
            gap: 48px;
            animation: marquee 30s linear infinite;
            white-space: nowrap;
        }
        .marquee-item {
            font-family: 'Space Grotesk', sans-serif;
            font-size: clamp(1.5rem, 3vw, 2.2rem);
            font-weight: 600;
            color: var(--text-dim);
            display: flex;
            align-items: center;
            gap: 48px;
        }
        .marquee-item span { color: var(--accent); font-size: 0.5em; margin-top: -4px; }
        @keyframes marquee { from { transform: translateX(0); } to { transform: translateX(-50%); } }

        /* === SECTIONS === */
        section { padding: 120px 0; }

        .section-header {
            margin-bottom: 72px;
            display: flex;
            align-items: baseline;
        }
        .section-title {
            font-family: 'Space Grotesk', sans-serif;
            font-size: clamp(2.5rem, 5vw, 4rem);
            font-weight: 600;
            letter-spacing: -0.02em;
        }
        .section-title .accent {
            color: var(--accent);
            font-weight: 600; /* Убран курсив */
        }

        /* === ABOUT === */
        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1.5fr;
            gap: 80px;
            align-items: start;
        }
        .about-text {
            font-size: 1.35rem;
            line-height: 1.7;
            color: var(--text-dim);
        }
        .about-text p { margin-bottom: 28px; }
        .about-text .highlight {
            color: var(--text);
            font-family: 'Space Grotesk', sans-serif;
            font-size: 1.6rem;
            font-weight: 600;
            line-height: 1.4;
            display: block;
            margin: 40px 0;
            padding-left: 24px;
            border-left: 2px solid var(--accent);
        }
        @media (max-width: 768px) {
            .about-grid { grid-template-columns: 1fr; gap: 40px; }
            .about-text { font-size: 1.15rem; }
        }

        /* === EXPERIENCE === */
        .exp-list { display: flex; flex-direction: column; }
        .exp-item {
            display: grid;
            grid-template-columns: 140px 1fr auto;
            gap: 40px;
            padding: 40px 0;
            border-top: 1px solid var(--border);
            align-items: baseline;
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .exp-item:last-child { border-bottom: 1px solid var(--border); }
        .exp-item:hover { padding-left: 16px; }
        
        .exp-year {
            font-family: 'Space Grotesk', sans-serif;
            font-size: 0.9rem;
            color: var(--accent);
            font-weight: 500;
        }
        .exp-content h3 {
            font-size: 1.4rem;
            font-weight: 600;
            margin-bottom: 8px;
            color: var(--text);
            transition: color 0.3s ease;
        }
        .exp-item:hover .exp-content h3 { color: var(--accent); }
        .exp-content .company {
            color: var(--text-dim);
            font-size: 0.95rem;
            margin-bottom: 12px;
            display: block;
        }
        .exp-content p {
            color: var(--text-dim);
            font-size: 1rem;
            max-width: 600px;
            line-height: 1.6;
        }
        .exp-arrow {
            font-size: 1.5rem;
            color: var(--border);
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .exp-item:hover .exp-arrow { color: var(--accent); transform: translateX(8px); }
        @media (max-width: 768px) {
            .exp-item { grid-template-columns: 1fr; gap: 12px; padding: 32px 0; }
            .exp-arrow { display: none; }
        }

        /* === PROJECTS === */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(400px, 1fr));
            gap: 32px;
        }
        @media (max-width: 768px) { .projects-grid { grid-template-columns: 1fr; } }

        .project-card {
            background: var(--surface);
            border: 1px solid var(--border);
            border-radius: 4px;
            padding: 40px;
            text-decoration: none;
            color: inherit;
            transition: all 0.5s cubic-bezier(0.16, 1, 0.3, 1);
            display: flex;
            flex-direction: column;
            position: relative;
            overflow: hidden;
        }
        
        .project-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 2px;
            background: var(--accent);
            transform: scaleX(0);
            transform-origin: left;
            transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .project-card:hover {
            border-color: rgba(201, 169, 97, 0.3);
            background: var(--surface-hover);
            transform: translateY(-6px);
            box-shadow: 0 30px 60px -15px rgba(0,0,0,0.6), 0 0 40px var(--accent-glow);
        }
        .project-card:hover::before { transform: scaleX(1); }

        .project-info { flex-grow: 1; display: flex; flex-direction: column; }
        .project-info h3 {
            font-family: 'Space Grotesk', sans-serif;
            font-size: 1.6rem;
            font-weight: 600;
            margin-bottom: 16px;
            color: var(--text);
            transition: color 0.3s ease;
        }
        .project-card:hover .project-info h3 { color: var(--accent); }
        
        .project-info p {
            color: var(--text-dim);
            font-size: 1rem;
            line-height: 1.6;
            margin-bottom: 32px;
            flex-grow: 1;
        }
        
        .tech-stack {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 32px;
        }
        .tech-tag {
            padding: 8px 16px;
            background: transparent;
            border: 1px solid var(--border);
            border-radius: 100px;
            font-size: 0.8rem;
            color: var(--text-dim);
            font-weight: 500;
            transition: all 0.3s ease;
        }
        .project-card:hover .tech-tag {
            border-color: var(--accent);
            color: var(--accent);
            background: var(--accent-glow);
        }
        
        .project-link {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            color: var(--text);
            font-weight: 600;
            font-size: 0.95rem;
            transition: all 0.3s ease;
        }
        .project-card:hover .project-link {
            color: var(--accent);
            gap: 14px;
        }

        /* === CONTACT === */
        .contact {
            text-align: center;
            padding: 140px 0;
        }
        .contact-title {
            font-family: 'Space Grotesk', sans-serif;
            font-size: clamp(3rem, 8vw, 7rem);
            font-weight: 700;
            line-height: 1;
            letter-spacing: -0.03em;
            margin-bottom: 48px;
        }
        .contact-title .accent { 
            color: var(--accent); 
            font-weight: 600; /* Убран курсив */
        }
        
        .contact-links {
            display: flex;
            justify-content: center;
            gap: 24px;
            flex-wrap: wrap;
        }
        .contact-link {
            text-decoration: none;
            color: var(--text);
            font-size: 1.05rem;
            font-weight: 500;
            padding: 18px 36px;
            border: 1px solid var(--border);
            border-radius: 100px;
            transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
            background: var(--surface);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .contact-link:hover {
            border-color: var(--accent);
            color: var(--accent);
            background: var(--accent-glow);
            transform: translateY(-3px);
            box-shadow: 0 15px 30px -10px var(--accent-glow);
        }

        /* === FOOTER (ПРОФЕССИОНАЛЬНЫЙ) === */
        footer {
            padding: 60px 0 40px;
            border-top: 1px solid var(--border);
            background: var(--surface);
        }
        .footer-top {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            flex-wrap: wrap;
            gap: 40px;
            margin-bottom: 48px;
            padding-bottom: 48px;
            border-bottom: 1px solid var(--border);
        }
        .footer-brand h3 {
            font-family: 'Space Grotesk', sans-serif;
            font-size: 1.2rem;
            font-weight: 600;
            margin-bottom: 16px;
            color: var(--text);
        }
        .footer-brand p {
            color: var(--text-dim);
            font-size: 0.9rem;
            max-width: 320px;
            line-height: 1.6;
        }
        .footer-nav {
            display: flex;
            gap: 80px;
            flex-wrap: wrap;
        }
        .footer-col h4 {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 0.15em;
            color: var(--text-dim);
            margin-bottom: 20px;
            font-weight: 600;
        }
        .footer-col ul {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 14px;
        }
        .footer-col a {
            color: var(--text);
            text-decoration: none;
            font-size: 0.95rem;
            transition: color 0.3s ease;
        }
        .footer-col a:hover {
            color: var(--accent);
        }
        .footer-col .legal {
            color: var(--text-dim);
        }
        .footer-col .legal:hover {
            color: var(--text);
        }

        .footer-bottom {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 20px;
            font-size: 0.85rem;
            color: var(--text-dim);
        }

        @media (max-width: 768px) {
            .footer-top { flex-direction: column; }
            .footer-nav { gap: 40px; width: 100%; }
            .footer-bottom { flex-direction: column; text-align: center; }
        }

        /* === REVEAL ANIMATIONS === */
        .reveal {
            opacity: 0;
            transform: translateY(50px);
            transition: all 1.1s cubic-bezier(0.16, 1, 0.3, 1);
            will-change: transform, opacity;
        }
        .reveal.active { opacity: 1; transform: translateY(0); }
        .delay-1 { transition-delay: 0.1s; }
        .delay-2 { transition-delay: 0.2s; }
        .delay-3 { transition-delay: 0.3s; }
    </style>
</head>
<body>

    <div class="grain"></div>
    <div class="cursor-dot"></div>
    <div class="cursor-ring"></div>

    <!-- HERO -->
    <section class="hero">
        <div class="wrap">
            <div class="hero-meta reveal">
                <span>Санкт-Петербург</span>
                <span class="divider"></span>
                <span>2021 — 2026</span>
                <span class="divider"></span>
                <span>Доступна для проектов</span>
            </div>

            <h1 class="hero-title">
                <span class="line"><span class="word">Виктория</span></span>
                <span class="line"><span class="word"><span class="accent">Дементьева</span>.</span></span>
            </h1>

            <div class="reveal delay-1">
                <p class="hero-desc">
                    Senior Frontend-разработчик и UI/UX дизайнер. <strong>Создаю веб-интерфейсы, которые работают молниеносно, выглядят дорого и решают сложные бизнес-задачи.</strong> 5 лет коммерческого опыта.
                </p>
            </div>

            <div class="scroll-indicator reveal delay-2">
                <span>Исследовать</span>
            </div>
        </div>
    </section>

    <!-- MARQUEE -->
    <div class="marquee">
        <div class="marquee-track">
            <div class="marquee-item">React <span>✦</span></div>
            <div class="marquee-item">TypeScript <span>✦</span></div>
            <div class="marquee-item">Next.js <span>✦</span></div>
            <div class="marquee-item">Figma <span>✦</span></div>
            <div class="marquee-item">UI/UX Design <span>✦</span></div>
            <div class="marquee-item">Animation <span>✦</span></div>
            <div class="marquee-item">React <span>✦</span></div>
            <div class="marquee-item">TypeScript <span>✦</span></div>
            <div class="marquee-item">Next.js <span>✦</span></div>
            <div class="marquee-item">Figma <span>✦</span></div>
            <div class="marquee-item">UI/UX Design <span>✦</span></div>
            <div class="marquee-item">Animation <span>✦</span></div>
        </div>
    </div>

    <!-- ABOUT -->
    <section id="about">
        <div class="wrap">
            <div class="section-header reveal">
                <h2 class="section-title">Обо <span class="accent">мне</span></h2>
            </div>
            <div class="about-grid">
                <div class="reveal delay-1">
                    <p style="color: var(--text-dim); font-size: 1.15rem; font-weight: 500;">Мой подход к разработке — это баланс между эстетикой и инженерной точностью.</p>
                </div>
                <div class="about-text reveal delay-2">
                    <p>Делаю сайты и интерфейсы с 2021 года. Начинала с верстки лендингов, сейчас проектирую архитектуру сложных SPA-приложений и масштабируемые дизайн-системы.</p>
                    <span class="highlight">Мне важно, чтобы продукт был не только визуально безупречным, но и быстрым, доступным и интуитивно понятным пользователю.</span>
                    <p>Работаю на стыке дизайна и разработки. Понимаю и макет в Figma, и код в продакшене. Умею слышать клиента, соблюдать дедлайны и не пропадать после оплаты.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- EXPERIENCE -->
    <section id="experience">
        <div class="wrap">
            <div class="section-header reveal">
                <h2 class="section-title">Опыт <span class="accent">работы</span></h2>
            </div>
            
            <div class="exp-list">
                <div class="exp-item reveal delay-1">
                    <div class="exp-year">2024 — 2026</div>
                    <div class="exp-content">
                        <h3>Senior Frontend Developer</h3>
                        <span class="company">FinTech Solutions · Remote</span>
                        <p>Руковожу frontend-командой из 4 человек. Ускорила загрузку основного продукта на 45%. Внедрила дизайн-систему на Storybook, сократив time-to-market новых фич.</p>
                    </div>
                    <div class="exp-arrow">→</div>
                </div>

                <div class="exp-item reveal delay-2">
                    <div class="exp-year">2022 — 2024</div>
                    <div class="exp-content">
                        <h3>Middle UI/UX Designer & Developer</h3>
                        <span class="company">Digital Agency "Pixel Perfect"</span>
                        <p>Полный цикл: от макета в Figma до деплоя на React/Next.js. Успешно сдала 15+ коммерческих проектов для e-commerce и edtech сегментов.</p>
                    </div>
                    <div class="exp-arrow">→</div>
                </div>

                <div class="exp-item reveal delay-3">
                    <div class="exp-year">2021 — 2022</div>
                    <div class="exp-content">
                        <h3>Junior Frontend Developer</h3>
                        <span class="company">StartUp Hub</span>
                        <p>Адаптивная верстка, JavaScript, интеграция с REST API. Научилась работать в Agile-команде, писать чистый код и использовать Git/GitHub.</p>
                    </div>
                    <div class="exp-arrow">→</div>
                </div>
            </div>
        </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects">
        <div class="wrap">
            <div class="section-header reveal">
                <h2 class="section-title">Избранные <span class="accent">проекты</span></h2>
            </div>

            <div class="projects-grid">
                <a href="https://github.com/nicedebug/crypto-dashboard" target="_blank" class="project-card reveal delay-1">
                    <div class="project-info">
                        <h3>Крипто-дашборд</h3>
                        <p>Высоконагруженный интерфейс для отслеживания торговых пар в реальном времени с оптимизацией рендеринга больших данных.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">React</span>
                            <span class="tech-tag">TypeScript</span>
                            <span class="tech-tag">D3.js</span>
                        </div>
                        <span class="project-link">Открыть демо <span>↗</span></span>
                    </div>
                </a>

                <a href="https://github.com/nicedebug/ecomarket" target="_blank" class="project-card reveal delay-2">
                    <div class="project-info">
                        <h3>EcoMarket</h3>
                        <p>Маркетплейс экотоваров с нуля. Внедрен умный поиск и бесшовная интеграция Stripe. Конверсия в покупку выросла на 28%.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">Next.js</span>
                            <span class="tech-tag">Tailwind</span>
                            <span class="tech-tag">Stripe</span>
                        </div>
                        <span class="project-link">Посмотреть кейс <span>↗</span></span>
                    </div>
                </a>

                <a href="https://github.com/nicedebug/medtech-portal" target="_blank" class="project-card reveal delay-3">
                    <div class="project-info">
                        <h3>Телемедицина</h3>
                        <p>Интерфейс для онлайн-консультаций с врачами. Реализована видеосвязь через WebRTC и личный кабинет пациента.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">Vue 3</span>
                            <span class="tech-tag">WebRTC</span>
                            <span class="tech-tag">Node.js</span>
                        </div>
                        <span class="project-link">Код на GitHub <span>↗</span></span>
                    </div>
                </a>

                <a href="https://github.com/nicedebug/premium-real-estate" target="_blank" class="project-card reveal delay-1">
                    <div class="project-info">
                        <h3>Премиальный ЖК</h3>
                        <p>Иммерсивный промо-сайт с интеграцией 3D-тура по квартирам и сложными скролл-анимациями на GSAP.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">Three.js</span>
                            <span class="tech-tag">GSAP</span>
                            <span class="tech-tag">React</span>
                        </div>
                        <span class="project-link">Открыть сайт <span>↗</span></span>
                    </div>
                </a>

                <a href="https://github.com/nicedebug/lms-platform" target="_blank" class="project-card reveal delay-2">
                    <div class="project-info">
                        <h3>LMS платформа</h3>
                        <p>Система управления обучением с интерактивным видеоплеером, системой тестов и трекингом прогресса.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">React</span>
                            <span class="tech-tag">Redux</span>
                            <span class="tech-tag">Firebase</span>
                        </div>
                        <span class="project-link">Посмотреть код <span>↗</span></span>
                    </div>
                </a>

                <a href="https://github.com/nicedebug/logistics-crm" target="_blank" class="project-card reveal delay-3">
                    <div class="project-info">
                        <h3>CRM для логистики</h3>
                        <p>Внутренний инструмент с drag-and-drop канбан-доской. Автоматизация отчетов сэкономила менеджерам 10 часов в неделю.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">Vue 3</span>
                            <span class="tech-tag">Vuetify</span>
                            <span class="tech-tag">TypeScript</span>
                        </div>
                        <span class="project-link">Демо-версия <span>↗</span></span>
                    </div>
                </a>

                <a href="https://github.com/nicedebug/ai-image-generator" target="_blank" class="project-card reveal delay-1">
                    <div class="project-info">
                        <h3>AI Image Generator</h3>
                        <p>Интерфейс для нейросети генерации изображений с динамическим обновлением превью и настройкой промптов в реальном времени.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">React</span>
                            <span class="tech-tag">Framer Motion</span>
                            <span class="tech-tag">OpenAI</span>
                        </div>
                        <span class="project-link">Изучить проект <span>↗</span></span>
                    </div>
                </a>

                <a href="https://github.com/nicedebug/nft-marketplace" target="_blank" class="project-card reveal delay-2">
                    <div class="project-info">
                        <h3>NFT Маркетплейс</h3>
                        <p>Полный редизайн ключевого флоу покупки цифрового искусства. Снижение процента брошенных корзин на 15%.</p>
                        <div class="tech-stack">
                            <span class="tech-tag">Figma</span>
                            <span class="tech-tag">Web3.js</span>
                            <span class="tech-tag">SCSS</span>
                        </div>
                        <span class="project-link">Смотреть макет <span>↗</span></span>
                    </div>
                </a>
            </div>
        </div>
    </section>

    <!-- CONTACT -->
    <section id="contacts" class="contact">
        <div class="wrap">
            <h2 class="contact-title reveal delay-1">
                Давайте<br>
                <span class="accent">работать</span> вместе
            </h2>

            <div class="contact-links reveal delay-2">
                <a href="mailto:vika.dementeva.07@list.ru" class="contact-link">Email <span>↗</span></a>
                <a href="tel:+79114998132" class="contact-link">Телефон <span>↗</span></a>
                <a href="https://t.me/superficial_genius" target="_blank" class="contact-link">Telegram <span>↗</span></a>
                <a href="https://github.com/vika-dementeva" target="_blank" class="contact-link">GitHub <span>↗</span></a>
            </div>
        </div>
    </section>

    <!-- FOOTER (ПРОФЕССИОНАЛЬНЫЙ) -->
    <footer>
        <div class="wrap">
            <div class="footer-top">
                <div class="footer-brand">
                    <h3>Виктория Дементьева</h3>
                    <p>Senior Frontend-разработчик и UI/UX дизайнер. Создаю цифровые продукты высшего качества с фокусом на производительность и пользовательский опыт.</p>
                </div>
                <div class="footer-nav">
                    <div class="footer-col">
                        <h4>Навигация</h4>
                        <ul>
                            <li><a href="#about">Обо мне</a></li>
                            <li><a href="#experience">Опыт работы</a></li>
                            <li><a href="#projects">Проекты</a></li>
                            <li><a href="#contacts">Контакты</a></li>
                        </ul>
                    </div>
                    <div class="footer-col">
                        <h4>Юридическая информация</h4>
                        <ul>
                            <li><a href="#" class="legal">Политика конфиденциальности</a></li>
                            <li><a href="#" class="legal">Условия использования</a></li>
                            <li><a href="#" class="legal">Карта сайта</a></li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <div class="footer-bottom">
                <span>© 2026 Виктория Дементьева. Все права защищены.</span>
                <span>Сделано с вниманием к деталям</span>
            </div>
        </div>
    </footer>

    <script>
        // === КАСТОМНЫЙ КУРСОР ===
        const dot = document.querySelector('.cursor-dot');
        const ring = document.querySelector('.cursor-ring');
        let mouseX = 0, mouseY = 0;
        let ringX = 0, ringY = 0;

        document.addEventListener('mousemove', (e) => {
            mouseX = e.clientX;
            mouseY = e.clientY;
            dot.style.left = mouseX + 'px';
            dot.style.top = mouseY + 'px';
        });

        function animateRing() {
            ringX += (mouseX - ringX) * 0.15;
            ringY += (mouseY - ringY) * 0.15;
            ring.style.left = ringX + 'px';
            ring.style.top = ringY + 'px';
            requestAnimationFrame(animateRing);
        }
        animateRing();

        const hoverElements = document.querySelectorAll('a, button, .project-card, .exp-item');
        hoverElements.forEach(el => {
            el.addEventListener('mouseenter', () => ring.classList.add('hover'));
            el.addEventListener('mouseleave', () => ring.classList.remove('hover'));
        });

        // === REVEAL ON SCROLL ===
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('active');
                    observer.unobserve(entry.target);
                }
            });
        }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

        document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

        // === ПАРАЛЛАКС ДЛЯ HERO ===
        window.addEventListener('scroll', () => {
            const scrolled = window.pageYOffset;
            const heroTitle = document.querySelector('.hero-title');
            if (heroTitle && scrolled < window.innerHeight) {
                heroTitle.style.transform = `translateY(${scrolled * 0.15}px)`;
                heroTitle.style.opacity = 1 - (scrolled / (window.innerHeight * 0.8));
            }
        });
    </script>
</body>
</html>
