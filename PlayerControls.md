
![keyboard_Arrows](https://user-images.githubusercontent.com/103567242/163224759-8b8de985-ca0a-4e3b-8685-fc431fbf5a90.png)



# PlayerControls
***
Weitere Themen zu PlayerControls:
- [[Multiplayer (Lokal)]]
***

Die PlayerControls Komponente kannst Du im Manager finden. Klicke hierzu in der "Hierarchie" auf Manager:

![Inspector_Manager](https://user-images.githubusercontent.com/103567242/163173331-612f348c-917a-403f-af0b-900e223f7eb3.png)

Anschließend scrolle im Inespector auf der rechten Seite runter bis du die PlayerControls Kompenente gefunden hast:

![Inspector_PlayerControls](https://user-images.githubusercontent.com/103567242/163339890-9f43feb0-4792-4ac0-9aa0-3a33a75a8f08.png)


| Variable        | Datentyp | Beschreibung |
| -------------|------------- |:-------------|
| Multiplayer| bool | Aktiviere den Multiplayer. Es wird trotzdem überprüft ob 2 Spieler die Kontrolle besitzen, andernfalls wird dieser Wert wieder auf ```false``` gesetzt |
| Tastenzuweisungen| KeyCode | Fall (Multiplayer = ```false```): Zweite Taste ist eine Alternativbelegung. |
| | | Fall (Multiplayer = ```true```): Zweite Taste ist die Steuerung für den zweiten Spieler. |

Weitere Infos zum Multiplayer findest du [hier](Multiplayer&20(Lokal)).