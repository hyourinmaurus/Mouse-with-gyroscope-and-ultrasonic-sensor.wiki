6 axis measurement: accel x, accel y, accel z(measure the gravitational force endured in each axis), gyro x, gyro y, gyro(measure the angle of rotation per second in each axis).
Gyro y is used as the x coordinate of the cursor and Gyro x is used as the y coordinate of the cursor.
## how to get values
```
#include <Wire.h>
#include <I2Cdev.h>  
```
**//the library is included in the code**
```
#include <MPU6050.h> 
```
**//the library is included in the code**
```
MPU6050 mpu;
int16_t ax, ay, az, gx, gy, gz;
long gyro_x_cal, gyro_y_cal, gyro_z_cal;
void setup() {
mpu.initialize();
mpu.setFullScaleAccelRange(MPU6050_ACCEL_FS_8); 
```
**// 8 means choose the +-8*g for accelmeter**
```
mpu.setFullScaleGyroRange(MPU6050_GYRO_FS_500); 
```
**//Setting the gyro to full scale +/- 500deg./s**
```
for (int cal_int = 0; cal_int < 2000 ; cal_int ++){                 
```
**//calibrate the gyro by find the offset**
```
mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);
    gyro_x_cal += gx;                                              
    gyro_y_cal += gy;                                              
    gyro_z_cal += gz;                                              
    delay(3);                                                          
```
**//Delay 3us to simulate the 250Hz program loop(this is important)**
```
  gyro_x_cal /= 2000;                                                  
  gyro_y_cal /= 2000;                                                  
  gyro_z_cal /= 2000;
  }
}
void loop() {
 mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);
gx -= gyro_x_cal;                    
```
**//get rid of the offset**                        
```
  gy -= gyro_y_cal;                                                
  gz -= gyro_z_cal; 
}
``` 
### How to get angles
