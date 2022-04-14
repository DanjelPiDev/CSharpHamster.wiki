# Quest Events

Quest Events können im Script "QuestEvents" hinzugefügt werden.

Beispiel:

```csharp
public void NewQuestEvent(Quest quest)
{ 
     // Quest event... 
}
```

Die Quest Events befinden sich im GameObject "QuestEvents":

![Hierarchie_QuestEvents](https://user-images.githubusercontent.com/103567242/163219294-41ff43ee-6e8c-496a-a7ef-124707b947d6.png)


***
## Quest Event zu einer Quest hinzufügen

Klicke auf eine Quest, anschließend musst Du dich entscheiden wann ein Event ausgelöst werden soll (Siehe in [Conditions](Conditions)):

![Inspector_QuestEvents](https://user-images.githubusercontent.com/103567242/163219658-704666ea-0c27-4223-ab4b-060c819bb8be.png)


Klicke hierzu auf das '+' Zeichen um ein Event hinzuzufügen und auf das '-' um das ausgewählte Event zu entfernen.
Nachdem du ein Event hinzugefügt hast müsste das bei dir ungefähr wie folgt aussehen:

![Inspector_AddEvent](https://user-images.githubusercontent.com/103567242/163214699-404b60bb-981b-4ccf-a3f1-0b81111e4d89.png)

Neben "None (Object)", musst du noch diesen Kreis anklicken. Hier wählst du dann das Prefab "QuestEvents" aus.
Als Function dann die Methode die ausgeführt werden soll, es wird dann ein "None (Quest)" dargestellt. Dort muss die Quest selber nochmal rein tun.

***
### OnAddGrain()

Führe das Event aus, sobald ein Hamster ein Korn aufgehoben hat.

***
### OnRemoveGrain()

Führe das Event aus, sobald ein Hamster ein Korn abgelegt.

***
### OnMove()

Führe das Event aus, sobald der Hamster sich bewegt.