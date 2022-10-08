## Adding a new tab
1) Copy and edit [a class extending TabPanel](https://github.com/gbishop/OS-DPI/blob/christine-menu-bar/components/toolbar-tabs/file.js).
2) Register your tab in your branch's [index.js](https://github.com/gbishop/OS-DPI/blob/christine-menu-bar/components/index.js) file so the class is discoverable when the site is being rendered.
2) Add the tab panel as a child to the appropriate object tied to the relevant TabControl. ([example](https://github.com/gbishop/OS-DPI/blob/christine-menu-bar/components/toolbar.js))

## Adding a new set of tabs
1) Create a new class extending TabControl in your branch's [tabcontrol.js](https://github.com/gbishop/OS-DPI/blob/christine-menu-bar/components/tabcontrol.js) file. 
2) Define a object tied to the relevant TabControl created in Step 1. ([example](https://github.com/gbishop/OS-DPI/blob/christine-menu-bar/components/toolbar.js))
3) Follow the instructions for adding a new tab to populate your set of tabs.