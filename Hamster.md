# Hamster

<img src="https://user-images.githubusercontent.com/103567242/163191719-2c2a9d08-e639-45e3-ba6f-c75ee8837e02.png" width="100">
<img src="https://user-images.githubusercontent.com/103567242/163191722-e1480e2e-51b4-497e-aaf6-505bb20a215d.png" width="100">
<img src="https://user-images.githubusercontent.com/103567242/163191725-37ec2d92-adc2-470d-8005-8ca0b5014922.png" width="100">
<img src="https://user-images.githubusercontent.com/103567242/163191726-1c5dfdf3-78d0-417f-a0ad-8b24d7597156.png" width="100">

Hier findest Du eine Übersicht über alle vorhandenen Methoden die der Hamster besitzt.

***
### AddItem
| Methode        | Beschreibung |
| ------------- |:-------------|
| AddItem(string itemName, int amount = 1)| Füge dem Inventar ein Item hinzu (Default amount = 1). |
| AddItem(int itemId, int amount = 1)| |
| AddItem(Item item, int amount = 1)| |
***
### RemoveItem
Das Item muss sich im Inventar befinden, anonsten wird ein Error geworfen.
| Methode        | Beschreibung |
| ------------- |:-------------|
| RemoveItem(string itemName, int amount = 1)| Entferne ein Item, das sich im Inventar befindet (Default amount = 1). |
| RemoveItem(int itemId, int amount = 1)| |
| RemoveItem(Item item, int amount = 1)| |
***
### UseItem
Das Item muss sich im Inventar befinden, ansonsten wird ein Fehler geworfen und das Spiel wird pausiert.
| Methode        | Beschreibung |
| ------------- |:-------------|
| UseItem(string itemName, int amount = 1)| Verwende ein item (Default amount = 1). |
| UseItem(int itemId, int amount = 1)|  |
| UseItem(Item item, int amount = 1)| |
***
### Aktions Methoden
| Methode        | Beschreibung |
| ------------- |:-------------|
| DisplayName(bool b)| Bestimme ob der Name des Hamsters auf dem Feld angezeigt werden soll. (Über dem Kopf des Hamsters) |
| DisplayHealth(bool b)| Bestimme ob die Lebensanzeige des Hamsters auf dem Feld angezeigt werden soll (Über dem Kopf und unter dem Namen des Hamsters)|
| DamageHamster(int amount = 1)| Füge dem Hamster Schaden zu (Default amount = 1). |
| HealHamster(int amount = 1)| Heile den Hamster (Default amount = 1) |
| DamageEndurance(int amount = 1)| Füge der Ausdauer des Hamsters Schaden zu (Default amount = 1) |
| HealEndurance(int amount = 1)| Heile die Ausdauer des Hamsters (Default amount = 1) |
| DisplayInventory()| Schalte das Inventar An/Aus (Hängt vom derzeitigen Zustand ab) |
| Trade()| Starte einen Handel mit einem anderen Hamster, der sich vor diesem Hamster befindet.|
| Talk()| Starte eine Konversation mti einem anderen Hamster, der sich vor diesem Hamster befindet. |
| Move()| Bewege den Hamster in Blickrichtung nach vorne (Default bewegt sich der Hamster um einen Block weiter) |
| TurnLeft()| Drehe den Hamster gegen den Uhrzeigersinn (nach links; Norden -> Westen -> Süden -> Osten)  |
| PickUpGrain()| Hebe ein Korn auf, der Hamster muss darauf stehen. |
| DropGrain()| Lege ein Korn auf das Feldm, auf dem dieser Hamster steht. |
***
### Getter Methoden
| Methode        | Beschreibung |
| ------------- |:-------------|
| bool FrontIsClear()| return true wenn Weg frei ist, andernfalls false|
| bool IsOnGrain()| return true wenn der Hamster sich auf einem Korn befindet, andernfalls false |
| int GetGrainCount()| return Anzahl der Körner, die der Hamster besitzt. |
| Vector2Int GetHamsterPosition()| return Vector2Int, erhalte die aktuelle Position des Hamsters |
***
### Setter Methoden
| Methode        | Beschreibung |
| ------------- |:-------------|
| SetName(string name)| Setze den Namen des Hamsters. |
| SetX(int x)| Setze die aktuelle x-Koordinate des Hamsters. |
| SetColumn(int x)| Setze die aktuelle x-Koordinate des Hamsters. |
| SetY(int y)| Setze die aktuelle y-Koordinate des Hamsters |
| SetRow(int y)| Setze die akutelle y-Koordinate des Hamsters.|
| SetPosition(int x, int y)| Setze die aktuelle Position des Hamsters.|
| SetColor(Hamster.HamsterColor)| Verändere die Fellfarbe des Hamsters |
| SetGrainCount(int amount)| Verändere die Anzahl der Körner, die der Hamster besitzt. |
| SetPlayerControls(bool playerControl, bool cameraSnap = false)| Aktiviere / Deaktiviere die Spielerkontrolle (Spieler kann Bewegungen etc. steuern). kameraSnap is default = false, wenn true, dann verfolgt die Kamera den Spieler (Bei multiplayer unerwünscht).|
| SetEquipmentEffects(bool b)| Aktiviere / Deaktiviere die Effekte der Items. |
| SetEnduranceConsumption(bool b)| Aktiviere / Deaktiviere den Ausdauerverbrauch. |