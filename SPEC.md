# Plainform 1.0 spec

Nov 26, 2026 · @Semper-r

## Goals and principles

A form is one YAML file that reads top to bottom like the form it produces, so the raw file already shows the layout. The format borrows its spirit from Markdown (simple, human-readable) and its shape from GitHub's YAML form definitions, but it is a form file first: Markdown syntax is used only for text.

- **One form per file, one fixed structure.** Every file follows the same tree: form, pages, sections, components.
- **Order is layout.** What comes first in the file appears first on screen. Anything with an order is a YAML list.
- **Readable raw.** Someone who has never seen the format should be able to guess the layout from the file.
- **Markdown only for text.** Formatted text (headings, tables, emphasis) lives in `markdown` components. Everything else is plain YAML keys.
- **One way to do each thing.** The same pattern is used everywhere, for example markdown text is always written with a `|` block, even when it is one line.
- **Modular.** Pages, sections and components are building blocks that can be reordered without changing how they are written.

## File structure

Every form file has the same four levels: a form contains pages, a page contains sections, and a section contains components. Pages, sections and components are lists, so their order in the file is their order on screen. Each page ends with an `action`, its next or send button.

The whole file sits under one `form:` key, so a plain text editor shows at a glance that it is a form file.

Above it, the first line of every file is `plainform: 1.0`. It names the format (Plainform) and the version of the spec the file follows, so a person or a tool knows right away what kind of file it is and how to read it.

&#91;embedded content: file structure · form, pages, sections, components, action\]

A form holds pages, a page holds sections and one action, and a section holds components.

```yaml
plainform: 1.0

form:
  id: customer_survey
  title: Customer survey

  page:
    - page_id: main

      section:
        - section_id: intro

          component:
            - type: markdown
              text: |
                ## Customer survey
                Thanks for taking a minute to answer a few questions.

        - section_id: about_you

          component:
            - type: markdown
              text: |
                ### Question 1
                What's your age range?

            - type: radio
              id: age_range
              options:
                - 18-40
                - 41-60
                - 61+
              validation:
                required: true

      action:
        label: Next
        go_to:
          - when: age_range = "61+"
            page_id: seniors
          - page_id: general
```

The `seniors` and `general` pages would follow the same shape. A longer example that uses every control is at the bottom of this document, under Complete example.

## Writing conventions

These rules apply to every file, so a reader never has to wonder how something is written.

- **Lists for order, keys for description.** Pages, sections, components and options are lists, because their order matters. A component's own fields (`type`, `id`, `options`, `validation`) are keys, and their order does not matter to a parser.
- **Markdown text always uses `|`.** Write the text on the lines below the key, indented, even when it is one line. A plain value breaks easily: a `#` after a space starts a YAML comment, so `text: ### Title` silently loses the title, and a ` :  ` inside the text is a parse error. A `|` block treats both as plain text. Short plain values such as `label: Send` do not need it.
- **Ids.** The key is `id` on the form and on input controls, `page_id` on pages and `section_id` on sections, and all of these are required. Optional on markdown components, since nothing points at them. Ids are readable, lowercase with underscores (`age_range`, not `00002`), and unique across the file.
- **Every item announces itself.** The first key of a page item is `page_id`, of a section item `section_id`, and of a component `type`. A list key such as `section:` is written once, above the first item, so the first key of each item is what shows a reader where a new page, section or component starts. The validator reports an item that does not start with its announcing key.
- **Titles are markdown.** A question title is a heading inside a `markdown` component. A markdown component placed directly before a control acts as that control's title, and the renderer connects the two (screen readers included). The control's `id` names its answer in the results.
- **`validation` is the last key of a component** and holds every rule about answers, `required` included.
- **Minimum rules.** A form has at least one page, a page at least one section, and a section at least one component. A validator (a checker program) reports a violation as an error with a clear message, instead of rendering a blank page.

## Form, page, section and action

