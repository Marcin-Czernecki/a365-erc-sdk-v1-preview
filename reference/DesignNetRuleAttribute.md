# DesignNetRuleAttribute

One setting of a net rule, such as `gap` = `6mil`.

| Field | Type | Description |
| --- | --- | --- |
| [`name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md#name) | `str` | Key identifying a setting within a rule, such as `gap` for a clearance rule. |
| [`value`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md#value) | `str \| None` | Configured setting as text, including any units, for example `6mil`. |

## Fields

### name

**Type:** `str`

Key identifying a setting within a rule, such as `gap` for a clearance rule.

Interpret the key in the context of the owning rule rather than as a net parameter.

### value

**Type:** `str | None`

Configured setting as text, including any units, for example `6mil`.

The value can be `None`. When comparing distances, convert both values to the
same unit rather than comparing the strings.
