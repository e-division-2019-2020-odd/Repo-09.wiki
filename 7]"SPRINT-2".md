### SPRINT 2 BUILDING PHASE:

## A] Sub-system name: loading and unloading.

## B]Fabrication plan: The fabrication of this sub-system involves the usage of 1 Servo MG 995 motor for the movement of the robotic arm and the arm  is built using acrylic sheet using laser cutting.

## C] Interaction aspect details:
||Interaction|Vision|
|----|----|----|
||Data|Yes|
|loading and unloading|Material|No|
||Energy|Yes|
||Spatial|Yes|

## D] Program:
#include <Servo.h>



Servo myservo;  // create servo object to control a servo
// twelve servo objects can be created on most boards



int pos = 0;    // variable to store the servo position

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}


void loop() {
  for (pos = 0; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}


