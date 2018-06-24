_Anleitung geschrieben von Algo (vielen Dank!), modifiziert von Marcel_

## Vorraussetzung:

- Erstellen eines AWS: Ubuntu Server 16.04 LTS (HVM)

- Putty Terminalprogramm Zugriff per SSH https://putty.org/
- Puttygen https://putty.org/ (zur Verwendung des Schlüss        
Einrichtung dazu siehe: https://docs.aws.amazon.com/de_de/AWSEC2/latest/UserGuide/putty.html


## Benötigte Daten zum Einrichten:
- Public DNS (Ipv4): z.B. ec2-18-245-32-21.us-east-2.compute.amazonaws.com
- Telegram API (siehe Bot configuration)
- Telegram UserID (siehe Bot configuration)
- API-Schlüssel der jeweiligen Exchanges

## Schritte
### Verbindung per Putty zu AWS aufbauen:
- Standardpasswort: ubuntu
- Ubuntu einrichten und Git herunterladen:
````
sudo apt-get update    //Ubuntu updaten
sudo apt-get upgrade    //Ubuntu upgraden
sudo apt-get install git // Git installieren
````
###  Bot herunterladen und Verzeichnis wechseln
- Anmerkung: Dies entspricht der Installation durch herunterladen, eine Alternative ist pip zu nutzen (siehe [hier](https://github.com/MarcelBeining/EazeBot#installing) )
````
git clone git://github.com/MarcelBeining/EazeBot.git  // Bot herunterladen
cd EazeBot // Wechsel ins Verzeichnis EazeBot
cd eazebot // Wechsel ins Verzeichnis eazebot
````
###  Daten für den Bot eintragen
````
nano APIs.Json //Exchanges einrichten
````
- ungenutze Exchanges rauslöschen oder hinzufügen (siehe auch Listenlink aus https://github.com/MarcelBeining/EazeBot )
- In Nano kann mit der rechten Maustaste die Zwischenablage von Windows z.B. in das Terminalfenst eingefügt werden. Mit Strg+K zum ausschneiden von Zeilen, Strg+U zum einfügen dieser Zeilen
nach Dateneingabe „STRG X“ Datei beenden, y Änderungen speichern, enter

### Analog dazu den Telegram Bot einrichten
````
nano botConfig.json
````
### Python Version 3 installieren
````
sudo apt install python3-pip
````
### Eazebot installieren
````
cd //wechsel ins Hauptverzeichnis
cd EazeBot //wechsel ins EazeBot-Verzeichnis
sudo python3 setup.py install // installieren des Bots, dauert etwas
````
- mit STRG Z kann dann aus Python zurück zur Konsole gesprungen werden

### Starten des Bots:
````
cd eazebot // Verzeichniswechsel
python3 EazeBot.py // Starten des Bots
````
### Fertig
- Über den Telegram kann nun mit dem Bot komuniziert werden
- Falls Putty beendet bzw. geschlossen wird ist auch der Bot bzw. Eazebot beendet.    
1. Abhilfe schafft z.B. https://wiki.ubuntuusers.de/Screen/
z.B. nach Neustart von Putty
2. screen -S xyz //neue Sitzung mit Namen xyz wird innerhalb Putty gestartet und verwendet
3. dann dort den Bot starten (siehe Schritt _Updaten und Starten vom Bot_)

- Putty kann nun geschlossen werden ohne dass der Bot beendet wird