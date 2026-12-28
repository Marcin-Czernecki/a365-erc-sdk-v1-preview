# load_design_data

Loads the design or upload named in the runner inputs and returns its design data snapshot. See [Load design data](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/altium_api.md#load-design-data) for the accepted inputs and variant selection.

```python
def load_design_data(
    context: ExecutionContext,
    input_parameters: dict,
    *,
    variant_name: str | None = None,
    variant_id: str | None = None,
) -> DesignData
```

## Parameters

| Name | Type | Description |
| --- | --- | --- |
| `context` | `ExecutionContext` | The execution context the runner passes to `onExecute`. |
| `input_parameters` | `dict` | The input dictionary the runner passes to `onExecute`, or your own. It must contain `project_id` or `upload_id`. If it contains both, the upload is loaded. To load a specific project revision, add `project_revision_id`. `design_id` is another name for `project_id` and is used if both are present. Keys can also be in camelCase or PascalCase, such as `projectId` or `ProjectId`. |
| `variant_name` | `str \| None` | The name of the variant to load. Omit both selectors, or leave them blank, for the base design. |
| `variant_id` | `str \| None` | The ID of the variant to load. |

## Returns

[`DesignData`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md): The loaded snapshot.
