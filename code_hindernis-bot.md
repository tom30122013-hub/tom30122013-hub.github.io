```cpp
#define TRIG 12
#define ECHO 11

int speedValue = 180;
int stopDistance = 5;

void setup() {
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);

  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);

  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
}

void loop() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  long duration = pulseIn(ECHO, HIGH, 30000);
  int distance = duration * 0.0343 / 2;

  if (distance > stopDistance && distance != 0) {
    digitalWrite(7, HIGH);
    digitalWrite(8, LOW);
    digitalWrite(9, HIGH);
    digitalWrite(10, LOW);

    analogWrite(5, speedValue);
    analogWrite(6, speedValue);
  }
  else {
    analogWrite(5, 0);
    analogWrite(6, 0);
  }
```



### [Lösung](loesung_hindernis-bot.md)


[Zurück zur Projektübersicht](hindernis-bot.md)
