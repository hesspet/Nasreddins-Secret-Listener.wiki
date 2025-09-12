## TODO

- Releases:
  - ESP Code für einen einfachen Upload zur Verfügung stellen, so das ein unbedarfter Anwender diesen Teil nicht selbst kompilieren muss
  - Google Android APK erstellen ggf. in die Paystore stellen (koste leider auch wieder Geld)
- Möglichkeit zur Magnet-Kalibrierung direkt vom Smartphone aus (==TBD==)
- Sammlung von Kunststückideen, z. B.:
  - „Which Hand“ – der Klassiker (==Video TBD==)
  - „Nasreddin zaubert“ (==Video TBD==)
  - TODO: Weitere Anwendungen
- Smartwatch als Bluetooth Client erstellen. Direktverbindung von Smartwatch zu Device ohne "Mann in the Middle(Smartphone)"
- Zentrale Konfigurationsdatei einbinden, so dass UID Änderungen automatisch in beiden Anwendungsteilen (Smartphone Companion und ESP32 Device) vorhanden sind.

## Erledigt

- Umstellung des ESP32 Boards auf das Board **Wemos Lolin C3 PICO ESP32-C3**. Dieses Board erfüllt alle Anforderungen die man für das Projekt benötigt.
- Prototyp erststellen
- Notifikation an Smartwach weitergeben
- Anbindung per Bluetooth LE, Kommunikation zwischen ESP32 Device und Smartphone
- ~~Umstellung auf Seeed Stud********io XIAO ESP32S3 mit integriertem Akkuanschluss und Ladeschaltung  
  Quelle: <https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/> - Wurde verworfen, da diese Platine nicht alle notwendigen Features bereitstellt.~~
- Entwicklung einer Smartphone-App als ~~Progressive Web App (PWA)~~ oder alternativ als MAUI-App
  - PWA wurde verworfen, da die Ansteuerung von Bluetooth nicht zu meiner Zufriedenheit gelöst werden konnte. (VERWORFEN)
  - Der Ansatz via MAUI hat sich als deutlich einfacher erwiesen  
