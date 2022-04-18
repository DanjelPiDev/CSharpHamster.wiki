# Conditions

To create a new condition, simply perform a right mouse button click in the project view in Unity-Engine. The default folder for all conditions is: 

```
Asstes/Objects/Quests/[Quest_name_folder]/Conditions/...
```

In the menu go to:

* Right Mouse button --> Create --> HamsterGame --> Quest --> Condition


The default name for a newly created item is "new Condition", change this name to whatever name you want. Subsequently, click on the newly created condition file, as a result, the inspector should look like this:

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