# CV — Славитинский Андрей Михайлович

Junior Manual QA  
Уфа · удалённо · готов от 20 часов в неделю

Andrwhat86@gmail.com · [Telegram @byTekhno](https://t.me/byTekhno) · [GitHub](https://github.com/byTekhno)

---

## Кратко

Начинающий Manual QA с учебной практикой, практикой на билде Spinova (Steam, собственный движок) и полной тестовой документацией в GitHub.

|                     |                                                               |
| ------------------- | ------------------------------------------------------------- |
| **Сильные стороны** | внимательность, системность в документации и прогонах         |
| **Фокус**           | web / mobile (ручное), продуктовое QA, игровое QA             |
| **Сейчас учу**      | API (Postman/Swagger), основы клиент-сервер и БД, базовый код |

---

## Портфолио
### [spinova-qa](https://github.com/byTekhno/spinova-qa)

Ручное тестирование игры **Spinova** (Steam, рогалик-декбилдер на собственном движке) — практика на реальном билде 0.0.19, 19.11.2026

- Тест-план: **81 проверка** (P0/P1/P2) — [checklists/spinova-checklist.md](https://github.com/byTekhno/spinova-qa/blob/main/checklists/spinova-checklist.md)
- Test run: **81/81 Pass** — [test-runs/spinova-0.0.19.md](https://github.com/byTekhno/spinova-qa/blob/main/test-runs/spinova-0.0.19.md)
- Конфигурация: Win 11 / RTX 3060 / DX11 / 1920×1080 / Fullscreen
- Покрыто: основной цикл, сохранения/Steam Cloud, комбо-формулы, режимы поля, Древние, инструменты, благословения/клятвы, день/ночь, магазин, локализация RU/EN, Steam-интеграции, soak 24–72 ч, fuzzing сейвов/конфигов
- Структура: [`checklists/`](https://github.com/byTekhno/spinova-qa/tree/main/checklists) · [`test-runs/`](https://github.com/byTekhno/spinova-qa/tree/main/test-runs) · [`screenshots/`](https://github.com/byTekhno/spinova-qa/tree/main/screenshots)

### [saucedemo-qa](https://github.com/byTekhno/saucedemo-qa)

Учебное ручное тестирование [saucedemo.com](https://www.saucedemo.com)

- Smoke: **14/14 Pass** ([checklists/smoke.md](https://github.com/byTekhno/saucedemo-qa/blob/main/checklists/smoke.md))
- Test run: **Pass 35 / Fail 2 / Blocked 1** ([test-runs/2026-08-20.md](https://github.com/byTekhno/saucedemo-qa/blob/main/test-runs/2026-08-20.md))
- Баг-репорты: [BUG-004](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-004-empty-cart-checkout.md), [BUG-005](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-005-reset-app-state-buttons.md), [BUG-006](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-006-error-user-remove-not-clickable.md), [BUG-007](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-007-error-user-add-disabled.md), [BUG-008](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-008-error-user-checkout-lastname-finish.md)
- Известные дефекты демо-стенда (подтверждены): [BUG-001](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-001-wrong-images-problem-user.md), [BUG-002](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-002-checkout-lastname-problem-user.md), [BUG-003](https://github.com/byTekhno/saucedemo-qa/blob/main/bugs/BUG-003-visual-user-layout.md)
- Модули: [логин](https://github.com/byTekhno/saucedemo-qa/blob/main/test-cases/01-login.md), [каталог](https://github.com/byTekhno/saucedemo-qa/blob/main/test-cases/02-inventory.md), [корзина](https://github.com/byTekhno/saucedemo-qa/blob/main/test-cases/03-cart.md), [checkout](https://github.com/byTekhno/saucedemo-qa/blob/main/test-cases/04-checkout.md), [меню и сессия](https://github.com/byTekhno/saucedemo-qa/blob/main/test-cases/05-menu-and-session.md)
- Структура: [`checklists/`](https://github.com/byTekhno/saucedemo-qa/tree/main/checklists) · [`test-cases/`](https://github.com/byTekhno/saucedemo-qa/tree/main/test-cases) · [`test-runs/`](https://github.com/byTekhno/saucedemo-qa/tree/main/test-runs) · [`bugs/`](https://github.com/byTekhno/saucedemo-qa/tree/main/bugs)

### [testgrow-internet-bank-qa](https://github.com/byTekhno/testgrow-internet-bank-qa)

Учебный интернет-банк (курс Test Grow): требования, тест-план, кейсы, прогоны, баг-репорты

- Smoke: **Pass 3 / Fail 2** ([test-runs/2026-08-29.md](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/test-runs/2026-08-29.md))
- Test run: **Pass 22 / Fail 10 / Blocked 3 / Skipped 3** ([test-runs/2026-08-29.md](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/test-runs/2026-08-29.md))
- Баг-репорты: [BUG-001](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-001-savings-no-account-details.md), [BUG-002](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-002-transfer-amount-question-marks.md), [BUG-003](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-003-same-account-type-transfer-blocked.md), [BUG-004](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-004-deposit-account-not-shown.md), [BUG-005](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-005-credit-list-no-currency-filter.md), [BUG-006](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-006-ruble-limit-boundary-transfer-allowed.md), [BUG-007](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-007-ruble-minimum-transfer-1000.md), [BUG-008](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/bug-reports/BUG-008-negative-amount-button-active.md)
- Модули: авторизация, меню, список счетов, детали счёта, перевод, регресс
- Qase: 38 кейсов и результаты прогона (22 Pass / 10 Fail / 3 Blocked / 3 Skipped) перенесены в учебный проект, [скриншоты](https://github.com/byTekhno/testgrow-internet-bank-qa#кейсы-и-прогон-в-qase)
- Jira: 8 багов перенесены в учебный проект (CSV-импорт, метки, доска), [скриншоты](https://github.com/byTekhno/testgrow-internet-bank-qa#баги-в-jira)
- Требования и тест-план: [requirements/ibrequirements.md](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/requirements/ibrequirements.md), [test-plans/](https://github.com/byTekhno/testgrow-internet-bank-qa/blob/main/test-plans)

### [mobile-qa](https://github.com/byTekhno/mobile-qa)

Мобильный веб на реальном iPhone 11 (iOS 27.0.1, Safari): [saucedemo.com](https://www.saucedemo.com)

- Чек-лист: **37 проверок** — смоук, вёрстка, клавиатура, навигация, прерывания, сеть ([checklists/smoke-ios-safari.md](https://github.com/byTekhno/mobile-qa/blob/main/checklists/smoke-ios-safari.md))
- Test run: **Pass 36 / Fail 0 / Blocked 1** ([test-runs/2026-10-19.md](https://github.com/byTekhno/mobile-qa/blob/main/test-runs/2026-10-19.md))
- Новых дефектов нет; подтверждён известный дефект `visual_user`, наблюдения сверены с десктопом на 375px

---

## Навыки

**Тестирование:** ручное функциональное (web, мобильный веб на iPhone / Safari) · smoke · регрессионное · сквозное (E2E) · альфа- и бета-тестирование · юзабилити и совместимость (базово)  
**Уровни тестирования (теория):** модульное · интеграционное · системное · приёмочное  
**Подходы:** black box · white box (теория)  
**Тест-дизайн:** EP · BVA · Decision Table · Pairwise · State Transition  
**Документация:** тест-кейсы · чек-листы · баг-репорты · test runs  
**Инструменты:** DevTools · Jira (учебный проект) · Qase (учебный проект) · TestIT · Git / GitHub  
**Игровое QA:** тест-план P0/P1/P2 · сохранения/Steam Cloud · комбо-формулы · soak 24–72 ч · fuzzing сейвов/конфигов · Steam-интеграции (достижения, оверлей, Steam Input, Big Picture) · локализация RU/EN
**Языки:** RU — родной · EN — A2

---

## Файлы в этом репозитории

| Файл                                 | Описание                |
| ------------------------------------ | ----------------------- |
| [resume.md](./resume.md)             | Полное резюме           |
| [resume.pdf](./resume.pdf)           | Резюме в PDF            |
| [cover-letter.md](./cover-letter.md) | Сопроводительное письмо |

**Скачать PDF:**
- [Прямая ссылка (raw)](https://github.com/byTekhno/cv/raw/main/resume.pdf)

---

## Опыт и обучение

- **Test Grow** — курс по тестированию *(в процессе)*
- **Hexlet** — [Введение в тестирование](https://ru.hexlet.io/programs/testing-basics-free)
- **Stepik** — [Тестирование ПО с нуля](https://stepik.org/course/171826/syllabus)

**Опыт до QA:** 3 года на производстве (Транснефть — Сибирь, РН-Юганскнефтегаз) — сборка, ремонт и испытания оборудования на стенде, выявление и предупреждение брака.  
**Образование:** УрФУ (Екатеринбург), Институт материаловедения и металлургии, 2018

---

*Учебные проекты и курсы — не коммерческий опыт.*
