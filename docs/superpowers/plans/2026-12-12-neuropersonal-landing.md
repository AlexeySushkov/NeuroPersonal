# NeuroPersonal Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Один HTML-файл — тёмный премиальный лендинг «Агентство цифровых сотрудников» на фирменной палитре, с якорным меню и адаптивом.

**Architecture:** Один статический HTML-файл с инлайн-CSS (без внешних библиотек, кроме шрифтов с Google Fonts). Секции как `<section>` с якорями `id`; сквозное меню на CSS sticky. Интерактив — нативный JS (плавный скролл, reveal-анимации, мобильное меню).

**Tech Stack:** HTML5, CSS (кастомные свойства-токены), ванильный JS. Шрифт Google Fonts.

**Spec:** `docs/superpowers/specs/2026-12-12-neuropersonal-landing-design.md`

## Global Constraints

- Палитра строго: `#091D2C` (фон), `#48DBA5` (акцент), `#26A69A` (вторичный), `#F1F5F9` (текст).
- Язык контента — русский; текст и цвета брать из брифа без изменений.
- Боковой отступ на мобильных 16px; горизонтального скролла на 375px быть не должно.
- Заголовок страницы — `<title>` из двух–четырёх слов, не «Name: explainer».
- Внешние скрипты только с cdnjs/cloudflare; шрифты только Google Fonts; всё остальное инлайн.
- Тёмная тема: цвета как токены на `:root`, `body` с явным фоном.

## Review Focus

1. **Узкий экран (375px):** карточки L1–L5 и три продукта не должны вызывать горизонтальный скролл — тест: открыть на 375px, убедиться в отсутствии скролла.
2. **Цвета:** все четыре hex должны встречаться ровно в этих значениях — тест: grep по файлу.
3. **Навигация:** клик по пункту меню прокручивает к секции; на мобильном меню открывается/закрывается — тест: ручная проверка в браузере.
4. **Контент:** каждая строка брифа (оффер, 3 шага, 8 пунктов, 5 уровней, 3 продукта) присутствует — тест: сверка с `_extracted.txt`.
5. **Типографика контраст:** зелёный/бирюзовый текст на тёмно-синем читается — тест: визуальная проверка.

---

### Task 1: Каркас, дизайн-токены и Hero

**Files:**
- Create: `index.html`

**Interfaces:**
- Produces: CSS-токены `--bg: #091D2C; --accent: #48DBA5; --secondary: #26A69A; --text: #F1F5F9;`; секция `<header id="top">` и `<section id="hero">` с кнопкой-якорем `#contact`; меню с ссылками `#process`, `#levels`, `#products`, `#contact`.

- [ ] **Step 1: Создать `index.html` со скелетом и токенами**

`<!doctype html>`, `<meta charset="utf-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>NeuroPersonal — цифровые сотрудники</title>`. В `<style>` на `:root` объявить ровно четыре токена цветов. Подключить шрифт с Google Fonts (например, Inter) одним `<link>`. Задать `body { background: var(--bg); color: var(--text); }`.

- [ ] **Step 2: Добавить шапку и Hero**

Шапка: логотип `neuropersonal.ru` + меню (Главная, Процесс, Уровни, Продукты, Контакты). Hero: заголовок «Агентство цифровых сотрудников», подзаголовок «Расширяйте бизнес, а не штат», чипы «ИИ-ассистенты · Цифровые сотрудники · Автоматизация бизнеса», кнопка-якорь «Связаться» → `#contact`.

- [ ] **Step 3: Проверить токены и скелет**

Run: `grep -o '#091D2C\|#48DBA5\|#26A69A\|#F1F5F9' index.html | sort | uniq -c`
Expected: все четыре hex присутствуют, каждый ≥1.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "add landing skeleton, tokens and hero"
```

---

### Task 2: Контентные секции

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: токены и шапку из Task 1.
- Produces: `<section id="manifest">`, `<section id="process">`, `<section id="method">`, `<section id="levels">`, `<section id="products">`, `<section id="examples">`, `<section id="contact">`.

- [ ] **Step 1: Секция «Манифест» (`#manifest`)**

Текст: «Мы не просто программируем искусственный интеллект. Мы проектируем цифровые должности, создаём сотрудников и формируем цифровые команды для вашего бизнеса.»

