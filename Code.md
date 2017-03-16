To move the cursor back and forth across the screen I used a for loop. for (k = 0; k<16; k++) and  for (k = 15; k>=0; k--)  
Each time through the loop the position of the character on the top row needs to move over one spot. To do this I used setCursor(k,0). That way each time through the loop the value of k increases by one and sets the cursor one spot over while staying in the top row. The target stays set in one spot so it can stay at (8,1) each time. After the cursor is set you can print what ever you want to move across the screen. After it is printed there needs to be a delay to give the program time to actually print whatever it is you want. Without a delay the program will just move on the the next line without really printing it on the screen. To figure out the delay I need I started at 1 second a decreased until I found the timing I liked  at 50 milliseconds. This allowed the image to be displayed, but also moved the cursor across the screen fast enough to make the game interesting. Finally, the screen can be cleared so the next position can be placed and also I set a variable pos to k so that way I can keep track of the position the cursor is at. This loop is done twice. One time it increases the value of k to move it right across the screen the other time it decreases k to move left across the screen.    
        
        if(switchState ==LOW){
      for (k = 0; k<16; k++){
        switchState = digitalRead(switchPin);
        if(switchState == LOW){
        lcd.setCursor(8,1);
        lcd.print ("^");
        lcd.setCursor(k,0);
        lcd.print("*");
        delay(50);
        lcd.clear();
        delay(50);
        pos = k;}}
    }  
      switchState = digitalRead(switchPin);
      if(switchState == LOW){
      for (k = 15; k>=0; k--){
        switchState = digitalRead(switchPin);
        if(switchState == LOW){
        lcd.setCursor(8,1);
        lcd.print ("^");
        lcd.setCursor(k,0);
        lcd.print("*");
        delay(50);
        lcd.clear();
        delay(50);
        pos = k;}} 
At the beginning of the loop, the button (switchState) is set to the value that the pin is reading (digitalRead(switchPin)). The value of the pin can either be high (button is pressed) or low (button is not pressed). The if-statement checks the state of the button. If it is not pressed the loop continues to move the cursor. If the the button is pressed the state of it will be high and the program will leave the loop and tell you if you have won or not. If the button is pressed and the pos is equal to the same position as the target (8) then "winner" is printed, however if the button is pressed and the pos does not equal the position of the target then "Try Again" is printed.    
  
      if (switchState == HIGH && pos == 8){
          lcd.setCursor(0,0);
          lcd.print("Winner");
          delay(2000); 
        }
        if(switchState == HIGH && pos!=8){
           lcd.setCursor(0,0);
           lcd.print("Try Again");
           delay(2000);
     } 


