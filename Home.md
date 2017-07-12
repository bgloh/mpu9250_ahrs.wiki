Welcome to the mpu9250_ahrs wiki!
progress report 7.12.2017
* mpu9250 Vcc ==> 3.3V
* Huge bias in acceleration of x-axis observed ==> calibration required.
* how to set gyro measurement 
  method : rate setRate(GYRO_RATE_DIVIDER); GYRO RATE = 8 KHZ /(1+GYRO_RATE_DIVIDER);
  (ex.) GYRO_RATE_DIVIDER = 300 ==> 8000/(300+1) = 26.6 HZ 
