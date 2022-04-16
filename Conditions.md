# Conditions

Um eine neue Condition zu erstellen, mache eine rechte Maustaste in Unity im Projekt Ordner (Standard Ordner für Conditions: Asstes/Objects/Quests/"QuestName"/Conditions/)
* Rechte Maustaste --> Create --> HamsterGame --> Quest --> Condition

Nachdem Du die Datei erstellt hast, kannst du ihr noch einen Namen geben, default name ist "new Condition". Klicke anschließend auf die neu erstellte Datei. Du solltest nun im Inspector sowas sehen:

![Inspector_Condition](https://user-images.githubusercontent.com/103567242/163184078-a7641210-fce0-4413-8e94-eeb3627ef9c3.png)

Erläuterung zu den einzelnen Punkten:
| Name        | Datentyp           | Beschreibung  |
| ------------- |:-------------:| :-----:|
| **PickUpAllGrains**      | bool| Sollen alle Körner aufgehoben werden? |
| **NeedSpecificAmountOfGrains**      | bool | Soll eine bestimmte Anzahl an Körner auf jedem Feld liegen? |
| **SpecificAmountOfGrains**      | int | Wieviele Körner sollen jeweils auf einem Feld sein? |
| **HasLimitedEndurance**      | bool | Sollen die Hamster nur eine bestimmte Anzahl von Ausdauer besitzen? |
| **MaxEndurancePoints**      | int | Was ist die maximale Anzahl der Ausdauerpunkte? |
| **DisplayEndurance**      | bool | Sollen die Ausdauerpunkte ingame dargestellt werden? |
| **FindExit**      | bool | Soll ein Hamster ein gewisses Feld erreichen? |
| **NeedToFindExit**      | bool | Klicken um die Referenzierung freizuschalten und um den Exit Trigger zuweisen zu können. |
| **ExitTransform**      | Transform | Der Transform des Exit Triggers |
| **OnAddGrain()**      | UnityEvent | Was soll beim aufheben eines Korns passieren? |
| **OnRemoveGrain()**      | UnityEvent | Was soll beim ablegen eines Korns passieren? |
| **OnMove()**      | UnityEvent | Was soll bei einer Bewegung passieren? |

Nachdem Du alles nach deinen wünschen eingestellt hast, kannst du die Condition der Quest zuweisen, wie im Kapitel [Quests](Quests) beschrieben.