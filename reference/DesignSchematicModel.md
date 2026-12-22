# DesignSchematicModel

The schematic portion of the design, containing components and nets for the requested variant selection.

| Field | Type | Description |
| --- | --- | --- |
| [`components`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md#components) | `tuple[`[`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)`, ...]` | Component placements in the selected design, each with its own pins and parameters. |
| [`nets`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md#nets) | `tuple[`[`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)`, ...]` | Electrical connections in the selected design, each with its connected pins and attached rules. |

## Fields

### components

**Type:** `tuple[`[`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)`, ...]`

Component placements in the selected design, each with its own pins and parameters.

Start here for checks that run once per component, such as checking a required
parameter. Two placements can refer to the same library item.

### nets

**Type:** `tuple[`[`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)`, ...]`

Electrical connections in the selected design, each with its connected pins and attached rules.

Start here for checks that run once per net. Following `pin.net` from every
component instead can visit the same net many times.
