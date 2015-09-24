Building the menu structure without C++ macros.

It's a bit harder to code but provides cleaner error messages.

    /////////////////////////////////////////////////////////////////////////
    // MENU DEFINITION WITHOUT MACROS
    prompt sub1("Option 1",ledOn);
    prompt sub2("Option 2",ledOff);
    prompt* subMenuData[]={&sub1,&sub2};
    menu subMenu("Sub-menu",2,subMenuData);
    
    prompt empty("Empty");
    
    prompt* mainMenuData[]={&subMenu,&empty};
    menu mainMenu("Main menu",2,mainMenuData);


