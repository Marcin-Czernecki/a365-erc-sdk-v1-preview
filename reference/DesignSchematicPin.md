# DesignSchematicPin

A pin of a component, with its electrical type and the net it connects to.

| Field | Type | Description |
| --- | --- | --- |
| [`pin_id`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#pin_id) | `str` | Identifier for the pin in the design data, distinct from its label and package number. |
| [`number`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#number) | `str \| None` | Package pin identifier, which can contain letters as well as digits. |
| [`name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#name) | `str \| None` | Schematic label describing the pin's role, such as `VIN`, `RESET` or `GND`. |
| [`full_name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#full_name) | `str \| None` | Qualified pin label that typically combines the component designator and pin number. |
| [`description`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#description) | `str \| None` | Additional text explaining the pin's purpose, such as `Active-low reset input`. |
| [`electrical_type`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#electrical_type) | `str \| None` | Electrical classification assigned to the pin in the schematic, such as `eElectricInput`. |
| [`component`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#component) | [`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)` \| None` | Component that owns this pin, or `None` if the SDK can't find it. |
| [`net`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#net) | [`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)` \| None` | Electrical connection shared with other pins, or `None` if no net can be resolved. |
| [`parameters`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#parameters) | `tuple[`[`DesignPinParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignPinParameter.md)`, ...]` | Named properties attached to this pin rather than to the component as a whole. |
| [`designator`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#designator) | `str \| None` | Designator of the component that owns the pin, such as `U2`. |
| [`direction`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#direction) | `str \| None` | Short label derived from the pin's electrical type, such as `In`, `Out` or `BiDir`. |
| [`document`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#document) | [`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md) | Schematic sheet on which the pin appears. |
| [`functions`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#functions) | `tuple[str, ...] \| None` | Named functions defined for this pin, which can have more than one role. |
| [`is_no_connect`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#is_no_connect) | `bool \| None` | Indicates whether the designer explicitly marked the pin as intentionally unconnected. |
| [`propagation_delay`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#propagation_delay) | `float \| None` | Signal delay of this pin in seconds, not the total delay along the connected net. |

## Fields

### pin_id

**Type:** `str`

Identifier for the pin in the design data, distinct from its label and package number.

When [reporting a violation](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/ValidationResult.md#add_violation), pass the pin
object itself, not this ID.

### number

**Type:** `str | None`

Package pin identifier, which can contain letters as well as digits.

Examples include `14`, `A1` and `K`. Compare it as text rather than converting it to an integer.

### name

**Type:** `str | None`

Schematic label describing the pin's role, such as `VIN`, `RESET` or `GND`.

Several pins on one component can share a name. Use [number](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#number) to
distinguish separate package connections.

### full_name

**Type:** `str | None`

Qualified pin label that typically combines the component designator and pin number.

For example, pin `3` of `U2` may have the name `VIN` and the full name `U2-3`.
Read [designator](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#designator) and [number](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#number) directly rather than parsing this label.

### description

**Type:** `str | None`

Additional text explaining the pin's purpose, such as `Active-low reset input`.

This text can be blank or `None`. For electrical checks, use the structured
[electrical_type](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#electrical_type) rather than matching words in the description.

### electrical_type

**Type:** `str | None`

Electrical classification assigned to the pin in the schematic, such as `eElectricInput`.

This describes the pin, not whether the owning component is passive. See
[Understand pin properties](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/altium_api.md#understand-pin-properties)
for examples of the corresponding direction labels.

### component

**Type:** [`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)` | None`

Component that owns this pin, or `None` if the SDK can't find it.

When iterating over `net.pins`, follow `pin.component` to inspect the connected
component's category or parameters.

### net

**Type:** [`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)` | None`

Electrical connection shared with other pins, or `None` if no net can be resolved.

On a loaded design this is the same object as the corresponding entry in
`project.schematic_model.nets`. A missing reference alone does not establish
that the pin was [intentionally left open](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#is_no_connect).

### parameters

**Type:** `tuple[`[`DesignPinParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignPinParameter.md)`, ...]`

Named properties attached to this pin rather than to the component as a whole.

For example, a library can assign a `Role` parameter to one pin. An empty
tuple means there are no pin parameters to inspect.

### designator

**Type:** `str | None`

Designator of the component that owns the pin, such as `U2`.

For a pin labeled `U2-3`, the designator is typically `U2`, not `3`. This is the physical designator if there is one, and the logical designator otherwise.

### direction

**Type:** `str | None`

Short label derived from the pin's electrical type, such as `In`, `Out` or `BiDir`.

Labels such as `Pwr` and `Passive` describe electrical roles rather than a
direction of signal flow. A missing label is not equivalent to `Passive`.

### document

**Type:** [`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)

Schematic sheet on which the pin appears.

Use `pin.document.file_name` to identify the sheet even when the owning
[component](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#component) cannot be resolved.

### functions

**Type:** `tuple[str, ...] | None`

Named functions defined for this pin, which can have more than one role.

For example, a programmable pin might list `UART_TX` and `GPIO`. These labels
are separate from the pin's electrical type and do not tell you which function
is active. Use `"GPIO" in (pin.functions or ())` to test for a listed function.

### is_no_connect

**Type:** `bool | None`

Indicates whether the designer explicitly marked the pin as intentionally unconnected.

`True` indicates an explicit mark, `False` indicates no mark, and `None` means
the source did not supply this information. Check [net](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#net) separately for connectivity.

### propagation_delay

**Type:** `float | None`

Signal delay of this pin in seconds, not the total delay along the connected net.

For example, a delay of 25 ps is `2.5e-11`. If no delay is set in the schematic, the
value is usually `0`. It can also be `None`, so check it before using it in a calculation:

```python
if pin.propagation_delay is not None:
    print(f"{pin.propagation_delay * 1e12:.1f} ps")
```
