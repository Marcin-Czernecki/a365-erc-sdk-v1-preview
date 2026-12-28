# Getting started with custom ERC checks

Custom electrical rule checks (ERC) use Python scripts to validate Altium 365
project data and report violations against specific design objects.

## How a check runs

Each script must define `onExecute(context, input_parameters)`. Altium 365
calls it once per run. `context` provides access to Altium 365, and
`input_parameters` contains the run inputs, including the project ID.

1. Pass both arguments to [load_design_data](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/load_design_data.md) to load the design.
2. Apply your rule to the components, pins or nets in `project.schematic_model`.
3. For each violation, call [result.add_violation()](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/ValidationResult.md#add_violation) with a message and the affected object. Pass the object itself, not its ID or designator.
4. Return the [ValidationResult](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/ValidationResult.md), even if it is empty.

## Create and test a check

1. In your Altium 365 workspace, open **Admin > Customization > Electrical Rule Checks**.
2. Select **Add Check** and name the check **Required Voltage parameter**.
3. In the **Implementation** column for the new check, select **Select implementation > Script**.

![Electrical Rule Checks list with the Implementation menu open](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/assets/images/screenshot-1-d0209661ffc43610a04bd6932389bf14.png)

:::note
The editor opens with a default script. It always reports a violation on the
first component, so you can confirm that reporting works.
:::

### Test violation reporting

Replace the default script with the following Altium Python SDK v1 example.
It also prints the component count to the **Console**.

```python
from altium_api.v1 import ValidationResult, load_design_data


def onExecute(context, input_parameters):
    print("Fetching design data")
    project = load_design_data(context, input_parameters)
    model = project.schematic_model
    if model is None:
        raise RuntimeError("No schematic model is available for this project")

    result = ValidationResult()
    print(f"Components: {len(model.components)}")
    if model.components:
        result.add_violation("Test violation: first component", model.components[0])
    return result
```

Select **Save**, then **Test Run**. In **Script Run Parameters**, enter the
project ID (GUID) in the **Value** column next to **ProjectId**. Use a workspace
project with at least one schematic component. Select **Run**.

![Script Run Parameters dialog with a project ID entered](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/assets/images/screenshot-2-13f6034f65522d9dcb8397493bcd8d09.png)

### Verify the result

**Console** displays output from `print()`, along with progress messages from
the loader. In this example, `Components: 3` means that the base design
contains three components.

![Console tab showing the component count](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/assets/images/screenshot-3.png)

**Response** displays the script result. For a design with at least one
component, the `violations` entry contains `Test violation: first component`.

![Response tab showing the test violation](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/assets/images/screenshot-4.png)

If the component count is zero, the script returns an empty result. If the
schematic model is unavailable, the script raises an error.

## Work with design data

### Design data

`load_design_data` returns a [DesignData](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md) object, named
`project` in these examples. It lists the schematic sheets in `project.schematics` and
the design variants in `project.variants`. Project settings are available
in `project.configuration`.

For electrical checks, use `project.schematic_model` to access components,
pins and nets.

The script in [Test violation reporting](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/index.md#test-violation-reporting) assigns
`project.schematic_model` to `model`. To try one of the next three
examples, insert it in that script just above `result = ValidationResult()`, at
the same indentation level.

### Components, pins and nets

Start with `model.components` for a check that applies to each placement.
Follow `component.pins` and `pin.net` to identify the connections on each pin.

```python
for component in model.components:
    for pin in component.pins:
        if pin.net is not None:
            print(component.designator, pin.number, pin.net.name)
```

For a check that applies once per net, iterate over `model.nets` instead.
Several pins can refer to the same net.

### Parameters

Each [component parameter](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponentParameter.md) has a name
and a value. To confirm the parameter names used in a project, print them
for a specific component:

```python
for component in model.components:
    if component.designator == "U1":
        for parameter in component.parameters:
            print(parameter.name, parameter.value)
```

`Voltage` and `Voltage Rating` are distinct names. A parameter can also exist
without a value.

### Inferred classifications

`component.category` identifies a type of part, such as `LED`. `component.group`
identifies the broader family, such as `Diode`. Use `component.is_passive` to
check whether a component is classified as passive and `net.is_power` to
identify power connections.

Each classification provides a `value` and a `confidence` level. This example
lists only nets classified as power connections with `HIGH` confidence:

```python
for net in model.nets:
    power = net.is_power
    if power.value is True and power.confidence == "HIGH":
        print(net.name)
```

Nets omitted from this list are not necessarily signal nets. The classification
may be unavailable or the confidence may be lower than `HIGH`.

### Check a specific variant

By default, `project.schematic_model` contains the base design. To check a
specific assembly variant, pass its name as a keyword argument:

```python
project = load_design_data(context, input_parameters, variant_name="Production")
```

Use a variant name defined in the project. The selection affects the schematic
model, not the list of variants in `project.variants`.

## Write your own check

1. Select the objects the rule applies to and confirm that the script finds them.
2. Inspect the relevant properties in **Console** before writing the validation logic.
3. Define what counts as a violation, and report it on the affected object.
4. Test the rule with a known passing case and a known failing case.

### Check a required parameter

Replace the test script with the following rule. Set `TARGET` to the
designator of the component to check. The default is `U1`.

The rule looks for a parameter named `Voltage`, ignoring case. It checks that
the value is not blank, but does not check the number or units.

```python
from altium_api.v1 import ValidationResult, load_design_data

TARGET = "U1"


def has_voltage(component):
    return any(
        parameter.name.casefold() == "voltage" and (parameter.value or "").strip()
        for parameter in component.parameters
    )


def onExecute(context, input_parameters):
    project = load_design_data(context, input_parameters)
    model = project.schematic_model
    if model is None:
        raise RuntimeError("No schematic model is available for this project")

    result = ValidationResult()
    checked = 0
    for component in model.components:
        if component.designator != TARGET:
            continue
        checked += 1
        if not has_voltage(component):
            result.add_violation(f"{TARGET} requires a Voltage parameter", component)
    print(f"Components checked for {TARGET}: {checked}")
    return result
```

Save the script and select **Test Run** again. Use the same project ID.

### Interpret the result

Check the component count in **Console** before interpreting **Response**.
For `TARGET = "U1"`, the possible outcomes are:

* **No match:** `Components checked for U1: 0` means the rule did not evaluate any component. Verify the designator in `TARGET`.
* **Violation:** `U1 requires a Voltage parameter` means the parameter is missing, has no value or contains only whitespace.
* **Pass:** A positive component count and `"[]"` in `violations` indicate that every matching component has a nonblank value.

## Best practices

* Keep `onExecute` focused on loading data and returning the result. Put each rule in a separate function so it can be tested independently.
* Distinguish missing data from a passing check. If a rule requires a schematic model, report an error when the model is unavailable.
* Check inferred values explicitly. `False` means no. `None` means the result is unavailable. Choose a confidence level appropriate for the rule.
* Use `print()` for diagnostic output in **Console**. Use `add_violation()` for findings that belong in **Response**.
* Attach each finding to the most specific object available. For example, report a pin connection issue against the pin rather than the entire component.

## Next steps

* [Design Model](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/altium_api.md) explains how to select a variant, follow electrical connections and handle unavailable data.
* [Custom Validation](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/checks.md) describes which objects a check can report and how the runner groups violations.
* [SDK reference](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference.md) lists the functions, models and fields in `altium_api.v1`, including their types and examples.
