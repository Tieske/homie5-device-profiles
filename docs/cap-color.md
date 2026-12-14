# Capability: Color

This capability description describes a color node.

## Color introduction

A color node represents the color output of an actor, such as a light.

**This is just the standard Homie 5 `color` datatype, with one added constraint: `rgb`
MUST be one of the listed `format`s** (the core spec only requires at least one of
`rgb`/`hsv`/`xyz`).

### Examples

A Homie device with 1 node as a color.

#### Minimal example

This minimal example only implements the required properties.

Description:

```json
{
  "homie": "5.0",
  "name": "main-light",
  "version": 3,
  "nodes": {

    "color": {
      "$profile": ["homie-color/1/0"],
      "name": "Color",
      "properties": {
        "value": {
          "settable": true,
          "retained": true,
          "datatype": "color",
          "format": "rgb"
        }
      }
    }

  }
}
```

Topics:

```
homie/5/main-light/$state            → "ready"
homie/5/main-light/$description      → "{... the above json doc ...}"
homie/5/main-light/color/$profile/homie-color/1 → "0"
homie/5/main-light/color/value       → "255,128,0"
```

## homie-color/1/0

The profile name is: `homie-color/1/0`.

### Required properties

#### value

The `value` property (required) is the property of type `color` that holds the color value and allows to update it.

attributes | value | remark
-|-|-
property-id | "`value`" |
settable | `true` |
retained | `true` |
datatype | "`color`" |
format | | the standard `format` for colors. It MUST include `rgb`, other color formats MAY be specified in addition.

### Optional properties

none
