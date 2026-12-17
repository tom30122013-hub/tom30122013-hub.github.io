```cpp
#include <Servo.h>

Servo servo;

void setup() {
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);

  servo.attach(11);
  servo.write(90);
}

void loop() {
  // Roboter fährt 1 Sekunde
  digitalWrite(7, HIGH);
  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  digitalWrite(10, LOW);

  analogWrite(5, 180);
  analogWrite(6, 180);
  delay(1000);

  // Roboter stoppt
  analogWrite(5, 0);
  analogWrite(6, 0);

  // Servo winkt
  winken();
}

void winken() {
  for (int i = 90; i <= 180; i++) {
    servo.write(i);
    delay(12);
  }

  for (int i = 180; i >= 0; i--) {
    servo.write(i);
    delay(12);
  }

  for (int i = 0; i <= 90; i++) {
    servo.write(i);
    delay(12);
  }
}
```

## Gesamtablauf

1. Arduino startet und bereitet die Anschlüsse vor.
2. Der Roboter fährt eine Sekunde vorwärts.
3. Die Motoren werden gestoppt.
4. Der Servo bewegt sich nach rechts.
5. Der Servo bewegt sich nach links.
6. Der Servo kehrt in die Mittelstellung zurück.
7. Der gesamte Ablauf beginnt erneut.





#### [Lösung](loesung_winke-bot.md)


[Zurück zur Projektübersicht](winke-bot.md)