The four overarching parts and their keys. Each part lists its children under a key named after them, in the singular: `page`, `section` and `component`. Each item in such a list is one page, one section or one component, and its first key announces it: `page_id`, `section_id` or `type`. Keys marked required must be present, or the validator reports an error.

| Part | Key | Required | What it does |
| --- | --- | --- | --- |
| Form | `id` | yes | Unique name of the form |
| Form | `title` | yes | The form's name as metadata: browser tab, lists of forms, email subjects, export filenames. It is not displayed in the form body |
| Form | `page` | yes | The form's list of pages, at least one |
| Page | `page_id` | yes | Announces the page and names it as a navigation target |
| Page | `section` | yes | The page's list of sections, at least one |
| Page | `action` | yes | The page's button, always last |
| Section | `section_id` | yes | Announces the section and gives it a unique name |
| Section | `component` | yes | The section's components, at least one. `type` is the kind of component, such as markdown or radio, and its other keys depend on it |
| Action | `label` | yes | Button text, for example Next or Send |
| Action | `go_to` | no | Where the button leads. Omitted: the next page, or send on the last page |

The action is a field of the page, not an item in a list, so a page always has exactly one button and it is always last.

## Conditions

Conditions are short spreadsheet-style expressions that refer to answers by `id`. They are used in the `when` of a `go_to` rule.

```yaml
action:
  label: Next
  go_to:
    - when: age_range = "18-40"
      submit: true
    - when: age_range = "61+"
      page_id: seniors
    - when: age_range = "41-60" and country = "CH"
      page_id: swiss_adults
    - page_id: general
```

Rules are checked from top to bottom and the first match wins. A rule without `when` is the fallback. If no rule matches and there is no fallback, the form advances to the next page, or sends on the last page; choosing sensible routing is up to the author. Each rule has exactly one destination: `page_id`, the id of a page, or `submit: true`, which sends the form. A rule with both is a validator error, and so is a rule that points to the current page or an earlier one, so a form can never loop.

### Writing a condition

- **Answers** are referred to by their control `id`, written without quotes: `age_range`, `guests`.
- **Text** goes in double quotes: `"61+"`. **Dates** also go in double quotes: `"2026-12-01"`. **Numbers** are written bare: `5`, `0.7`.
- An unquoted word is always an answer reference, so two answers can be compared (`email = email_confirm`), and the validator catches a typo in an `id`.
- The keyword `today` stands for the current date. It works in conditions and as `min` or `max` on a `date` control, such as `min: today`.

A reference on its own, with no comparison, is true when that question was answered, so `not vip` is true while `vip` is still empty.

### Comparing values

The comparison follows the values. If both sides are numbers, they are compared as numbers, so an option with `value: 0.7` works with `>`. If both are dates, they are compared by date: earlier is lower, later is higher. Otherwise they are compared as text, ignoring upper and lower case, so `"yes"` matches `"Yes"`. Ordering operators (`<`, `>`) on text, or on a date against a text answer, are a validator error. The quotes around a date only mark it inside the condition and do not change how the date answer is stored.

| Operator | Meaning | Example |
| --- | --- | --- |
| `=` and `<>` | Equal, not equal | `age_range = "61+"` |
| `<` `>` `<=` `>=` | Numbers and dates | `guests >= 5` |
| `and`, `or`, `not` | Combine conditions | `guests > 5 and not vip` |
| `( )` | Group | `(a = "x" or a = "y") and b > 2` |
| `is empty`, `is not empty` | Answered or not | `phone is not empty` |
| `contains` | Text inside text, or an option in a `checkboxes` answer | `interests contains "Music"` |
| `is other` | The answer was a typed "Other" | `source is other` |

`not` binds tightest, then `and`, then `or`. `is empty` is a test used for routing and never blocks anything, unlike `required`, which stops the person submitting until they answer.

