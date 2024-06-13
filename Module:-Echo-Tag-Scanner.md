## Echo Tag Scanner overview
Echo Tag Scanner is a camera application designed to perform OCR on physical tag signs in Equinor installations.

### Where it is used today
The Tag Scanner is integrated in Echo today and is available to all installations.

### Features
The Tag Scanner is designed like a modern text reader or barcode scanner where the user is presented with a designated "read area" on the camera viewfinder. The tag scanner will capture a series of frames which are processed and relayed for OCR operation.

If the tag scanner is able to read text in the image, there is a further process where the text is determined to be a valid Equinor tagnumber. If it is, the user is presented with some UI to open the tag as a tag search in Echo.

## Data
The Tag Scanner relays images to the Echopedia API and receives the textual content of the images. In addition, it also receives metadata like the position of text in the image.

## Technical
Echo Tag Scanner is a standard Echo-Cli built single page application that runs as a module under Echopedia.

### Tech-stack
React, Typescript, REST API.

### Dependencies
- Echo Components
- Echo Utils
- Echo Search
- Echo CLI
- EDS Core React
- EDS Icons


### Contributors
#### Developers
- Erlend Andreas Hall
- Torbjørn Høiland


#### Designers
- Mari Søpstad Eggen


