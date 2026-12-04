# OWrite Document Manager

The library implements a working document manager to demonstrate the features of the Brainy Data external components OWrite, PDFDevice and OSpell2. The document manager is used by Brainy Data to manage external component documentation. The library demonstrates many features such as desktop and javascript document management and editing, desktop label printing, data merging, mailing, PDF and HTML production, library-wide spell checking, and much more.

## Additional Requirements

To build the library you will require the following external components by Brainy Data; OWrite (v5.7), jsOWrite (v5.6.8.4), PDFDevice (v6.1) and OSpell2 (v3.6.0). If you do not have a license, demo versions are available on request by filling in the form at https://demos.brainydata.com/request.htm. Furthermore, additional files and libraries are required which can also be downloaded from the same location.

Please also refer to the online documentation for further information.
https://www.brainydata.com/supportpublic/documentation.htm

The latest OSpell2Interface.lbs library can be downloaded from a separate Github repository within this organization.

## Contents

### src/OWriteDocumentManager

This folder contains the JSON source files for the Omnis library in Github.

Follow these steps when building the OWrite Document Manager library from source:
- install the required external components (latest OWrite, PDFDevice and OSpell2)
- located in the lib folder of this repository you find the OWriteDocumentManager example folder. Downloaded and unzip it.
- import the OSpell2 library (source is available at https://github.com/BrainyData/OSpell2Interface) and save it to the OWriteDocumentManager example folder, replacing the old library (the JSON source will be more up to date).
- Now you build the OWrite Document Manager library, see below.

To build the library from source: in Omnis Studio, click 'Project Libraries' in the Studio Browser, then click 'Create project library from JSON'. In the import dialog, navigate to this source folder (containing library.json), then specify a different location for the new Library (replace the library in the examples folder you downloaded). Click on Import.


To test your builds, simply replace the library with the identical name in the downloaded folders, with the ones you have just build.