```yaml
go_to:
  - when: age_range = "61+"
    page_id: seniors
  - when: guests = 5
    page_id: group_booking
  - when: email = email_confirm
    page_id: thanks
  - when: end_date > start_date and not (country = "CH")
    page_id: abroad
  - when: interests contains "Music"
    page_id: music
  - when: arrival < today
    page_id: past_date
  - when: source is other
    page_id: other_source
  - page_id: general
```

### Quoting in the file

YAML itself trips on a colon followed by a space anywhere in a plain value, even inside quotes. If a condition contains one, wrap the whole expression in single quotes, for example `when: 'note contains "a: b"'`.

### Not in 1.0

Conditions only compare. There is no arithmetic (`guests * 2`) and there are no spreadsheet functions (`SUM()`, `IF()`). The ordered rules in `go_to` already give IF-like behaviour. These could be added later without breaking existing files.

## Components

A component is one item in a section's list: a block of markdown text or a form control. Every component has a `type`. Input controls also have an `id` (it names their answer) and may have `validation`, always as the last key.

| Key | Applies to | Required |
| --- | --- | --- |
| `type` | all components | yes |
| `id` | all except `markdown` | yes |
| `validation` | input controls | no |

First-cut list of types, taken from GitHub forms and Google Forms. The names are placeholders. Each type will be settled one by one: its keys, its validation rules and how it looks in the file.

| Type | What it is | Main keys |
| --- | --- | --- |
| `markdown` | Formatted text | `text` |
| `short_text` | One-line answer | `placeholder`, `default` |
| `long_text` | Multi-line answer | `placeholder`, `default` |
| `radio` | Pick one | `options` |
| `checkboxes` | Pick several | `options` |
| `dropdown` | Pick one from a menu | `placeholder`, `options` |
| `number` | A number | `placeholder`, `default` |
| `date` | A date | `default` |
| `slider` | A draggable control that picks a number, in steps | `from`, `to`, `step`, `from_label`, `to_label` |
| `file` | An upload | `none, rules are under validation` |

### Options

`radio`, `checkboxes` and `dropdown` take an `options` list. Each option is either plain text, or a `label` with an optional `value`. Plain text is shown and recorded as written. With a `label`, the label is what people see and the `value` is what gets recorded; leave `value` out to record the label itself. Both forms can be mixed in one list, so long phrases are never repeated.

```yaml
options:
  - Under 18
  - label: Happy
    value: 0.7
  - label: Neutral
    value: 0.5
  - Prefer not to say
```

Conditions compare the recorded value, so rewording a label never breaks routing. A map item without a `label` is a validator error.

Quote a label or value when it contains a colon followed by a space, starts with a special character such as `#`, `[`, `{`, `*`, `&`, `!`, `|`, `>`, `%` or `@`, or is a word like yes, no, true, false or null that must be recorded as text and not as a true/false value. An unquoted colon in a plain option turns it into a pair, which the validator reports as an error.

```yaml
options:
  - "Not sure: ask me later"
  - label: Subscribe
    value: "yes"
```

### Input controls

Every control that collects an answer has a `type` and an `id`, both required, and an optional `validation`, always last. There is no `label` key: the question is the markdown component placed just before the control. The `id` names the answer in the results.

### markdown

Formatted text. Its key is `text`, required and always written with `|`. `id` is optional, and there is no `validation`, since it collects nothing. Only markdown syntax is allowed in `text`; raw HTML is not.

```yaml
- type: markdown
  text: |
    ### Question 1
    What's your age range?
```

### short\_text and long\_text

`short_text` is a one-line box and `long_text` a multi-line box. Both take the same keys, and the renderer chooses the size of the long box.

| Key | What it does |
| --- | --- |
| `placeholder` | Faint hint text inside the empty box, gone once someone types |
| `default` | Text already filled in, which the person can change |

```yaml
- type: short_text
  id: email
  placeholder: name@example.com
  validation:
    required: true
    format: email
    error_message: Please enter a valid email address.
```

Validation rules for both text controls:

