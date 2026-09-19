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
| `<field name='code'>`\*\*\* |      x      |              |      x      |   x   |

XML IDs declared through `<function model="ir.model.data" name="_update_xmlids">` are indexed as
definitions, so references to them resolve from anywhere. The declaration itself offers no assists.

</details>

<details open>
  <summary>XML schema</summary>

Element names, attribute names and attribute values are checked against the bundled RELAX NG schema.
Unknown elements, unknown attribute values and missing required attributes are reported as
diagnostics. Turn this off with `xml.schemaCompletions` if you use another XML schema provider.

| Usage                     | Completions | References | Definitions | Hover |
| ------------------------- | :---------: | :--------: | :---------: | :---: |
| `<element>` names         |      x      |            |             |   x   |
| `attribute=` names        |      x      |            |             |   x   |
| `attribute="value"` enums |      x      |            |             |       |

</details>

<details open>
  <summary>QWeb templates</summary>

| Usage        | Completions | References | Definitions | Hover |
| ------------ | :---------: | :--------: | :---------: | :---: |
| `t-inherit=` |      x      |      x     |      x      |       |
| `t-call=`    |      x      |      x     |      x      |       |
| `t-name=`    |             |      x     |             |       |
| `t-*=` \*\*\*\*  |      x      |            |      x      |   x   |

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
| `inverse_name=`       |      x      |            |      x      |   x   |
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
| `BaseModel` methods\*\*\*\*\* |      x      |            |      x      |   x   |

Methods that declare `-> Self`, or that carry `@api.returns('self')`, keep the model of the record
set they are called on, so chains like `record.sudo().browse(ids).field` resolve.

</details>

<details open>
  <summary>Configuration parameters</summary>

| Usage                             | Completions | References | Definitions | Hover |
| --------------------------------- | :---------: | :--------: | :---------: | :---: |
| `*.get_param('..')`               |      x      |     x      |      x      |   x   |
| `*.set_param('..')`               |      x      |     x      |      x      |   x   |
| `fields.*(config_parameter='..')` |      x      |     x      |      x      |   x   |
| `<field name='key'>`              |             |     x      |      x      |   x   |

</details>

<details open>
  <summary>JavaScript</summary>

| Usage                        | Completions | References | Definitions | Hover |
| ---------------------------- | :---------: | :--------: | :---------: | :---: |
| `orm.call('..', ..)`         |      x      |            |      x      |   x   |
| `orm.call(.., '..')`         |      x      |            |      x      |   x   |
| `{ *_view_ref: '..' }`       |      x      |            |      x      |   x   |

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
\*\*\*: On `ir.actions.server` records, whose Python code is analyzed with `records`, `record` and `env` in scope.  
\*\*\*\*: Python expressions in `t-` attributes, e.g. `t-value=`, `t-out=`, `t-if=`. Annotate a variable's
model with a preceding `<!-- @type name model.name -->` comment.  
\*\*\*\*\*: `browse`, `sudo`, `mapped` and the rest of `BaseModel`, read from the Odoo source in your
configured roots. Every model inherits them, and jumping to one lands in `odoo/models.py`.