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
### Python PIP für Python installieren
````
sudo apt-get update
sudo apt-get -y upgrade
sudo apt install python3-pip
````
###  Bot installieren
````
sudo python3 -m pip install eazebot
````
- In ein Wunschverzeichnis wechseln und dort folgendes ausführen um die Konfigurationsdateien zu kopieren
````
python3 -c "from eazebot.EazeBot import copyJSON; copyJSON()"
````
- der Ordner sollte nun _APIs.json_, _botConfig.json_, _updateBot.bat_ und _startBotScript.py_ enthalten, was man mit dem `ls` Befehl checken kann.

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

### Starten des Bots:
````
python3 startBotScript.py // Starten des Bots
````
### Fertig
- Über den Telegram kann nun mit dem Bot komuniziert werden
- Falls Putty beendet bzw. geschlossen wird ist auch der Bot bzw. Eazebot beendet.    
1. Abhilfe schafft z.B. https://wiki.ubuntuusers.de/Screen/
z.B. nach Neustart von Putty
2. screen -S xyz //neue Sitzung mit Namen xyz wird innerhalb Putty gestartet und verwendet
3. dann dort den Bot starten (siehe Schritt _Updaten und Starten vom Bot_)

- Putty kann nun geschlossen werden ohne dass der Bot beendet wird

### Updaten
Vergesst nicht regelmäßig euren Bot mit folgendem Befehl upzudaten:
````
sudo python3 -m pip install eazebot --upgrade
````