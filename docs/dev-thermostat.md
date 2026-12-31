# Device: Thermostat

This device description describes a thermostat: a device that regulates
temperature by heating and/or cooling toward one or more setpoints.

## Thermostat introduction

A thermostat drives heating and/or cooling equipment to bring a measured
temperature toward a target. It is composed from a `temperature` node that
supplies the measured room temperature, one or two
[`cap-regulator`](cap-regulator.md) nodes -- `heating` and/or `cooling` --
and a `mode` node that decides which of the regulators, if any, is currently
allowed to act.

## Profile name

The profile for this device is `homie-thermostat/1/0`. It is located in the
device description JSON document in the device level `$profile` attribute,
and the `$profile` topic.

## Examples

Description:

```json
{
  "homie": "5.0",
  "name": "Living room thermostat",
  "version": 3,
  "$profile": ["homie-thermostat/1/0"],
  "nodes": {

    "mode": {
      "properties": {
        "value": {
          "settable": true,
          "retained": true,
          "datatype": "enum",
          "format": "off,heat,cool,auto"
        },
        "deadband": {
          "settable": true,
          "retained": true,
          "datatype": "float",
          "format": "0:",
          "unit": "°C"
        }
      }
    },
    "temperature": {
      "$profile": ["homie-sensor-temperature/1/0"],
      ...
    },
    "heating": {
      "$profile": ["homie-regulator-switch/1/0"],
      ...
    },
    "cooling": {
      "$profile": ["homie-regulator-level/1/0"],
      ...
    }

  }
}
```

Topics:

```
homie/5/living-thermostat/$profile/homie-thermostat/1 → "0"
homie/5/living-thermostat/mode/value                  → "auto"
homie/5/living-thermostat/mode/deadband               → "2"
homie/5/living-thermostat/temperature/value           → "21.5"
homie/5/living-thermostat/heating/setpoint            → "20"
homie/5/living-thermostat/cooling/setpoint            → "24"
```

## Device logic

`mode`'s `value` determines which of `heating`/`cooling` may actively drive
their output:

mode value | effect
-|-
`off` | Both `heating` and `cooling` (whichever are present) MUST have their output held at the off value (`output-switch` = `false`, `output-level` = `0`).
`heat` | `cooling`'s output (if present) MUST be held at its off value. `heating` regulates normally.
`cool` | `heating`'s output (if present) MUST be held at its off value. `cooling` regulates normally.
`auto` | Both regulate independently against their own setpoints, subject to the deadband rules below.

**Baseline setpoint ordering**: regardless of whether `deadband` is present,
it MUST always hold that `heating.setpoint` < `cooling.setpoint`. This is
the only requirement of its own kind that applies even on a device that
does not expose `deadband` at all.

**Deadband enforcement**: if `mode`'s `deadband` property is present, the
device MUST enforce `cooling.setpoint - heating.setpoint >= deadband` at
all times. If a `set` command on one of the two setpoints would violate
this, the device MUST adjust the *other* setpoint to restore exactly
`deadband` separation, publishing the updated value on that other node.
This is the one deliberate exception in this whole profile to nodes
otherwise being fully independent of one another: a write to
`heating.setpoint` can, as a side effect, change the published value of
`cooling.setpoint`, and vice versa.

**Measured value**: `temperature` is the device's single source for the
measured room temperature. The device MUST mirror `temperature`'s `value`
into the `measured` property of `heating` and `cooling` (whichever are
present), so an integrator reads or sets the temperature in exactly one
place regardless of how many regulator nodes the device implements.

## Nodes

This device-profile implements the following nodes and capability-profiles:

