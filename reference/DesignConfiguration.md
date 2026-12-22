# DesignConfiguration

Represents the configuration settings for a design.

| Field | Type | Description |
| --- | --- | --- |
| [`custom_checks`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md#custom_checks) | `tuple[`[`DesignCustomCheckConfigurationItem`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignCustomCheckConfigurationItem.md)`, ...]` | Custom electrical checks configured for the design and their reporting levels. |

## Fields

### custom_checks

**Type:** `tuple[`[`DesignCustomCheckConfigurationItem`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignCustomCheckConfigurationItem.md)`, ...]`

Custom electrical checks configured for the design and their reporting levels.

Use each entry's [error_report_level](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignCustomCheckConfigurationItem.md#error_report_level)
to see how a finding would be reported. An empty tuple means no entries are
listed; it does not mean the design passed validation.
