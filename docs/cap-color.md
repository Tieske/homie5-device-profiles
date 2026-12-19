# Capability: Color

This capability description describes a color-only actor: hue and saturation, with brightness deliberately excluded.

## Color introduction

A color actor represents the hue and saturation of a light, independent of its brightness. The Homie Convention's `color` datatype supports three formats -- `rgb`, `hsv`, and `xyz` -- but only `xyz` is brightness-free by construction; `rgb` and `hsv` payloads both encode brightness alongside color (the Convention's own notes on the `color` type say as much, and suggest normalizing `rgb` to extract color-only information from it).

To keep this capability unambiguous regardless of which format is used, every value accepted or published through it is normalized to a fixed, maximum brightness, so only hue/saturation ever varies. See [Brightness exclusion](#brightness-exclusion) below for the exact rules.

### Examples

A Homie device with 1 node as a color control.

#### Minimal example

Description:

```json
{
  "homie": "5.0",
  "name": "RGB strip",
  "version": 3,
  "nodes": {

    "color": {
      "$profile": ["homie-color/1/0"],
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
homie/5/rgb-strip/$state                       → "ready"
homie/5/rgb-strip/$description                 → "{... the above json doc ...}"
homie/5/rgb-strip/color/$profile/homie-color/1 → "0"
homie/5/rgb-strip/color/value                  → "rgb,255,0,128"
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
format | | the standard `format` for colors. It MUST include `rgb`, other color formats (`hsv`, `xyz`) MAY be specified in addition.


### Optional properties

none

### Brightness exclusion

This capability's `value` property MUST only ever encode hue/saturation, never brightness. Regardless of which format a `set` command uses, the following normalization MUST be applied before the resulting value is (re-)published:

- **`rgb`**: rescale all three channels so the largest of the three equals `255`
  (`r' = 255 * r / max(r,g,b)`, and likewise for `g'`/`b'`).
- **`hsv`**: force the `v` (value/brightness) channel to `100`, regardless of what was sent.
- **`xyz`**: pass through unchanged -- it already encodes color only.

A device MAY support publishing `value` in more than one format (per the `format` attribute above); whichever format(s) it uses, the published value MUST reflect the same, already-normalized hue/saturation. A controller reading `value` in any supported format can therefore rely on it never encoding anything other than hue/saturation.

**Note**: this capability has no brightness property of its own, and no interaction with one. A device profile that wants to pair color control with a brightness control adds a separate brightness node of its own -- see [`dev-light`](dev-light.md#color-optional) for an example.

## Emulating temperature with color

A device that implements the `color` node but not the `temperature` node MAY still support a white-temperature setpoint, by converting a Kelvin value into an equivalent RGB color before it reaches the `color` node's `value` property -- whether that conversion is done by the device itself, or by a controller/app before it sends the `set` command. This section defines that conversion so the result stays consistent across implementations.

This uses Tanner Helland's blackbody-radiation approximation. It is not colorimetrically exact, but it is the de-facto standard for this purpose across lighting software (e.g. Home Assistant, f.lux), which matters more here than precision.

**Supported range**: 2000 K - 6500 K (warm white to daylight). Values outside this range MAY be clamped to the nearest bound before conversion.

**Conversion**: given a Kelvin value `K`, compute each channel directly in Homie's `rgb` range of `0-255`:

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
- MUST NOT advertise a `temperature` node if the device has no dedicated white-temperature hardware; emulation is an internal mapping, not a substitute for the capability itself.
- SHOULD apply the resulting color at the same brightness as before the change, consistent with [Brightness exclusion](#brightness-exclusion) above.
