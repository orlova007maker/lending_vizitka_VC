# Виктория Орлова — сайт-визитка

Одностраничный лендинг AI-разработчика и вайбкодера. HTML, CSS и JavaScript в одном файле, без фреймворков и сборки.

**Домен:** [viktoria-orlova.ru](https://viktoria-orlova.ru/)

---

## Структура проекта

| Файл | Назначение |
|------|------------|
| `index.html` | Главная страница (все секции, стили, скрипты) |
| `logo.svg` | Логотип в шапке и прелоадере |
| `viktoria-photo.png` | Фото в блоке «Обо мне» |
| `case-telegram-bot.png` | Превью кейса Telegram-бота |
| `case-landing-interior.png` | Превью лендинга OVInterior |
| `case-interior-ai.png` | Превью Interior AI |
| `case-quiz.png` | Превью квиза |
| `case-letnik-shop.png` | Превью интернет-магазина LETNIK.msk |
| `privacy.html` | Политика конфиденциальности |
| `consent.html` | Согласие на обработку ПДн |
| `offer.html` | Публичная оферта |
| `cookies.html` | Cookie Policy |
| `requisites.html` | Сведения об исполнителе |
| `robots.txt` | Правила для поисковых роботов |
| `sitemap.xml` | Карта сайта |

---

## Как открыть локально

1. Откройте `index.html` двойным кликом или через браузер (Файл → Открыть).
2. Для проверки формы заявки нужен интернет — используется [FormSubmit](https://formsubmit.co/).
3. Некоторые эффекты (canvas, частицы) на `file://` могут работать иначе, чем на хостинге.

---

## Публикация на хостинг

Загрузите **все файлы** из папки проекта в корень сайта (public_html или аналог):

- HTML-страницы
- `logo.svg`
- все PNG (фото и скриншоты кейсов)
- `robots.txt`, `sitemap.xml`

После привязки домена проверьте:

- [ ] Главная открывается по `https://viktoria-orlova.ru/`
- [ ] Фото и превью кейсов отображаются
- [ ] Ссылки в портфолио работают
- [ ] Форма отправляет заявку (см. ниже)
- [ ] Сайт корректно смотрится на телефоне

---

## Форма заявки

Отправка через FormSubmit на **viktoria-romanova-1993@mail.ru**.

При **первой** тестовой отправке FormSubmit пришлёт письмо с подтверждением email — его нужно открыть и подтвердить. После этого заявки будут приходить на почту.

---

## Портфолио (ссылки в кейсах)

| Проект | Ссылка |
|--------|--------|
| Telegram-бот (демо) | [t.me/klient007_bot](https://t.me/klient007_bot) |
| OVInterior | [orlova007maker.github.io/lending_for_interior_designer/](https://orlova007maker.github.io/lending_for_interior_designer/) |
| Interior AI | [orlova007maker.github.io/AI_interior_designer/](https://orlova007maker.github.io/AI_interior_designer/) |
| Квиз | [orlova007maker.github.io/proekt_kviz/](https://orlova007maker.github.io/proekt_kviz/) |
| LETNIK.msk | [letnik-msk-runway.lovable.app/](https://letnik-msk-runway.lovable.app/) |

---

## Контакты на сайте

- **Email:** viktoria-romanova-1993@mail.ru  
- **Telegram:** [@mysteria_design](https://t.me/mysteria_design)  
- **MAX:** [профиль](https://max.ru/u/f9LHodD0cOKsSlRmP2VstRr9XWs8wwjIHHecAA8L9A6l8SHqLLzZV2NJAaA)

**Исполнитель:** Орлова Виктория Всеволодовна, самозанятая, ИНН 262610757416.

---

## Telegram-бот и токен

Ссылка на демо-бота в портфолио — это **публичная ссылка** для пользователей.

**Токен бота** (из @BotFather) **не вставляется в сайт** — это секрет для серверного кода или no-code-платформы, где бот запущен. Если токен попал в чат или в открытый код, отзовите его в BotFather и выпустите новый.

---

## Технологии

- HTML5, CSS3 (custom properties, glassmorphism, адаптив)
- Vanilla JavaScript (Intersection Observer, FormSubmit AJAX, слайдер отзывов)
- Schema.org (Person), Open Graph, favicon
- Без npm, без React/Vue, без сборщика

---

## Редактирование

Основной контент — в `index.html`:

- **Услуги и цены** — секция `#services`
- **Портфолио** — HTML-карточки `#cases` и массив `CASES` в `<script>` (модальные окна)
- **Контакты и форма** — секция `#contact`
- **Meta и SEO** — блок `<head>` в начале файла

Юридические тексты — в отдельных HTML-файлах в корне проекта.

---

© 2026 Виктория Орлова
