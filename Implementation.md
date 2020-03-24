We used [JSON-Schema](https://json-schema.org/) version 3.0.2 and [draft-07](http://json-schema.org/draft-07/schema) for implementing all versions of the SANDS metadata schemas. If you need more information on the used JSON-Schema syntax than what is stated below, please go to the official [JSON-Schema (draft-01) documentation](https://json-schema.org/understanding-json-schema/).

Each SANDS JSON-Schema is generally structured in the following way:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "https://schema.hbp.eu/<<schema-version>>/<<schema-category>>/<<schema-label>>.schema.json",
  "title": "<<schema-label>>",
  "description": "<<schema-description>>",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "@type",
    "@id",
    "<<property-label>>"
  ],
  "properties": {
    "@type": {
      "const": "https://schema.hbp.eu/<<schema-version>>/<<node-type>>",
      "description": "Metadata node type (schema)."
    },
    "@id": {
      "type": "string",
      "pattern": "<<schema-version>>/<<schema-category>>/<<schema-label>>/v1.0.0/([A-Za-z0-9_-]+).json",
      "description": "Metadata node identifier."
    },
    "<<property-label>>": {
      "type": "<<expected-entry-type>>",
      "description": "<<property-description>>"
    }
  }
}
```
The SANDS JSON-Schemas can be used to generate and validate corresponding JSON-LD metadata files which, if correctly organized in a hierarchical collection, can be automatically digested into the Knowledge Graph (KG) database by the HBP/EBRAINS curation team ([curation-support@ebrain.eu](curation-support@ebrain.eu)). How the structure of each JSON-LD SANDS metadata file and a valid SANDS metadata collection of such files look like is described under [Usage](https://github.com/HumanBrainProject/SANDS/wiki/Usage).
