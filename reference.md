# Reference

Everything below is importable from `altium_api.v1`. Model classes are also available through `altium_api.v1.models`. Model instances are frozen, and their collections are tuples.

## Functions

| Name | Description |
| --- | --- |
| [`load_design_data`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/load_design_data.md) | Loads the design or upload named in the runner inputs and returns its design data snapshot. |

## Models

| Name | Description |
| --- | --- |
| [`DesignData`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignData.md) | Represents the design data extracted from a design project. |
| [`DesignSchematicModel`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicModel.md) | The schematic portion of the design, containing components and nets for the requested variant selection. |
| [`DesignComponent`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponent.md) | Represents a component in the design. |
| [`DesignComponentParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignComponentParameter.md) | Represents a parameter associated with a component. |
| [`DesignSchematicPin`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicPin.md) | Represents a pin on a component or part. |
| [`DesignPinParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignPinParameter.md) | Represents a parameter associated with a pin. |
| [`DesignSchematicNet`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNet.md) | Represents a net (electrical connection) in the design. |
| [`DesignSchematicNetParameter`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicNetParameter.md) | Represents a parameter associated with a net. |
| [`DesignDifferentialPair`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignDifferentialPair.md) | Represents a differential pair and its associated positive and negative nets. |
| [`DesignNetRule`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRule.md) | Represents a rule associated with a net. |
| [`DesignNetRuleAttribute`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignNetRuleAttribute.md) | Represents an attribute associated with a rule. |
| [`DesignVariant`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariant.md) | Represents a project variant in the design. |
| [`DesignVariation`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignVariation.md) | Represents a variation applied to a component within a project variant. |
| [`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md) | Represents a schematic document in the design. |
| [`DesignConfiguration`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignConfiguration.md) | Represents the configuration settings for a design. |
| [`DesignCustomCheckConfigurationItem`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignCustomCheckConfigurationItem.md) | Represents a custom check configuration item in the design. |
| [`DesignStringHeuristic`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignStringHeuristic.md) | A value inferred from schematic data, together with the confidence in that inference. |
| [`DesignBooleanHeuristic`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignBooleanHeuristic.md) | A value inferred from schematic data, together with the confidence in that inference. |

## Classes

| Name | Description |
| --- | --- |
| [`ValidationResult`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/ValidationResult.md) | Collects the violations a check finds and converts them to the runner response. |
