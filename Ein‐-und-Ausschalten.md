Das Device hat keine dezidierten Ein- oder Ausschalter.

Aufgrund der Baugröße wurde ein Kompromiss eingegangen. Man kann das Device in den sogenannten Deep Sleep Modus versetzen. Ist es in dem Modus, dann sollte in der Praxis das Gerät mehrere Monate in der Schublade liegen können bis der Akku leer ist.

Für eine längere Zeit ist es natürlich auf möglich, einfach den Stecker des Akkus herauszusziehen um das Gerät einfach von der Stromversorgung zu trennen.

Die einzigen zwei Taster auf der Platine sind 

* RST - Reset
* 9 - Funktionstaster (Interne Bezeichnung PIN 9)

![Buttons vergrößert](https://github.com/hesspet/Nasreddins-Secret-Listener/blob/main/Images/wemos_pico_buttons.png)

WICHTIG: Soll das Gerät z.B. in Schrumpfschlauch eingeschrumpft werden, so muss man natürlich dafür sorgen, dass man diese zwei Taster weiterhin gut bedienen kann. Insbesondere wenn man das Board in den Programmierungsmodus setzen will. Hierzu müssen beide Taster getrückt werden. (Siehe Wiki:  Firmwarepdate)

## Einschalten (Taster RST - Reset)

Da das Gerät zum Beenden in den Deep Sleep Modus versetzt wird, erfolgt das "Aufwecken" einfach durch ein Druck auf die Reset Taste der ESP32 Platine. Das Gerät bootet dann und starten den Bluetooth Server. Dann kann vom Smartphone Client die Verbindung aufgebaut werden. Im Smartphone Client kann das Gerät mit der Funktion Scan gefunden werden. Dies jedes mal nach dem Start gemacht werden. In Plaung ist aktuell noch ein automatisch Reconnect seitens der Smartphone App. Dies ist aktuell noch nicht umgesetzt.

![Pfeil auf Button RST](https://github.com/hesspet/Nasreddins-Secret-Listener/blob/main/Images/device_on.png)

## Auschalten (Taster 9)

Das Ausschalten, also das Gerät in den Deep Sleep Modus versetzen, erfolgt durch das Drücken der zweiten Taste für mehr als 10 Sekunden. Nach dem Erreichen des Deep Sleep Modus erlischt die Betriebskontrolllampe. Ein erneutest Starten erfolgt dann wie im Absatze "Einschalten" beschrieben.

![Pfeil auf Taster 9](https://github.com/hesspet/Nasreddins-Secret-Listener/blob/main/Images/device_off.png)