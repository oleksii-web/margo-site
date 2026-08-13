# План реализации: сайт-визитка дизайнера Марго

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Статический одностраничник-воронка «Марго — логотипы и сайты» (RU + EN), опубликованный на GitHub Pages, все призывы ведут в Telegram.

**Architecture:** Чистая статика без сборщиков: `index.html` (RU), `en/index.html` (EN), общий `styles.css`. Плавный скролл — через CSS `scroll-behavior`. Единственный JS — 5 строк, которые проставляют одну Telegram-ссылку всем кнопкам (`data-tg`), чтобы менять её в одном месте.

**Tech Stack:** HTML5, CSS3, минимальный vanilla JS, GitHub Pages, gh CLI.

**Спека:** `docs/superpowers/specs/2026-08-13-margo-site-design.md`

---

## Структура файлов

- `styles.css` — вся стилистика (палитра «тёплый и личный»: фон `#fdf1e7`, текст `#3a2e28`, акцент `#3a7d5d`).
- `index.html` — русская версия, основная. Внизу — блок констант с `TODO`-заглушками (Telegram, Instagram, email).
- `en/index.html` — английская версия, идентичная по блокам, стили из `../styles.css`.
- Тестов-фреймворков нет — проверка каждой задачи руками в браузере по чек-листу из шага «Проверка».

---

### Task 1: Стили (`styles.css`)

**Files:**
- Create: `styles.css`

- [ ] **Step 1: Создать `styles.css` целиком**

```css
:root {
  --bg: #fdf1e7;
  --ink: #3a2e28;
  --muted: #8d7466;
  --accent: #3a7d5d;
  --card: #fff8f1;
  --line: #ecd9c6;
  --label: #b08968;
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  font-family: "Avenir Next", Avenir, "Segoe UI", system-ui, sans-serif;
  background: var(--bg);
  color: var(--ink);
  line-height: 1.55;
}
.wrap { max-width: 960px; margin: 0 auto; padding: 0 20px; }
h1, h2, h3, h4 { line-height: 1.2; margin: 0 0 12px; }
h2 { font-size: 30px; margin-bottom: 24px; }
section { padding: 56px 0; }

/* Шапка */
.site-header {
  position: sticky; top: 0; z-index: 10;
  background: rgba(253, 241, 231, 0.93);
  backdrop-filter: blur(6px);
  border-bottom: 1px solid var(--line);
}
.header-inner {
  max-width: 960px; margin: 0 auto; padding: 12px 20px;
  display: flex; align-items: center; gap: 18px;
}
.brand { font-weight: 700; color: var(--ink); text-decoration: none; }
.site-nav { display: flex; gap: 16px; margin-right: auto; }
.site-nav a, .lang { color: var(--muted); text-decoration: none; }
.site-nav a:hover, .lang:hover { color: var(--accent); }

/* Кнопки */
.btn {
  display: inline-block; background: var(--accent); color: #fff;
  padding: 12px 26px; border-radius: 26px; text-decoration: none;
  font-weight: 600;
}
.btn:hover { filter: brightness(1.08); }
.btn-small { padding: 8px 18px; font-size: 14px; }

/* Hero */
.hero { text-align: center; padding: 90px 0 70px; }
.hero .kicker {
  font-size: 13px; letter-spacing: 2px; text-transform: uppercase;
  color: var(--label);
}
.hero h1 { font-size: 42px; margin: 14px 0 12px; }
.hero .lead { max-width: 620px; margin: 0 auto 28px; color: var(--muted); font-size: 18px; }
.hero .note { display: block; margin-top: 12px; color: var(--muted); font-size: 14px; }

/* Пакеты услуг */
.package-group { margin-bottom: 36px; }
.packages { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
.package {
  background: var(--card); border: 1px solid var(--line); border-radius: 14px;
  padding: 22px; display: flex; flex-direction: column;
}
.package h4 { font-size: 19px; }
.package ul { margin: 0 0 14px; padding-left: 18px; color: var(--muted); }
.package .meta { color: var(--label); font-size: 14px; margin-bottom: 6px; }
.package .price { margin-top: auto; font-size: 22px; font-weight: 700; color: var(--accent); }

/* Преимущества */
.features { display: grid; grid-template-columns: repeat(2, 1fr); gap: 18px; }
.feature {
  background: var(--card); border: 1px solid var(--line); border-radius: 14px;
  padding: 22px;
}
.feature p { margin: 0; color: var(--muted); }

/* Процесс */
.steps { counter-reset: step; list-style: none; margin: 0; padding: 0; display: grid; gap: 14px; }
.steps li {
  counter-increment: step; background: var(--card); border: 1px solid var(--line);
  border-radius: 14px; padding: 18px 22px 18px 64px; position: relative;
}
.steps li::before {
  content: counter(step); position: absolute; left: 18px; top: 16px;
  width: 30px; height: 30px; border-radius: 50%; background: var(--accent);
  color: #fff; font-weight: 700; display: flex; align-items: center; justify-content: center;
}

/* Работы */
.works { display: grid; grid-template-columns: repeat(3, 1fr); gap: 18px; }
.work-placeholder {
  border: 2px dashed var(--line); border-radius: 14px; min-height: 160px;
  display: flex; align-items: center; justify-content: center;
  color: var(--label); text-align: center; padding: 20px; font-size: 15px;
}

/* Финальный призыв */
.cta { text-align: center; background: var(--card); border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); }
.cta p { color: var(--muted); max-width: 520px; margin: 0 auto 24px; }

/* Футер */
.site-footer { padding: 28px 0; text-align: center; color: var(--muted); font-size: 14px; }
.site-footer a { color: var(--muted); }

/* Мобильная версия */
@media (max-width: 760px) {
  .site-nav { display: none; }
  .hero h1 { font-size: 30px; }
  h2 { font-size: 24px; }
  .packages, .features, .works { grid-template-columns: 1fr; }
}
```

