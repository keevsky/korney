# English localization of Russian UI copy

Use this file in EN translator and EN review modes. All universal principles from `core-principles.md` and `errors-and-critical-states.md` apply unchanged. This file covers what changes when the target language is English.

## 1. Translate intent, not words

Treat each Russian string as a specification:

- **role** — action, state, result, instruction, choice, setting, warning, question, consent, entity name
- **facts** — amounts, dates, limits, conditions, eligibility
- **consequence** — what happens after the action, reversibility, money, data
- **modality** — possibility, obligation, probability, restriction
- **voice** — warm, neutral, or literal (high-stakes)

Rebuild the string from these in natural English for the same component. A literal translation is correct only if it is also what a native English product would write.

Do not "improve" the meaning while translating. Improve only the form. If the meaning itself needs fixing, say so separately.

## 2. Workflow

1. Identify the component and its role (same taxonomy as `russian-language.md`, section 1).
2. Extract role, facts, consequence, modality, and voice.
3. Resolve ambiguous source words by component and context (see section 6). If context cannot resolve them, choose the most likely option and mark `[confirm: …]`.
4. Apply the glossary. If there is none, build a mini-glossary from the screen first and keep it consistent across all strings.
5. Choose the English pattern for the component (sections 3–4).
6. Apply the voice mapping (section 5).
7. Check variables, plurals, typography, and length (`english-style.md`).
8. Read the whole English screen as one dialogue: heading + CTA, error + recovery, question + answers.

## 3. Russian grammar → English UI grammar

| Russian pattern | Example | English pattern | Example |
|---|---|---|---|
| Button, perfective infinitive | `Сохранить`, `Добавить карту` | imperative verb, no article | `Save`, `Add card` |
| Button with amount | `Оплатить 1 500 ₽` | verb + amount | `Pay ₽1,500` |
| Start of a multi-step flow `К + noun` | `К оформлению` | `Continue to` / `Go to` + noun | `Continue to checkout` |
| Toggle / recurring behavior, imperfective | `Получать уведомления`, `Сохранять автоматически` | noun or state phrase that reads well on and off | `Notifications`, `Auto-save`, `Show balance` |
| Status / result, short participle | `Сохранено`, `Карта удалена` | past participle, no "successfully" | `Saved`, `Card removed` |
| Ongoing process, present tense | `Проверяем документы` | `-ing` + ellipsis, or `We're …` | `Checking documents…`, `We're checking your documents` |
| Impersonal failure | `Не удалось загрузить файл` | `Couldn't` + verb | `Couldn't upload file` |
| Field label, nominative noun | `Номер телефона` | noun phrase | `Phone number` |
| Instruction, imperative | `Проверьте номер` | imperative, often with `your` | `Check your phone number` |
| Question in a modal | `Удалить карту?` | short question naming the object | `Remove this card?` |
| Possibility `можно` | `Перевод можно отменить до 18:00` | `You can …` | `You can cancel the transfer until 6:00 PM` |
| Obligation `нужно / необходимо` | `Нужно подтвердить номер` | imperative or `You need to …` | `Confirm your phone number` |
| Probability `может` | `Платёж может идти до 3 дней` | `can` / `may` + keep the limit | `Payments can take up to 3 days` |
| Restriction `нельзя` | `Данные нельзя восстановить` | `can't` / `won't be able to` | `You won't be able to restore this data` |
| Negative fact | `Не хватает денег` | plain negative | `Not enough money` |

### Things that disappear

- **Verb aspect.** English has no aspect on buttons. Express recurrence explicitly: `Отправить отчёт` → `Send report`; `Отправлять отчёт каждый месяц` → `Send report every month` or `Monthly report`.
- **Grammatical gender.** Russian workarounds for unknown gender (`Данные сохранены` instead of `Ты сохранил`) are unnecessary in English. Use `you` naturally: `Your details are saved`. For a third person of unknown gender, use singular `they`.
- **Cases and declension.** English templates are easier, but word order and articles still break concatenation. Never build sentences from fragments.
- **«ты / вы».** Both become `you`. Register moves into vocabulary, contractions, and sentence length.

### Things that appear

- **Articles.** Drop them in buttons, labels, tabs, and headings (`Add card`, not `Add a card`). Keep them in sentences (`Add a card to pay faster`).
- **Possessives.** English uses `your` more often than Russian uses `твой / ваш`: `Заказ в пути` → `Your order is on its way`. Do not use `my` in navigation (`My account`) unless the product already does.
- **Explicit subject.** Russian impersonal constructions often become `we` + verb when the product is the actor: `Уже исправляем` → `We're working on a fix`.

## 4. Component patterns in English

**Buttons.** Start with a specific verb. 1–3 words. Sentence case by default. No ending punctuation. Prefer the concrete action over `Continue` / `OK` when the result is consequential: `Pay ₽1,500`, `Delete account`, `Subscribe for ₽499/month`.

