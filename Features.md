A more complete listing is also available in the [Support Matrix](./Support-Matrix).

## Legend
- :snake: Python
- :memo: XML
- :coffee: JavaScript

## CLI commands

- `odoo-lsp init` generates an `.odoo_lsp` config file for the LSP
- `odoo-lsp tsconfig` generates a `tsconfig.json` prefilled with [paths](https://www.typescriptlang.org/tsconfig#paths) to legacy modules

## Completion, definition and references for XML records
- :snake: `*.env.ref()`
- :snake: `request.render()`
- :memo: `inherit_id=`
- :memo: `id=` (references only)
- :memo: `ref=`
- :memo: `<menuitem parent=".." />`

[![inherit_id demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/inherit_id.gif)](https://asciinema.org/a/604546)

## Completion, definition and references for QWeb templates

- :memo: `t-inherit=`, `t-call=`
  - No usage references yet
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

## Browse records and models 🐍 📝

- VSCode: <kbd>Ctrl+T</kbd>, or **Quick Open** <kbd>Ctrl+P</kbd> and prefix with `#`
- Helix: <kbd>Space</kbd> then <kbd>Shift+S</kbd> in normal mode

By default, records and models are matched by prefix, unless when the query contains a period in which case
it will be parsed as a module-scoped query. For example `base.view_` searches for:
- all records whose `id` starts with `view_` **and** defined in the `base` module; and
- all models whose `_name` starts with `view_`

[![symbols demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/symbols.gif)](https://asciinema.org/a/604560)

## Diagnostics

- :snake: Non-existent fields, XML records
- :snake: Invalid dotted access