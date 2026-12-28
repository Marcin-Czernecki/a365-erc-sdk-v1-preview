# DesignNetRuleAttribute

One setting of a net rule, such as `gap` = `6mil`.

| Field | Type | Description |
| --- | --- | --- |
| [`name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md#name) | `str` | Key identifying a setting within a rule, such as `gap` for a clearance rule. |
| [`value`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md#value) | `str \| None` | Configured setting as text, including any units, such as `6mil`. |

## Fields

### name

**Type:** `str`

Key identifying a setting within a rule, such as `gap` for a clearance rule.

The meaning of the name depends on the rule.

### value

**Type:** `str | None`

Configured setting as text, including any units, such as `6mil`.

The value can be `None`. When comparing distances, convert both values to the
same unit. Do not compare the strings.
