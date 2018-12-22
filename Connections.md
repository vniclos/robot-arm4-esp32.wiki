
The 4 Servos are connected to pins  18 19 22 23, the Led in D32

![squematic connection ](https://github.com/vniclos/robot-arm4-esp32/blob/master/img/squematic.svg)

You can change using define.h file
``
#ifndef _DEFINES_H
#define _DEFINES_H
// ================================================================
// DEFINES
// ================================================================
#define WS_STATIC_IP   // WS_STATIC_IP for easy test WS_STATIC_IP_NO for normal use 
#define PIN_LED_INT  2 // LED_BUILTIN  blue led inside pcb, flash when web server receive data
#define BUILTIN_LED  2  // backward compatibility
#define LED  32  //  external led

// #define PIN_BUZER 12 // not used

// Recommended PWM GPIO pins on the ESP32 include 2,4,12-19,21-23,25-27,32-33
#define SERVO_COUNT  4  // number or servos of this arm
#define PIN_SERVO_0  18   // Servo 0 turn 
#define PIN_SERVO_1  19   // Servo arm 1
#define PIN_SERVO_2  22   // servo arm 2
#define PIN_SERVO_3  23   // Servo fingers
// for split time internal web server and servos 
#define TIMMER_INTERVAL  1000000


#define WIFIMODE_WS 1 // 1 workstation, 2= accesspoint
#define WIFIMODE_AP 2 // 1 workstation, 2= accesspoint

#endif
``