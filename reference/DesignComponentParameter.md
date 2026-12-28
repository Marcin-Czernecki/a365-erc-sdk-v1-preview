# DesignComponentParameter

A named property of a component, such as `Voltage` = `16V`.

| Field | Type | Description |
| --- | --- | --- |
| [`name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponentParameter.md#name) | `str` | Key used to look up a component property, such as `Voltage` or `Tolerance`. |
| [`value`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponentParameter.md#value) | `str \| None` | Text stored for the property, including any units or symbols such as `16V` or `5%`. |

## Fields

### name

**Type:** `str`

Key used to look up a component property, such as `Voltage` or `Tolerance`.

The SDK [merges component and part parameters](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md#parameters)
ignoring case. Different names, such as `Voltage` and `Voltage Rating`, are still
separate keys.

### value

**Type:** `str | None`

Text stored for the property, including any units or symbols such as `16V` or `5%`.

A named parameter can have a missing or blank value. Use `(parameter.value or
"").strip()` when a check requires a value that is not blank.
