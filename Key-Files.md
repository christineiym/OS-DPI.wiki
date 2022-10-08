While much of the repository is self-documenting, here is an overview of some key folders and files:

## OS-DPI (Main repository folder)

### [README.md](https://github.com/gbishop/OS-DPI/blob/main/README.md)
Read this first for an overview of the main aims and implementation of the project. For more details on how AAC researchers use the project for development, see [the project wiki](https://github.com/UNC-Project-Open-AAC/OS-DPI/wiki/Actions).

#### On uhtml versus React versus Angular
Like it would if it were built with React and Angular, the project follows a hierarchical structure, with components being imported and reused as needed. HTML, JavaScript, and CSS are kept in the same file.
However, through its use of [uhtml](https://github.com/WebReflection/uhtml), the project has no heavy compilation step before displaying the webpage. This both lightens overhead and enhances debugging, since changes made to files are reflected directly on pages instead of being recompiled to separate files.
At present, the whole page is reloaded when changes are made, but with a lightweight project, the cost is negligible.

### [Makefile](https://github.com/gbishop/OS-DPI/blob/main/Makefile)
When developing, simply run:
```
npm install
npm run start
```
Refresh your browser to see results of file changes.

### [start.js](https://github.com/gbishop/OS-DPI/blob/main/start.js)
This file can be thought of as the proverbial *main* of the project, pulling together Globals, Rules, Data, State, and various components to form the two main views: welcome, and designing.

#### Designing view components
- **Toolbar:** Displays common design actions common to at the top.
- **UI:** The actual AAC interface under development.
- **Designer:** Tabs for editing the AAC interface.
- **Monitor:** Displays information for debugging under the AAC interface.

## [Designs in Progress](https://github.com/gbishop/OS-DPI/tree/main/Designs%20In%20Progress)
OSDPI files for incomplete designs currently being developed by AAC researchers. Only added to when a researcher desires help/support on the design from developers or AAC researchers. 

## [Tango Documents](https://github.com/gbishop/OS-DPI/tree/main/Tango%20Documents)
PDF versions of instructions for AAC researchers on how to use the interface.

## [components](https://github.com/gbishop/OS-DPI/tree/main/components)
Parts that actually make up the site.

## [docs](https://github.com/gbishop/OS-DPI/tree/main/docs)
This appears to hold a copy of code used in the last build for easy reference.

## [examples](https://github.com/gbishop/OS-DPI/tree/main/examples)
Completed examples of designs. Simply load a copy of the relevant OSDPI file into the interface to view and work on the design locally.

## [thinking](https://github.com/gbishop/OS-DPI/tree/main/thinking)
A folder for experimentation and discussion documents.

## [types](https://github.com/gbishop/OS-DPI/tree/main/types)
Though not everything is typed, various types utilized in the interface are defined here.