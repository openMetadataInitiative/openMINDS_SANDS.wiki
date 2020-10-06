# OVERVIEW <a name="overview"></a>	

| SANDS/CORE | SANDS/ELEMENTS | SANDS/OPTIONS |
|:-----------|:---------------|:--------------|
| [anatomicalEntity.schema.json](#anatomicalEntity) | [coordinates.schema.json](#coordinates) | [axes.schema.json](#axes) |
| [annotation.schema.json](#annotation) | [electrode.schema.json](#electrode) | [indexingParameters.schema.json](#indexingParameters) |  
| [brainAtlas.schema.json](#brainAtlas) | [electrodeArray.schema.json](#electrodeArray) |  |
| [brainAtlasVersion.schema.json](#brainAtlasVersion) | [electrodeContact.schema.json](#electrodeContact) |  |
| [coordinateSpace.schema.json](#coordinateSpace) | [image.schema.json](#image) |  |
| [entityToEntity.schema.json](#entityToEntity) |  |  |
| [terminology.schema.json](#terminology) |  |  |
| [visualizationParameters.schema.json](#visualizationParameters) |  |  |

***

## SANDS/CORE

### $id: https\://schema.ebrains.eu/sands/core/anatomicalEntity.schema.json <a name="anatomicalEntity"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/AnatomicalEntity"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/anatomicalentity/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `nameOfLocation` | string (free text) | 1 - 1 |
| `parentStructure` | object (type: `https://schema.ebrains.eu/sands/AnatomicalEntity`) | 0 - 1 |
| `relatedOntology` | string (uri) | 0 - 1 |
| `source` | object (type: `https://schema.ebrains.eu/Terminology`) | 0 - 1 |

For more details have a look at the raw [anatomicalEntity.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/anatomicalEntity.schema.json).  
Back to [OVERVIEW](#overview).

### $id: https\://schema.ebrains.eu/sands/core/annotation.schema.json <a name="annotation"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/Annotation"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/annotation/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `alias` | string (free text) | 0 - 1 | 
| `criteria` | object (type: `https://schema.ebrains.eu/openminds/Protocol\|ProtocolExecution`) | 0 - 1 |
| `criteriaType` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |
| `inspiredBy` | object (type: `https://schema.ebrains.eu/sands/Image`) | 0 - n |
| `laterality` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 2 |
| `namingTerm` | object (type: `https://schema.ebrains.eu/sands/AnatomicalEntity`) | 1 - n |
| `relatedAtlasTerm` | object (type: `https://schema.ebrains.eu/sands/AnatomicalEntity`) | 0 - n |
| `visualizedIn` | object (type: `https://schema.ebrains.eu/sands/VisualizationParameters`) | 1 - 1 |

For more details have a look at the raw [annotation.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/annotation.schema.json).  
Back to [OVERVIEW](#overview).

### $id: https\://schema.ebrains.eu/sands/core/brainAtlas.schema.json <a name="brainAtlas"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/BrainAtlas"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/brainatlas/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `alias` | string (free text) | 1 - 1 |
| `description` | string (free text) | 1 - 1 |
| `fullName` | string (free text) | 1 - 1 |
| `hasVersions` | object (type: `https://schema.ebrains.eu/sands/BrainAtlasVersion`) | 1 - n | 
| `referenceProject` | object (type: `https://schema.ebrains.eu/openminds/Project\|https://schema.ebrains.eu/minds/Project`) | 0 - 1 |

For more details have a look at the raw [brainAtlas.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/brainAtlas.schema.json).  
Back to [OVERVIEW](#overview).

### $id: https\://schema.ebrains.eu/sands/core/brainAtlasVersion.schema.json <a name="brainAtlasVersion"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/BrainAtlasVersion"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/brainAtlasVersion/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `alias` | string (free text) | 1 - 1 |
| `alternativeVersionOf` | object (type: `https://schema.ebrains.eu/sands/BrainAtlasVersion`) | 0 - n | 
| `annotationSet` | object (type: `https://schema.ebrains.eu/sands/Annotation`) | 1 - n | 
| `coordinateSpace` | object (type: `https://schema.ebrains.eu/sands/CoordinateSpace`) | 1 - 1 |
| `fullName` | string (free text) | 1 - 1 |
| `newVersionOf` | object (type: `https://schema.ebrains.eu/sands/BrainAtlasVersion`) | 0 - n | 
| `referenceDataset` | object (type: `https://schema.ebrains.eu/openminds/DatasetVersion\|https://schema.ebrains.eu/minds/Dataset`) | 0 - 1 |
| `relatedOntology` | string (pattern: URI) | 0 - 1 |
| `releaseDate` | string (pattern: date) | 1 - 1 |
| `terminology` | object (type: `https://schema.ebrains.eu/sands/Terminology`) | 1 - 1 | 
| `versionIdentifier` | string (free text) | 1 - 1 |  
| `versionInnovation` | string (free text) | 1 - 1 |  

For more details have a look at the raw [brainAtlasVersion.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/brainAtlasVersion.schema.json).  
Back to [OVERVIEW](#overview).

### $id: https\://schema.ebrains.eu/sands/core/coordinateSpace.schema.json <a name="coordinateSpace"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/CoordinateSpace"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/coordinateSpace/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `alias` | string (free text) | 1 - 1 |
| `axes` | object (type: `https://schema.ebrains.eu/sands/Axes`) | 1 - 1 |
| `defaultImages` | object (type: `https://schema.ebrains.eu/sands/Image`) | 0 - n |
| `fullName` | string (free text) | 1 - 1 |
| `relatedOntology` | string (pattern: URI) | 0 - 1 |
| `releaseDate` | string (pattern: date) | 1 - 1 |
| `versionIdentifier` | string (free text) | 1 - 1 |

For more details have a look at the raw [coordinateSpace.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/coordinateSpace.schema.json).  
Back to [OVERVIEW](#overview).

### $id: https\://schema.ebrains.eu/sands/core/entityToEntity.schema.json <a name="entityToEntity"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/EntityToEntity"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/entityToEntity/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `anatomicalEntityObject` | object (type: `https://schema.ebrains.eu/sands/AnatomicalEntity`) | 1 - 1 |
| `anatomicalEntitySubject` | object (type: `https://schema.ebrains.eu/sands/AnatomicalEntity`) | 1 - 1 |
| `confidence` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |
| `relationType` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 | 
| `percentalOverlap` | integer (0-100) | 0 - 1 |

For more details have a look at the raw [entityToEntity.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/entityToEntity.schema.json).  
Back to [OVERVIEW](#overview).

### $id: https\://schema.ebrains.eu/sands/core/terminology.schema.json <a name="terminology"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/Terminology"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/terminology/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `alias` | string (free text) | 1 - 1 |
| `anatomicalEntities` | object (type: `https://schema.ebrains.eu/sands/AnatomicalEntity`) | 1 - n |
| `definedIn` | object (type: `https://schema.ebrains.eu/openminds/FileInstance \| https://schema.hbp/cscs/File`) | 0 - n |
| `fullName` | string (free text) | 1 - 1 |
| `relatedOntology` | string (URI) | 0 - 1 | 
| `releaseDate` | string (pattern: date) | 1 - 1 |
| `versionIdentifier` | string (free text) | 1 - 1 |
| `versionInnovation` | string (free text) | 1 - 1 |  

For more details have a look at the raw [terminology.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/terminology.schema.json).  
Back to [OVERVIEW](#overview).

### $id: https\://schema.ebrains.eu/sands/core/visualizationParameters.schema.json <a name="visualizationParameters"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/visualizationParameters"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/visualizationParameters/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `bestViewPoint` | object (type: `https://schema.ebrains.eu/sands/coordinate`) | 1 - 1 |
| `definedIn` | object (type: `https://schema.ebrains.eu/sands/Image`) | 1 - 1 |
| `displayColor` | array (3; integer (0-255)) | 0 - 1 |
| `internalFileIdentifier` | string (free text) | 1 - 1 |

For more details have a look at the raw [visualizationParameters.schema.json](https://raw.githubusercontent.com/HumanBrainProject/SANDS/master/v0.1/core/visualizationParameters.schema.json).  
Back to [OVERVIEW](#overview).

***

## SANDS/ELEMENTS

### $id: https\://schema.ebrains.eu/sands/core/annotationFile.schema.json <a name="annotationFile"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/AnnotationFile"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/annotationFile/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `annotationFile` | object (type: `https://schema.ebrains.eu/openminds/FileInstance`) | 1 - 1 |
| `internalFileIdentifier` | string (free text) | 1 -1 |

### $id: https\://schema.ebrains.eu/sands/core/coordinates.schema.json <a name="coordinate"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/Coordinates"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/coordinates/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `coordinates` | array (3; number) | 1 - 1 |
| `coordinateSpace` | object (type: `https://schema.ebrains.eu/sands/CoordinateSpace`) | 1 - 1 |

### $id: https\://schema.ebrains.eu/sands/core/electrode.schema.json <a name="electrode"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/Electrode"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/electrode/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `identifier` | string (free text) | 1 - 1 |
| `electrodeContacts` | object (type: `https://schema.ebrains.eu/sands/ElectrodeContact`) | 1 - n |

### $id: https\://schema.ebrains.eu/sands/core/electrodeArray.schema.json <a name="electrodeArray"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/ElectrodeArray"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/electrodeArray/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `identifier` | string (free text) | 1 - 1 |
| `electrodes` | object (type: `https://schema.ebrains.eu/sands/Electrode`) | 2 - n |

### $id: https\://schema.ebrains.eu/sands/core/electrodeContact.schema.json <a name="electrodeContact"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/ElectrodeContact"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/electrodeContact/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `identifier` | string (free text) | 1 - 1 |
| `coordinate` | object (type: `https://schema.ebrains.eu/sands/Coordinate`) | 1 - 1 |
| `definedIn` | object (type: `https://schema.ebrains.eu/openminds/FileInstance \| https://schema.hbp/cscs/File`) | 0 - n |
| `relatedRecordings` | object (type: `https://schema.ebrains.eu/openminds/FileInstance \| https://schema.hbp/cscs/File`) | 0 - n |
| `relatedStimulations` | object (type: `https://schema.ebrains.eu/openminds/FileInstance \| https://schema.hbp/cscs/File`) | 0 - n |

### $id: https\://schema.ebrains.eu/sands/core/image.schema.json <a name="image"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/Image"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/image/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `axes` | object (type: `https://schema.ebrains.eu/sands/Axes`) | 1 - 1 |
| `spacing` | object (type: `https://schema.ebrains.eu/sands/Spacing`) | 1 - 1 |
| `definedIn` | object (type: `https://schema.ebrains.eu/openminds/FileInstance`) | 0 - 1 |

Back to [OVERVIEW](#overview) 

***

## SANDS/OPTIONS

### $id: https\://schema.ebrains.eu/sands/core/axes.schema.json <a name="axes"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/Axes"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/axes/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `origin` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |
| `units` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |
| `directions` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |
| `anatomicalLables` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |
| `indexingParameters` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |

### $id: https\://schema.ebrains.eu/sands/core/indexingParameters.schema.json <a name="indexingParameters"></a>
| property | expects | count |
| :--- | :--- | :--- |
| `@type` | string (constant: `"https://schema.ebrains.eu/sands/IndexingParameters"`) | 1 - 1 |
| `@id` | string (pattern: `"sands/v0.1/core/indexingParameters/([A-Za-z0-9_-]+).json"`) | 1 - 1 |
| `units` | object (type: `https://schema.ebrains.eu/controlledterm`) | 1 - 1 |
| `axesMin` | array (3; number) | 1 - 1 |
| `axesMax` | array (3; number) | 1 - 1 |
| `steps` | array (3; number) | 1 - 1 |

Back to [OVERVIEW](#overview).