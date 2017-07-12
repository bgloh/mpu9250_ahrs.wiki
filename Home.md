Welcome to the mpu9250_ahrs wiki!
progress report 7.12.2017
* mpu9250 Vcc ==> 3.3V
* Huge bias in acceleration of x-axis observed ==> calibration required.
** bias calibration of accelerometer :  int16_t ax_bias = 9900, int16_t ay_bias = -1300, int16_t az_bias = 1100
* how to set gyro measurement 
  method : rate setRate(GYRO_RATE_DIVIDER); GYRO RATE = 8 KHZ /(1+GYRO_RATE_DIVIDER);
  (ex.) GYRO_RATE_DIVIDER = 300 ==> 8000/(300+1) = 26.6 HZ 
