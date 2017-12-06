Der Socket-Server wird mit node.js und dem Modul 'ws' realisiert. Die Clients werden in Python geschrieben und verwenden die Socket-Implementierung [websocket-client 0.44.0](https://pypi.python.org/pypi/websocket-client/)

Der Socket-Server wird mit der Anwendung gestartet und wartet auf Verbindungen von Clients. Jedes Zugangstor verbindet sich als eigener Client zum Server. Die Clients können nur direkt mit dem Server kommunizieren, der Server hingegen kann Nachrichten an einzelne Clients oder als Broadcast an alle verbundenen Clients schicken.

Die Daten werden als JSON verschickt und können folgende Inhalte haben.
# Client -> Server:

| JSON Attribut | Datentyp | Beschreibung |
| --- | --- | --- |
| user | String | ID des Besuchers. Die ID wird von der Karte eingelesen. Es handelt sich um eine 10 oder 13-stellige EAN codierte Zahl |
| entry | Boolean | Beschreibt, ob der Besucher den Park durch das Tor betreten (true) oder verlassen (false) will |
| time | Float | Der aktuelle Zeitpunkt zu dem der Besucher das Tor verwendet hat. [(Unixzeit)](https://de.wikipedia.org/wiki/Unixzeit) |

Beispiel:
`{
    user : '9783238423',
    entry : true,
    time : 1512566524.54
}`
# Server -> Client:

| JSON Attribut | Datentyp | Beschreibung |
| --- | --- | --- |
| user | String | ID des Besuchers. Die ID wird von der Karte eingelesen. Es handelt sich um eine 10 oder 13-stellige EAN codierte Zahl |
| success | Boolean | Zeigt an, ob der Besucher zu der angeforderten Aktion (z.B. in den Park eintreten) berechtigt ist. |
| remaining_time | Integer | Die verbleibenden Minuten, die der Besucher noch im Park verbringen kann.]|

Beispiel:
`{
    user : '97832384234',
    success : true,
    remaining_time : 52
}`