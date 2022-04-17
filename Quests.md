# Quests
***
More topics about Quests:
- [[Conditions]]
- [[Quest Events]]
***
To create a new quest, simply perform a right mouse button click in the project view in Unity-Engine. The default folder for all items is: 

```
Asstes/Objects/Quests/[Quest_name_folder]/...
```

In the menu go to:

* Right Mouse button --> Create --> HamsterGame --> Quest --> Quest


The default name for a newly created item is "new Quest", change this name to whatever name you want. Subsequently, click on the newly created quest file, as a result, the inspector should look like this:

![Inspector_Quest](https://user-images.githubusercontent.com/103567242/163179548-ebd1e958-9f14-4638-890b-a3b660bd95ef.png)

Explanation of the properties:
| Name        | Datatype           | Description |
| ------------- |:-------------:| :-----:|
| **QuestName**      | string | Name of the Quest. |
| **QuestDescription**      | string | Description of the quest gets displayed in questlog (Questlog not implemented yet). |
| **StageDescription**      | string | Description of the current queststage, gets displayed in the questlog (Main Screen). |
| **Condition**      | Condition | What conditions does this quest has? |
| **QuestDone**      | bool | If the conditions are fullfilled. |
| **QuestFailed**      | bool| If it is no longer possible to fullfill the condition. |

Eine Quest funktioniert natürlich nicht ohne eine Abbruchbedingung, weiteres zu den Bedingungen im Kapitel [Conditions](Conditions).

Nachdem Du alles eingestellt hast, musst Du das Item noch in den Manager einfügen, klicke dazu in der Level Hierarchie (Links) einmal auf das GameObject "Manager".

![Inspector_Manager](https://user-images.githubusercontent.com/103567242/163173331-612f348c-917a-403f-af0b-900e223f7eb3.png)

Auf der rechten Seite müsstest Du dann runterscrollen, bis Du die Komponente "Quest Collection" findest.

![Inspector_QuestCollection](https://user-images.githubusercontent.com/103567242/163186191-ea9fc8e3-f9e2-46a6-8558-eabc8cc34aad.png)

Klicke hier auf das "+" zeichen und füge deine Quests hinzu. Du musst anschließend nichts mehr machen, bei Spielstart werden die Infos automatisch ausgelesen.