# DesignNetRule

A design rule attached to a net, such as `Clearance`.

| Field | Type | Description |
| --- | --- | --- |
| [`attributes`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRule.md#attributes) | `tuple[`[`DesignNetRuleAttribute`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md)`, ...]` | Named settings that describe how the rule is configured. |
| [`name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRule.md#name) | `str` | Label identifying the rule attached to the net, such as `Clearance`. |

## Fields

### attributes

**Type:** `tuple[`[`DesignNetRuleAttribute`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md)`, ...]`

Named settings that describe how the rule is configured.

For example, a clearance rule might have an attribute named `gap` with the
value `6mil`. An empty tuple means no settings were supplied.

### name

**Type:** `str`

Label identifying the rule attached to the net, such as `Clearance`.

Use it to select a rule before interpreting its settings.
