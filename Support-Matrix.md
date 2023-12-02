<details open>
  <summary>XML references</summary>

| Usage                    | Completions | References\* | Definitions | Hover |
| ------------------------ | :---------: | :----------: | :---------: | :---: |
| `*.env.ref('..')`        |      x      |      x       |      x      |       |
| `request.render('..')`   |      x      |      x       |      x      |       |
| `id=`                    |             |      x       |             |       |
| `ref=`                   |      x      |      x       |      x      |       |
| `<menuitem parent='..'>` |      x      |      x       |      x      |       |
| `<menuitem action='..'>` |             |              |      x      |       |
| `groups=`                |             |              |             |       |

</details>

<details open>
  <summary>QWeb templates</summary>

| Usage        | Completions | References | Definitions | Hover |
| ------------ | :---------: | :--------: | :---------: | :---: |
| `t-inherit=` |      x      |            |      x      |       |
| `t-call=`    |      x      |            |      x      |       |
| `t-name=`    |             |            |             |       |

</details>

<details open>
  <summary>Models</summary>

| Usage                | Completions | References | Definitions | Hover |
| -------------------- | :---------: | :--------: | :---------: | :---: |
| `*.env['..']`        |      x      |     x      |      x      |   x   |
| `_inherit=`          |      x      |     x      |      x      |   x   |
| `_inherits=`         |             |            |             |       |
| `comodel_name=`      |      x      |     x      |      x      |   x   |
| `_name=`             |             |     x      |             |       |
| `@api.returns('..')` |             |            |             |       |

</details>

<details open>
  <summary>Fields</summary>

| Usage                 | Completions | References | Definitions | Hover |
| --------------------- | :---------: | :--------: | :---------: | :---: |
| `Model.field`         |      x      |     x      |      x      |   x   |
| `related=`            |      x      |            |             |   x   |
| `inverse_name=`       |             |            |             |       |
| `Model._fields['..']` |             |            |             |       |

</details>

<details open>
  <summary>Fields in ORM methods</summary>

| Usage                               | Completions | References | Definitions | Hover |
| ----------------------------------- | :---------: | :--------: | :---------: | :---: |
| `@api.depends('..')`                |      x      |            |             |   x   |
| `@api.constrains('..')`             |      x      |            |             |   x   |
| `@api.onchange('..')`               |      x      |            |             |   x   |
| `Model.create({'..'})`              |      x      |            |             |   x   |
| `Model.write({'..'})`               |      x      |            |             |   x   |
| `Model.mapped('..')`                |      x      |            |             |   x   |
| `Model.mapped(lambda r: r.field)`   |      x      |     x      |      x      |   x   |
| `Model.filtered('..')`              |      x      |            |             |   x   |
| `Model.filtered(lambda r: r.field)` |      x      |     x      |      x      |   x   |
| `Model.sorted('..')`                |      x      |            |             |   x   |
| `Model.sorted(lambda r: r.field)`   |      x      |     x      |      x      |   x   |
| `domain=[('..')]`\*\*               |      x      |            |             |   x   |
| `fields.*(domain='[("..")]')`       |             |            |             |       |
| `Model.copy({'..'})`                |             |            |             |       |
| `Model.read(['..'])`                |             |            |             |       |
| `Model.read_group(fields=['..'])`   |             |            |             |       |
| `Model.read_group(groupby=['..'])`  |             |            |             |       |
| `Model.fields_get(['..'])`          |             |            |             |       |

</details>

<details open>
  <summary>Methods</summary>

| Usage            | Completions | References | Definitions | Hover |
| ---------------- | :---------: | :--------: | :---------: | :---: |
| `compute=`       |             |            |             |       |
| `inverse=`       |             |            |             |       |
| `default=`       |             |            |             |       |
| `Model.method()` |             |            |             |       |

</details>

<details open>
  <summary>Owl components</summary>

| Usage                    | Completions | References | Definitions | Hover |
| ------------------------ | :---------: | :--------: | :---------: | :---: |
| `static template=`       |             |            |             |       |
| `<Component />`          |             |            |             |       |
| `<Component props=.. />` |             |            |             |       |

</details>

<details open>
  <summary>Constants</summary>

| Usage               | Completions | References | Definitions | Hover |
| ------------------- | :---------: | :--------: | :---------: | :---: |
| `env.user`          |             |            |      x      |   x   |
| `env.company`       |             |            |      x      |   x   |
| `env.companies`     |             |            |      x      |   x   |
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