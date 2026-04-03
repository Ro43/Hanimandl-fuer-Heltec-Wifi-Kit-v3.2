# Hanimandl-fuer-Heltec-Wifi-Kit-v3.2
Hanimandl für Heltec Wifi Kit v3.2

Der Heltec Wifi Kit V3.2 ist mit neuer Pinbelegung bzw. Funktionen der Ausgänge ausgestattet. Es wurden folgende Änderungen am Code durchgeführt und diese als Hardwarelevel 4 definiert:

Servo Steuerungspin auf Pin 1
Buzzer auf Pin 3

Alle im Code mit VCC gekennzeichneten Pins wurden zusätzlich an 3,3, V gelegt. Dies sind
Pin 5
Pin 7
Pin 41


 Damit das Display funktioniert wurde folgender Code im Bereich bootscreen eingetragen
  
  pinMode(VEXT_POWER_CONTROL, OUTPUT);
  digitalWrite(VEXT_POWER_CONTROL, LOW);
  delay(200);
