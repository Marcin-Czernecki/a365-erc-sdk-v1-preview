# DesignData

Represents the design data extracted from a design project.

| Field | Type | Description |
| --- | --- | --- |
| [`schematic_model`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#schematic_model) | [`DesignSchematicModel`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md)` \| None` | The schematic components and nets for the selected variant. |
| [`schematics`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#schematics) | `tuple[`[`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)`, ...] \| None` | The schematic documents contained in the design. |
| [`variants`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#variants) | `tuple[`[`DesignVariant`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariant.md)`, ...] \| None` | The project variants defined in the design. |
| [`configuration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#configuration) | [`DesignConfiguration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md)` \| None` | The configuration settings for the design. |
| [`version`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md#version) | `str \| None` | The schema version of the stored design data. |

## Fields

### schematic_model

**Type:** [`DesignSchematicModel`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md)` | None`

The schematic components and nets for the selected variant. If both selectors are omitted, null, or blank, returns the base design.

The components and nets in the loaded schematic snapshot.

### schematics

**Type:** `tuple[`[`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)`, ...] | None`

The schematic documents contained in the design.

### variants

**Type:** `tuple[`[`DesignVariant`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariant.md)`, ...] | None`

The project variants defined in the design.

### configuration

**Type:** [`DesignConfiguration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md)` | None`

The configuration settings for the design.

### version

**Type:** `str | None`

The schema version of the stored design data.
