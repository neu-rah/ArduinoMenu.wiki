#class menuOut:public Print

This class serves as a base for menu output devices. It is derived from system's Print class, that makes it handy for printing out information on the device.

##Enums

###enum styles

describes the output device attributes and or capabilities

* **none** use default
* **redraw** device uses multiple pass redraw (ex: U8Glib 1)
* **minimalRedraw** device can do partial screen updates. LCD's and TFT usually can, Serial can't.
* **drawNumIndex** draw numeric index accelerators on this device, if true options from 1 to 9 are printed with the respective [index] at left.
* **usePreview** use menu or options preview on next panel, if available.
* **expandEnums** the last element of the enum, just for size control.

###enum fmtParts 

Enumerates drawing parts for use in wrapping clients, as the web interface used by ESP8266.
The driver or formatter functions will be called on star and end of eac part, and parts are wrapped starting with a fmtPanel at root.

**_parts:_**

fmtPanel,fmtTitle,fmtBody,fmtOp,fmtIdx,fmtCursor,fmtOpBody,fmtPreview,fmtPrompt,fmtField,fmtToggle,fmtSelect,fmtChoose,fmtUnit

##Public data members

**idx_t* tops** ram workspace for scroll position for panel/node on this device

**panelsList& panels** the list of panels

**idx_t lastSel=-1** internal control of last selection (might be removed)


