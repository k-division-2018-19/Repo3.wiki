# Sub system name: Movement of the bot and arm

## Fabrication plan:
###  For the movement of bot we have made use of four DC motors and for the movement of base and arm we have used three DC motors. Out of those three , one is used for the movement of base and the other two are used for the movement of arm. Servo motors are used for the movement of the claws. We have made use of acrylic sheets to make the claws and the arms. 

## Interaction aspect details: 
### The movement of the bot and arm is controlled by the Bluetooth application which is self built through MIT app. The application consists of the buttons forward, backward, left and right which is predominantly for the bot movement. The app also consists of the buttons for movement of both arms. Claw movement is controlled by the buttons separately made for them. 

## Program

int l1=23;

int l2=22;

int r1=34;

int r2=35;

int b1=38;

int b2=39;

int arma1=30;

int arma2=31;

int armb1=26;

int armb2=27;

void setup() {

  pinMode(l1,OUTPUT);//LEFT WHEEL

  pinMode(l2,OUTPUT);//LEFT WHEEL

  pinMode(r1,OUTPUT);//RIGHT WHEEL

  pinMode(r2,OUTPUT);//RIGHT WHEEL

  pinMode(b1,OUTPUT);//BASE

  pinMode(b2,OUTPUT);//BASE

  pinMode(arma1,OUTPUT);//ARM A

  pinMode(arma2,OUTPUT);//ARM A

  pinMode(armb1,OUTPUT);//ARM B

  pinMode(armb2,OUTPUT);//ARM B

  Serial.begin(9600);

}

void loop() {

  char data=Serial.read();

  if(data=='a')
{

Serial.println("FORWARD");

forward();

}
  
else if(data=='b')
{

Serial.println("BACKWARD");
    
backward();

}

else if(data=='c')
{

Serial.println("left");

left();

}

   else if(data=='d')
{

Serial.println("right");

right();

}

   else if(data=='1')
  {

Serial.println("Base Right");

baseright();

}

   else if(data=='2')
  {

Serial.println("Base LEFT");

baseleft();

}
    
else if(data=='4')
{

Serial.println("Arm A up");

armaup();

}

else if(data=='3')
{

Serial.println("Arm A Down");

armadown();

}

else if(data=='5')
{

Serial.println("Arm b Up");

armbup();

}

else if(data=='6')
{

Serial.println("Arm b down");

armbdown();

}

}

void forward()
{

   digitalWrite(l1,HIGH); 

   digitalWrite(l2,LOW);

   digitalWrite(r1,HIGH);

   digitalWrite(r2,LOW);

   delay(100);

   digitalWrite(l1,HIGH); 

   digitalWrite(l2,HIGH);

   digitalWrite(r1,HIGH);

   digitalWrite(r2,HIGH);

}

void backward()
{

   digitalWrite(l1,LOW); 

   digitalWrite(l2,HIGH);

   digitalWrite(r1,LOW);

   digitalWrite(r2,HIGH);

   delay(100);

   digitalWrite(l1,HIGH); 

   digitalWrite(l2,HIGH);

   digitalWrite(r1,HIGH);

   digitalWrite(r2,HIGH);

}

void left()
{

   digitalWrite(l1,HIGH); 

   digitalWrite(l2,HIGH);
 
   digitalWrite(r1,HIGH);

   digitalWrite(r2,LOW);

   delay(100);

   digitalWrite(l1,HIGH); 

   digitalWrite(l2,HIGH);

   digitalWrite(r1,HIGH);

   digitalWrite(r2,HIGH);

}

void right()
{

   digitalWrite(l1,HIGH); 

   digitalWrite(l2,LOW);

   digitalWrite(r1,HIGH);

   digitalWrite(r2,HIGH);

   delay(100);

   digitalWrite(l1,HIGH); 

   digitalWrite(l2,HIGH);

   digitalWrite(r1,HIGH);

   digitalWrite(r2,HIGH);

}

void baseright()
{

   digitalWrite(b1,HIGH); 

   digitalWrite(b2,LOW);

   delay(50);

   digitalWrite(b1,HIGH);

   digitalWrite(b2,HIGH);   

}

void baseleft()
{

   digitalWrite(b1,LOW); 

   digitalWrite(b2,HIGH);

   delay(50);

   digitalWrite(b1,HIGH);

   digitalWrite(b2,HIGH);   

}

void armaup()
{

  digitalWrite(arma1,LOW);

  digitalWrite(arma2,HIGH);

  delay(50);

  digitalWrite(arma1,HIGH);

  digitalWrite(arma2,HIGH); 

}

void armadown()
{

  digitalWrite(arma1,HIGH);

  digitalWrite(arma2,LOW);

  delay(50);

  digitalWrite(arma1,HIGH);

  digitalWrite(arma2,HIGH); 

}

void armbup()
{

  digitalWrite(armb1,LOW);

  digitalWrite(armb2,HIGH);

  delay(50);

  digitalWrite(armb1,HIGH);

  digitalWrite(armb2,HIGH);

}

void armbdown()
{

  digitalWrite(armb1,HIGH);

  digitalWrite(armb2,LOW);

  delay(50);

  digitalWrite(armb1,HIGH);

  digitalWrite(armb2,HIGH);

}

## Built sub system photo

![](https://user-images.githubusercontent.com/46111182/57349807-20fddb80-7179-11e9-8dd9-87d70cacc6cf.jpeg)