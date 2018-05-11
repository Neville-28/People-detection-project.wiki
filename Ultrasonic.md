![](https://github.com/Neville-28/People-detection-project/blob/master/Ultrasonic.png)

The ultrasonic sensor emits an ultrasound at 40 000 Hz through the air and detects an object on its path. It will travel back to the module.

Finding the travel time and the speed of the sound. We can get the distance of the object.

The HC-SR04 Ultrasonic Module has 4 pins, Ground, VCC, Trig and Echo. 

The Ground pin of the module needs to be connected to the Ground on the Arduino Board

The VCC pins of the module needs to be connected to the 5 volts pins on the Arduino Board

The trig and echo pins to any Digital I/O pin on the Arduino Board.
![Circuit](https://github.com/Neville-28/People-detection-project/blob/master/Circuit.png)

Set the Trig pin on a High State for 10 µs.That will send out an 8 cycle sonic burst which will travel at the speed sound and it will be received in the Echo pin. The Echo pin will output the time in microseconds the sound wave traveled.

``` 
digitalWrite(trigPin, HIGH) // set the trigPin on HIGH state for 10 micro seconds
  
delayMicroseconds(10)

digitalWrite(trigPin,LOW)
```

```
duration =pulseIn(echoPin,HIGH)
// Read the echoPin, return the sound wave travel time in microseconds
```

according to the equation:

s=t*0.034/2

```
distance=duration*0.034/2;
```

we can know the distance in CM.

## How I use
I measure the distance by the Ultrasonic sensor. 

Different distance will trig different condition in my code.



