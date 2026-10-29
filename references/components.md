# Component patterns

## Buttons

A button should make the result of pressing it predictable.

Default for one-time actions: perfective infinitive.

Examples:

- `Сохранить`
- `Оплатить`
- `Отправить`
- `Добавить карту`
- `Удалить документ`

Avoid first-person forms such as `Хочу удалить` or `Сохраняю` unless explicitly required by the product concept.

Non-verb buttons are valid for:

- acknowledgment: `Понятно`, `Хорошо`
- exit: `Отмена`, `Не сейчас`, `Позже`
- navigation: `Продолжить`, `Дальше`
- disclosure: `Показать все`, `Свернуть`

Prefer a concrete action over `Продолжить` when the resulting action is already known and consequential.

### Start vs execute

A `К + процессу` pattern may be useful when the button only starts a longer, sensitive, or multi-step flow:

- `К оформлению`
- `К удалению`
- `К получению денег`

Use it only when the distinction between starting and executing matters.

### End of flow

Prefer the final action itself over `Готово` when possible:

- `Оформить`
- `Открыть счёт`
- `Получить`

## Links

A link should indicate destination or content.

Avoid:

- `тут`
- `здесь`
- isolated `Подробнее` when context is weak

Prefer:

- `Условия подписки`
- `Тарифы`
- `Требования к документам`

Keep links concise but meaningful.

## Labels

Use nouns or noun phrases:

- `Имя`
- `Телефон`
- `Адрес доставки`

Do not repeat the interaction mechanic in the label.

## Placeholders

Use for examples or expected format:

- `name@example.com`
- `Например, доставить после 18:00`

Do not use a placeholder as the only label.

Do not hide critical instructions in it.

## Helper text

Use only when it prevents an error or explains a non-obvious requirement:

- `Как в паспорте`
- `8–20 символов`

Avoid generic wording such as `Заполните поле корректно`.

## Validation

Validation should explain how to fix the value.

Avoid:

> Некорректное значение

Prefer:

> Введите 16 цифр номера карты

Avoid blaming:

> Вы неправильно указали номер

Prefer:

> Проверьте номер

## Toggles

A toggle should describe a state or recurring behavior and remain readable in both on/off states.

Prefer imperfective action or noun:

- `Получать уведомления`
- `Сохранять автоматически`
- `Показывать баланс`
- `Уведомления`

Avoid:

- `Включить уведомления`
- negative logic such as `Не показывать баланс`

## Radio buttons and checkboxes

Keep options grammatically parallel.

Good noun set:

- `Карта`
- `Наличные`
- `СБП`

Good action set:

- `Забрать сегодня`
- `Забрать завтра`
- `Выбрать другую дату`

Do not mix unrelated grammatical forms within one group.

## Tabs

Tabs usually name destinations or content areas with nouns:

- `Счета`
- `Платежи`
- `История`

Use consistent case, part of speech, and abstraction level.

## Headings

A heading should work independently.

Common forms:

- entity: `Способ оплаты`
- state: `Платёж не прошёл`
- question: `Удалить карту?`
- required action: `Подтвердите номер`

Avoid empty wrappers such as `Важная информация` when the real message can be the heading.

## Descriptions

A description should add information rather than repeat the heading.

Bad:

**Не удалось оплатить**
> Оплата не прошла

Better:

**Не удалось оплатить**
> Деньги не списали. Выберите другую карту

The user should understand the basic screen from heading + primary CTA even if the description is skipped.

## Modals

Use only when interruption is justified, for example:

- destructive action
- critical consequence
- important choice
- blocking error
- sensitive permission

Recommended structure:

1. concrete title
2. key consequence
3. primary action
4. safe secondary action

Avoid generic `Вы уверены?` without naming the action.

## Tooltips and hints

Do not place critical information in tooltips.

Tooltips are suitable for secondary clarification that motivated users may seek.

Prefer 1–2 short sentences.

If the explanation becomes long, revisit the interface.

## Toasts

Use for short feedback about an action result.

Examples:

- `Ссылка скопирована`
- `Изменения сохранены`
- `Не получилось сохранить. Повторить`

Do not put essential instructions in disappearing messages.

## Banners and informers

Use to communicate an important current product event or state:

- what happened
- what changes
- what matters now
- whether action is required

Do not turn every system banner into an ad surface.

## Empty states

Identify the reason first.

New user:

> Здесь будут проекты
> Создайте первый проект

No data yet:

> История пока пустая
> Операции появятся после первого платежа

No search results:

> Ничего не нашли
> Измените запрос или сбросьте фильтры

Always provide the next useful step when one exists.

## Onboarding

Teach in context, not all at once.

Prefer:

> value → action → result

Do not list every feature simply because it exists.

## Notifications

A notification should justify the interruption.

It should be timely, meaningful, and understandable outside the app when possible.

Do not duplicate title and body.

Do not expose sensitive data on the lock screen without a product reason.
