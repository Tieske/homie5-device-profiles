# Capability: Regulator

This capability description describes a generic closed-loop regulator node.

## Regulator introduction

A regulator is a node that drives a `measured` quantity toward a target
`setpoint` by means of an `output`. A thermostat's heating or cooling loop
is the most familiar example; the same shape also covers a humidity
regulator or an irrigation-moisture controller.

Unlike most other capabilities in this project, which center on a single
`value` property, a regulator has three distinct values that all matter at
the same time: the target (`setpoint`), what's currently measured
(`measured`), and the actuation result (`output`). Using the generic
`value` property name for any one of these would be ambiguous, so this
capability uses distinct names instead.

On its own, a regulator node doesn't say which way `output` should move to
close the gap between `measured` and `setpoint` -- that depends on
what the node is regulating (e.g. a `heating` node needs to raise output as
the temperature drops, a `cooling` node needs to raise it as the
temperature rises). The `direction` property makes this explicit on the
node itself, so a generic consumer can act on it without needing a separate
document explaining what kind of device it's part of.

The `output` can be a plain on/off actuator (e.g. a relay or a solenoid
valve), a modulating one (e.g. a PWM-driven valve, 0-100%), or both at once
for a device that has both. This is modeled as two profile-id variants,
[`homie-regulator-switch/1/0`](#homie-regulator-switch10) and
[`homie-regulator-level/1/0`](#homie-regulator-level10), which a node MAY
implement simultaneously -- see
[Implementing both outputs](#implementing-both-outputs).

`output` is always read-only: it reflects what the device's own control
logic has decided to do, derived from `setpoint`, `measured`, and
`direction`. A controller influences the regulator by writing `setpoint` (or
`measured`, for a device with no sensor of its own), never by writing
`output` directly.

`setpoint` itself is not reinvented here: it carries over
[`homie-level/1/0`](cap-level.md#homie-level10)'s `value` property,
its optional `step-size`/`minimum`/`maximum` properties, and its
`step-up`/`step-down` actions, wholesale -- renamed, and with one
exclusion (`transition-time`). See [setpoint](#setpoint) below for the
specifics. `measured`, `direction`, and `output` are new.

### Examples

#### Minimal example: switch output

A Homie device with 1 node as an on/off-driven regulator (e.g. a relay
driving an underfloor-heating valve).

Description:

```json
{
  "homie": "5.0",
  "name": "Living room thermostat",
  "version": 3,
  "nodes": {

    "heating": {
      "$profile": ["homie-regulator-switch/1/0"],
      "name": "Heating",
      "properties": {
        "setpoint": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "5:35:0.5",
          "unit": "°C"
        },
        "measured": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "-20:50:0.1",
          "unit": "°C"
        },
        "direction": {
          "settable": false,
          "retained": true,
          "datatype": "enum",
          "format": "direct,reverse"
        },
        "output-switch": {
          "settable": false,
          "retained": true,
          "datatype": "boolean",
          "format": "idle,heating"
        }
      }
    }

  }
}
```

Topics:

```
homie/5/living-thermostat/$state                                    → "ready"
homie/5/living-thermostat/$description                              → "{... the above json doc ...}"
homie/5/living-thermostat/heating/$profile/homie-regulator-switch/1 → "0"
homie/5/living-thermostat/heating/setpoint                          → "20"
homie/5/living-thermostat/heating/measured                          → "18.5"
homie/5/living-thermostat/heating/direction                         → "reverse"
homie/5/living-thermostat/heating/output-switch                     → "true"
```

#### Full example: level output, with optional properties

This example implements a modulating regulator (e.g. a cooling valve driven
0-100%), including all optional properties.

Description:

```json
{
  "homie": "5.0",
  "name": "Living room thermostat",
  "version": 3,
  "nodes": {

    "cooling": {
      "$profile": ["homie-regulator-level/1/0"],
      "name": "Cooling",
      "properties": {
        "setpoint": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "5:35:0.5",
          "unit": "°C"
        },
        "step-size": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "0.5:5:0.5",
          "unit": "°C"
        },
        "minimum": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "5:35"
        },
        "maximum": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "5:35"
        },
        "measured": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "-20:50:0.1",
          "unit": "°C"
        },
        "direction": {
          "settable": false,
          "retained": true,
          "datatype": "enum",
          "format": "direct,reverse"
        },
        "output-level": {
          "settable": false,
          "retained": true,
          "datatype": "float",
          "format": "0:100",
          "unit": "%"
        }
      }
    }

  }
}
```

Topics:

```
homie/5/living-thermostat/$state                                      → "ready"
homie/5/living-thermostat/$description                                → "{... the above json doc ...}"
homie/5/living-thermostat/cooling/$profile/homie-regulator-level/1    → "0"
homie/5/living-thermostat/cooling/setpoint                            → "24"
homie/5/living-thermostat/cooling/step-size                           → "1"
homie/5/living-thermostat/cooling/minimum                             → "5"
homie/5/living-thermostat/cooling/maximum                             → "35"
homie/5/living-thermostat/cooling/measured                            → "21.5"
homie/5/living-thermostat/cooling/direction                           → "direct"
homie/5/living-thermostat/cooling/output-level                        → "0"
```

## Required properties

The following properties are required by every variant of this capability.

### setpoint

The `setpoint` property (required) is identical to the `value` property of
[`homie-level/1/0`](cap-level.md#homie-level10), with the following
modifications:

- the `property-id` is `setpoint` instead of `value`.
- the `unit` attribute, if specified, MUST be the same as the
  [`measured`](#measured) property's unit.

This also carries over `homie-level/1/0`'s optional `step-size`,
`minimum`, and `maximum` properties (see
[Optional properties](#optional-properties) below, likewise retargeted to
`setpoint`), and its `step-up`/`step-down` actions (see
[Actions](#actions) below). `homie-level/1/0`'s `transition-time` property
is not carried over: a setpoint is a target a controller picks, not an
actor physically ramping between two states, so a time-to-transition
doesn't apply here.

### measured

The `measured` property (required) is the property of type `float` that
holds the value the regulator is currently measuring.

It MUST be settable, mirroring the [`cap-inputs`](cap-inputs.md) pattern: a
device with its own sensor publishes its own reading here; a device with no
sensor of its own relies entirely on a controller or remote probe to write
it. A device that has its own sensor and does not want externally-written
values to have any lasting effect MAY simply republish its own reading
immediately after accepting a `set` command.

attributes | value | remark
-|-|-
property-id | "`measured`" |
settable | `true` |
retained | `true` |
format | | the `format` attribute SHOULD be specified for precision, minimum, and maximum.
datatype | "`float`" |
unit | | the unit attribute MAY be specified, and MUST be the same as the [`setpoint`](#setpoint) property's unit. A device profile using this capability MAY mandate a specific unit.

### direction

The `direction` property (required) is the property of type `enum` that
declares which way `output` (i.e. [`output-switch`](#output-switch) and/or
[`output-level`](#output-level)) moves relative
to the gap between [`measured`](#measured) and
[`setpoint`](#setpoint). It is fixed by what the node regulates and is not
runtime-configurable.

attributes | value | remark
-|-|-
property-id | "`direction`" |
settable | `false` |
retained | `true` |
format | "`direct,reverse`" |
datatype | "`enum`" |

Behaviour:

- `direct`: `output` increases as `measured` rises above `setpoint`
  (e.g. cooling, dehumidifying).
- `reverse`: `output` increases as `measured` falls below `setpoint`
  (e.g. heating, humidifying).

## Optional properties

The following properties are optional, and identical in behaviour to the
properties of the same name in
[`homie-level/1/0`](cap-level.md#homie-level10), applied to `setpoint`
instead of `value`:

- [`step-size`](cap-level.md#step-size)
- [`minimum`](cap-level.md#minimum)
- [`maximum`](cap-level.md#maximum)

`homie-level/1/0`'s `transition-time` property is not included here -- see
[setpoint](#setpoint) above for why.

## Actions

A device implementing this profile can use the following actions (see also
[homie-action/1/0](cap-action.md#homie-action10)), identical in behaviour
to [`homie-level/1/0`'s actions](cap-level.md#actions), applied to
`setpoint` instead of `value`:

action | behaviour
-|-
`step-up` | Will step up the state of the [`setpoint` property](#setpoint) by the optional `step-size` property, but never beyond its maximum.
`step-down` | Will step down the state of the [`setpoint` property](#setpoint) by the optional `step-size` property, but never below its minimum.

The behaviour of the step-up/down actions should be as if the new value is
posted on the `set` attribute of the [`setpoint` property](#setpoint).

If the optional `step-size` property is not specified, then the `step-up`
and `step-down` actions may use an implementation defined step-size.

## homie-regulator-switch/1/0

The profile name is: `homie-regulator-switch/1/0`.

A node implementing this profile MUST implement all of the properties
described under [Required properties](#required-properties) above, MAY
implement any of the properties described under
[Optional properties](#optional-properties) above, MAY implement the
actions described under [Actions](#actions) above, plus the following
additional required property.

#### output-switch

The `output-switch` property (required) is the property of type `boolean`
that holds the regulator's on/off actuation result.

attributes | value | remark
-|-|-
property-id | "`output-switch`" |
settable | `false` |
retained | `true` |
format | | the `format` attribute SHOULD be specified to add labels for the `false` and `true` values.
datatype | "`boolean`" |

A node implementing this profile MAY also implement the following optional
properties, identical in behaviour to the properties of the same
name in [`homie-switch/1/0`](cap-switch.md#homie-switch10), applied to
`output-switch` instead of `value`. They exist to cover slow actuators,
such as a thermal valve -- see
[`cap-switch`'s `switch-time` examples](cap-switch.md#switch-time) for the
underfloor-heating-valve case this was originally written for.

- `switch-time`
- `enable-time`
- `disable-time`
- `auto-disable`
- `auto-enable`

## homie-regulator-level/1/0

The profile name is: `homie-regulator-level/1/0`.

A node implementing this profile MUST implement all of the properties
described under [Required properties](#required-properties) above, MAY
implement any of the properties described under
[Optional properties](#optional-properties) above, MAY implement the
actions described under [Actions](#actions) above, plus the following
additional required property.

#### output-level

The `output-level` property (required) is the property of type `float` that
holds the regulator's modulating actuation result, as a percentage.

attributes | value | remark
-|-|-
property-id | "`output-level`" |
settable | `false` |
retained | `true` |
format | "`0:100`" |
datatype | "`float`" |
unit | "`%`" |

This profile defines no additional optional properties or actions.

## Implementing both outputs

A node MAY implement both `homie-regulator-switch/1/0` and
`homie-regulator-level/1/0` simultaneously, by listing both profile ids in
its `$profile` array. The shared properties (`setpoint`, `measured`,
`direction`, and any of the optional properties) and the shared actions are
then published/available once; both `output-switch` and `output-level` are
published side by side, independently reflecting the same underlying
actuation.
