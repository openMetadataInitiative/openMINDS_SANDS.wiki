## SANDS/CORE

### $id: https\://schema.ebrains.eu/sands/core/anatomicalEntity.schema.json <a name="anatomicalEntity"></a>
| property          | expects                                             | is   | max # |
|:------------------|:----------------------------------------------------|:-----|:------|
| `laterality`      | `https\://schema.ebrains.eu/controlledterm`         | opt  | 2     |
| `nameOfLocation`  | free text (string)                                  | req  | 1     |
| `parentStructure` | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | opt  | 1     |
| `performedBy`     | `https\://schema.ebrains.eu/controlledterm`         | req  | 1     |
| `source`          | `https\://schema.ebrains.eu/controlledterm`         | req  | 1     |

**`laterality`** || optional || expects: `https\://schema.ebrains.eu/controlledterm` [max: 2]  
**`nameOfLocation`** || required || expects: free text (string) [max: 1]  
**`parentStructure`** || optional || expects: `https\://schema.ebrains.eu/sands/AnatomicalEntity` [max: 1]  
**`performedBy`** || required || expects: `https\://schema.ebrains.eu/controlledterm` [max: 1]  
**`source`** || required || expects: `https\://schema.ebrains.eu/controlledterm` (string) [max: 1]  

| property          | is   | expects                                              | max # |
|:------------------|:-----|:-----------------------------------------------------|:------|
| `laterality`      | opt  | `https\://schema.ebrains.eu/controlledterm`  | 2 |
| `nameOfLocation`  | req  | free text (string)                     | 1 |
| `parentStructure` | opt  | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | 1 |
| `performedBy`     | req  | `https\://schema.ebrains.eu/controlledterm`  | 1 |
| `source`          | req  | `https\://schema.ebrains.eu/controlledterm`  | 1 |


| property          | is   | expects                                              |
|:------------------|:-----|:-----------------------------------------------------|
| `laterality`      | opt  | `https\://schema.ebrains.eu/controlledterm` <sup>[max: 2]</sup> |
| `nameOfLocation`  | req  | free text (string) [max: 1]                          |
| `parentStructure` | opt  | `https\://schema.ebrains.eu/sands/AnatomicalEntity` [max: 1] |
| `performedBy`     | req  | `https\://schema.ebrains.eu/controlledterm` [max: 1] |
| `source`          | req  | `https\://schema.ebrains.eu/controlledterm` [max: 1] |

### $id: https\://schema.ebrains.eu/sands/core/annotation.schema.json <a name="annotation"></a>
| property                | expects                                                  | is   | max # |
|:------------------------|:---------------------------------------------------------|:-----|:------|
| `performedBy`           | `https\://schema.ebrains.eu/controlledterm`              | req  | 1     |
| `anatomicalEntity`      | `https\://schema.ebrains.eu/sands/AnatomicalEntity`      | req  | 1     |
| `criteriaType`          | `https\://schema.ebrains.eu/controlledterm`              | req  | 1     |
| `inspiredBy`            | `https\://schema.ebrains.eu/openminds/FileInstance`      | req  | 1     |
| `annotationFile`        | `https\://schema.ebrains.eu/sands/AnnotationFile`        | req  | 1     |
| `criteria`              | `https\://schema.ebrains.eu/openminds/ProtocolExecution` | req  | 1     |
| `nativeCoordinateSpace` | `https\://schema.ebrains.eu/sands/CoordinateSpace`       | req  | 1     |
| `navigationRules`       | `https\://schema.ebrains.eu/sands/NavigationRules`       | req  | 1     |

### $id: https\://schema.ebrains.eu/sands/core/annotationToEntity.schema.json <a name="annotationToEntity"></a>

### $id: https\://schema.ebrains.eu/sands/core/brainatlas.schema.json <a name="brainAtlas"></a>

### $id: https\://schema.ebrains.eu/sands/core/coordinateSpace.schema.json <a name="coordinateSpace"></a>

### $id: https\://schema.ebrains.eu/sands/core/entityToEntity.schema.json <a name="entityToEntity"></a>

### $id: https\://schema.ebrains.eu/sands/core/terminology.schema.json <a name="terminology"></a>

***

## SANDS/ELEMENTS

### $id: https\://schema.ebrains.eu/sands/elements/annotationFile.schema.json <a name="annotationFile"></a>

### $id: https\://schema.ebrains.eu/sands/elements/coordinates.schema.json <a name="coordinates"></a>

### $id: https\://schema.ebrains.eu/sands/elements/image.schema.json <a name="image"></a>

***

## SANDS/OPTIONS

### $id: https\://schema.ebrains.eu/sands/options/axes.schema.json <a name="axes"></a>

### $id: https\://schema.ebrains.eu/sands/options/indexingParameters.schema.json <a name="indexingParameters"></a>