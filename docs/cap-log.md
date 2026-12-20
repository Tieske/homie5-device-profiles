# Capability: Log

This capability description describes a device-level logging configuration node.

## Log introduction

The Homie convention defines a `$log` device attribute (`$log/[level]`, levels
`debug`/`info`/`warn`/`error`/`fatal`) but specifies no mechanism for
configuring it. This capability adds a controller-settable severity threshold
for a device's `$log` publishing.

### Examples

A Homie device with 1 node for logging configuration.

#### Example

Description:

```json
{
  "homie": "5.0",
  "name": "ESP sensor node",
  "version": 2,
  "nodes": {

    "log": {
      "$profile": ["homie-log/1/0"],
      "name": "Logging",
      "properties": {
        "level": {
          "settable": true,
          "retained": true,
          "datatype": "enum",
          "format": "debug,info,warn,error,fatal,off,parent"
        }
      }
    }

  }
}
```

Topics:

```
homie/5/esp-sensor/$state                   → "ready"
homie/5/esp-sensor/$description             → "{... the above json doc ...}"
homie/5/esp-sensor/log/$profile/homie-log/1 → "0"
homie/5/esp-sensor/log/level                → "info"
```

## homie-log/1/0

The profile name is: `homie-log/1/0`.

This capability MUST only be present on a device that implements the
convention's `$log` attribute. The node-id for this capability MUST be `log`.

### Required properties

#### level

The `level` property (required) is the property of type `enum` that sets the
minimum severity of messages the device publishes on its `$log` attribute.

attributes | value | remark
-|-|-
property-id | "`level`" |
settable | `true` |
retained | `true` |
type | "`enum`" |
format | "`debug,info,warn,error,fatal,off,parent`" | `parent` MUST NOT be present in the format if the device is a root device (has no `root` attribute).

Behaviour:

- A value of `debug`, `info`, `warn`, `error`, or `fatal` is a minimum-severity
  threshold: the device publishes `$log` messages at that severity and more
  severe, and suppresses less severe ones.
- A value of `off` suppresses all `$log` publishing. `off` MUST NOT itself
  appear as a `$log/[level]` topic value.
- A value of `parent` MUST NOT be used if the device is a root device. Where
  used, the device's effective threshold is its immediate parent's resolved
  `level` value, resolved recursively if the parent is itself set to
  `parent`. A device MUST NOT accept or report `parent` unless its parent
  device also implements `homie-log/1/0`. `parent` changes only the
  threshold used for the device's own `$log` publishing; it does not
  redirect messages to the parent device's `$log` topic.
- Root devices SHOULD default to `info` before any value has been set. Child
  devices SHOULD default to `parent`.
- A device that recovers its retained property values from the broker on
  reconnect recovers this value the same way as any other settable property.
  A device with persistent storage SHOULD also persist this value locally.

### Optional properties

none
