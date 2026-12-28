# DesignSchematicModel

The components and nets of the base design or the selected variant.

| Field | Type | Description |
| --- | --- | --- |
| [`components`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md#components) | `tuple[`[`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)`, ...]` | Components in the base design or the selected variant, each with its own pins and parameters. |
| [`nets`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md#nets) | `tuple[`[`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)`, ...]` | Nets in the base design or the selected variant, each with its connected pins and attached rules. |

## Fields

### components

**Type:** `tuple[`[`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md)`, ...]`

Components in the base design or the selected variant, each with its own pins and parameters.

Start here for checks that run once per component, such as checking a required
parameter. Two components can refer to the same library item.

### nets

**Type:** `tuple[`[`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md)`, ...]`

Nets in the base design or the selected variant, each with its connected pins and attached rules.

Start here for checks that run once per net. Following `pin.net` from every
component instead can visit the same net many times.
