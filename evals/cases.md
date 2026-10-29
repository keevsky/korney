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
