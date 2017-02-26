#class outputsList

Specifies a set ou output devices to construct a root navigation object.

Most of this function members need not be called by the user.

For headless menu (no output devices) we can use a zero length list for device output

example:
```c++
outputsList out(NULL,0);
```

##public data members

**int cnt=1** number of output devices

**menuOut* const* outs** array of output device drivers


##Constructing

```c++
outputsList(menuOut* const outA[],int n);
```

where:

  **outA** array of output devices

  **n** number of output devices

##public function members

**menuOut& operator[](idx_t i)** get output device by index

**void printMenu(navNode& nav) const** print specified navNode on all devices

**void clearLine(idx_t ln,idx_t panelNr=0,colorDefs color=bgColor,bool selected=false,status stat=enabledStatus) const** clear a line

**void clearChanged(navNode& nav) const** signal navNode as drawn

**void clear()** clear all devices

**void setCursor(idx_t x,idx_t y)** set cursor position

**void setColor(colorDefs c,bool selected=false,status s=enabledStatus)** set current color

**void drawCursor(idx_t ln,bool selected,status stat,idx_t panelNr=0)** draw cursor

**void doNav(navCmd cmd,class navNode &nav)** apply navigation command on all devices (experimental)

**result idle(idleFunc f,idleEvent e)** apply idle on all devices