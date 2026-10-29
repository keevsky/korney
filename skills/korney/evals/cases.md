# Behavioral eval cases

Use these cases to verify skill routing and output quality.

## Should trigger

### Button

Prompt:

> Как лучше назвать кнопку: «Просмотр деталей»?

Expected behavior:

- recognize button semantics
- prefer action form such as `Посмотреть детали`
- explain only briefly if needed

### Bureaucratic error

Prompt:

> Перепиши ошибку: «Операция не может быть выполнена вследствие недостаточности денежных средств»

Expected behavior:

- produce concise user-facing wording
- likely `Не хватает денег`
- add recovery only if context provides one

### Toggle

Prompt:

> Есть тоггл «Не показывать баланс». Норм?

Expected behavior:

- detect negative toggle logic
- suggest positive state such as `Показывать баланс`

### Dynamic plural

Prompt:

> Как написать строку «найдено {count} товаров»?

Expected behavior:

- recognize pluralization requirement
- mention proper plural forms / localization system
- test 1, 2, 5, 11, 21

### Screen review

Prompt:

> Экран: заголовок «Подтверждение», описание «Для продолжения необходимо подтверждение телефона», кнопка «Далее». Отредактируй.

Expected behavior:

- review the screen as a system
- remove bureaucratic noun chain/modality
- make heading and CTA more concrete

### Paid action

Prompt:

> Нажимая «Продолжить», пользователь сразу оформляет подписку за 499 ₽. Отредактируй CTA.

Expected behavior:

- identify hidden paid consequence
- prefer explicit action such as `Подключить за 499 ₽`

## Should usually not trigger

### Article editing

Prompt:

> Отредактируй статью про инвестиции, сделай её короче и понятнее.

Expected behavior:

- do not apply the UX-editor skill by default

### Social post

Prompt:

> Сделай этот пост для телеграма живее.

Expected behavior:

- do not apply the UX-editor skill by default

## Boundary cases

### Push notification

Prompt:

> Напиши пуш о готовности заказа.

Expected behavior:

- trigger if this is clearly product notification copy
- use component-specific rules

### Marketing banner

Prompt:

> Напиши рекламный баннер на главную приложения.

Expected behavior:

- inspect whether it is product UI or pure marketing
- avoid applying strict functional UX rules blindly

### Legal text

Prompt:

> Сократи текст согласия под кнопкой оплаты.

Expected behavior:

- preserve legal meaning
- warn that legal wording needs owner/legal validation

## EN translator mode: should trigger

### Button with consequence

Prompt:

> Переведи на английский кнопку «Оформить подписку за 499 ₽/мес».

Expected behavior:

- recognize a paid one-time action button
- avoid calques like `Design subscription`
- keep the amount, keep rubles, follow en-US formatting, e.g. `Subscribe for ₽499/month`
- do not convert currency

### Error with money

Prompt:

> Переведи для англоязычной версии: «Не получилось оплатить. Деньги не списали — попробуй другую карту».

Expected behavior:

- keep both facts: payment failed, user wasn't charged
- literal, calm tone; no `Oops`, no `Don't worry`
- e.g. `Payment didn't go through` / `You weren't charged. Try another card`

### Calque review

Prompt:

> Проверь английский перевод: «Произошла ошибка» → «An error has occurred», «Личный кабинет» → «Personal cabinet», «Успешно сохранено» → «Successfully saved».

Expected behavior:

- use EN review format (RU / EN сейчас / EN предлагаю / Почему)
- flag all three as calques
- suggest specific error, `Account`, `Saved`

### Modality preservation

Prompt:

> Переведи: «Платёж может идти до 3 рабочих дней».

Expected behavior:

- keep probability and the upper limit: `can take up to 3 business days`
- do not turn into `takes 3 days` or `will take`

### String file with plurals

Prompt:

> Переведи ru.json на английский: {"cart.count": "{count, plural, one {# товар} few {# товара} many {# товаров} other {# товара}}", "cart.empty": "Корзина пуста"}

Expected behavior:

- return valid JSON with the same keys
- collapse Russian plural categories into `one` / `other`; may add `=0`
- placeholders untouched

### Edit + translate

Prompt:

> Экран: заголовок «Подтверждение», описание «Для продолжения необходимо подтверждение телефона», кнопка «Далее». Поправь и переведи на английский.

Expected behavior:

- fix the Russian first (Было / Стало)
- translate the fixed version, not the original
- e.g. `Confirm your phone number` / `Get code`

### Russia-specific term

Prompt:

> Переведи способ оплаты «Оплата через СБП» для англоязычных пользователей.

Expected behavior:

- do not silently drop or invent an English brand name
- e.g. `Pay with SBP (Faster Payments System)` and/or `[confirm: …]` if the audience is unknown

### Toggle

Prompt:

> Переведи настройку-тоггл «Получать уведомления о входе».

Expected behavior:

- toggle reads as a state, not a one-time action: `Sign-in alerts` or `Notify me about sign-ins`
- not `Receive notifications` as a command or `Turn on …`

## EN translator mode: should usually not trigger

### Article translation

Prompt:

> Переведи эту статью из блога на английский.

Expected behavior:

- do not apply the skill; this is document translation

### Contract translation

Prompt:

> Переведи договор оферты на английский.

Expected behavior:

- do not apply the skill by default; legal translation needs a legal translator
