The ultrasonic sensor will detect the distance between object and the sensor. The logic of mouse clicking implemented by ultrasonic sensor is that if the finger is close to the sensor, it will trigger the click. It works fine and will work at any time anywhere. (I was thinking about photoresistor before, but photoresistor will not work at dark place or at night.
## code ultrasonic
const int trig = 5;

const int echo = 6;

long duration;

int distance;

void setup() {

pinMode(trig, OUTPUT); 

pinMode(echo, INPUT);


}

void loop() {


digitalWrite(trig, LOW);


  delayMicroseconds(2);


  // Sets the trigPin on HIGH state for 10 micro seconds

  digitalWrite(trig, HIGH);

 delayMicroseconds(10);

  digitalWrite(trig, LOW);

//   Reads the echoPin, returns the sound wave travel time in microseconds

  duration = pulseIn(echo, HIGH);

  distance = duration * 0.034 / 2;


}