On of the most important parts of this project is using the liquid crystal library - #include<LiquidCrystal.h>  
LiquidCrystal lcd(12,11,...) - initializes what pins the LCD is using  
lcd.begin(16,2) - sets the size of the LCD to 16X2  
lcd.setCursor() - set the position of where you want to start writing  
lcd.print() - prints characters on the screen  
lcd.clear() - clears the screan and resets cursor to (0,0)  
For more information on these functions and others check out the Arduino website!  
[https://www.arduino.cc/en/Reference/LiquidCrystalConstructor](https://www.arduino.cc/en/Reference/LiquidCrystalConstructor)    
 