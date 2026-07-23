A more complete listing is also available in the [Support Matrix](./Support-Matrix).

## Legend
- :snake: Python
- :memo: XML
- :coffee: JavaScript
- :star2: Specific to odoo-lsp

## CLI commands

- `odoo-lsp init` generates an `.odoo_lsp` config file for the LSP
- `odoo-lsp tsconfig` generates a `tsconfig.json` prefilled with [paths](https://www.typescriptlang.org/tsconfig#paths) to legacy modules
- `odoo-lsp self-update` to update the binary  
  Also recommended to add `--nightly` flag while the LSP is still under heavy development

## Completion, definition and references for XML records
- :snake: `*.env.ref()`
- :snake: `request.render()`
- :memo: `inherit_id=`
- :memo: `id=` (references only)
- :memo: `ref=`
- :memo: `<menuitem parent=".." />`

[![inherit_id demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/inherit_id.gif)](https://asciinema.org/a/604546)

### 🌟 Model annotations

odoo-lsp offers a non-standard syntax to annotate the model of a binding in XML:

```xml
<template>
  <!-- @type foo stock.picking -->
  <t t-out="foo.|"/>
  <!--          ^
                fields of stock.picking should appear here -->
</template>
```

## Completion, definition and references for QWeb templates

- :memo: `t-inherit=`, `t-call=`
  - No usage references yet
- :memo: `<Component prop=".." />`
- :coffee: `static template=`

## Completion, definition and references for models
- :snake: `*.env[]`
- :snake: `_inherit=`
- :snake: `comodel_name` for relational fields
- :snake: `_name=` (references only)

[![model demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/model.gif)](https://asciinema.org/a/604545)

## Completion and definition for model fields
- :memo: `name=`
- :snake: `Model.field`
- :snake: Mapped access (completions, hover)
  - `fields.*(related='..')`
  - `@api.{depends,constrains}('..')`
  - `Model.{mapped,sorted,create,write..}(..)`
  - Fields in domains (for `search`, `read_group` etc.)

[![field demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/fields.gif)](https://asciinema.org/a/605164)

## Code actions

### 📝 Jump to Owl component definition

[goto_owl.webm](https://github.com/Desdaemon/odoo-lsp/assets/36768030/b807c968-cc76-4c2c-9e3d-d3eac33f240f)

## Browse records and models 🐍 📝

- VSCode: <kbd>Ctrl + T</kbd>, or **Quick Open** <kbd>Ctrl + P</kbd> and prefix with `#`
- Helix: <kbd>Space</kbd> then <kbd>Shift + S</kbd> in normal mode

By default, records and models are matched by prefix, unless when the query contains a period in which case
it will be parsed as a module-scoped query. For example `base.view_` searches for:
- all records whose `id` starts with `view_` **and** defined in the `base` module; and
- all models whose `_name` starts with `view_`

[![symbols demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/symbols.gif)](https://asciinema.org/a/604560)

## Diagnostics

- :snake: Non-existent fields, XML records
- :snake: Invalid dotted access

## VS Code extension features

### Syntax enhancements

Language injections for Python, JavaScript and XPath expressions in XML attributes.

- :snake: `t-*` and other attributes
- :coffee: `t-on-click*`
- :memo: `<xpath expr=".." />` (requires the [XSLT/XPath](https://marketplace.visualstudio.com/items?itemName=deltaxml.xslt-xpath) extension)

https://github.com/Desdaemon/odoo-lsp/assets/36768030/6003d5fe-9617-41df-ae3d-a704af77455c

### Odoo XML completions and diagnostics

Schema sourced from the official XML validator used by Odoo.
Supports `<record>`, `<field>`, `<menuitem>` and many other structures.
Powered by the [XML](https://marketplace.visualstudio.com/items?itemName=DotJoshJohnson.xml) extension.

https://github.com/Desdaemon/odoo-lsp/assets/36768030/5b70ae1d-022e-45f4-92ad-a9dae0840322

## Anti-features

Things that are explicitly non-goals for odoo-lsp but might be implemented either in [odoo-ls] or (based)pyright:

- Be a complete, generic-purpose language server for Python; odoo-lsp is best run as a sidecar for pyright.
- Integrate Odoo recordsets into pyright's typesystem; consider [Odoo IDE] instead
- Be used as a linter for known bad code patterns; [odoo-ls] implements more opinionated diagnostics
- Be a robust, infallible language server; odoo-lsp is a technical sandbox first and foremost, and the barrier to contribution is also lower as a consequence.

That said, these are not hard rules and may change as more contributions are made.

[odoo-ls]: https://github.com/odoo/odoo-ls
[Odoo IDE]: https://marketplace.visualstudio.com/items?itemName=trinhanhngoc.vscode-odoo