| Rule | What it checks |
| --- | --- |
| `required` | An answer must be given |
| `min_length` | Minimum number of characters |
| `max_length` | Maximum number of characters |
| `format` | A built-in check: `email`, `url` or `phone` |
| `pattern` | An advanced custom check, written as a regular expression |
| `error_message` | The text shown when any rule fails. There is one message per validation block, and the author writes it to fit the rules used |

Numbers and dates are their own types with their own rules, so `format` covers text only.

### radio, checkboxes and dropdown

Choice controls take a required `options` list, written as described under Options. A single option is allowed, but the validator gives a warning. There is no `default` on these controls.

| Type | What it is | Extra key | Validation rules |
| --- | --- | --- | --- |
| `radio` | Pick one, shown as buttons | none | `required`, `error_message` |
| `checkboxes` | Pick several | none | `required`, `min_selected`, `max_selected`, `error_message` |
| `dropdown` | Pick one from a menu, suited to long lists | `placeholder`, the text shown before anything is chosen | `required`, `error_message` |

```yaml
- type: checkboxes
  id: interests
  options:
    - Music
    - Sport
    - Travel
  validation:
    min_selected: 1
    max_selected: 2
    error_message: Pick one or two interests.
```

```yaml
- type: dropdown
  id: country
  placeholder: Select your country
  options:
    - Switzerland
    - Spain
  validation:
    required: true
```

An option can be an "Other" choice with a text box. Mark it with `other: true`: when it is picked, a text box appears and what the person types is recorded as the answer. A control has at most one such option, and `value` is not used on it.

```yaml
options:
  - Friend
  - Online ad
  - label: Other
    other: true
```

An agree / disagree question, such as consent to be contacted, is a `radio` with two options like Agree and Disagree, so the person has to choose one explicitly. A `checkboxes` answer is recorded as a list.

### number, date, slider and file

| Type | Keys | Validation rules |
| --- | --- | --- |
| `number` | `placeholder`, `default` | `required`, `min`, `max`, `integer` (whole numbers only), `error_message` |
| `date` | `default` | `required`, `min` (earliest date), `max` (latest date), `error_message` |
| `slider` | `from`, `to`, `step` (default 1), `from_label`, `to_label` | `required`, `error_message` |
| `file` | none | `required`, `accept` (file types, such as `pdf`), `max_size`, `max_files`, `error_message` |

Dates are written like `2026-12-31`. A slider's range is part of the control, so `from`, `to` and `step` are keys and not validation rules. The slider handle starts unset, so `required` can tell whether it was touched. File limits are rules about answers, so they sit under `validation`. Where uploaded files go is the renderer's concern. File sizes are always written in megabytes, like 5MB. On a `date` control, `min` and `max` also accept the keyword `today`. There is no `time` control.

A `date` control's `default` also accepts `today`, like `min` and `max`. A `file` control accepts one file unless `max_files` is more than 1, and `1MB` means 1,000,000 bytes.

```yaml
- type: number
  id: guests
  placeholder: How many people?
  validation:
    required: true
    min: 1
    max: 10
    integer: true
```

```yaml
- type: date
  id: arrival
  validation:
    required: true
    min: 2026-12-01
```

```yaml
- type: slider
  id: satisfaction
  from: 1
  to: 10
  step: 1
  from_label: Not at all
  to_label: Completely
  validation:
    required: true
```

```yaml
- type: file
  id: cv
  validation:
    required: true
    accept: pdf
    max_size: 5MB
```

## Results format

Each submission is one row of results. The first column is `submitted_at`, a timestamp with date and time, written in UTC like `2026-11-26T03:59:12Z`. After it come one column per input control, in the order they appear in the file, each headed by the control's `id`.

| Control | Recorded as |
| --- | --- |
| `short_text`, `long_text` | Text |
| `radio`, `dropdown` | The option's recorded value: text, or a number if `value` is a number |
| `checkboxes` | One cell, with the recorded values joined by commas |
| `number`, `slider` | A number |
| `date` | A real date, written like `2026-12-01` |
| `file` | A link to each uploaded file |
| "Other" option | The typed text, in the same cell |
| `markdown` | No column |
| Not answered, or on a page never reached | An empty cell |

