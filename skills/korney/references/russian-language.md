# Russian morphology and interface syntax

## 1. Determine the grammatical role first

Before writing, classify the component as one of:

- user action
- system action
- entity name
- state
- result
- instruction
- choice
- setting
- warning
- question
- legal consent
- dynamic string

The same lexical meaning may require different grammar:

- button: `Сохранить`
- status: `Сохранено`
- field label: `Название`
- setting: `Сохранять автоматически`
- instruction: `Сохраните документ перед выходом`

## 2. Interface syntax

Read neighboring UI strings as one exchange.

System:

> Не хватает денег

User action:

> Пополнить счёт

System:

> Удалить карту?

User action:

> Удалить

Check that headings, descriptions, controls, and results fit grammatically and semantically.

## 3. Verb aspect

Use aspect intentionally.

### Perfective aspect

Usually for a one-time action with a concrete result:

- `Сохранить`
- `Отправить`
- `Оплатить`
- `Подключить`
- `Удалить`
- `Добавить`

This is the default for one-shot action buttons.

### Imperfective aspect

Use for ongoing or repeated behavior:

- `Получать уведомления`
- `Сохранять автоматически`
- `Показывать баланс`
- `Отправлять отчёт каждый месяц`

Compare:

- `Отправить отчёт` — once
- `Отправлять отчёт каждый месяц` — recurring

## 4. Infinitive vs imperative

A button usually represents the user's action and therefore commonly uses an infinitive:

> Добавить карту

System instruction may use imperative when action is required:

> Добавьте карту

Do not use imperative automatically for optional behavior because it can imply obligation.

## 5. Modality

Words such as `можно`, `нужно`, `необходимо`, `должен`, `может`, `нельзя` are not automatically bad.

Remove them when they only add verbal padding:

> Для продолжения необходимо подтвердить номер

→

> Подтвердите номер, чтобы продолжить

Keep them when they carry the meaning:

> Перевод можно отменить до 18:00

> Платёж может идти до 3 дней

> Данные нельзя восстановить

Rule: preserve modality when it expresses possibility, obligation, probability, permission, or restriction.

## 6. Voice and subject

Do not apply `active voice always`.

Use active construction when the actor matters:

> Проверим документы до завтра

Use resultative construction when the state matters:

> Платёж отправлен

Use impersonal construction when the actor is irrelevant:

> Не удалось загрузить файл

Avoid bureaucratic passive:

> Заявка была рассмотрена сотрудниками

Prefer:

> Заявку рассмотрели

or:

> Заявка рассмотрена

## 7. Tense

Use present for current process or state:

> Проверяем документы

> Подписка действует до 12 апреля

Use result constructions for completed events:

> Карта удалена

> Платёж отправлен

Use future only when the future event matters:

> Пришлём СМС, когда закончим

Avoid formal future padding:

> После нажатия будет выполнено сохранение

## 8. Cases and government

Check verb + preposition + case as one unit.

Examples:

- `удалить карту`
- `оплатить заказ`
- `управлять подпиской`
- `войти в аккаунт`
- `выйти из аккаунта`
- `перевести деньги на счёт`
- `списать деньги со счёта`
- `написать в чат`

Do not shorten at the cost of correct government.

## 9. Labels

Field labels are usually nouns or noun phrases in the nominative:

- `Имя`
- `Номер телефона`
- `Дата рождения`
- `Адрес доставки`

Avoid imperative labels such as `Введите имя` unless the design system explicitly requires that pattern.

## 10. Parallelism

Equal UI options should share one grammatical pattern.

Bad:

- `Разовая`
- `Отправлять каждый день`
- `По пятницам`

Better, adjectives:

- `Разовая`
- `Ежедневная`
- `Еженедельная`

Or actions:

- `Отправить один раз`
- `Отправлять каждый день`
- `Отправлять каждую неделю`

Check tabs, radio options, checkboxes, menus, filters, and lists.

## 11. Verbal nouns

Look for heavy action nouns such as:

- `осуществление`
- `выполнение`
- `проведение`
- `завершение`
- `просмотр`

Convert to a verb when the word represents an action:

> Выполнить вход

→

> Войти

> Просмотр деталей

→

> Посмотреть детали

Do not ban verbal nouns when they are natural entity names such as `Настройки`, `Уведомления`, `Доставка`.

## 12. Participles and gerunds

Simplify them in short interface copy when possible.

> Документы, необходимые для получения карты

→

> Документы для получения карты

Legal consent is a common exception:

> Нажимая «Оплатить», вы соглашаетесь с условиями

Do not change legal meaning without approval.

## 13. Word order

Russian word order is flexible but changes focus.

Neutral:

> Оплатите счёт до 18:00

If deadline is critical:

> До 18:00 осталось 20 минут
> Оплатите счёт, чтобы сохранить заказ

Front-load important information without producing unnatural bureaucratic syntax.

## 14. Genitive chains

Avoid long noun chains:

> Настройка параметров отображения уведомлений операций

Prefer:

> Настройки уведомлений об операциях

Or split the information.

## 15. Negation

Avoid double negation and negative toggle logic.

Bad:

> Не отключать уведомления

Prefer a positive state:

> Получать уведомления

Negative error messages are natural when they describe a fact:

> Не хватает денег

> Номер не найден

> Не удалось загрузить

## 16. Gender neutrality

Do not assume the user's gender.

Avoid:

- `Я согласен`
- `Я потерял карту`
- `Я зарегистрирован`

Prefer neutral constructions:

- `Согласиться`
- `Карта потерялась`
- `Регистрация завершена`

`Вы` often avoids gender marking, but do not add it if an impersonal form is shorter and clearer.

## 17. Pronoun ambiguity

Check `он`, `она`, `они`, `его`, `её`, `этот`, `такой`, `там`, `здесь`.

If the referent is ambiguous, repeat the noun.

In interfaces, terminological repetition is often better than literary variety.
