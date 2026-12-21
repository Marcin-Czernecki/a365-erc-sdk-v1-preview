# DesignSchematicModel

The schematic portion of the design, containing components and nets for the requested variant selection.

| Field | Type | Description |
| --- | --- | --- |
| [`components`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md#components) | `tuple[`[`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)`, ...]` | The components included in this schematic model. |
| [`nets`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md#nets) | `tuple[`[`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)`, ...]` | The electrical nets connecting pins in this schematic model. |

## Fields

### components

**Type:** `tuple[`[`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)`, ...]`

The components included in this schematic model.

Components in this snapshot. Each component carries its pins and parameters.

### nets

**Type:** `tuple[`[`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)`, ...]`

The electrical nets connecting pins in this schematic model.

Electrical nets in this snapshot, including their pins and attached design rules.