- [ ] **Step 2: Коммит**

```bash
git add styles.css && git commit -m "feat: стили сайта — тёплая палитра, карточки, адаптив"
```

---

### Task 2: Русская версия (`index.html`)

**Files:**
- Create: `index.html`

- [ ] **Step 1: Создать `index.html` целиком**

```html
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Марго — логотипы и сайты для малого бизнеса</title>
  <meta name="description" content="Дизайнер Марго: логотипы и сайты с фиксированной ценой и сроком. Правки включены, общение напрямую.">
  <link rel="stylesheet" href="styles.css">
</head>
<body>

<header class="site-header">
  <div class="header-inner">
    <a class="brand" href="#top">Марго · дизайнер</a>
    <nav class="site-nav">
      <a href="#services">Услуги</a>
      <a href="#works">Работы</a>
      <a href="#contact">Контакты</a>
    </nav>
    <a class="lang" href="en/">EN</a>
    <a class="btn btn-small" data-tg href="https://t.me/username">Написать в Telegram</a>
  </div>
</header>

<main id="top">

  <section class="hero">
    <div class="wrap">
      <div class="kicker">Логотипы · Сайты</div>
      <h1>Привет! Я Марго — делаю логотипы и сайты для малого бизнеса</h1>
      <p class="lead">Тепло, лично и в срок: фиксированная цена, правки уже включены, а весь визуальный образ — от логотипа до сайта — в одних руках.</p>
      <a class="btn" data-tg href="https://t.me/username">Написать в Telegram</a>
      <span class="note">Отвечу в течение дня</span>
    </div>
  </section>

  <section id="services">
    <div class="wrap">
      <h2>Услуги и цены</h2>

      <div class="package-group">
        <h3>Логотип</h3>
        <div class="packages">
          <div class="package">
            <h4>Базовый</h4>
            <div class="meta">5–7 дней · 2 раунда правок</div>
            <ul>
              <li>2 концепции на выбор</li>
              <li>Файлы PNG + SVG</li>
            </ul>
            <div class="price">от $150</div>
          </div>
          <div class="package">
            <h4>Стандарт</h4>
            <div class="meta">7–10 дней · 3 раунда правок</div>
            <ul>
              <li>3 концепции на выбор</li>
              <li>Мини-гайд: цвета и шрифты</li>
              <li>Файлы PNG + SVG</li>
            </ul>
            <div class="price">от $300</div>
          </div>
          <div class="package">
            <h4>Бренд</h4>
            <div class="meta">2–3 недели · правки включены</div>
            <ul>
              <li>Логотип + фирменный стиль</li>
              <li>Визитки, шаблоны для соцсетей</li>
              <li>Брендбук</li>
            </ul>
            <div class="price">от $500</div>
          </div>
        </div>
      </div>

      <div class="package-group">
        <h3>Сайт</h3>
        <div class="packages">
          <div class="package">
            <h4>Лендинг</h4>
            <div class="meta">1–2 недели</div>
            <ul>
              <li>Одностраничник</li>
              <li>Адаптив под телефон</li>
              <li>Базовая настройка</li>
            </ul>
            <div class="price">от $400</div>
          </div>
          <div class="package">
            <h4>Сайт-каталог</h4>
            <div class="meta">2–3 недели</div>
            <ul>
              <li>До 5 страниц</li>
              <li>Главная, услуги, о компании, контакты</li>
            </ul>
            <div class="price">от $800</div>
          </div>
          <div class="package">
            <h4>Под ключ</h4>
            <div class="meta">3–4 недели · выгода ~15%</div>
            <ul>
              <li>Логотип «Стандарт»</li>
              <li>Лендинг единым стилем</li>
            </ul>
            <div class="price">от $900</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="why">
    <div class="wrap">
      <h2>Почему я</h2>
      <div class="features">
        <div class="feature">
          <h4>Цена и срок — до старта</h4>
          <p>Смета за 1 день, дальше цифры не меняются.</p>
        </div>
        <div class="feature">
          <h4>Правки включены</h4>
          <p>Раунды правок уже в цене — без доплат и неловких разговоров.</p>
        </div>
        <div class="feature">
          <h4>Лого + сайт в одних руках</h4>
          <p>Единый стиль без поиска второго подрядчика.</p>
        </div>
        <div class="feature">
          <h4>Пишете мне — отвечаю я</h4>
          <p>Без менеджеров и испорченного телефона.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="process">
    <div class="wrap">
      <h2>Как проходит работа</h2>
      <ol class="steps">
        <li>Пишете в Telegram пару слов о задаче.</li>
        <li>За день присылаю бриф-вопросы и точную смету.</li>
        <li>Показываю варианты, вместе доводим до идеала.</li>
        <li>Отдаю все файлы или запускаю сайт.</li>
      </ol>
    </div>
  </section>

  <section id="works">
    <div class="wrap">
      <h2>Работы</h2>
      <div class="works">
        <div class="work-placeholder">Скоро здесь будут кейсы</div>
        <div class="work-placeholder">Скоро здесь будут кейсы</div>
        <div class="work-placeholder">Скоро здесь будут кейсы</div>
      </div>
    </div>
  </section>

  <section id="contact" class="cta">
    <div class="wrap">
      <h2>Расскажите о задаче</h2>
      <p>Опишите в двух словах, что нужно — отвечу в течение дня со сметой и сроками.</p>
      <a class="btn" data-tg href="https://t.me/username">Написать в Telegram</a>
    </div>
  </section>

</main>

<footer class="site-footer">
  <div class="wrap">
    © Марго · <a href="https://instagram.com/username">Instagram</a> · <a href="mailto:hello@example.com">Email</a>
  </div>
</footer>

<script>
  // Единая точка замены контактов. TODO: подставить реальные значения.
  const TG_URL = "https://t.me/username"; // TODO: юзернейм Марго
  document.querySelectorAll("[data-tg]").forEach(function (a) { a.href = TG_URL; });
</script>

</body>
</html>
```