Node-ID | Capability-Profile | required | additional<br/>requirements
-|-|-|-
mode | n.a. | yes | yes
temperature | [homie-sensor-temperature/1/0](cap-sensors-numeric.md#homie-sensor-temperature10)<br/>or<br/>[homie-input-temperature/1/0](cap-inputs.md#numeric-inputs) | yes | yes
heating | [homie-regulator-switch/1/0](cap-regulator.md#homie-regulator-switch10)<br/>and/or<br/>[homie-regulator-level/1/0](cap-regulator.md#homie-regulator-level10) | no | yes
cooling | [homie-regulator-switch/1/0](cap-regulator.md#homie-regulator-switch10)<br/>and/or<br/>[homie-regulator-level/1/0](cap-regulator.md#homie-regulator-level10) | no | yes
action | [homie-action/1/0](cap-action.md#homie-action10) | no | yes

This device-profile MUST implement at least one of `heating` or `cooling`.

Additional nodes MAY be added to the device.

### mode (required)

The mode node governs which of [heating](#heating-conditional) and/or
[cooling](#cooling-conditional) is currently allowed to drive its output. It
MUST be present on every thermostat, regardless of which of
`heating`/`cooling` is implemented.

#### Property: value

attributes | value | remark
-|-|-
property-id | "`value`" |
settable | `true` |
retained | `true` |
datatype | "`enum`" |
format | | `off` MUST always be included; `heat` MUST be included if [heating](#heating-conditional) is present; `cool` MUST be included if [cooling](#cooling-conditional) is present; `auto` MUST only be included if both [heating](#heating-conditional) and [cooling](#cooling-conditional) are present.

#### Property: deadband (optional)

MUST only be present if both [heating](#heating-conditional) and
[cooling](#cooling-conditional) are present. See
[Device logic](#device-logic) for its enforcement behaviour.

attributes | value | remark
-|-|-
property-id | "`deadband`" |
settable | `true`/`false` | device's choice -- a device with a fixed internal band MAY publish it read-only; a device with a tunable comfort gap publishes it settable. Either way, it MUST be enforced as described in [Device logic](#device-logic).
retained | `true` |
datatype | "`float`" |
format | "`0:`" | value must be 0 or more
unit | | SHOULD be the same unit as [heating](#heating-conditional)/[cooling](#cooling-conditional)'s `setpoint` property.

### temperature (required)

The temperature node supplies the measured room temperature. It MUST
conform to exactly one of
[`homie-sensor-temperature/1/0`](cap-sensors-numeric.md#homie-sensor-temperature10)
or
[`homie-input-temperature/1/0`](cap-inputs.md#numeric-inputs) -- the
device's choice: a device with its own built-in sensor publishes it as a
sensor (read-only `value`); a device that relies on an external or remote
probe publishes it as an input (settable `value`, or settable
`raw`/`raw-topic`).

Its `value` MUST be mirrored into `heating`/`cooling`'s `measured` property
as described in [Device logic](#device-logic). As a consequence,
`heating`/`cooling`'s `measured` property MUST be `settable: false`: with
`temperature` as the device's single entry point for the measured value,
the regulators have no need to accept writes of their own.

### heating (conditional)

This device-profile MUST implement at least one of `heating` or `cooling`.

If present, the heating node MUST conform to
[`homie-regulator-switch/1/0`](cap-regulator.md#homie-regulator-switch10)
and/or
[`homie-regulator-level/1/0`](cap-regulator.md#homie-regulator-level10) (a
node MAY implement one or both; see
[Implementing both outputs](cap-regulator.md#implementing-both-outputs)).

It MUST also conform to the following additional requirements:

- The `direction` property's value MUST be `reverse`.
- The `unit` attribute of the `setpoint` and `measured` properties MUST be `°C`.
- The `measured` property MUST be `settable: false`; its value comes from [temperature](#temperature-required) instead.
- See [Device logic](#device-logic) for the cross-node rules governing `heating`'s output and setpoint relative to `mode`, `cooling`, and `deadband`.

### cooling (conditional)

This device-profile MUST implement at least one of `heating` or `cooling`.

If present, the cooling node MUST conform to
[`homie-regulator-switch/1/0`](cap-regulator.md#homie-regulator-switch10)
and/or
[`homie-regulator-level/1/0`](cap-regulator.md#homie-regulator-level10) (a
node MAY implement one or both; see
[Implementing both outputs](cap-regulator.md#implementing-both-outputs)).

It MUST also conform to the following additional requirements:

- The `direction` property's value MUST be `direct`.
- The `unit` attribute of the `setpoint` and `measured` properties MUST be `°C`.
- The `measured` property MUST be `settable: false`; its value comes from [temperature](#temperature-required) instead.
- See [Device logic](#device-logic) for the cross-node rules governing `cooling`'s output and setpoint relative to `mode`, `heating`, and `deadband`.

### action (optional)

Once the `action` node is included, it MUST implement the action(s) for every node below that is present on the device:

node | action | description
-|-|-
heating (if present) | heating-step-up | maps to the `heating` node, implementing the `step-up` action of the `cap-regulator` capability.
heating (if present) | heating-step-down | maps to the `heating` node, implementing the `step-down` action of the `cap-regulator` capability.
cooling (if present) | cooling-step-up | maps to the `cooling` node, implementing the `step-up` action of the `cap-regulator` capability.
cooling (if present) | cooling-step-down | maps to the `cooling` node, implementing the `step-down` action of the `cap-regulator` capability.

`heating` and `cooling` can both independently implement `step-up`/`step-down`; the actions are renamed per-node here to avoid colliding with each other, the same way [`homie-light`'s action table](dev-light.md#action-optional) renames `temperature`'s steps to avoid colliding with `brightness`'s.

There is no action for `mode`.
