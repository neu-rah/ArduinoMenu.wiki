#class navNode

This object controls a single navigation depth layer, targeting a menu or multi-choice option.
navRoot object uses an array of this object with size maxDepth.

##public data members

**idx_t sel=0** current selection index

**menuNode* target** focused menu node

**static navRoot* root** navigation root object (experimental), this might change to non static to allow multiple navigation root objects.

##public member functions

**idx_t sz() const** number of menu or selection/choice elements.

**prompt* const * data() const** menu data

**prompt& selected() const** focused menu element

**bool wrap() const** true if current target uses wrap navigation

**result event(eventMask e,idx_t i)** send event to item index i

**result event(eventMask e)** send event to current item

**result sysEvent(eventMask e,idx_t i)** send system event to item index i

**result sysEvent(eventMask e)** send system event to current item

**navCmd navKeys(char ch)** produce navigation command from navigation character

**navCmd doNavigation(navCmd cmd)** aux function, generic navigation routine

**bool changed(const menuOut& out) const** true if current item needs to be drawn on **__out__** device

**prompt& operator[](idx_t i) const** get item by index
