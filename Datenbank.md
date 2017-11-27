In dem Projekt hat man sich auf Nutzung einer MongoDB geeinigt. Diese ist leicht zu verwerden und bietet eine gute Schnittstelle zur Nutzung mit einem JavaScript-Backends.

## Einrichtung (Windows)
Zunächst muss MongoDB installiert werden. Den Download findet man hier: https://www.mongodb.com/download-center#community
Anschließend führt man die heruntergeladene MSI-Datei aus. Es kann die Komplett-Installation ausgewählt werden.

Zum Starten der MongoDB schreibt man sich am besten ein Skript, in dem folgendes ausgeführt wird. Durch das Skript werden die Logs direkt in die Konsole ausgegeben.
>"C:\Program Files\MongoDB\Server\3.4\bin\mongod.exe"

Damit die MongoDB weiß, wo sie die Daten auf die Festplatte legen kann, muss noch ein Verzeichnis erstellt werden. Das Standard-Verzeichnis ist:
>\data\db\

Zusätzlich wird zur Nutzung von MongoDB Robo 3T ([Link](http://blog.robomongo.org/)) empfohlen. Damit erhält man eine Oberfläche zur Arbeit mit MongoDB.

## Wichtige Funktionen im Code
Alle Funktionen, die verwendet werden, sind im Code kommentiert. Hier folgt nur eine kleine Übersicht:

| Funktion | Nutzen |
| ------------- | ------------- |
| getPic | Gibt das Base64-kodierte Bild zurück, welches für einen Nutzer hinterlegt ist. Dies kann in Zukunft für den Fingerabdruck oder das Gesichtbild genutzt werden. |
| setEntryTime | Zum setzen des Zeitstempels, wann ein Nutzer eintritt. |
| addRemainingTime | Zum Hinzufügen von Zeit zu einem Nutzer. |
| calculateRemainingTime | Zum Berechnen der restlich verbleibenden Zeit des Nutzers. |
| getRemainingTime | Gibt die restlich verbleibende Zeit eines Nutzer zurück. |
| addUser | Zum hinzufügen eines Nutzers in die Datenbank |