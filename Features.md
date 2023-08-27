## Completion, definition and references for `inherit_id` XML references

- `*.env.ref()`
- `inherit_id=`
- `id=` (references)

[![inherit_id demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/inherit_id.gif)](https://asciinema.org/a/604546)

## Completion, definition and references for models

- `*.env[]`
- `_inherit=`
- relational fields
- `_name=` (references)

[![model demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/model.gif)](https://asciinema.org/a/604545)

## Browse records and models

- VSCode: <kbd>Ctrl+T</kbd>, or **Quick Open** <kbd>Ctrl+P</kbd> and prefix with `#`
- Helix: <kbd>gS</kbd> in normal mode

By default, records and models are matched by prefix, unless when the query contains a period in which case
it will be parsed as a module-scoped query. For example `base.view_` searches for:
- all records whose `id` starts with `view_`
- all models whose `_name` starts with `view_`
- both of which were defined in the `base` module

[![symbols demo](https://raw.githubusercontent.com/Desdaemon/odoo-lsp/main/static/symbols.gif)](https://asciinema.org/a/604560)