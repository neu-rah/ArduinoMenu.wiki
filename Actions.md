## Actions

Menu actions are hooks into your code. That means the object used by the menu system to store a reference to your function, to be called later in response to some events.

They are the core of the structure unit (prompt/option) and all other menu structure objects. So every element can have its own custom dispatch function.

The system initializes it from user callback functions with a couple of allowed formats.

At construction moment usually an event mask is also provided to filter the action call.

###Callback format

Your functions must belong to a strict set of accepted formats to be used as actions callbacks.

####Return

The return type can be:

**result** - function can return **proceed** or **quit**

`enum result {proceed=0,quit};`

**void** - menu system will consider it a proceed (with default action).

returning quit can be ignored or be interpreted as a menu exit in some combination of cases, depending on the context.

####Parameters

Callback functions can have parameters format:

**()** - void, no parameters
**(eventMask event)** - the event being delivered
**(eventMask event, prompt &item)** - the event and the related menu prompt

###Example

_example:_

```c++
void myFunc1();
result myFunc2();
void myFunc3(eventMask e);
result myFunc3(eventMask e,prompt& p);
```
_etc.._

Note that the delivered prompt objects does not provide information about navigation, even if it is a menu, there is no direct information about the selected option. Unless you know beforehand who has the handler and by consequence who's the owner menu or at the very least you are **sure** that its a menu...

The provided context passed by is somehow short, but because we can have customize this functions per element we can have extra information by knowing the set of actions that has been given a particular callback function.
Without this user organization there is no information on the given prompt object about the menu structure it was inserted into or the navigation status. That can only arise from your organization.

_example:_

if `void op2()` has been given as a callback function to a single menu option along with an event mask of `enterEvent`, then no extra info is needed, we already know it was an enter on that single menu option.

menu options can sometimes share the same callback, either because we do not care about any context or because they belong to a group who's context is known, like: they are all members of a known menu.

If so, we can inquire the known context object about extra information or the navigation root.
