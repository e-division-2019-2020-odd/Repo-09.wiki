# SPRINT 1 BUILDING PHASE:

##  A] Subsystem name: movement of the bot

## B] Fabrication plan:

The fabrication of this sub-system involves the usage of 4 DC motors for the movement of the bot and the chassis is built using acrylic sheet using laser cutting.

## C] Interaction aspect details

||Interaction|Vision|
|----|----|----|
||Data|Yes|
|Moving|Material|No|
||Energy|Yes|
||Spatial|Yes|

## Program:

void setup() {

  // put your setup code here, to run once:

  pinMode(9,OUTPUT);

  pinMode(10,OUTPUT);

  pinMode(7,OUTPUT);

  pinMode(8,OUTPUT);

  Serial.begin(9600);

}

 

void loop() {

   char x=Serial.read();

   if(x=='1')

  {

    digitalWrite(7,HIGH);

    digitalWrite(8,HIGH);

    digitalWrite(10,HIGH);

    digitalWrite(9,HIGH);

    delay(500);

  }

  else if(x=='2')

  {

    digitalWrite(7,HIGH);

    digitalWrite(8,LOW);

    digitalWrite(10,HIGH);

    digitalWrite(9,LOW);

    delay(500);

  }

  else if(x=='3')

  {

    digitalWrite(7,LOW);

    digitalWrite(8,HIGH);

    digitalWrite(10,LOW);

    digitalWrite(9,HIGH);

    delay(500);

  

  }

  else if(x=='4')

  {

    digitalWrite(7,LOW);

    digitalWrite(8,LOW);

    digitalWrite(10,HIGH);

    digitalWrite(9,LOW);

    delay(500);

  

  }

  else if(x=='5')

  {

    digitalWrite(7,HIGH);

    digitalWrite(8,LOW);

    digitalWrite(10,LOW);

    digitalWrite(9,LOW);

    delay(500);
### E] Image of sprint 1:
![](https://github.com/e-division-2019-2020-odd/Repo-09/blob/master/sprint%201.jpeg?raw=true)

![](https://github.com/e-division-2019-2020-odd/Repo-09/blob/master/sprint%2011.jpeg)