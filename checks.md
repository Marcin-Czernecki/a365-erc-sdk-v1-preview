# Custom Validation

Use `ValidationResult` to report the problems your check finds. Create one result
per run, add a violation for each problem, and return the result from `onExecute`.

```python
from altium_api.v1 import ValidationResult, load_design_data


def onExecute(context, input_parameters):
    project = load_design_data(context, input_parameters)
    model = project.schematic_model
    if model is None:
        raise RuntimeError("No schematic model is available for this project")

    result = ValidationResult()
    for component in model.components:
        if not (component.designator or "").strip():
            result.add_violation("Component has no designator", component)
    return result
```

If the check finds no problems, return the empty result. If the check can't run,
raise an error. Otherwise, it looks as if the design passed.

## Report a violation

Call `add_violation()` with a message and the object that has the problem:

```python
result.add_violation("Component has no designator", component)
```

The object can be a component, pin, net or variant. Pass the object itself, not
its ID. Any other type raises `TypeError`.

## What the result contains

Altium 365 converts the returned result to JSON. Violations on the same schematic
sheet with the same message are grouped together. If there are no violations, the
list is empty (`[]`).

A component or pin violation also includes the variant ID and name in these cases:

* You loaded a specific variant.
* The component is the fitted part from a variation, or the pin belongs to one.

For method details, see [ValidationResult](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/ValidationResult.md).
