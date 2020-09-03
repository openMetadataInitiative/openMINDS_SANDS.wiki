## SANDS/CORE

### $id: https\://schema.ebrains.eu/sands/core/anatomicalEntity.schema.json <a name="anatomicalEntity"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `laterality` | opt | `https\://schema.ebrains.eu/controlledterm` | 2 |
| `nameOfLocation` | req | string (free text) | 1 |
| `parentStructure` | opt | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | 1 |
| `performedBy` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `source` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |

### $id: https\://schema.ebrains.eu/sands/core/annotation.schema.json <a name="annotation"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `anatomicalEntity` | req | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | N? |
| `annotationFile` | req | `https\://schema.ebrains.eu/sands/AnnotationFile` | N |
| `criteria` | req | `https\://schema.ebrains.eu/openminds/Protocol` | 1 |
| `criteriaType` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `inspiredBy` | req | `https\://schema.ebrains.eu/openminds/FileInstance` | N |
| `navigationRules` | req | `https\://schema.ebrains.eu/sands/NavigationRules` | N |
| `nativeCoordinateSpace` | req | `https\://schema.ebrains.eu/sands/CoordinateSpace` | 1 |
| `performedBy` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |

### $id: https\://schema.ebrains.eu/sands/core/annotationToEntity.schema.json <a name="annotationToEntity"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `anatomicalEntity` | req | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | 1 |
| `annotation` | req | `https\://schema.ebrains.eu/sands/Annotation` | 1 |
| `performedBy` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `verifiable` | req | boolean | 1 |

### $id: https\://schema.ebrains.eu/sands/core/brainatlas.schema.json <a name="brainAtlas"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `alias` | req | string (free text) | 1 |
| `annotationSet` | req | `https\://schema.ebrains.eu/sands/Annotation` | N |
| `coordinateSpace` | req | `https\://schema.ebrains.eu/sands/CoordinateSpace` | 1 |
| `fullName` | req | string (free text) | 1 |
| `referenceDataset` | opt | `https\://schema.ebrains.eu/openminds/DatasetVersion` | 1 |
| `relatedOntology` | opt | string (IRI) | 1 |
| `releaseDate` | req | string (date) | 1 |
| `supportedByEBRAINS` | req | boolean | 1 |
| `terminology` | req | `https\://schema.ebrains.eu/sands/Terminology` | N |
| `version` | req | string (free text) | 1 |

### $id: https\://schema.ebrains.eu/sands/core/coordinateSpace.schema.json <a name="coordinateSpace"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `alias` | req | string (free text) | 1 |
| `axes` | req | `https\://schema.ebrains.eu/sands/Axes` | 1 |
| `defaultImages` | opt | `https\://schema.ebrains.eu/openminds/FileInstance` | N |
| `fullName` | req | string (free text) | 1 |
| `relatedOntology` | opt | string (IRI) | 1 |
| `releaseDate` | req | string (date) | 1 |
| `supportedByEBRAINS` | req | boolean | 1 |
| `version` | req | string (free text) | 1 |

### $id: https\://schema.ebrains.eu/sands/core/entityToEntity.schema.json <a name="entityToEntity"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `anatomicalEntityObject` | req | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | 1 |
| `anatomicalEntitySubject` | req | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | 1 |
| `confidence` | req | number | 1 |
| `performedBy` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `relationType` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |

### $id: https\://schema.ebrains.eu/sands/core/terminology.schema.json <a name="terminology"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `alias` | req | string (free text) | 1 |
| `anatomicalDefinitions` | req | `https\://schema.ebrains.eu/sands/AnatomicalDefinition` | N |
| `definedIn` | req | `https\://schema.ebrains.eu/openminds/FileInstance` | N |
| `fullName` | req | string (free text) | 1 |
| `relatedOntology` | opt | string (IRI) | 1 |
| `releaseDate` | req | string (date) | 1 |
| `supportedByEBRAINS` | req | boolean | 1 |
| `version` | req | string (free text) | 1 |

***

## SANDS/ELEMENTS

### $id: https\://schema.ebrains.eu/sands/elements/annotationFile.schema.json <a name="annotationFile"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `annotationFile` | req | `https\://schema.ebrains.eu/openminds/FileInstance` | 1 |
| `internalFileIdentifier` | req | string (free text) | 1 |
* feedback LZ:
  * rename property or schema `annotationFile`

### $id: https\://schema.ebrains.eu/sands/elements/coordinates.schema.json <a name="coordinates"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `coordinates` | req | array (3; number) | 1 |
| `coordinateSpace` | req | `https\://schema.ebrains.eu/sands/CoordinateSpace` | 1 |
* feedback LZ:
  * add a `definedIn` ?

### $id: https\://schema.ebrains.eu/sands/elements/image.schema.json <a name="image"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `axes` | req | `https\://schema.ebrains.eu/sands/Axes` | 1 |
| `spacing` | req | `https\://schema.ebrains.eu/sands/Spacing` | 1 |
| `definedIn` | opt | `https\://schema.ebrains.eu/openminds/FileInstance` | 1 |
* feedback LZ:
  * what is in `spacing` ? not defined yet

***

## SANDS/OPTIONS

### $id: https\://schema.ebrains.eu/sands/options/axes.schema.json <a name="axes"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `origin` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `units` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `directions` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `anatomicalLables` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `indexingParameters` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
* feedback LZ:
  * `origin` and `directions` should be an array of numbers no?
  * if `anatomicalLables` is the semantic version of `directions` do we also need one for `origin`?

### $id: https\://schema.ebrains.eu/sands/options/indexingParameters.schema.json <a name="indexingParameters"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `units` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `axesMin` | req | array (3, number) | 1 |
| `axesMax` | req | array (3, number) | 1 |
| `steps` | req | array (3, number) | 1 |