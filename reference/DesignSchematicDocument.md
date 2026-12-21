# DesignSchematicDocument

Represents a schematic document in the design.

| Field | Type | Description |
| --- | --- | --- |
| [`document_id`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md#document_id) | `str` | The identifier of the schematic document. |
| [`file_name`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md#file_name) | `str` | The file name of the schematic document. |
| [`parent_documents`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md#parent_documents) | `tuple[`[`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)`, ...]` | The logical parent documents found in this design, in source order. |

## Fields

### document_id

**Type:** `str`

The identifier of the schematic document.

### file_name

**Type:** `str`

The file name of the schematic document.

### parent_documents

**Type:** `tuple[`[`DesignSchematicDocument`](https://marcin-czernecki.github.io/a365-erc-sdk-v1-preview/reference/DesignSchematicDocument.md)`, ...]`

The logical parent documents found in this design, in source order.
