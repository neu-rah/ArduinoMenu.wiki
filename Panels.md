#panels

Menu output devices use a list of panels with at least one defined panel. A panel describes an output area within the output device, it can be a single panel occupying all the device or part of it, leaving some share space, or it may be a list of several panels.

Multiple panels allow preview of sub-menus or field option values if the output device has the __usePreview__ style.
If there are more available panels then previous menus can be used to fill the navigation history on the free panels (left).
The current menu used panel is between the history and the preview.

##Panel
```c++
  struct panel {
    idx_t x,y,w,h;
    inline idx_t maxX() const {return x+w;}
    inline idx_t maxY() const {return y+h;}
  };
```

##Panels list

###class panelsList {

public data members:

**const panel* panels** an array of __panel__ structures.

**navNode** nodes** some ram space for dynamic navigation data, basically what node is at what panel. This is static allocated and delivered here for usage. MENU_OUTPUTS Macro automates this construction.

**const idx_t sz** number of panels

**idx_t cur=0** current panel

###construction

```c++
panelsList(const panel panels[],navNode* nodes[],idx_t sz)
```

where:

  **panels** array of panel structures

  **nodes** array of **__navNode__** pointers (ram) with size equals the number of panels

  **sz** number of panels

###Public functions members

void reset(idx_t from=0) clear all panels references to menu nodes

**const panel operator[](idx_t i) const** get a panel by index

**idx_t maxX() const** get max X of all panels

**idx_t maxY() const** get max Y of all panels