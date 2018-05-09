Overall, the code is not difficult.

Originally, I want each ultrasonic sensor can work independently. If sensor one detect someone coming in certain range, the LCD will display some message. If sensor two detect someone coming, the LCD will display other message. 

However, when I actually connect two sensor together, I found that ,only one sensor is working. 

At the beginning, I thought it was the connection problem. But, nothin wrong. When I start to debug the code, I found that,I write the two ``
pulseIn
`` together.

Although both ultrasonic sensors work, the LCD display the sentence of the second ultrasonic sensor. 

I searched online that the the connection of two sensors is parallel. If I let both ``
pulseIn
`` work at same time. The Arduino will consider it as series. 

Instead of writing code as following
```
igitalWrite(trigPin, LOW);
delayMicroseconds(2);
digitalWrite(trigPin, HIGH);
delayMicroseconds(10);
digitalWrite(trigPin, LOW);
digitalWrite(trigPin2, LOW);
delayMicroseconds(2);
digitalWrite(trigPin2, HIGH);
delayMicroseconds(10);
digitalWrite(trigPin2, LOW);
duration2 = pulseIn(echoPin2, HIGH);
duration = pulseIn(echoPin, HIGH);
```

```
lcd.println(............)
```

I should let one sensor work and display something, and then let the second sensor work and display what I want.

```
digitalWrite(trigPin, LOW);
delayMicroseconds(2);
digitalWrite(trigPin, HIGH);
delayMicroseconds(10);
digitalWrite(trigPin, LOW);
duration = pulseIn(echoPin, HIGH);
distance= duration/29/2;
lcd.setCursor(0,0); // Sets the location at which subsequent text written to the LCD will be displayed
if(distance < 10){
lcd.println("Warning! Closing "); // Prints string "Distance" on the LCD
}
else if(distance >= 10 && distance <=18){
lcd.println("Coming!!!!      ");
}
else{
lcd.println("                 ");
}
delay(100);
lcd.setCursor(0,1);
lcd.print("                ");
delay(500);
digitalWrite(trigPin2, LOW);
delayMicroseconds(2);
digitalWrite(trigPin2, HIGH);
delayMicroseconds(10);
digitalWrite(trigPin2, LOW);
duration2 = pulseIn(echoPin2, HIGH);
distance2= duration2/29/2;
lcd.setCursor(0,1); // Sets the location at which subsequent text written to the LCD will be displayed
if(distance2 < 10){
lcd.println("Warning! Leaving "); // Prints string "Distance" on the LCD
}
```

After I found the problem, my project works perfect.
