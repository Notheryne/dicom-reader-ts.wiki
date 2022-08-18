# DICOM Image Annotator

It's a TypeScript library to open, parse and possibly display DICOM images in the browser or in node environment.

## Quick Start

After installing the library, simply import what you need and you're ready to go!

```javascript
import { readFile } from 'image-annotator';

const onFileInput = (event: ChangeEvent<HTMLInputElement>) => {
    if (!event.target.files) {
        return;
    }

    readFile(event.target.files[0]).then((dataset) => {
        // your dataset logic
    }
}
```


## Api Reference

The whole library is split into a few modules, but it's seemless when you use it. For the sake of documentation readability, the modules will be included.

### Displaying

This module handles displaying pixelData onto canvas and some manipulation of the view.

#### displayImage(elementId: string, dataset: FullDataset, options?: IDisplayImageOptions): void

This function provides a way to display image in the div element with given id. It will create a canvas inside with id `image-annotator-canvas` or use it if it already exists. **Note:** you need to have the dataset already generated before using this function.

|   Param   |            Type            |                                                                                                                              Description                                                                                                                             |
|:---------:|:--------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| elementId |           string           |                                                                                                           Id of the div that will contain the DICOM canvas.                                                                                                          |
|  dataset  |         FullDataset        |                                                                                                      A dataset generated using readFile or readBytes functions.                                                                                                      |
|  options  |   IDisplayImageOptions  | Customization of the displayed canvas.<br> - disableScroll?: boolean<br> - scrollSensitivity?: number<br> - disablePan?: boolean<br> -disableBrightness?: boolean<br> - brightnessSensitivity?: number<br> - minBrightness?: number<br> - maxBrightness?: number<br> |


### File reader

This module allows reading files. If you have already read the file, you can use ArrayBuffer or Uint8Array.

#### readBytes(data: ArrayBuffer | Uint8Array): FullDataset

Parses given data as a DICOM file, returning a FullDataset object.

#### readFiles(file:File): Promise<FullDataset> [async]

First reads the file's arrayBuffer, then utilises readBytes.

### Tags Helpers

#### createTag(group: number, element: number, values: ITagValues<any>): ITag<any>

Creates a tag with given group, element and values. Searches the DicomDictionary for additional information and adds it if available.

#### getTagInfo(rawValue: Uint8Array, length: number, group?: number, element?: number, VR?: string): ITagInfo

Creates a base of the tag with VR, length and value read from file. If VR is not passed it tries to guess proper VR using DicomDictionary. 

#### getTagsGroup(dataset: Dataset, group: string)

Extracts all tags within a given group in a dataset.


#### getTagValue(dataset: Dataset, representation: string | (number|string)[]): ITag<any>

Reads the value of the tag from the dataset. Allows using many notations to represent the tag. Possible combination (using (0002,0010) Transfer Syntax UID tag as an example)

- [2, 16]
- ['0002', '0010']
- '00020010'

### Pixel Data

#### getPixelData(dataset: Dataset)

Extracts Pixel Data and other display related tags (from group 0028 mostly) to convert pixel data into an array of hex strings that can be easily put onto canvas. The support for encodings and transfer syntaxes is limited and can be checked out in the Compatibility section.


## Compatibility

### Transfer Syntax

The table below presents most common [transfer syntaxes](https://dicom.nema.org/medical/Dicom/2016e/output/chtml/part05/chapter_10.html) used and how (and if) they work with this library. It's fair to say most DICOMs' data can be read, but displaying isn't as advanced. 


| Transfer Syntax UID    | Transfer Syntax Name                                                                           | Can be opened | Can be displayed | Notes                                          |
|------------------------|------------------------------------------------------------------------------------------------|---------------|------------------|------------------------------------------------|
| 1.2.840.10008.1.2      | Implicit VR Endian                                                                             | Yes           | Yes              | Sometimes has wrong contrast                   |
| 1.2.840.10008.1.2.1.99 | Deflated Explicit VR Little Endian                                                             | Partly        | No               |                                                |
| 1.2.840.10008.1.2.1    | Explicit VR Little Endian                                                                      | Yes           | Yes              | Unless it's RGB for Photometric Interpretation |
| 1.2.840.10008.1.2.2    | Explicit VR Big Endian Transfer Syntax                                                         | Yes           | No               |                                                |
| 1.2.840.10008.1.2.4.50 | JPEG Baseline 8-bit                                                                            | Partly        | No               |                                                |
| 1.2.840.10008.1.2.4.51 | JPEG Baseline 12-bit                                                                           | Partly        | No               |                                                |
| 1.2.840.10008.1.2.4.57 | JPEG Lossless, Nonhierarchical                                                                 | Yes           | No               |                                                |
| 1.2.840.10008.1.2.4.70 | JPEG Lossless, Nonhierarchical, First-Order Prediction                                         | Yes           | No               |                                                |
| 1.2.840.10008.1.2.4.80 | Default Transfer Syntax for Lossless JPEG Image Compression JPEG-LS Lossless Image Compression | Yes           | No               |                                                |
| 1.2.840.10008.1.2.4.81 | JPEG-LS Lossy (Near-Lossless) Image Compression                                                | No data       | No data          |                                                |
| 1.2.840.10008.1.2.4.90 | JPEG 2000 Image Compression (Lossless Only)                                                    | Yes           | No               |                                                |
| 1.2.840.10008.1.2.4.91 | JPEG 2000 Image Compression                                                                    | Partly        | No               |                                                |
| 1.2.840.10008.1.2.4.92 | JPEG 2000 Part 2 Multicomponent Image Compression (Lossless Only)                              | No data       | No data          |                                                |
| 1.2.840.10008.1.2.4.93 | JPEG 2000 Part 2 Multicomponent Image Compression                                              | No data       | No data          |                                                |
| 1.2.840.10008.1.2.5    | RLE Lossless                                                                                   | Yes           | No               |                                                |


### Photometric Interpretation

[https://dicom.nema.org/medical/Dicom/2016e/output/chtml/part03/sect_C.7.6.3.html](Photometric interpretation) shows the way in which colors are encoded into the image. The "standard" black and grey images are mostly MONOCHROME2, but there are several options. The table below shows the support for them in current version.


| Photometric Interpretation | Can it be displayed | Notes                       |
|----------------------------|---------------------|-----------------------------|
| MONOCHROME1                | No data             |                             |
| MONOCHROME2                | Yes                 |                             |
| PALETTE COLOUR             | No data             |                             |
| RGB                        | No                  |                             |
| YBR FULL                   | No                  | Some noise may be displayed |
| YBR FULL 422               | No                  | Some noise may be displayed |
| YBR ICT                    | No data             |                             |
| YBR PARTIAL 422            | No data             |                             |
| YBR RCT                    | No                  |                             |


