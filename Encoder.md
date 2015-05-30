The LCD_menu example [here](https://github.com/neu-rah/ArduinoMenu/tree/master/examples/LCD_menu)
uses a quad-encoder to navigate the menu.

    //define the pins to be used
    #define encA 2
    #define encB 4
    //this encoder has a button here
    #define encBtn A0
    
    ...
    
    //the quadEncoder
    quadEncoder quadEncoder(encA,encB);//simple quad encoder driver
    quadEncoderStream enc(quadEncoder,5);// simple quad encoder fake Stream

    //a keyboard with only one key :D, this is the encoder button
    keyMap encBtn_map[]={{-encBtn,menu::enterCode}};//negative pin numbers means we have a pull-up, this is on when low
    keyLook<1> encButton(encBtn_map);
    
    //multiple inputs allow conjugation of the quadEncoder with a single key keyboard that is the quadEncoder button
    Stream* in[]={&enc,&encButton};
    chainStream<2> quadEncoder_button(in);

    //alternative to previous but now we can input from Serial too...
    Stream* in3[]={&enc,&encButton,&Serial};
    chainStream<3> allIn(in3);

check out the example file, it runs on the lcd also used on ide demo