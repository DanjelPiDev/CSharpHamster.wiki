# Quests
***
Weitere Themen zu Quests:
- [[Conditions]]
- [[Quest%20Events]]
***
Um eine neue Quest zu erstellen, mache eine rechte Maustaste in Unity im Projekt Ordner (Standard Ordner für Quests: Asstes/Objects/Quests/"QuestName"/)
* Rechte Maustaste --> Create --> HamsterGame --> Quest --> Quest

Nachdem Du die Datei erstellt hast, kannst du ihr noch einen Namen geben, default name ist "new Quest". Klicke anschließend auf die neu erstellte Datei. Du solltest nun im Inspector sowas sehen:

![Inspector_Quest](https://user-images.githubusercontent.com/103567242/163179548-ebd1e958-9f14-4638-890b-a3b660bd95ef.png)

Erläuterung zu den einzelnen Punkten:
| Name        | Datentyp           | Beschreibung  |
| ------------- |:-------------:| :-----:|
| **QuestName**      | string | Name der Quest. |
| **QuestDescription**      | string | Beschreibung der Quest, wird dann später im Questlog dargestellt. |
| **StageDescription**      | string | Beschreibung der Queststage, wird dann später im QuestStagelog dargestellt. (Main Screen) |
| **Condition**      | Condition | Welche Bedingungen besitzt die Quest? |
| **QuestDone**      | bool | Wenn die Bedingungen der Condition erfüllt wurden. |
| **QuestFailed**      | bool| Wenn die Bedingungen der Condition nicht mehr erfüllt werden können. |

Eine Quest funktioniert natürlich nicht ohne eine Abbruchbedingung, weiteres zu den Bedingungen im Kapitel [Conditions](Conditions).

Nachdem Du alles eingestellt hast, musst Du das Item noch in den Manager einfügen, klicke dazu in der Level Hierarchie (Links) einmal auf das GameObject "Manager".

![Inspector_Manager](https://user-images.githubusercontent.com/103567242/163173331-612f348c-917a-403f-af0b-900e223f7eb3.png)

Auf der rechten Seite müsstest Du dann runterscrollen, bis Du die Komponente "Quest Collection" findest.

![Inspector_QuestCollection](https://user-images.githubusercontent.com/103567242/163186191-ea9fc8e3-f9e2-46a6-8558-eabc8cc34aad.png)

Klicke hier auf das "+" zeichen und füge deine Quests hinzu. Du musst anschließend nichts mehr machen, bei Spielstart werden die Infos automatisch ausgelesen.