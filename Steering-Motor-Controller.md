Cytron 30A Bi-directional DC Motor Driver
![](https://github.com/ros-agriculture/ros-agriculture.github.io/blob/master/media/cytron.png?raw=true)
### Wiring Diagram

![](https://github.com/ros-agriculture/ros-agriculture.github.io/blob/master/media/cytron%20wiring.png?raw=true)
### Teensy 3.2 code
```
int DIRPin = 14; 
int PWMPin = 20;

void setup() {  

    pinMode(DIRPin, OUTPUT);  // Set digital pin 14 as an output.
}

void loop() {
    digitalWrite(DIRPin, HIGH);  // Set the rotation direction.
    analogWrite(PWMPin, 50);   // Turn the motor on at half speed for one second.
    delay(1000);  
    analogWrite(PWMPin, 0);      // Turn the motor off for one second.  
    delay(1000); 
    digitalWrite(DIRPin, LOW);  // Reverse the rotation direction.
    analogWrite(PWMPin, 50);   // Turn the motor on at half speed for one second.
    delay(1000);  
    analogWrite(PWMPin, 0);   // Turn the motor off for one second. 
    delay(1000); 
}
```

## Steer angle sensor
![](http://rosagriculture.org/media/steer%20sensor.jpg)

### Wiring Diagram
![](http://rosagriculture.org/media/steer%20sensor%20wiring.png)

### Teensy 3.2 code
```
int SteerSensor = ;

void setup() {  

    pinMode(SteerSensor, INPUT);  // Set analog pin as an output.
}

void loop() {
}
```

