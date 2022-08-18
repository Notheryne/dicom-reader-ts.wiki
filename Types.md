## Tags

### IKnownTagValues<T>

Represents basic attributes of the tag.

| Attribute name | Type       |
|----------------|------------|
| VR             | string     |
| length         | number     |
| rawValue       | Uint8Array |
| value          | T (any)    |

### ITagValues<T>

Extends IKnownTagValues by adding custom keys to it.

| Attribute name | Type       |
|----------------|------------|
| VR             | string     |
| length         | number     |
| rawValue       | Uint8Array |
| value          | T (any)    |
| [key: string]  | unknown    |

### ITag<T>

The type used for tags in the final dataset. Extends ITagValues.

| Attribute name  | Type                                                                                                                                                                          |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| VR              | string                                                                                                                                                                        |
| length          | number                                                                                                                                                                        |
| rawValue        | Uint8Array                                                                                                                                                                    |
| value           | T (any)                                                                                                                                                                       |
| name            | string                                                                                                                                                                        |
| representation  | string                                                                                                                                                                        |
| representations | Object containing<br> - group: number<br> - element: number<br> - hexGroup: string<br> - hexElement: string<br> - tuple: string[]<br> - string: string<br> - name: string<br> |
| keyword         | string                                                                                                                                                                        |


## Datasets

### Dataset

Simply a type of Dataset - `Record<string, ITag<any>>`. Defines the structure for results of file parsing.

### FullDataset

Provides additional attributes to Dataset that are very usefull when working with DICOM files. It extends Dataset (`Record<string, ITag<any>>`) by:

| Attribute name | Type    |
|----------------|---------|
| isLittleEndian | boolean |
| isImplicitVR   | boolean |


## Customization

### IDisplayImageOptions

Defines options that can be passed to `displayImage` to customize the resulting canvas.

| Attribute name        | Type    | Default | Description                                                       |
|-----------------------|---------|---------|-------------------------------------------------------------------|
| disableScroll         | boolean | false   | Should zoom on scroll be disabled                                 |
| scrollSensitivity     | number  | 0.001   | How fast should scrolling zoom                                    |
| disablePan            | boolean | false   | Should disable pan on left mouse button drag                      |
| disableBrightness     | boolean | false   | Should disable changing brightness on right <br>mouse button drag |
| brigthnessSensitivity | number  | 10      | How fast should RMB dragging change brightness                    |
| minBrightness         | number  | 0.3     | Lowest brightness setting possible                                |
| maxBrightness         | number  | 10      | Highest brightness setting possible                               |