# Reference

Import everything on this page from `altium_api.v1`. The models are also available from `altium_api.v1.models`. Models are read-only.

## Functions

| Name | Description |
| --- | --- |
| [`load_design_data`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/load_design_data.md) | Loads a design and returns its data. |

## Models

| Name | Description |
| --- | --- |
| [`DesignData`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md) | The data loaded for a design: its schematic model, sheets, variants and settings. |
| [`DesignSchematicModel`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md) | The components and nets of the base design or the selected variant. |
| [`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md) | A component in the schematic, with its properties, parameters and pins. |
| [`DesignComponentParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponentParameter.md) | A named property of a component, such as `Voltage` = `16V`. |
| [`DesignSchematicPin`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md) | A pin of a component, with its electrical type and the net it connects to. |
| [`DesignPinParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignPinParameter.md) | A named property of a pin, such as `Role` = `Supply`. |
| [`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md) | An electrical connection between pins. |
| [`DesignSchematicNetParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNetParameter.md) | A named property of a net, such as `Impedance` = `50 Ohm`. |
| [`DesignDifferentialPair`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignDifferentialPair.md) | The positive and negative nets that carry a differential signal. |
| [`DesignNetRule`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRule.md) | A design rule attached to a net, such as `Clearance`. |
| [`DesignNetRuleAttribute`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md) | One setting of a net rule, such as `gap` = `6mil`. |
| [`DesignVariant`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariant.md) | An assembly variant of the project, such as `Prototype` or `Production`. |
| [`DesignVariation`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariation.md) | One difference between a variant and the base design, such as a component that is not fitted. |
| [`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md) | A schematic sheet in the project. |
| [`DesignConfiguration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md) | The custom checks configured for a design. |
| [`DesignCustomCheckConfigurationItem`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignCustomCheckConfigurationItem.md) | A custom check and how its violations are reported. |
| [`DesignStringHeuristic`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignStringHeuristic.md) | A label that Altium 365 inferred, such as a component category, and its confidence. |
| [`DesignBooleanHeuristic`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignBooleanHeuristic.md) | A yes-or-no answer that Altium 365 inferred, such as whether a net carries power, and its confidence. |

## Classes

| Name | Description |
| --- | --- |
| [`ValidationResult`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/ValidationResult.md) | Collects the violations a check finds. |
