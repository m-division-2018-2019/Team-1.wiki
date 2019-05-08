# PROGRAM
int a = 8;

int b = 6;

int c = 5;

int d = 9;

int e = 7;

int f = 4;

char incomingchar = NULL;


void setup()
 
{

  pinMode(a,OUTPUT);

  pinMode(b,OUTPUT);

  pinMode(c,OUTPUT);

  pinMode(d,OUTPUT);

  pinMode(e,OUTPUT);

  pinMode(f,OUTPUT);

  Serial.begin(9600);

  Serial.print("serial ready ...");

}


void loop()
 
{
  if(Serial.available()>0)

  {

    incomingchar = Serial.read();

    Serial.print("characters to be converted : ");

    Serial.println(incomingchar);

    if(incomingchar >='A' && incomingchar <='Z')

    {

      incomingchar = incomingchar+32;

    }

  }

  switch(incomingchar)

  {

    case 'a':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      break;

    case 'b':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

    case 'c':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,HIGH);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

    case 'd':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

    case 'e':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'f':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,LOW);

      digitalWrite(d,HIGH);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'g':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,LOW);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'h':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'i':

      digitalWrite(a,LOW);

      digitalWrite(b,HIGH);

      digitalWrite(c,LOW);

      digitalWrite(d,HIGH);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'j':

      digitalWrite(a,LOW);

      digitalWrite(b,HIGH);

      digitalWrite(c,LOW);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'k':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

. 
      digitalWrite(c,HIGH);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'l':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,HIGH);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'm':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'n':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'o':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,HIGH);

      digitalWrite(d,LOW);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'p':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'q':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'r':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,HIGH);

      digitalWrite(d,LOW);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 's':

      digitalWrite(a,LOW);

      digitalWrite(b,HIGH);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 't':

      digitalWrite(a,LOW);

      digitalWrite(b,HIGH);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,LOW);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'u':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,HIGH);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,HIGH);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'v':

      digitalWrite(a,HIGH);

      digitalWrite(b,HIGH);

      digitalWrite(c,HIGH);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,HIGH);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'w':

      digitalWrite(a,LOW);

      digitalWrite(b,HIGH);

      digitalWrite(c,LOW);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,HIGH);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'x':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,LOW);

      digitalWrite(f,HIGH);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'y':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,HIGH);

      digitalWrite(d,HIGH);

      digitalWrite(e,HIGH);

      digitalWrite(f,HIGH);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     case 'z':

      digitalWrite(a,HIGH);

      digitalWrite(b,LOW);

      digitalWrite(c,HIGH);

      digitalWrite(d,LOW);

      digitalWrite(e,HIGH);

      digitalWrite(f,HIGH);

      delay(1000);

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

      break;

     default:

      digitalWrite(a,LOW);

      digitalWrite(b,LOW);

      digitalWrite(c,LOW);

      digitalWrite(d,LOW);

      digitalWrite(e,LOW);

      digitalWrite(f,LOW);

  }

}