- [ ] **Step 2: Проверка в браузере**

Run: `open index.html`

Чек-лист: страница открывается; палитра кремовая; все 6 блоков на месте (hero → услуги → преимущества → процесс → работы → призыв); клик по якорям шапки плавно скроллит; все три кнопки Telegram ведут на `t.me/username`. Сузить окно до ширины телефона — колонки складываются в одну, меню-якоря скрываются.

- [ ] **Step 3: Коммит**

```bash
git add index.html && git commit -m "feat: русская версия одностраничника"
```

---

### Task 3: Английская версия (`en/index.html`)

**Files:**
- Create: `en/index.html`

- [ ] **Step 1: Создать `en/index.html` целиком**

Структура и классы идентичны `index.html`; отличия: `lang="en"`, пути `../styles.css` и ссылка `../` для переключателя RU, переведённые тексты.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Margo — logos and websites for small business</title>
  <meta name="description" content="Designer Margo: logos and websites with a fixed price and deadline. Revisions included, direct communication.">
  <link rel="stylesheet" href="../styles.css">
</head>
<body>

<header class="site-header">
  <div class="header-inner">
    <a class="brand" href="#top">Margo · designer</a>
    <nav class="site-nav">
      <a href="#services">Services</a>
      <a href="#works">Work</a>
      <a href="#contact">Contact</a>
    </nav>
    <a class="lang" href="../">RU</a>
    <a class="btn btn-small" data-tg href="https://t.me/username">Message on Telegram</a>
  </div>
