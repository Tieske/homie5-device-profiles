# Device: Light

This device description describes a light.

## Light introduction

A light resembles a device that can be switched on/off, and optionally dimmed, tinted (color temperature), and/or colored.

## Profile name

The profile for this device is `homie-light/1/0`. It is located in the device description JSON document in the device level `$profile` attribute, and the `$profile` topic.

## Examples

Description:

```json
{
  "homie": "5.0",
  "name": "main-light",
  "version": 3,
  "$profile": ["homie-light/1/0"],
  "nodes": {

    "power": {
      "$profile": ["homie-power-switch/1/0"],
      ...
    },
    "brightness": {
      "$profile": ["homie-level/1/0"],
      ...
    },
    "color": {
      "$profile": ["homie-color/1/0"],
      ...
    },
    "temperature": {
      "$profile": ["homie-level/1/0"],
      ...
    },
    "mode": {
      "properties": {
        "value": {
          "settable": true,
          "retained": true,
          "datatype": "enum",
          "format": "color,white"
        }
      }
    },
    "action": {
      "$profile": ["homie-action/1/0"],
      ...
    },
    "startup": {
      "properties": {
        "value": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "1:100",
          "unit": "%"
        },
        "delay": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "0:",
          "unit": "s"
        }
      }
    }
  }
}
```

Topics:

```
homie/5/main-light/$profile/homie-light/1 → "0"
```

## Device logic

Power and brightness are independent. The brightness value cannot be `0`. The brightness value must be between 1 and 100. To turn the device off, the power node must be set to `false`.

The `brightness`, `color`, `temperature`, and `mode` nodes are fully independent of each other -- setting one MUST NOT change the value of another.

`brightness` is required whenever `color` and/or `temperature` is present.

`mode` indicates which of `color`/`temperature` is currently driving the light's output. It is required if both `color` and `temperature` are present. See [mode](#mode-optional) below.

## Nodes

This device-profile implements the following nodes and capability-profiles:

