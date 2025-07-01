> [!NOTE]
> This page might be out of date. Suggestions and requests via issues/discussions are welcome!

<details open>
  <summary>XML references</summary>

| Usage                    | Completions | References\* | Definitions | Hover |
| ------------------------ | :---------: | :----------: | :---------: | :---: |
| `*.env.ref('..')`        |      x      |      x       |      x      |   x   |
| `request.render('..')`   |      x      |      x       |      x      |   x   |
| `id=`                    |      x      |              |      x      |   x   |
| `ref=`                   |      x      |      x       |      x      |   x   |
| `<menuitem parent='..'>` |      x      |      x       |      x      |   x   |
| `<menuitem action='..'>` |             |              |      x      |   x   |
| `groups=`                |      x      |      x       |      x      |   x   |
| `<button name='..'>`     |      x      |              |      x      |   x   |
| `<field widget='..'>`    |      x      |              |      x      |       |

</details>

<details open>
  <summary>QWeb templates</summary>

| Usage        | Completions | References | Definitions | Hover |
| ------------ | :---------: | :--------: | :---------: | :---: |
| `t-inherit=` |      x      |      x     |      x      |       |
| `t-call=`    |      x      |      x     |      x      |       |
| `t-name=`    |             |      x     |             |       |

</details>

<details open>
  <summary>Models</summary>

| Usage                | Completions | References | Definitions | Hover |
| -------------------- | :---------: | :--------: | :---------: | :---: |
| `*.env['..']`        |      x      |     x      |      x      |   x   |
| `_inherit=`          |      x      |     x      |      x      |   x   |
| `_inherits=`         |             |            |             |       |
| `comodel_name=`      |      x      |     x      |      x      |   x   |
| `_name=`             |             |     x      |      x      |   x   |
| `@api.returns('..')` |             |            |             |       |

</details>

<details open>
  <summary>Fields</summary>

| Usage                 | Completions | References | Definitions | Hover |
| --------------------- | :---------: | :--------: | :---------: | :---: |
| `Model.field`         |      x      |     x      |      x      |   x   |
| `related=`            |      x      |            |      x      |   x   |
| `inverse_name=`       |             |            |             |       |
| `Model._fields['..']` |             |            |             |       |

</details>

<details open>
  <summary>Fields in ORM methods</summary>

| Usage                               | Completions | References | Definitions | Hover |
| ----------------------------------- | :---------: | :--------: | :---------: | :---: |
| `@api.depends('..')`                |      x      |            |      x      |   x   |
| `@api.constrains('..')`             |      x      |            |      x      |   x   |
| `@api.onchange('..')`               |      x      |            |      x      |   x   |
| `Model.create({'..'})`              |      x      |            |      x      |   x   |
| `Model.write({'..'})`               |      x      |            |      x      |   x   |
| `Model.mapped('..')`                |      x      |            |      x      |   x   |
| `Model.mapped(lambda r: r.field)`   |      x      |     x      |      x      |   x   |
| `Model.filtered('..')`              |      x      |            |      x      |   x   |
| `Model.filtered(lambda r: r.field)` |      x      |     x      |      x      |   x   |
| `Model.sorted('..')`                |      x      |            |      x      |   x   |
| `Model.sorted(lambda r: r.field)`   |      x      |     x      |      x      |   x   |
| `domain=[('..')]`\*\*               |      x      |            |      x      |   x   |
| `fields.*(domain='[("..")]')`       |             |            |             |       |
| `Model.copy({'..'})`                |             |            |             |       |
| `Model.read(['..'])`                |      x      |            |      x      |   x   |
| `Model.read_group(fields=['..'])`   |      x      |            |      x      |   x   |
| `Model.read_group(groupby=['..'])`  |      x      |            |      x      |   x   |
| `Model.fields_get(['..'])`          |             |            |             |       |
| `Command.create({'..'})`            |      x      |            |      x      |   x   |

</details>

<details open>
  <summary>Methods</summary>

| Usage            | Completions | References | Definitions | Hover |
| ---------------- | :---------: | :--------: | :---------: | :---: |
| `compute=`       |      x      |            |      x      |   x   |
| `inverse=`       |      x      |            |      x      |   x   |
| `default=`       |             |            |             |       |
| `Model.method()` |      x      |            |      x      |   x   |

</details>

<details open>
  <summary>Owl components</summary>

| Usage                    | Completions | References | Definitions | Hover |
| ------------------------ | :---------: | :--------: | :---------: | :---: |
| `static template=`       |             |      x     |      x      |   x   |
| `<Component />`          |             |            |      x      |   x   |
| `<Component props=.. />` |      x      |            |      x      |   x   |

</details>

<details open>
  <summary>Constants</summary>

| Usage               | Completions | References | Definitions | Hover |
| ------------------- | :---------: | :--------: | :---------: | :---: |
| `env.user`          |             |            |             |       |
| `env.company`       |             |            |             |       |
| `env.companies`     |             |            |             |       |
| `group_operator=`   |             |            |             |       |
| `Selection` choices |             |            |             |       |
| `Model._origin`     |             |            |             |       |
| `ondelete=`         |             |            |             |       |

</details>

<details open>
  <summary>Special conventions</summary>

| Usage                                   | Completions | References | Definitions | Hover |
| --------------------------------------- | :---------: | :--------: | :---------: | :---: |
| `<field name='model_id' ref='..' />`    |             |            |             |       |
| `*.env.cr.execute('SELECT .. FROM ..')` |             |            |             |       |

</details>

\*: Implementations, but may also refer to usage references.  
\*\*: Methods like `search`, `search_read` that take this parameter.