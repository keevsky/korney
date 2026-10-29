# Russian interface typography

Typography rules are partly universal and partly product-specific. Prefer project style guides when available.

## Quotes

Default Russian quotation marks:

> «ёлочки»

Nested quotation marks:

> “лапки”

Do not automatically quote foreign brand names.

## Dash, range dash, hyphen, minus

Distinguish:

- em dash: `—`
- en dash: `–`
- hyphen: `-`
- non-breaking hyphen: `‑`
- mathematical minus: `−`

Use the mathematical minus for negative amounts when the platform supports it:

> −39 021 ₽

Range formatting may be brand-specific.

## Non-breaking spaces

Use when a line break would damage a semantic unit, especially:

- number + currency
- number + unit
- phone-number groups
- some product names
- initials where relevant

Do not overuse non-breaking spaces if they create poor mobile wrapping.

## Percentages

Follow the project style guide.

A common product pattern is:

> 15%

## Currency

For Russian interface text, a common default is:

- `1 500 ₽`
- `10,25 ₽`
- `1 000 €`
- `1 000 $`

Use non-breaking space between amount and currency sign when supported.

Do not force decimals where the product does not need them.

Financial tables may intentionally use fixed decimals.

## Large numbers

Group thousands:

- `1 000`
- `15 000`
- `1 000 000`

Prefer non-breaking spacing inside financial values where practical.

## Dates

For ordinary prose-like UI, prefer month names:

> 14 декабря 2026

Numeric formats are appropriate for:

- input masks
- dense tables
- products with an established numeric standard

Example input mask:

> ДД.ММ.ГГГГ

## Inclusive deadlines

If inclusivity matters, say it explicitly:

> до 12 апреля включительно

Do not rely on users interpreting `до` or `по` the same way in high-stakes flows.

## Question marks

Use when the sentence is genuinely a question.

Do not put a question mark on an action button.

## Exclamation marks

Avoid by default in functional UI.

They increase emotional intensity and rarely add useful meaning.

A brand may allow them in safe celebratory contexts.

## Slashes

Avoid slash-based compression when normal Russian wording is clear.

Prefer:

> ₽ в месяц

Over:

> ₽/мес

unless space constraints or an established financial pattern justify the abbreviation.

## Abbreviations

Use only established, understandable abbreviations.

Keep a product glossary for:

- `мин`
- `ч`
- `мес`
- `млн`
- `млрд`
- product-specific units

Do not invent abbreviations just to save a few characters.

## Ё

This is a brand setting rather than a universal interface rule.

Common modes:

- always use `ё`
- use only when needed for disambiguation
- rarely use `ё`

Even in ambiguity-only mode, use it when meaning changes or reading becomes unclear, for example:

- `всё / все`
- `узнаём / узнаем`
