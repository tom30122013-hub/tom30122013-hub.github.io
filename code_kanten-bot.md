```cpp


#define SENSOR 4

void setup() {
  pinMode(5, OUTPUT);   // Linker Motor: Geschwindigkeit
  pinMode(6, OUTPUT);   // Rechter Motor: Geschwindigkeit

  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);

  pinMode(SENSOR, INPUT);
}

void loop() {

  if (digitalRead(SENSOR) == LOW) {

    // Beide Motorseiten vorwärts
    digitalWrite(7, HIGH);
    digitalWrite(8, LOW);
    digitalWrite(9, HIGH);
    digitalWrite(10, LOW);

    // Motoren einschalten
    analogWrite(5, 180);
    analogWrite(6, 180);

  } else {

    // Motoren stoppen
    analogWrite(5, 0);
    analogWrite(6, 0);
  }
}

```


#### [Lösung](loesung_kanten-bot.md)

[Zurück zur Projektübersicht](kanten-bot.md)
