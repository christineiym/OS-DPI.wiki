These CFGs (Context-Free Grammars) describe various pages.

When applied, they will produce strings that describe the structure of the elements produced. For example, the string "pageStart logger stackStart button button stackEnd pageEnd" describes a page in layout with a logger and a stack for children; the stack, in turn, has two buttons for children that will appear on the page.

## Overview
- *V* is the set of variables. They will not appear in the final string produced. 
- *T* is the set of terminals. Those with Start or End in their name are used when a node in the layout tree has children; any terminals that come between paired Start and End terminals are children of that node. The amount of children of each type possible per node is assumed to be unbounded.
- *P* is the set of productions.
- *S* is the starting symbol.


## Layout
Current as of 10-28-2022, 5:20p, gbishop/OS-DPI/main

```
V = {
    Grid, GridChild, 
    ModalDialog, ModalDialogChild, 
    Page, PageChild, 
    Radio, RadioChild, 
    Stack, StackChild, 
    TabControl, TabControlChild
}

T = {
    gridStart, gridEnd, 
    modalDialogStart, modalDialogEnd, 
    pageStart, pageEnd, 
    radioStart, radioEnd, 
    stackStart, stackEnd, 
    tabControlStart, tabControlEnd, 
    audio, 
    button, 
    display, 
    gap, 
    gridFilter, 
    logger, 
    speech, 
    vsd
}

P = {
    Grid -> gridStart GridChild* gridEnd, 
    GridChild -> gridFilter, 
    ModalDialog -> modalDialogStart ModalDialogChild, modalDialogEnd, 
    ModalDialogChild -> Stack*, 
    Page -> pageStart PageChild* pageEnd, 
    PageChild -> audio | logger | speech | StackChild, 
    Radio -> radioStart RadioChild* radioEnd, 
    RadioChild -> option, 
    Stack -> stackStart StackChild* stackEnd, 
    StackChild -> button | display | gap | Grid | Radio | Stack | TabControl | vsd, 
    TabControl -> tabControlStart TabControlChild* tabControlEnd, 
    TabControlChild -> TabPanel, 
    TabPanel -> tabPanelStart TabPanelChild* tabPanelEnd, 
    TabPanelChild -> StackChild
}

S = Page
```

## Actions
Current as of 10-29-2022, 5:15p, gbishop/OS-DPI/main

```
V = {
    Actions, ActionsChild, 
    Action, ActionChild
}

T = {
    actionsStart, actionsEnd, 
    actionStart, actionEnd
}

P = {
    Actions -> actionsStart ActionsChild* actionsEnd,
    ActionsChild -> Action,
    Action -> actionStart ActionChild* actionEnd,
    ActionChild -> actionCondition | actionUpdate
}

S = Actions
```

## Cues
Current as of 10-29-2022, 5:15p, gbishop/OS-DPI/main

```
V = {
    CueList, CueListChild
}

T = {
    cueList, cueListEnd, 
    cueCSS, 
    cueOverlay
}

P = {
    CueList -> cueListStart CueListChild* cueListEnd,
    CueListChild -> cueCSS | cueOverlay
}

S = CueList
```