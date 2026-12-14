# Plainform

---
>
AI Use Disclaimer;
>
- The original idea was human, from the author of the project, AI only helped as a technical assistant for adapting it to the constraints, specs and limitations of the used technologies
- The documentation was initially created by AI and edited by the author of the project
- AI Assistant; Claude Sonnet 5.5

---

**Plainform is a form in one plain YAML file.** It reads top to bottom like the form it produces, uses Markdown only for text, and is meant to be easy to write by hand, easy to read raw, and easy to implement.

```yaml
plainform: 1.0

form:
  id: customer_survey
  title: Customer survey

  page:
    - page_id: main

      section:
        - section_id: about_you

          component:
            - type: markdown
              text: |
                ### How old are you?

            - type: radio
              id: age_range
              options:
                - 18-40
                - 41-60
                - 61+
              validation:
                required: true

      action:
        label: Send
```

- **One form per file**, with a fixed structure: form, pages, sections, components. Order in the file is order on screen.
- **Routing** between pages with simple spreadsheet-style conditions.
- **Ten components:** markdown, short text, long text, radio, checkboxes, dropdown, number, date, slider, file.
- **File name:** `something.plainform.yaml`, so editors read it as YAML and tools can recognise it.
- **Results:** one row per submission, one column per question.

## Read the spec

[`SPEC.md`](SPEC.md) is the Plainform 1.0 specification. [`examples/`](examples) has two complete forms that follow it.

## Tools

An editor and a small file server that check, preview and edit Plainform files live in a separate repository: **plainform-editor** (https://github.com/semper-r/plainform-editor). You do not need it to use the format, and you are welcome to build your own tools.

## Free for everyone, for good

The format is free to implement, forever, under any licence. The specification text is under CC BY-SA 4.0, see [`LICENSE.md`](LICENSE.md).

**"Plainform" is the name of this open format.** Software may say it "supports Plainform 1.0" or "reads and writes `.plainform.yaml` files". Please do not use the name for an incompatible format, or suggest that this project endorses your product.

## Contributing

Questions, ideas and corrections are welcome as issues. A change to the format itself should come with a short reason and an example file.
