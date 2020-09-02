## SANDS/CORE

### $id: https\://schema.ebrains.eu/sands/core/anatomicalEntity.schema.json <a name="anatomicalEntity"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `laterality` | opt | `https\://schema.ebrains.eu/controlledterm` | 2 |
| `nameOfLocation` | req | string (free text) | 1 |
| `parentStructure` | opt | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | 1 |
| `performedBy` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `source` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
* Feedback LZ: 
  * delete `performedBy`
  * make `source` optional and change **expects** to `https\://schema.ebrains.eu/sands/brainAtlas`
  * note: `parentStructure` has to have the same source (would be required if this is mirrors the terminology of an atlas)
  * I think source should be either linked to `brainAtlas` or `terminology`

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
* feedback LZ:
  * delete `performedBy`
  * discuss linkage between `annotation` and `anatomicalEntity`
    * should be `annotation` -> `annotationToEntity` -> `anatomicalEntity`
    * why? because in principle there are three cases:
      * atlas annotation is linked to its anatomical entity / terminology term used in that atlas
      * user-defined annotation is linked to an anatomical entity of a defined atlas
      * user-defined annotation is linked to a user-defined anatomical entity
    * But do we need a full `annotationToEntity` schema or could this be defined in specific links? e.g.:
      * definingTerm: link between user-defined annotation and user-defined entity OR atlas annotation and atlas entity
      * relatedAtlasTerm: link between user-defined annotation and atlas entity
  * `criteria` and and `criteriaType` should be grouped? e.g.,:
      * criteria-schema with properties: criteriaType, protocol(execution)??
  * delete `nativeCoordinateSpace` (or explain why this is needed)
    * comes back to: is an annotation always connected to at least one annotationFile?      

### $id: https\://schema.ebrains.eu/sands/core/annotationToEntity.schema.json <a name="annotationToEntity"></a>
| property | is | expects | max # |
| :--- | :--- | :--- | :--- |
| `anatomicalEntity` | req | `https\://schema.ebrains.eu/sands/AnatomicalEntity` | 1 |
| `annotation` | req | `https\://schema.ebrains.eu/sands/Annotation` | 1 |
| `performedBy` | req | `https\://schema.ebrains.eu/controlledterm` | 1 |
| `verifiable` | req | boolean | 1 |
* feedback LZ:
  * the `verifiable` property only makes sense to me between user-defined annotations to atlas defined entities
  * even then its not really `verifiable` but just the confirmation/judgment of the curator that needs to be captured here
  * can this be solved differently?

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
* feedback LZ:
  * should `terminology` be schema or just a property (see below)
  * is the `referenceDataset` not implicitly given by the files of `annotationSet`/`terminology`/`coordinateSpace`?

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
* feedback LZ:
  * this should only be used between entities from different sources
  * I'm not sure if confidence should be a number...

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
* feedback LZ:
  * replace `anatomicalDefinitions` wiht `anatomicalEntities`
  * can a terminology have versions that are independent of the atlas version?
    * yes -> keep the element and use it to group the corresponding entities
    * no -> delete scheman, keep it only as property of brainAtlas and directly connect to the corresponding entities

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