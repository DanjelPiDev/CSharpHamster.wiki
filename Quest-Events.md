# Quest Events

You can add new quest events in the script "QuestEvents".

Example:

```csharp
public void NewQuestEvent(Quest quest)
{ 
     // Quest event... 
}
```

The quest events are located in the "QuestEvents" game object:

![Hierarchie_QuestEvents](https://user-images.githubusercontent.com/103567242/163219294-41ff43ee-6e8c-496a-a7ef-124707b947d6.png)


***
## Add a Quest Event to a Quest

Click onto the quest file, after that, you have to decide when a specific event should be triggered (See [Conditions](Conditions)):

![Inspector_QuestEvents](https://user-images.githubusercontent.com/103567242/163219658-704666ea-0c27-4223-ab4b-060c819bb8be.png)

Simply, click on the "+" sign to add a new event, and the "-" sign to remove the currently selected event from the list.
After you added an event, the window should look like this:

![Inspector_AddEvent](https://user-images.githubusercontent.com/103567242/163214699-404b60bb-981b-4ccf-a3f1-0b81111e4d89.png)

Next to "None (Object)", you have to press the small circle. Select the Prefab "QuestEvents".
For function, you have to select the method which should be executed on this event. After you selected a method, there should appear a field that says "None (Quest)". In there, you have to insert the quest itself again (File).

***
### OnAddGrain()

Execute this event, if the hamster picks up one or more grains.

***
### OnRemoveGrain()

Execute this event, if the hamster drops one or more grains.

***
### OnMove()

Execute this event, if the hamster moved.