- [ ] **Step 2: Секция «Процесс» (`#process`) — 3 карточки**

AI-аудит процессов (цель: понять, где ИИ даст наибольший эффект) → Работающий цифровой сотрудник (цель: сократить время ручной работы) → Цифровая команда (цель: сопровождение и развитие). Каждая карточка: название + цель.

- [ ] **Step 3: Секция «Проектирование» (`#method`) — 8 пунктов**

Подводка: «Каждый цифровой сотрудник начинается с должностной инструкции». Список из 8 пунктов «Что вы получаете»: описание должности; функции и обязанности; требования к знаниям; рабочие сценарии и регламенты; интеграции; границы полномочий; критерии эффективности; основа для ТЗ.

- [ ] **Step 4: Секция «Уровни автономности» (`#levels`) — L1–L5**

Пять карточек с бейджами: L1 Консультант, L2 Ассистент, L3 Исполнитель, L4 Автономный сотрудник, L5 Цифровой координатор. Оформить как шкалу прогрессии (L1 слева → L5 справа). Добавить примечание про закрепление уровня в должностной инструкции и права доступа.

- [ ] **Step 5: Секция «Продукты» (`#products`) — 3 карточки**

Персональный ИИ-ассистент, Цифровая служба поддержки (AI Customer Support), Корпоративный ИИ-ассистент (AI Knowledge Assistant). Для каждой: проблема / решение / «что умеет» (список) / результат.

- [ ] **Step 6: Секции «Примеры» и «Контакты» (`#examples`, `#contact`)**

Примеры: MirrorVote, FactChecker, ссылки GitHub/Habr. Контакты: заголовок «Как связаться», место под Telegram-QR (плейсхолдер-блок), CTA.

- [ ] **Step 7: Сверка контента**

Run: сверить текст секций со списком разделов в `docs/_extracted.txt` — каждый смысловой блок брифа присутствует.

- [ ] **Step 8: Commit**

```bash
git add index.html
git commit -m "add all content sections"
```

---

### Task 3: Интерактив и адаптив

**Files:**
- Modify: `index.html`

**Interfaces:**
- Consumes: секции и якоря из Task 2.
- Produces: JS-обработчики плавного скролла, reveal-при-скролле (IntersectionObserver), toggle мобильного меню; `@media (max-width: 768px)`.

- [ ] **Step 1: Плавный скролл и активное меню**

JS: клик по якорю → `scrollIntoView({behavior:'smooth'})`; закрытие мобильного меню после клика.

- [ ] **Step 2: Reveal-анимации**

JS: `IntersectionObserver` добавляет класс `visible` элементам с классом `reveal`; в CSS `.reveal { opacity:0; transform: translateY(16px); transition: ... }` и `.reveal.visible { opacity:1; transform:none; }`.

- [ ] **Step 3: Мобильное меню**

Кнопка-бургер (показывается ≤768px) переключает класс `open` на навигации.

- [ ] **Step 4: Медиазапросы и сетки**

`@media (max-width: 768px)`: боковой отступ 16px; сетки карточек процессов/уровней/продуктов переходят в одну колонку; шкала L1–L5 становится вертикальной; `overflow-x: hidden` на `body`.

- [ ] **Step 5: Проверка адаптива**

Run: открыть `index.html` в браузере, DevTools → 375px: горизонтального скролла нет; меню открывается/закрывается; якоря работают.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "add interactions and responsive layout"
```

---

### Task 4: Проверка и публикация

**Files:**
- Modify: `index.html` (только если найдутся правки)

**Interfaces:**
- Consumes: готовую страницу из Task 3.

- [ ] **Step 1: Загрузить skill `artifact-design` и следовать контракту страницы**

- [ ] **Step 2: Финальная сверка с Review Focus**

Проверить все 5 пунктов Review Focus: 375px без скролла, ровно 4 hex-цвета, навигация, полнота контента, контраст.

- [ ] **Step 3: Опубликовать артефакт**

Run: `Artifact(action="publish", file_path="index.html", icon="bot")` — передать ссылку пользователю.

- [ ] **Step 4: Commit (если были правки)**

```bash
git add index.html
git commit -m "finalize landing page"
```
