## DICOM Image Annotator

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