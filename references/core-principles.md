# Core UX-writing principles

## 1. Useful now

Every interface string should help with the user's current task.

Ask:

> Какую задачу человека мы решаем этим текстом здесь и сейчас?

A useful string does at least one of these:

- communicates a necessary fact
- explains a consequence
- helps choose
- helps act
- prevents an error
- helps recover
- reduces uncertainty
- sets an accurate expectation

Remove decorative copy from functional interfaces.

## 2. Prefer interface fixes to explanatory copy

Before adding text, check whether the problem is better solved by:

- a better component
- different hierarchy
- clearer state
- a more specific CTA
- removing a step
- showing known data
- making the action reversible
- disabling an unavailable action
- progressive disclosure

If a simple interaction requires a paragraph to explain, inspect the interaction first.

## 3. Timely information

Show information when it affects the current decision.

Do not explain distant future steps too early.

Do not require users to remember important facts from a previous screen if they can be shown again when needed.

Use progressive disclosure:

1. information needed now
2. optional details
3. help, policy, or deeper documentation

Never hide a critical condition in level 3.

## 4. Important first

Users scan interfaces.

Prioritize:

- headings
- first words of lines
- numbers
- emphasized values
- buttons
- links

Prefer:

> Переводы временно недоступны
> Проводим технические работы

Over:

> В связи с проведением технических работ переводы временно недоступны

Do not force unnatural Russian word order just to front-load information.

## 5. Brevity means no unnecessary work

Brevity is not the fewest characters.

Use:

- short sentences
- one main thought per sentence
- one main task per visual block

Keep required conditions, consequences, prices, deadlines, and recovery information.

## 6. Plain language

Prefer the user's vocabulary over internal terminology.

Prefer:

> Не хватает денег

Over:

> Операция не может быть выполнена по причине недостаточности денежных средств

Avoid when unnecessary:

- bureaucratic wording
- internal process names
- technical codes
- abstract nouns
- long noun chains
- double negatives

Do not replace domain vocabulary that the target audience actually uses.

## 7. Consistency

One entity should have one canonical name.

Do not vary terminology for literary style.

If the product uses `заказ`, do not alternate casually between `заказ`, `покупка`, `отправление`, and `заявка`.

Prefer repetition of a key term over ambiguity.

Use a project glossary when available.

## 8. No redundant UI copy

Do not repeat what the component already communicates.

Avoid:

**Номер телефона**
> Введите номер телефона

Avoid:

**Настройки уведомлений**
> Здесь вы можете настроить уведомления

Do not describe obvious mechanics such as "нажмите кнопку" unless the action genuinely needs instruction.

## 9. User control

Before a significant action, make the real consequence understandable.

Especially for:

- payments
- subscriptions
- deletion
- publishing
- permissions
- data sharing
- irreversible changes
- legal consent

A CTA must match the actual result.

Do not use `Продолжить` when pressing the button actually purchases, deletes, publishes, or subscribes and that consequence is not otherwise unmistakable.

## 10. Neutral by default

Do not assign emotions to the user.

Avoid by default:

- `Ура!`
- `Поздравляем!`
- `Не переживайте`
- `К сожалению`

Prefer factual reassurance:

> Деньги не списали

> Повторять платёж не нужно

Emotion can be enabled by a product-specific brand profile in safe contexts.

## 11. High stakes require literal language

The higher the risk, the less personality the copy should use.

Be especially literal for:

- money
- security
- identity
- health
- data loss
- legal consequences
- destructive actions

Avoid jokes, cute metaphors, playful interjections, and ambiguity.

## 12. No dark patterns

Never use:

- confirmshaming
- false scarcity or urgency
- misleading CTA labels
- hidden paid consequences
- emotionally coercive opt-outs
- deliberate ambiguity around consent

Business metrics do not justify misleading copy.

## 13. Equal footing

Do not scold, shame, patronize, or test the user's competence.

Avoid:

> Если не справляетесь сами, напишите в чат

Prefer:

> Если не получится изменить данные, напишите в чат

## 14. Preserve truth over tone

Never soften an unpleasant product fact until it becomes inaccurate.

Neutral does not mean euphemistic.

Prefer:

> Заявку не одобрили

Over vague wording that hides the result.