</header>

<main id="top">

  <section class="hero">
    <div class="wrap">
      <div class="kicker">Logos · Websites</div>
      <h1>Hi! I'm Margo — I create logos and websites for small business</h1>
      <p class="lead">Warm, personal and on time: fixed price, revisions included, and your whole visual identity — from logo to website — in one pair of hands.</p>
      <a class="btn" data-tg href="https://t.me/username">Message on Telegram</a>
      <span class="note">I reply within a day</span>
    </div>
  </section>

  <section id="services">
    <div class="wrap">
      <h2>Services and pricing</h2>

      <div class="package-group">
        <h3>Logo</h3>
        <div class="packages">
          <div class="package">
            <h4>Basic</h4>
            <div class="meta">5–7 days · 2 revision rounds</div>
            <ul>
              <li>2 concepts to choose from</li>
              <li>PNG + SVG files</li>
            </ul>
            <div class="price">from $150</div>
          </div>
          <div class="package">
            <h4>Standard</h4>
            <div class="meta">7–10 days · 3 revision rounds</div>
            <ul>
              <li>3 concepts to choose from</li>
              <li>Mini style guide: colors and fonts</li>
              <li>PNG + SVG files</li>
            </ul>
            <div class="price">from $300</div>
          </div>
          <div class="package">
            <h4>Brand</h4>
            <div class="meta">2–3 weeks · revisions included</div>
            <ul>
              <li>Logo + visual identity</li>
              <li>Business cards, social media templates</li>
              <li>Brand book</li>
            </ul>
            <div class="price">from $500</div>
          </div>
        </div>
      </div>

      <div class="package-group">
        <h3>Website</h3>
        <div class="packages">
          <div class="package">
            <h4>Landing page</h4>
            <div class="meta">1–2 weeks</div>
            <ul>
              <li>One-page site</li>
              <li>Mobile-friendly</li>
              <li>Basic setup</li>
            </ul>
            <div class="price">from $400</div>
          </div>
          <div class="package">
            <h4>Multi-page site</h4>
            <div class="meta">2–3 weeks</div>
            <ul>
              <li>Up to 5 pages</li>
              <li>Home, services, about, contact</li>
            </ul>
            <div class="price">from $800</div>
          </div>
          <div class="package">
            <h4>All-inclusive</h4>
            <div class="meta">3–4 weeks · save ~15%</div>
            <ul>
              <li>“Standard” logo</li>
              <li>Landing page in one style</li>
            </ul>
            <div class="price">from $900</div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section id="why">
    <div class="wrap">
      <h2>Why me</h2>
      <div class="features">
        <div class="feature">
          <h4>Price and deadline up front</h4>
          <p>A quote within 1 day — the numbers don't change after that.</p>
        </div>
        <div class="feature">
          <h4>Revisions included</h4>
          <p>Revision rounds are already in the price — no surprise fees.</p>
        </div>
        <div class="feature">
          <h4>Logo + website in one pair of hands</h4>
          <p>One consistent style, no second contractor needed.</p>
        </div>
        <div class="feature">
          <h4>You write to me — I answer</h4>
          <p>No managers, nothing lost in translation.</p>
        </div>
      </div>
    </div>
  </section>

  <section id="process">
    <div class="wrap">
      <h2>How it works</h2>
      <ol class="steps">
        <li>Message me on Telegram with a few words about your project.</li>
        <li>Within a day I send brief questions and an exact quote.</li>
        <li>I show options and we polish them together.</li>
        <li>You get all the files, or I launch your website.</li>
      </ol>
    </div>
  </section>

  <section id="works">
    <div class="wrap">
      <h2>Work</h2>
      <div class="works">
        <div class="work-placeholder">Case studies coming soon</div>
        <div class="work-placeholder">Case studies coming soon</div>
        <div class="work-placeholder">Case studies coming soon</div>
      </div>
    </div>
  </section>

  <section id="contact" class="cta">
    <div class="wrap">
      <h2>Tell me about your project</h2>
      <p>Describe what you need in a couple of sentences — I'll reply within a day with a quote and timeline.</p>
      <a class="btn" data-tg href="https://t.me/username">Message on Telegram</a>
    </div>
  </section>

