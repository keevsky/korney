# Dynamic Russian copy

## 1. Treat variables as grammar risks

Any string containing variables must be checked for:

- number
- case
- gender
- animacy where relevant
- name declension
- product-name declension
- missing values
- large values

Do not assume that concatenating tokens will produce valid Russian.

## 2. Plural forms

Test at minimum:

- 0
- 1
- 2
- 5
- 11
- 14
- 21
- 22
- 25
- 101

Examples:

- `1 товар`
- `2 товара`
- `5 товаров`
- `11 товаров`
- `21 товар`
- `22 товара`
- `25 товаров`

Do not use only the last digit; 11–14 are exceptions.

## 3. Agreement around numbers

Check the full phrase, not only the noun.

Examples:

- `1 рабочий день`
- `2 рабочих дня`
- `5 рабочих дней`

Case changes the pattern:

- `через 1 рабочий день`
- `через 2 рабочих дня`
- `через 5 рабочих дней`

But:

- `в течение 1 рабочего дня`
- `в течение 2 рабочих дней`
- `в течение 5 рабочих дней`

## 4. Avoid manual suffix concatenation

Avoid patterns like:

```text
count + " товар" + ending
```

Use the localization system's plural forms or full localized variants.

## 5. Do not build grammatically dependent fragments

Risky:

```text
"Отправить " + {person}
```

The name may require a case the system cannot reliably produce.

If declension is not guaranteed, redesign the syntax so the variable remains nominative.

For example:

**Получатель**

> Александр Ким

## 6. Names

Be careful with:

- foreign names
- indeclinable surnames
- double surnames
- nicknames
- user-generated labels

Do not automatically decline a string unless the product has a reliable morphology layer.

## 7. Product and brand names

Store declension policy in a glossary or brand profile.

If unknown, a generic noun may avoid risky inflection:

> в приложении Example

instead of inventing a case form.

## 8. Gender

Avoid variable strings that require knowing the user's gender unless the product explicitly stores and validates it.

Prefer neutral syntax.

## 9. Money

Test:

- `0 ₽`
- `1 ₽`
- `1,01 ₽`
- `10 ₽`
- `10,25 ₽`
- `1 000 000 ₽`
- `−500 ₽`

Do not add or remove kopecks if financial precision matters to the product context.

## 10. Dates and time

Check whether the string needs:

- year
- timezone
- explicit inclusivity
- exact time

For critical boundaries, prefer unambiguous wording:

> до 12 апреля включительно

> до 12 апреля, 18:00

## 11. Ordinal vs cardinal meaning

Do not use a bare digit when the meaning could be ambiguous.

If order matters:

> первая покупка

If quantity matters:

> одна покупка

## 12. Missing values

Design explicit fallback behavior for unavailable values.

Do not output malformed fragments such as:

> Доставим до 

Use either a valid fallback message or omit the dependent string.

## 13. Minimum test matrix

For a dynamic interface string, test:

### Count
`0, 1, 2, 5, 11, 14, 21, 22, 25, 101`

### Person/name
- masculine Russian name
- feminine Russian name
- foreign name
- indeclinable name
- long name

### Money
- zero
- integer
- fractional
- large
- negative

### Optional data
- value present
- value missing

If the grammar breaks, redesign the template rather than patching individual cases.
