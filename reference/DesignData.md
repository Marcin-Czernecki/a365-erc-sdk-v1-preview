# DesignData

The data loaded for a design: its schematic model, sheets, variants and settings.

| Field | Type | Description |
| --- | --- | --- |
| [`schematic_model`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#schematic_model) | [`DesignSchematicModel`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md)` \| None` | Components and nets of the base design or the selected variant. |
| [`schematics`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#schematics) | `tuple[`[`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)`, ...] \| None` | Schematic sheets in the project, including their file names and links to parent sheets. |
| [`variants`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#variants) | `tuple[`[`DesignVariant`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariant.md)`, ...] \| None` | All assembly variants in the project, whichever one is loaded. |
| [`configuration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#configuration) | [`DesignConfiguration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md)` \| None` | Design settings for custom electrical checks, including how to report violations. |
| [`version`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#version) | `str \| None` | Version of the design data format, not of the SDK or the project. |

## Fields

### schematic_model

**Type:** [`DesignSchematicModel`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md)` | None`

Components and nets of the base design or the selected variant.

The base design is loaded by default. To load a variant, pass `variant_name` or
`variant_id` to [load_design_data](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/load_design_data.md). Check for `None` before
reading components or nets.

### schematics

**Type:** `tuple[`[`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)`, ...] | None`

Schematic sheets in the project, including their file names and links to parent sheets.

Use this collection to explore the sheet hierarchy. To locate a particular component,
follow its [document](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md#document) directly.

### variants

**Type:** `tuple[`[`DesignVariant`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariant.md)`, ...] | None`

All assembly variants in the project, whichever one is loaded.

Use each variant's [variations](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariant.md#variations) to compare individual
components with the base design. `None` means the list is unavailable.

### configuration

**Type:** [`DesignConfiguration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md)` | None`

Design settings for custom electrical checks, including how to report violations.

If available, inspect [custom_checks](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md#custom_checks) to see
the configured checks. These settings are not the results of a check run.

### version

**Type:** `str | None`

Version of the design data format, not of the SDK or the project.

It can be `None` when no version was recorded.