</main>

<footer class="site-footer">
  <div class="wrap">
    © Margo · <a href="https://instagram.com/username">Instagram</a> · <a href="mailto:hello@example.com">Email</a>
  </div>
</footer>

<script>
  // Single place to swap contacts. TODO: put real values.
  const TG_URL = "https://t.me/username"; // TODO: Margo's username
  document.querySelectorAll("[data-tg]").forEach(function (a) { a.href = TG_URL; });
</script>

</body>
</html>
```

- [ ] **Step 2: Проверка в браузере**

Run: `open en/index.html`

Чек-лист: стили подхватились (кремовый фон); блоки один в один как в RU-версии; ссылка «RU» в шапке ведёт на `../` (локально откроется список файлов — это нормально, на GitHub Pages откроется `index.html`); тексты без смеси языков.

- [ ] **Step 3: Коммит**

```bash
git add en/index.html && git commit -m "feat: английская версия страницы"
```

---

### Task 4: Публикация на GitHub Pages

**Files:** без новых файлов — репозиторий и настройки GitHub.

- [ ] **Step 1: Создать репозиторий и запушить**

```bash
gh repo create oleksii-web/margo-site --public --source=. --push
```

Expected: репозиторий создан, ветка `main` запушена.

- [ ] **Step 2: Включить GitHub Pages из ветки `main`**

```bash
gh api -X POST repos/oleksii-web/margo-site/pages -f "source[branch]=main" -f "source[path]=/"
```

Expected: JSON с `"status": "building"` (или уже `built`). Если Pages включены раньше — ошибка 409, тогда шаг пропустить.

- [ ] **Step 3: Проверить, что сайт открывается**

```bash
curl -s -o /dev/null -w "%{http_code}" https://oleksii-web.github.io/margo-site/
```

Expected: `200`. Первая сборка занимает до пары минут — если `404`, подождать минуту и повторить. Затем открыть в браузере обе версии: `/margo-site/` и `/margo-site/en/`.

- [ ] **Step 4: Финальный чек-лист по спеке**

- Обе языковые версии открываются и синхронны по блокам.
- Кнопки Telegram (3 шт. на каждой странице) ведут на одну ссылку из константы `TG_URL`.
- Мобильный вид: колонки в одну, ничего не выпирает за экран.
- Заглушки помечены `TODO` в коде (`TG_URL`, Instagram, email).

---

## Что остаётся после плана (не блокирует запуск)

- Заменить заглушки: Telegram-юзернейм, Instagram, email, подтвердить цены у Марго.
- Добавить реальные кейсы в блок «Работы».
- Привязать свой домен через Namecheap DNS (отдельная задача).
