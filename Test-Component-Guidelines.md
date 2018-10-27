


## Component API
When developing a component, we must always consider that the data going in is what determines the presentation. The module API contain three flavors of data — 1) presentation, 2) content, and 3) interactivity or state.

A basic example ...

```
properties: {},
modifiers: [],
state: {},
aria: {}
```

Let's look at each in more detail.

### properties
This object is only about content data such as titles, descriptions, urls, etc. The `properties` could influence the class names. Strive to define the minimum amount of information required to render the component.

> `properties.title: "Card Title"`
> //may output
> `<h1 class="tn-card__title">Card Title</h1>`.

Individual properties can be objects on their own when it makes sense. However, if the data object becomes complex, that's a good sign that sub-components may be needed.

```
"logo": {
  "url": "path/to/logo",
  "width": "200",
  "height": "90"
}
```

### modifiers
The `modifiers` array holds all the variants available for a single component. These are related only to the presentation and most commonly output as classes. The component templates should be able to either a `string` or an `array`.

>`button.modifiers: ["light", "negative"]`
> outputs
> `<button class="fd-button fd-button--light fd-button--negative">{{ properties.label }}</button>`

When defining modifiers consider the level of modification to the component. If only a single style is changing, a helper class can be used instead.

```
<div class="fd-tabs fd-has-bottom-border-none"></div>
```

## state
This is the interactivity part of the component. Options like `disabled`, `readonly`, `status` will be common. States are most often output as classes with an `is-` prefix and also as attributes when applicable, e.g., `readonly="readonly"`.

> `button.state: { "disabled": true }`
>  outputs
> `<button class="fd-button is-disabled">{{ properties.label }}</button>`

## aria
Very similar to state these indicate interactivity. In most cases, these mirror state classes, however, **ARIA is preferred for accessibility** advantages. The object is processed and output as applicable attributes, e.g., `role="button"`, `aria-hidden="true"`.

>`button.aria: { "label": "Submit" }`
> outputs
> `<button class="fd-button fd-button--light sap-icon--submit" aria-label="{{ aria.label }}"></button>`

ARIA and states classes are both included for convenience, i.e., `.tn-button.is-disabled, .tn-button[aria-disabled=true]` do the same thing.



------
# Nunjucks templates

Each Nunjucks macro should accept the API in a predictable but there are some variations on how they are authored. Generally, `properties` should be expanded to individual params and some common modifiers may be explicitly set as well.

Each macro file should define default values in the data object. This makes building example and test pages easier.

Let's look at some different types ...

### Simple components

Some modules are very simple. Like `token` which has no modifiers or states. At the top of the `token.njk` file define the defaults. This will ensure that these values are used when using the component in other pages and components — `{{ token() }}`.

```
{% set defaults = {
    properties: {
      label: "Label"
    }
  }
%}
```

The `token` macro is very simple with only one properties param. However, since the `token` is used as a button we are setting the `role` as the default.
```
{% macro token(
  label=defaults.properties.label,
  classes=""
  ) -%}
<span class="fd-tag{{ classes | classes }}" role="button">{{ label }}</span>
{%- endmacro %}
```

##### `classes`
The `classes` param should always be included on every component. This allows other classes to be passed in — `classes="card__token"` when necessary. _The namespace gets applied by the Nunjucks filter._

> ![tokens](https://user-images.githubusercontent.com/424119/47586916-096eac00-d927-11e8-957b-33660841fc13.png)
> `{{ token(label="Card Label", classes="card__token") }}`
> //outputs
> `<span class="fd-token fd-card__token" role="button">Card Label</span>`
> `{{ token(label="Card Label", classes=["has-background-color-accent-9", "has-color-text-5"]) }}`
> //outputs
> `<span class="fd-token fd-has-background-color-accent-9 fd-has-color-text-5" role="button">Card Label</span>`

### Presentation components

Some modules are simple in their properties but are heavily defined by their presentation, like `button`s. There are many types of buttons available so it makes sense to expose some of the `modifiers` as params.

The goal here is to simplify using the component. So instead of passing in a full  `modifiers` object, you can pass only the params needed. And since no other modifications are allowed, that object is not handled at all.

```
{% set defaults = {
    properties:{
      label: "Button",
      icon: "pool"
    }
  }
%}
{%- macro button(
    label=defaults.properties.label,
    icon="",
    size="",
    type="",
    color="",
    state={},
    aria={},
    classes=""
  ) -%}
<button class="fd-button{{ ' fd-button--'+size if size }}{{ ' fd-button--'+type if type }}{{ ' fd-button--'+color if color }}{{ ' sap-icon--'+icon if icon }}{{ state | state }}{{ classes | classes }}"{{ aria | aria }}>{%- if label %}{{label}}{%- endif %}</button>
{%- endmacro %}
```

As an added convenience, a second `icon_button` macro can be added to handle the icon-only button.

> This passes thorough most params to the `button` but it merges the `label` as a value into the `aria` object. [See all custom filters in app.js](https://github.com/SAP/fundamental/blob/develop/test/app.js)

```
{%- macro icon_button(
    label=defaults.properties.label,
    icon=defaults.properties.icon,
    size="",
    type="",
    color="",
    state={},
    aria={},
    classes=""
  ) -%}
{%- set aria_obj = { label: label } | merge_objs(aria) %}
{{ button(
  label="",
  aria=aria_obj,
  icon=icon,
  size=size, type=type, color=color, state=state, classes=classes
) }}
{%- endmacro %}
```

### Compound components

When a component has one or more children that may hve their own modifications and states, those should be dividing into separate macros. This is most useful for layout containers where large blocks of content are inside.

The `button-group` is a basic example.

![button-group](https://user-images.githubusercontent.com/424119/47597911-13f66900-d95a-11e8-8eea-1a2df1c193f6.png)

```
{% set defaults = {
    properties: {
      label: "Sort by"
    }
  }
%}
{% macro button_group(label="", classes="") -%}
<div class="fd-button-group{{ classes | classes }}" role="group" aria-label="{{label}}">
  {{- caller() | indent -}}
</div>
```

Since the macro has a body, it is called differently.

```
{% call button_group(label="Sort by") -%}
  {{ icon_button(size="compact",label="Survey",icon="survey") }}
  {{ icon_button(size="compact",label="Chart",icon="pie-chart") }}
  {{ icon_button(size="compact",label="Pool",icon="pool") }}
{%- endcall %}
```
