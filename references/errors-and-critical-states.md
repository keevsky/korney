# Errors and critical states

## General error model

An error should answer only the useful questions:

1. What happened?
2. What happened to the user's action or data?
3. What can they do now?
4. When can they retry, if known?
5. Where can they get help, if needed?

Do not include every answer when it is unnecessary.

Never invent a technical cause.

## User-correctable errors

Do not blame the user.

Avoid:

> Вы ввели неправильный код

Prefer:

> Код не подходит

or:

> Проверьте код

If the correction rule is known, state it directly.

## Product failure

Tell the user what failed and what they can do.

> Не загрузилось
> Попробуйте снова

If they cannot fix it themselves:

> Сервис временно недоступен
> Уже восстанавливаем работу

Do not send users to support by default when support cannot change the outcome.

## Mass outage

If the problem is known to be product-wide, do not suggest irrelevant self-service fixes.

Communicate:

- what is unavailable
- whether the user's data or money is safe, if known
- whether they need to do anything
- how they will know service is restored
- timing only when known

## Connection error

Mention internet connectivity only when the system actually knows connectivity is the problem.

If known:

> Нет подключения к интернету
> Проверьте соединение и попробуйте снова

Do not map every network or server failure to `проверьте интернет`.

## Partial loading failure

Name the failed content when possible:

> Не загрузилась история операций

Do not turn a local error into a full-screen blocker if the rest of the page still works.

## 404 / missing page

State that the page is unavailable and provide a useful route.

> Такой страницы нет
> Возможно, ссылка устарела

Action:

> На главную

Do not blame the user for an incorrect URL.

## Success states

Do not confirm what is already obvious from the interface.

If confirmation is useful, state the result:

- `Карта добавлена`
- `Документы отправлены`
- `Пароль изменён`

Avoid `успешно` when the result already communicates success.

## Destructive actions

Do not ask only:

> Вы уверены?

Name the action and the consequence.

Example:

**Удалить профиль?**

> Удалятся история и настройки. Восстановить профиль не получится

Actions:

- `Удалить профиль`
- `Отмена`

## Payments and money

For payment failures or uncertain states, clearly distinguish:

- whether money was charged
- whether the payment was sent
- whether the user should retry
- whether retrying could duplicate the action

If these facts are not known, do not guess.

Prefer concrete reassurance:

> Деньги не списали

Over emotional language:

> Не переживайте

## Data loss

State irreversibility explicitly before the action when possible.

Use literal wording:

> Восстановить данные не получится

Avoid euphemisms.

## Security and permissions

Explain why sensitive access or data is needed before asking for it when the reason is non-obvious.

Do not hide the consequence behind generic consent wording.

## Legal consequence

Do not rewrite legal meaning freely.

UX copy may clarify legal text, but legal claims and consent wording should be verified by legal owners.

## Tone in critical states

Use the most literal tone for:

- money
- security
- identity
- legal consent
- permanent deletion
- access loss
- sensitive data

Avoid:

- jokes
- `Ой`
- `Упс`
- emojis
- congratulations
- emotional pressure