Watch the `Cancel` collision: in a "cancel subscription" dialog, `Cancel` is ambiguous. Use `Cancel subscription` + `Keep subscription`.

Standard secondary actions: `Отмена` → `Cancel`; `Закрыть` → `Close`; `Назад` → `Back`; `Далее` → `Next` or `Continue`; `Не сейчас` → `Not now`; `Позже` → `Later`; `Понятно` → `Got it`; `Хорошо` → `OK`; `Повторить` → `Try again`; `Показать все` → `Show all` or `See all`.

**Links.** Name the destination: `Подробнее о комиссиях` → `Learn more about fees`, `Fee details`. Never `click here`. Bare `Learn more` only when the context makes the destination obvious.

**Labels.** Noun phrases: `Full name`, `Date of birth`, `Delivery address`. No colon unless the design system requires it.

**Placeholders.** Examples or format: `name@example.com`, `e.g. Leave at the door`. Never the only label.

**Helper text.** Short, non-obvious requirement: `As shown in your passport`, `8–20 characters`.

**Validation.** Say how to fix it: `Enter a 16-digit card number`, `Check your phone number`. Avoid `Invalid value`, `Incorrect input`, `You entered …`.

**Headings.** Work on their own: entity (`Payment method`), state (`Payment failed`), question (`Remove this card?`), required action (`Confirm your phone number`). Avoid wrappers like `Important information`.

**Errors.** What happened → what to do. `Couldn't load your history. Try again.` Use `Something went wrong` only as a last-resort fallback when nothing more specific is known — never as the default translation of `Произошла ошибка`.

**Success.** State the result: `Card added`, `Documents sent`. No `successfully`, no `Congratulations` for routine actions.

**Empty states.** Reason first, then next step: `No projects yet` / `Create your first project`; `No results` / `Try a different search or clear filters`.

**Toasts.** Short result, optional action: `Link copied`, `Changes saved`, `Couldn't save. Try again`.

**Notifications.** Title and body must not repeat each other. Understandable outside the app: `Your order is ready for pickup` / `Pick it up at Tverskaya 7 by April 12`.

**Modals.** Concrete title, key consequence, primary action, safe secondary action. Not `Are you sure?`.

**Interaction verbs.** `Нажмите` → `Tap` on mobile, `Click` on desktop web, `Select` when platform-neutral or for accessibility-friendly copy. Prefer not to describe mechanics at all.

## 5. Brand voice in English

The default Russian brand profile (`brand-profile.md`) maps to English like this.

| Russian voice trait | English equivalent |
|---|---|
| «ты», friendly, equal | `you`, contractions on (`you're`, `we'll`, `can't`), plain everyday words |
| «мы» when the product acts or takes responsibility | `we`: `We'll check your documents and let you know` |
| Warm `Не получилось` vs neutral `Не удалось` | `We couldn't …` (warm) vs `Couldn't …` (neutral) — both fine, pick one per product |
| `Попробуй ещё раз` | `Try again` |
| `Если не получится, напиши нам` | `If that doesn't work, message us` |
| `Готово` | `Done`, `All set` |
| `Всё получилось — карта добавлена` | `You're all set — card added` |
| Care through facts: `Деньги не списали` | `You weren't charged` |
| `Всё, что ты заполнил, сохранилось` | `Everything you entered is saved` |
| Apology for real product fault | `Sorry, we can't load your data right now. We're on it` |
| `Спасибо за отзыв` | `Thanks for your feedback` |
| Optional action: `Можно добавить фото позже` | `You can add a photo later` |
| Gentle recommendation | `We recommend keeping notifications on so you know about every payment` |

Keep the same restrictions as in Russian:

- No `Yay!`, `Awesome!`, `Woohoo`, `Oops`, `Uh-oh` in functional copy; never in errors, money, security, or destructive states.
- At most one `!`, only in safe positive moments.
- No `Dear user`, `Dear customer`, `We apologize for any inconvenience`.
- `Please` only for a real imposition on the user (`Please wait while we verify your identity`), not as padding before every instruction.
- High stakes (money, security, deletion, legal): literal and direct. Contractions are still fine except in legal or consent text.
- Do not translate warmth word-for-word. `Не переживай` → do not write `Don't worry`; state the fact that removes the worry.

## 6. Ambiguous words, calques, and false friends

Resolve by component and product context. Record the decision in the glossary.

