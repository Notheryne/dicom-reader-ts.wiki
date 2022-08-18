## DICOM

### DicomDictionary

This is an object ported directly from (pydicom)[https://github.com/pydicom/pydicom] repository that collects known tags along with their VR, VM, Name, Keyword and if they are Retired.

This object is of type `readonly [key: string]: readonly string[]` and has the following structure:

| Attribute | Index | Example values                           | Description                                                                                       |
|-----------|-------|------------------------------------------|---------------------------------------------------------------------------------------------------|
| VR        | 0     | 'UL', 'UI', 'US', 'DT', 'CS'             | Value Representation - defined type used in<br> DICOM standard for handling different data types. |
| VM        | 1     | '1', '2'                                 | Value Multiplicity - the number of values that<br> can be encoded in the value of this element.   |
| Name      | 2     | 'Patient\'s Name', "Transfer Syntax UID" | The name of the tag.                                                                              |
| Retired   | 3     | "", "Retired"                            | If the tag is currently retired.                                                                  |
| Keyword   | 4     | "PatientName", "TransferSyntaxUID"       | Tag name notation useful for manipulating data.                                                   |

Example row: `'00020010': ['UI', '1', 'Transfer Syntax UID', '', 'TransferSyntaxUID'],`

### UIDs

DICOM uses various UIDs to encode the data like transfer syntax. This contains a list of Known UIDs used to recognize them in a file.

## Image Annotator

### DicomDictionaryEntriesEnum

Allows referencing the DicomDictionary in a readable way instead of using indices.

Values:
  'VR',
  'VM',
  'Name',
  'Retired',
  'Keyword'
### ExtraLengthVRs

VRs that have a bigger length and need to be handled in a specific way.

Values:
  'OB',
  'OD',
  'OF',
  'OL',
  'OW',
  'SQ',
  'UC',
  'UN',
  'UR',
  'UT'

### Default values for displaying pixel data

- DefaultCanvasId - 'image-annotator-canvas'
- DefaultScrollSensitivity - 0.001
- DefaultBrightnessSensitivity - 10
- DefaultMinBrightness - 0.3
- DefaultMaxBrightness - 10


### Data attributes

Collects data attributes to reference them instead of relying on strings.

| Key [string] | Value [string]    | Description                                                    |
|--------------|-------------------|----------------------------------------------------------------|
| ZOOM         | data-zoom         | Stores the current zoom value.                                 |
| DRAG_LEFT_X  | data-drag-left-x  | Stores the value that the canvas was LMB dragged by on x-axis. |
| DRAG_LEFT_Y  | data-drag-left-y  | Stores the value that the canvas was LMB dragged by on y-axis. |
| DRAG_RIGHT_Y | data-drag-right-y | Stores the value that the canvas was RMB dragged by on y-axis. |
