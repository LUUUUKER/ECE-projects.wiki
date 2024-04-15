# Welcome to the ECE-projects wiki!
## ECE projects:
1. Alarm clock
2. MPU6050 interface
[Youtube Demo video](#include "MPU6050.h" #include <stdio.h> // For sprintf  int main(void) {     char strAx[16], strAy[16], strAz[16];     char strGx[16], strGy[16], strGz[16];     int16_t ax, ay, az, gx, gy, gz;      I2C_init(100000); // Initialize I2C at 100kHz     MPU6050_init(); // Initialize MPU6050      while (1) {         MPU6050_readAccel(&ax, &ay, &az);         MPU6050_readGyro(&gx, &gy, &gz);          sprintf(strAx, "Ax: %d", ax);         sprintf(strAy, "Ay: %d", ay);         sprintf(strAz, "Az: %d", az);         sprintf(strGx, "Gx: %d", gx);         sprintf(strGy, "Gy: %d", gy);         sprintf(strGz, "Gz: %d", gz);          // Add your code to do something with these strings     }     return 0; })

