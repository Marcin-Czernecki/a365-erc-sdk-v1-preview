# DesignBooleanHeuristic

A value inferred from schematic data, together with the confidence in that inference.

A Boolean inferred by the service, such as whether a net carries power.

Also importable as `BooleanHeuristic`.

| Field | Type | Description |
| --- | --- | --- |
| [`confidence`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignBooleanHeuristic.md#confidence) | `str` | Confidence in the inferred value, or UNKNOWN when unavailable. |
| [`value`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignBooleanHeuristic.md#value) | `bool \| None` | The inferred value, or null when it could not be determined. |

## Fields

### confidence

**Type:** `str`

Confidence in the inferred value, or UNKNOWN when unavailable. Known values: UNKNOWN, LOW, MEDIUM, HIGH. New values may be added; clients must tolerate unknown values.

The confidence label the service assigned to this inference.

### value

**Type:** `bool | None`

The inferred value, or null when it could not be determined.

False is a known result; None means the value could not be determined.