The validator warns when the recorded value of an option in a `checkboxes` control contains a comma, since it would make the joined cell ambiguous. Text must be written as text, so a spreadsheet does not read a value like `18-40` as a date. One column per checkbox option is left to an export setting and is not part of the form file.

If a renderer lets people go back to an earlier page, the answers on the page they went back from are not recorded.

## Complete example

One small form that uses every control type, three pages, and routing with a fallback. It is meant as a test of the spec: every rule above should be visible in it.

```yaml
plainform: 1.0

form:
  id: event_signup
  title: Event sign-up

  page:
    - page_id: about_you

      section:
        - section_id: welcome

          component:
            - type: markdown
              text: |
                ## Event sign-up
                Thanks for joining us. This takes about two minutes.

        - section_id: contact

          component:
            - type: markdown
              text: |
                ### Your name

            - type: short_text
              id: full_name
              placeholder: Jane Doe
              validation:
                required: true
                max_length: 80

            - type: markdown
              text: |
                ### Your email

            - type: short_text
              id: email
              placeholder: name@example.com
              validation:
                required: true
                format: email
                error_message: Please enter a valid email address.

            - type: markdown
              text: |
                ### Country

            - type: dropdown
              id: country
              placeholder: Select your country
              options:
                - Switzerland
                - Spain
                - label: Somewhere else
                  other: true
              validation:
                required: true

      action:
        label: Next

    - page_id: the_event

      section:
        - section_id: attendance

          component:
            - type: markdown
              text: |
                ### How many people are coming?

            - type: number
              id: guests
              placeholder: Including you
              validation:
                required: true
                min: 1
                max: 20
                integer: true

            - type: markdown
              text: |
                ### When do you arrive?

            - type: date
              id: arrival
              validation:
                required: true
                min: today
                max: 2027-06-30

            - type: markdown
              text: |
                ### Your age range

            - type: radio
              id: age_range
              options:
                - 18-40
                - 41-60
                - 61+
              validation:
                required: true

        - section_id: preferences

          component:
            - type: markdown
              text: |
                ### What interests you?

            - type: checkboxes
              id: interests
              options:
                - Music
                - Sport
                - Travel
              validation:
                min_selected: 1
                max_selected: 2
                error_message: Pick one or two interests.

            - type: markdown
              text: |
                ### How was your last event?

            - type: radio
              id: last_event
              options:
                - label: Great
                  value: 1
                - label: Okay
                  value: 0.5
                - label: Not good
                  value: 0

            - type: markdown
              text: |
                ### How excited are you?

            - type: slider
              id: excitement
              from: 1
              to: 10
              from_label: Not at all
              to_label: Very
              validation:
                required: true

            - type: markdown
              text: |
                ### Upload your ticket (optional)

            - type: file
              id: ticket
              validation:
                accept: pdf
                max_size: 5MB
                max_files: 1

      action:
        label: Next
        go_to:
          - when: guests > 5
            page_id: group_details
          - submit: true

    - page_id: group_details

      section:
        - section_id: group

          component:
            - type: markdown
              text: |
                ### Anything we should know about your group?

            - type: long_text
              id: group_notes
              placeholder: Dietary needs, accessibility, seating

            - type: markdown
              text: |
                ### May we contact you about this event?

            - type: radio
              id: consent
              options:
                - Agree
                - Disagree
              validation:
                required: true

      action:
        label: Send
```

## License and name

This specification is Copyright (c) 2026 semper-r and licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/legalcode). The licence covers this text only. The format itself is free: anyone may write software that reads or writes Plainform files, under any licence, without permission.

"Plainform" is the name of this open format. Software may say it "supports Plainform 1.0" or "reads and writes `.plainform.yaml` files". Please do not use the name for an incompatible format, or suggest that this project endorses your product.
