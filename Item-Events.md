# Item Events

Item Events können im Script "ItemEvents" hinzugefügt werden.

Beispiel:

```csharp
public void NewItemEvent(Item item)
{ 
    // Item event...
}
```

Die Item Events befinden sich im GameObject "ItemEvents":

![Hierarchie_ItemEvents](https://user-images.githubusercontent.com/103567242/163210664-19fb03f6-0dfb-49a5-8a5c-437bd0bab5ee.png)

***
## Item Event zu einem Item hinzufügen

Klicke auf ein Item, anschließend musst Du dich entscheiden wann ein Event ausgelöst werden soll:

![Inspector_ItemEvents](https://user-images.githubusercontent.com/103567242/163213704-23bd2fb4-0abc-4d4f-ac93-595aa10c51f5.png)

Klicke hierzu auf das '+' Zeichen um ein Event hinzuzufügen und auf das '-' um das ausgewählte Event zu entfernen.
Nachdem du ein Event hinzugefügt hast müsste das bei dir ungefähr wie folgt aussehen:

![Inspector_AddEvent](https://user-images.githubusercontent.com/103567242/163214699-404b60bb-981b-4ccf-a3f1-0b81111e4d89.png)

Neben "None (Object)", musst du noch diesen Kreis anklicken. Hier wählst du dann das Prefab "ItemEvents" aus.
Als Function dann die Methode die ausgeführt werden soll, es wird dann ein "None (Item)" dargestellt. Dort muss das Item selber nochmal rein.

***
### OnEquip()

Führe das Event aus, sobald der Hamster das Item ausrüstet.

***
### OnUnequip()

Führe das Event aus, sobald der Hamster das ausgerüstete Item wieder ablegt.

***
### OnUse()

Führe das Event aus, sobald der Hamster das Item verwendet (Consumable). Nicht kompatibel mit Items die als "Equippable" markiert sind.