Node-ID | Capability-Profile | required | additional<br/>requirements
-|-|-|-
power | [homie-power-switch/1/0](cap-switch.md#homie-power-switch10) | yes | yes
brightness | [homie-level/1/0](cap-level.md#homie-level10) | no (see note) | yes
color | [homie-color/1/0](cap-color.md#homie-color10) | no | yes
temperature | [homie-level/1/0](cap-level.md#homie-level10) | no | yes
mode | n.a. | no (see note) | yes
action | [homie-action/1/0](cap-action.md#homie-action10) | no | yes
startup | n.a. | no | yes

Additional nodes MAY be added to the device.

### power (required)

The power node MUST conform to the following additional requirements:

- A change in state of the `power` node MUST NOT affect the `brightness`, `color`, `temperature`, or `mode` values. They are independent.

### brightness (optional)

The brightness node MUST be present if either the [`color`](#color-optional) or [`temperature`](#temperature-optional) node is present.

If present, the brightness node MUST conform to the following additional requirements:

- The `unit` attribute of the `value` property MUST be set to `%` (percent).
- The `format` attribute of the `value` property MUST be set to a minimum of `1` and a maximum of `100`.
- `1` represents the lowest possible brightness at which the light is still visibly on.
- A change in `brightness` value MUST NOT affect the `power`, `color`, `temperature`, or `mode` state. They are independent.

### color (optional)

The color node MUST conform to the [`homie-color/1/0`](cap-color.md#homie-color10) capability, unmodified.

If present, the color node MUST conform to the following additional requirements:

- The [`brightness`](#brightness-optional) node MUST also be present.
- The [`mode`](#mode-optional) node's `value` format MUST include `color`.
- Setting `color`'s `value` property MUST NOT affect `brightness`, `temperature`, or `mode`. They are independent -- see [Device logic](#device-logic).

#### Emulating temperature with color

A device with `color` but no `temperature` node MAY support a white-temperature setpoint by converting a Kelvin value to an equivalent RGB color before it reaches the `color` node's `value` property -- whether that conversion is done by the device itself, or by a controller/app before it sends the `set` command.

**Conversion**: based on Tanner Helland's blackbody-radiation approximation, commonly used in lighting software (e.g. Home Assistant, f.lux). Supported range: 2000 K - 6500 K; values outside this range MAY be clamped to the nearest bound before conversion. Given a Kelvin value `K`, compute each channel directly in Homie's `rgb` range of `0-255`:

```
red:
  if K <= 6600:
    r = 255
  else:
    r = 329.698727446 * ((K - 6000) / 100) ^ -0.1332047592
  r = max(0, min(255, r))

green:
  if K <= 6600:
    g = 99.4708025861 * ln(K / 100) - 161.1195681661
  else:
    g = 288.1221695283 * ((K - 6000) / 100) ^ -0.0755148492
  g = max(0, min(255, g))

blue:
  if K >= 6600:
    b = 255
  else if K <= 1900:
    b = 0
  else:
    b = 138.5177312231 * ln((K - 1000) / 100) - 305.0447927307
  b = max(0, min(255, b))
```

`r`, `g`, `b` (clamped to `0-255`) are the final `rgb` value -- no rounding needed, `rgb` payloads are floats.

A device (or controller) performing this emulation:

- MUST still express the setpoint through the `color` node's `value`, not `temperature`.
- MUST NOT advertise a `temperature` node if the device has no dedicated white-temperature hardware.
- SHOULD apply the resulting color at the same brightness as before the change, consistent with [`homie-color/1/0`'s brightness exclusion](cap-color.md#brightness-exclusion).

### temperature (optional)

The temperature node MUST conform to the following additional requirements:

- The `unit` attribute of the `value` property MUST be set to `K` (Kelvin).
- The [`brightness`](#brightness-optional) node MUST also be present.
- The [`mode`](#mode-optional) node's `value` format MUST include `white`.
- Setting `temperature`'s `value` property MUST NOT affect `brightness`, `color`, or `mode`. They are independent -- see [Device logic](#device-logic).

### mode (optional)

The mode node indicates which of [`color`](#color-optional)/[`temperature`](#temperature-optional) is currently driving the light's visible output. It MUST be set explicitly by a controller; it MUST NOT be auto-derived from a `color` or `temperature` write.

**Required if both [`color`](#color-optional) and [`temperature`](#temperature-optional) are present.** Otherwise optional.

**Note**: `mode` SHOULD be omitted unless its format would have 2 or more entries.

#### Property: value

attributes | value | remark
-|-|-
property-id | "`value`" |
settable | `true` |
retained | `true` |
datatype | "`enum`" |
format | | `white` MUST be included if [`temperature`](#temperature-optional) is present; `color` MUST be included if [`color`](#color-optional) is present. Devices MAY add further, device-specific values (e.g. effects such as an RGB rotation or a flickering-candle look).

The behavior of any value beyond the `color`/`white` baseline, and its interaction with `color`/`temperature`/`brightness`, is left undefined/device-specific.

### action (optional)

Once the `action` node is included, it MUST implement the action(s) for every node below that is present on the device:

node | action | description
-|-|-
power (always present) | toggle | maps to the `power` node, implementing the `toggle` action of the `homie-power-switch` capability.
brightness (if present) | step-up | maps to the `brightness` node, implementing the `step-up` action of the `homie-level` capability.
brightness (if present) | step-down | maps to the `brightness` node, implementing the `step-down` action of the `homie-level` capability.
temperature (if present) | temperature-step-up | maps to the `temperature` node, implementing the `step-up` action of the `homie-level` capability. Renamed to avoid colliding with `brightness`'s own `step-up`.
temperature (if present) | temperature-step-down | maps to the `temperature` node, implementing the `step-down` action of the `homie-level` capability. Renamed to avoid colliding with `brightness`'s own `step-down`.

There is no action for `color` or `mode`.

### startup (optional)

Lights might need a minimum brightness level to start. Once started they can be dimmed to a lower brightness, but an initial higher level is required to turn the light on.

The startup node requires the [`brightness`](#brightness-optional) node to be present.

The startup node (optional) has 2 properties (required)

property | required |description
-|-|-
value | yes | the minimum brightness level to set when turning the device on
delay | yes | the delay, after which the brightness level can be switched to the brightness level specified by the [brightness](#brightness-optional) node.

Logic:

- **WHEN** the device is switched on using the [power](#power-required) node
- **AND** the brightness level as set in the [brightness](#brightness-optional) node is **LESS THAN** the startup `value` property
- **THEN** the brightness level should be set to the startup `value` property (without changing the `$target` value in the [brightness](#brightness-optional) node)
- **AFTER** `delay` number of seconds the device should set the brightness to the `$target` value as set in the [brightness](#brightness-optional) node

#### Property: value

The `value` property (required) is the property of type `float` that holds the start-level brightness value and allows to update it

attributes | value | remark
-|-|-
property-id | "`value`" |
settable | `true` |
retained | `true` |
format | `1:100` | the `format` attribute MUST set minimum (1) and maximum (100), precision MAY be set.
datatype | "`float`" |
unit | `%` | the unit attribute MUST be `%` to match the brightness property

#### Property: delay

The `delay` property (required) is the property of type `float` that holds the time required to start the light.
Setting the delay to 0 will disable the startup behaviour.

attributes | value | remark
-|-|-
property-id | "`delay`" |
settable | `true` |
retained | `true` |
format | `0:` | the `format` attribute MUST set minimum (0) and MAY set maximum and precision.
datatype | "`float`" |
unit | `s` | the delay is specified in seconds
