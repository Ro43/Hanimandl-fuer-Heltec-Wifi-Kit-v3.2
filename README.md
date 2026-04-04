# Hanimandl-fuer-Heltec-Wifi-Kit-v3.2
Hanimandl für Heltec Wifi Kit v3.2

Der Heltec Wifi Kit V3.2 ist mit neuer Pinbelegung bzw. Funktionen der Ausgänge ausgestattet. Es wurden folgende Änderungen am Code durchgeführt und diese als Hardwarelevel 4 definiert:

Servo Steuerungspin auf Pin 1
Buzzer auf Pin 3

Start Button
  Vcc wird über Taster auf 6 geschaltet
  7 bleibt frei
  
  Stop Button
  Vcc wird über Taster auf 4 geschaltet
  5 bleibt frei
  
Pin 41 wird zusätzlich an +3.3 V gelegt


 Damit das Display funktioniert wurde folgender Code im Bereich bootscreen eingetragen
  
  pinMode(VEXT_POWER_CONTROL, OUTPUT);
  digitalWrite(VEXT_POWER_CONTROL, LOW);
  delay(200);
