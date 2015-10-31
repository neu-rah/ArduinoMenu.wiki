## Using the menu with buttons only input or digital joystick

there is a clue on the encoder initialization, the actual encoder has a a single button but can have more... in fact it can be only buttons.

    keyMap encBtn_map[]={{-encBtn,menu::enterCode}};

there we defined a key map (with a single key) where:

**-encBtn** is the pin used for the button, minus sign means we use a pull-up and therefor the button connects to ground.

**menu::enterCode** is the code returned by the stream when the button is pressed and it is defined in **menu.h/.cpp** along with the other keys:

    char menu::escCode='/';
    char menu::enterCode='*';
    char menu::upCode='+';
    char menu::downCode='-';

a buttons only map would look like this:

    keyMap encBtn_map[]={
      {-enterPin,menu::enterCode},
      {-upPin,menu::upCode},
      ...
    };

where enterPin, upPin,... and others should be defined somewhere in your code or directly on the array.

"..." means you should complement the list for the remaining buttons you want to define.

after that you can construct the keyLook object given the defined map
    keyLook<4> encButton(encBtn_map);

where the 4 is the length of the map (up, down, enter, escape)

the keyLook object is a stream and if you are not using an encoder there is no need to chain the streams, so the chainStream line can be ignored and you can use the keyLook object as a stream input to the menu

an example using pins 4,5,6,7 as button inputs:

    keyMap myKeyMap[]={
        {-4,menu::enterCode},
        {-5,menu::escCode},
        {-6,menu::upCode},
        {-7,menu::downCode}, 
    };

    keyLook<4> keyIn(myKeyMap);

somewhere on the setup function the pins should be initialized as inputs with pull-ups:

    digitalWrite(4,HIGH);//activate pull-up on pin 4
    pinMode(4,INPUT);//make it an input
