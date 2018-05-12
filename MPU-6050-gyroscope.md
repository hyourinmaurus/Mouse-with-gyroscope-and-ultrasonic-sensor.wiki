6 axis measurement: accel x, accel y, accel z(measure the gravitational force endured in each axis), gyro x, gyro y, gyro(measure the angle of rotation per second in each axis).
Gyro y is used as the x coordinate of the cursor and Gyro x is used as the y coordinate of the cursor.
## how to get values
```
#include <Wire.h>
#include <I2Cdev.h>
#include <MPU6050.h>
``` 
