# Item Events

You can add new item events in the script "ItemEvents".

Example:

```csharp
public void NewItemEvent(Item item)
{ 
    // Item event...
}
```

The item events are located in the game object "ItemEvents"

![Hierarchie_ItemEvents](https://user-images.githubusercontent.com/103567242/163210664-19fb03f6-0dfb-49a5-8a5c-437bd0bab5ee.png)

***
## Add item events to an item

Click on an item, afterwards, you have to decide when this event should be triggered:

![Inspector_ItemEvents](https://user-images.githubusercontent.com/103567242/163213704-23bd2fb4-0abc-4d4f-ac93-595aa10c51f5.png)

Simply, click on the "+" sign to add a new event, and the "-" sign to remove the currently selected event from the list.
After you added an event, the window should look like this:

![Inspector_AddEvent](https://user-images.githubusercontent.com/103567242/163214699-404b60bb-981b-4ccf-a3f1-0b81111e4d89.png)

Next to "None (Object)", you have to press the small circle. Select the Prefab "ItemEvents".
For function, you have to select the method which should be executed on this event. After you selected a method, there should appear a field that says "None (Item)". In there, you have to insert the item itself again (File).

***
### OnEquip()

Execute the event, after the hamster is equipped with this item.

***
### OnUnequip()

Execute the event, after the hamster unequipped this item.

***
### OnUse()

Execute the event, after the hamster used this item (Consumable).
Not compatible with "Equippable" items.