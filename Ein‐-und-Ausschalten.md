Das Device hat keine dezidierten Ein- oder Ausschalter.

Aufgrund der Baugröße wurde ein Kompromiss eingegangen. Man kann das Device in den sogenannten Deep Sleep Modus versetzen. Ist es in dem Modus, dann sollte in der Praxis das Gerät mehrere Monate in der Schublade liegen können bis der Akku leer ist.

Für eine längere Zeit ist es natürlich auf möglich, einfach den Stecker des Akkus herauszusziehen um das Gerät einfach von der Stromversorgung zu trennen.

## Einschalten (RST - Reset)

Da das Gerät zum Beenden in den Deep Sleep Modus versetzt wird, erfolgt das "Aufwecken" einfach durch ein Druck auf die Reset Taste der ESP32 Platine. Das Gerät bootet dann und starten den Bluetooth Server. Dann kann vom Smartphone Client die Verbindung aufgebaut werden. Im Smartphone Client kann das Gerät mit der Funktion Scan gefunden werden. Dies jedes mal nach dem Start gemacht werden. In Plaung ist aktuell noch ein automatisch Reconnect seitens der Smartphone App. Dies ist aktuell noch nicht umgesetzt.

![alt](https://github.com/hesspet/Nasreddins-Secret-Listener/blob/main/Images/device_on.png)

## Auschalten ()

Das Ausschalten, also das Gerät in den Deep Sleep Modus versetzen, erfolgt durch das Drücken der zweiten Taste für mehr als 10 Sekunden. Nach dem Erreichen des Deep Sleep Modus erlischt die Betriebskontrolllampe. Ein erneutest Starten erfolgt dann wie im Absatze "Einschalten" beschrieben.

![alt](https://github.com/hesspet/Nasreddins-Secret-Listener/blob/main/Images/device_off.png)