| Russian | Calque to avoid | Use instead (by context) |
|---|---|---|
| Произошла ошибка | An error has occurred | `Couldn't [action]`; fallback `Something went wrong` |
| Успешно сохранено | Successfully saved | `Saved` |
| Вы уверены? | Are you sure? | `Delete this file?` (name the action) |
| Подробнее | More / In more detail | `Learn more about …`, `Details` |
| Оформить (заказ / карту / подписку / кредит) | Design, Arrange, Issue | `Place order`, `Get a card`, `Subscribe`, `Apply for a loan` |
| Подключить | Connect (everywhere) | `Turn on`, `Add`, `Subscribe`, `Set up`; `Connect` only for accounts, devices, integrations |
| Отключить | Disconnect (everywhere) | `Turn off`, `Unsubscribe`, `Remove`; `Disconnect` only for integrations |
| Заявка | Claim, Bid | `Application`, `Request`, `Order` |
| Счёт | Score, Check | `Account` (bank), `Bill`, `Invoice` |
| Личный кабинет | Personal cabinet, Personal area | `Account`, `Profile`, `Dashboard` |
| Обращение | Appeal, Address | `Request`, `Support request`, `Message` |
| Тариф | Tariff | `Plan` (subscription), `Rate`, `Fee` |
| Акция | Action, Share | `Offer`, `Deal`, `Promotion` |
| Актуальный | Actual | `Current`, `Up to date`, `Latest` |
| Пополнить | Replenish | `Top up` (en-GB), `Add money` (en-US) |
| Перевод | Translation | `Transfer`, `Payment` |
| Списание | Write-off | `Charge`, `Payment`, `Debit` |
| Выписка | Extract | `Statement` |
| Реквизиты | Requisites | `Account details`, `Bank details`, `Payment details` |
| Данные | Data (in friendly UI) | `Details`, `Info`; `data` for privacy or technical contexts |
| Функционал | Functional | `Features` |
| Ввести | Introduce | `Enter` |
| Авторизоваться / Войти | Authorize | `Sign in` or `Log in` — pick one and keep it |
| Регистрация | Registration | `Sign up`, `Create account` |
| Ознакомиться с условиями | Familiarize with conditions | `Read the terms`, `Review the terms` |
| Я согласен с условиями | I'm agree | `I agree to the terms` |
| ФИО | FIO | `Full name` |
| Код из СМС | Code from SMS | `Code we texted you`, `SMS code` |
| Не хватает денег / средств | Insufficient funds (in friendly UI) | `Not enough money` (banking contexts may keep `Insufficient funds`) |
| Удалить | Delete (everywhere) | `Delete` when the object is destroyed; `Remove` when it is detached from a list but still exists |

## 7. Russia-specific concepts

Terms like `СБП`, `Госуслуги`, `ИНН`, `СНИЛС`, `паспорт РФ`, `отчество`, `ИП` have no direct English equivalent.

- Use the glossary decision if one exists.
- Otherwise, for users who know the concept (expats in Russia, bilingual users): keep the familiar name in Latin script with a short gloss on first use — `SBP (Faster Payments System)`, `Gosuslugi (public services portal)`, `INN (taxpayer ID)`.
- `Отчество` → `Patronymic`. Do not map to `Middle name` silently; if the field is required, flag it for the product team, since most English-speaking users do not have one.
- Mark the choice with `[confirm: keep "SBP" or explain]` when the audience is unknown.

## 8. Strings and files

- Never change keys, IDs, comments meant for code, or file structure.
- Keep placeholders exactly: `{count}`, `{name}`, `%@`, `%1$s`, `%d`, `{{amount}}`, `$t(...)`. Move them where English syntax requires.
- Keep markup and escapes: `<b>`, `<a href>`, `**`, `\n`, `&nbsp;`, ` `.
- Plurals: English has two categories, `one` and `other`. Russian has four (`one`, `few`, `many`, `other`). Collapse Russian `few` / `many` into English `other`. Add an explicit zero message when it reads better:

```text
{count, plural, =0 {No items} one {# item} other {# items}}
```

- If a variable can inject Russian text (user content, Russian product names, Russian addresses), flag it — the English sentence must still read correctly with that value.
- Do not translate brand names, product names, or features marked `do_not_translate` in the glossary.
- Respect character limits. If the natural English is longer, give a compact variant and say which one fits.
- English is usually 10–30% shorter than Russian, but not always (`СБП` → `Faster Payments System`). Check, do not assume.

## 9. EN review checklist

When checking an existing English translation against the Russian source, look for, in this order:

1. **Meaning drift** — a fact, amount, date, condition, or modality added, lost, or changed.
2. **Wrong consequence** — CTA promises something different from the real action.
3. **Calques** — section 6, plus Russian word order and Russian-style passive (`The application was sent by you`).
4. **Component grammar** — buttons without a verb, labels with a verb, toggles phrased as one-time actions.
5. **Terminology** — the same entity under different names, glossary violations, `Sign in` vs `Log in` mixes.
6. **Voice** — too formal (`Kindly`, `Dear user`), too playful in high stakes, missing contractions in friendly UI.
7. **Style** — capitalization, punctuation, numbers, dates, currency, US/UK mix (`english-style.md`).
8. **Length** — overflows the limit.

Keep correct strings unchanged.
