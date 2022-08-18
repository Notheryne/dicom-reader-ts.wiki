The whole library is split into a few modules, but it's seemless when you use it. For the sake of documentation readability, the modules will be included.

## Displaying

This module handles displaying pixelData onto canvas and some manipulation of the view.

### displayImage(elementId: string, dataset: FullDataset, options?: IDisplayImageOptions): void

This function provides a way to display image in the div element with given id. It will create a canvas inside with id `image-annotator-canvas` or use it if it already exists. **Note:** you need to have the dataset already generated before using this function.

|   Param   |            Type            |                                                                                                                              Description                                                                                                                             |
|:---------:|:--------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| elementId |           string           |                                                                                                           Id of the div that will contain the DICOM canvas.                                                                                                          |
|  dataset  |         FullDataset        |                                                                                                      A dataset generated using readFile or readBytes functions.                                                                                                      |
|  options  |   IDisplayImageOptions  | Customization of the displayed canvas.<br> - disableScroll?: boolean<br> - scrollSensitivity?: number<br> - disablePan?: boolean<br> -disableBrightness?: boolean<br> - brightnessSensitivity?: number<br> - minBrightness?: number<br> - maxBrightness?: number<br> |


## File reader

This module allows reading files. If you have already read the file, you can use ArrayBuffer or Uint8Array.

### readBytes(data: ArrayBuffer | Uint8Array): FullDataset

Parses given data as a DICOM file, returning a FullDataset object.

### readFiles(file:File): Promise<FullDataset> [async]

First reads the file's arrayBuffer, then utilises readBytes.

## Tags Helpers

### createTag(group: number, element: number, values: ITagValues<any>): ITag<any>

Creates a tag with given group, element and values. Searches the DicomDictionary for additional information and adds it if available.

### getTagInfo(rawValue: Uint8Array, length: number, group?: number, element?: number, VR?: string): ITagInfo

Creates a base of the tag with VR, length and value read from file. If VR is not passed it tries to guess proper VR using DicomDictionary. 

### getTagsGroup(dataset: Dataset, group: string)

Extracts all tags within a given group in a dataset.


### getTagValue(dataset: Dataset, representation: string | (number|string)[]): ITag<any>

Reads the value of the tag from the dataset. Allows using many notations to represent the tag. Possible combination (using (0002,0010) Transfer Syntax UID tag as an example)

- [2, 16]
- ['0002', '0010']
- '00020010'

## Pixel Data

### getPixelData(dataset: Dataset)

Extracts Pixel Data and other display related tags (from group 0028 mostly) to convert pixel data into an array of hex strings that can be easily put onto canvas. The support for encodings and transfer syntaxes is limited and can be checked out in the Compatibility section.

