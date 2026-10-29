# English interface style

Typography and formatting for English UI copy. A project style guide or design system overrides these defaults. Whatever is chosen, apply it consistently across the whole product.

## 1. Locale

Default target is `en-US` unless the user or project says otherwise. Never mix US and UK conventions in one product.

| | en-US | en-GB |
|---|---|---|
| Spelling | color, canceled, license (noun), center | colour, cancelled, licence (noun), centre |
| Date | April 12, 2026 · Apr 12 | 12 April 2026 · 12 Apr |
| Time | 6:00 PM · 6 PM | 18:00 · 6pm |
| Working days | business days | working days |
| Adding money | Add money | Top up |
| Postal code | ZIP code | Postcode |
| Mobile phone | cell phone, phone | mobile, phone |
| Quotes | “double” | ‘single’ |

## 2. Capitalization

- Default: **sentence case** for buttons, headings, labels, tabs, menus, toasts: `Add payment method`, not `Add Payment Method`.
- If the platform or design system mandates title case (some Apple platform conventions, legacy products), follow it everywhere it applies.
- Capitalize proper nouns, brand and product names exactly as the brand writes them.
- Do not capitalize generic feature names (`notifications`, `savings account`) unless they are branded.
- Never write whole strings in ALL CAPS in source text; let styling do it.

## 3. Punctuation

- No period in buttons, labels, tabs, headings, and single-phrase toasts.
- In descriptions and multi-sentence messages, follow one rule: either always end sentences with a period, or omit the period only after a single sentence. Mirror the Russian product's convention if it has one.
- Question marks only for real questions, never on buttons.
- Exclamation marks: as in Russian — rarely, never in errors, money, security, or destructive states, never more than one.
- Ellipsis `…` (one character) for in-progress states (`Loading…`, `Saving…`) and, on desktop platforms that use the convention, for commands that open a dialog.
- Oxford comma: on by default for en-US (`cards, accounts, and payments`). Follow the style guide if it says otherwise.
- Ampersand `&` only where space is tight or in established names.
- Colons after labels only if the design system uses them.

## 4. Quotes and references to UI

- Russian «ёлочки» become “curly quotes” in en-US or ‘single quotes’ in en-GB. Straight quotes `"` only in code.
- When referring to a UI element, prefer the label in bold or without quotes: `Tap **Pay**`. Do not wrap button names in quotes in running text unless the style guide requires it.
- In consent text: `By tapping Pay, you agree to the Terms of Service`.

## 5. Dashes and hyphens

- Em dash `—` for a break in a sentence. en-US default: closed, without spaces (`You're all set—card added`) or spaced if the style guide says so; en-GB often uses a spaced en dash (`You're all set – card added`). Choose one per product.
- En dash `–` for ranges: `8–20 characters`, `9:00–18:00`, `Apr 12–15`. In running text `from 8 to 20 characters` also works.
- Hyphen `-` in compound modifiers: `16-digit number`, `two-factor authentication`, `auto-save`.
- Minus `−` for negative amounts when the platform supports it: `−₽500`.

## 6. Numbers

- Use numerals for all numbers in UI copy: `3 days`, `1 item`. Spell out only when the number is not a quantity (`one of your cards` vs `1 card` is a meaning choice — see `dynamic-copy.md`, section 11).
- Thousands separator: comma `1,500`. Decimal: period `10.25`.
- Percent without a space: `15%`.
- Units with a space: `5 MB`, `10 min`, `2 hr` or `2 hours`. Spell units out when space allows.
- Ordinals: `1st`, `2nd`, `3rd`, `4th`.
- Prefer the platform's locale formatter (`Intl.NumberFormat`, `NumberFormatter`, `DateFormatter`) over hard-coded strings.

## 7. Currency

- Never convert currency in translation. A Russian price in rubles stays in rubles.
- en-US and en-GB formatters render rubles either with the ISO code or with the symbol, depending on settings:
  - `RUB 1,500.50` — default currency display
  - `₽1,500.50` — narrow symbol
- Choose one form per product and record it in the glossary. `RUB` is clearer for international users; `₽` is shorter and familiar to users in Russia.
- Symbol before the amount, no space: `₽1,500`, `$20`, `€15`.
- Do not add kopecks/cents where the Russian source has none, unless the product's financial rules require fixed decimals.
- Per-period prices: `₽499/month` or `₽499 a month`. Both are standard in English; choose one.

## 8. Dates and time

- Prefer written months over numeric dates in prose UI: `April 12` (US), `12 April` (UK). Numeric `04/12` is ambiguous across locales.
- Include the year only when it is not the current year or when it matters.
- Inclusive deadlines: `до 12 апреля включительно` → `through April 12` (US) or `until 12 April inclusive` (UK). Clearer still for high stakes: `by 11:59 PM on April 12`.
- `до 18:00` → `by 6:00 PM` for deadlines, `until 6:00 PM` for availability windows.
- Add the time zone when users may be elsewhere: `6:00 PM Moscow time` or `6:00 PM MSK`.
- Relative time: `2 min ago`, `Yesterday`, `In 3 days`.
- Input masks: `MM/DD/YYYY` (US), `DD/MM/YYYY` (UK); keep the mask consistent with the formatter.

## 9. Plurals and variables

- English plural categories: `one`, `other`. Test with `0, 1, 2, 21, 101` (21 and 101 are `other` in English, unlike Russian).
- Use ICU or platform plural rules, not `count + "s"`.
- Prefer a dedicated zero message: `No messages` rather than `0 messages`.
- Possessives with variable names: avoid `{name}'s` when names may end in `s` or be non-Latin; rephrase (`Shared by {name}`).
- Articles before variables: avoid `a {item}` (`a apple`); rephrase or include the article in the variable.

## 10. Contractions and register

- Friendly product voice: contractions on (`can't`, `won't`, `you're`, `we'll`).
- Legal, consent, and formal policy text: no contractions.
- Avoid Latin abbreviations in running copy (`i.e.`, `etc.`, `via`) except `e.g.` in placeholders or very tight space.

## 11. Accessibility

- Do not rely on direction or color: not `the button below` / `the green button`.
- Link text must make sense out of context (screen readers list links).
- Write accessibility labels for icon buttons as actions: `Close`, `Search`, `More options`.
- Avoid abbreviations that screen readers mispronounce in critical copy.
