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