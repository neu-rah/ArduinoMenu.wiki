## Customizing menus

To keep it simple, some customization variables are exposed in menu class that allow:

some character codes with special meaning for menu navigation, the input stream delivers this codes to navigate the menu

- char escCode;//code for escape (menu exit)
- char enterCode;//code for select
- char upCode;//menu move up
- char downCode;//menu move down

or define cursor characters
- const char *exit;//text used for exit option, its a constant, can only be changed in original file
- char enabledCursor;//character to be used as navigation cursor
- char disabledCursor;//to be used when navigating over disabled options
- prompt exitOption;//option to append to menu allowing exit when no escape button/key is available

there is no get/set function for these settings, just use **menu::enterCode** to access the code defined as Enter or **menu::enabledCursor='*'** to change the character used for menu navigation.

In some displays you can even customize the shape of some characters, and this is the method of making the menu system use them

## Functionality access

Redrawing

    lcd.redraw();//signal this device to redraw menu on next poll
    mainMenu.redraw(out,in,true);//force an imediate redraw on selected device
    
Focus

    subMenu.focus(1);//set focus to subMenu options index 1 (zero based)

the focus function should be folowed by a redraw signal/request