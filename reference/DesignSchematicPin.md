# DesignSchematicPin

Represents a pin on a component or part.

| Field | Type | Description |
| --- | --- | --- |
| [`pin_id`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#pin_id) | `str` | The unique identifier of the pin. |
| [`number`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#number) | `str \| None` | The number of the pin. |
| [`name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#name) | `str \| None` | The name of the pin. |
| [`full_name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#full_name) | `str \| None` | The full name of the pin. |
| [`description`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#description) | `str \| None` | The description of the pin. |
| [`electrical_type`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#electrical_type) | `str \| None` | The electrical type of the pin. |
| [`component`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#component) | [`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)` \| None` | The component that owns this pin in this schematic model, or null when unresolved. |
| [`net`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#net) | [`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)` \| None` | The connected net in this schematic model, or null when unresolved. |
| [`parameters`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#parameters) | `tuple[`[`DesignPinParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignPinParameter.md)`, ...]` | The parameters associated with this pin. |
| [`designator`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#designator) | `str \| None` | The owning component's physical designator, falling back to its logical designator. |
| [`direction`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#direction) | `str \| None` | The semantic direction derived from the pin's electrical type. |
| [`document`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#document) | [`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md) | The schematic document that contains this pin. |
| [`functions`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#functions) | `tuple[str, ...] \| None` | The electrical type of the pin. |
| [`is_no_connect`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#is_no_connect) | `bool \| None` | Whether the pin is explicitly unconnected, or null when the source does not provide this information. |
| [`propagation_delay`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md#propagation_delay) | `float \| None` | The propagation delay of the pin. |

## Fields

### pin_id

**Type:** `str`

The unique identifier of the pin.

### number

**Type:** `str | None`

The number of the pin.

### name

**Type:** `str | None`

The name of the pin.

### full_name

**Type:** `str | None`

The full name of the pin.

### description

**Type:** `str | None`

The description of the pin.

### electrical_type

**Type:** `str | None`

The electrical type of the pin.

### component

**Type:** [`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)` | None`

The component that owns this pin in this schematic model, or null when unresolved.

### net

**Type:** [`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)` | None`

The connected net in this schematic model, or null when unresolved.

### parameters

**Type:** `tuple[`[`DesignPinParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignPinParameter.md)`, ...]`

The parameters associated with this pin.

### designator

**Type:** `str | None`

The owning component's physical designator, falling back to its logical designator.

### direction

**Type:** `str | None`

The semantic direction derived from the pin's electrical type.

### document

**Type:** [`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)

The schematic document that contains this pin.

### functions

**Type:** `tuple[str, ...] | None`

The electrical type of the pin.

### is_no_connect

**Type:** `bool | None`

Whether the pin is explicitly unconnected, or null when the source does not provide this information.

### propagation_delay

**Type:** `float | None`

The propagation delay of the pin.
