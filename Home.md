# GDC_CSharpHamster
C#-Hamster für GDC

***
# Setup
Um den C#-Hamster auf eurem PC zum laufen zu bekommen müsst Ihr zunächst das gesamte Projekt herunterladen. Anschließend alles entpacken, merkt euch auch den Ordner, wo Ihr es entpacken werdet.
Jetzt müsst Ihr nur noch UnityHub starten.

* Falls Ihr UnityHub noch nicht installiert habt, geht auf folgende Seite (Wählt euer OS): [https://unity.com/download](https://unity.com/download)

## Importiere das Projekt
Nachdem Ihr UnityHub installiert habt, könnt Ihr UnityHub starten. Es sollte ungefähr so aussehen:
![UnityHub_Empty](https://user-images.githubusercontent.com/103567242/163169324-e12be060-1858-4150-a649-496e57e1288e.png)

Jetzt nur noch den "Open" Button oben rechts einmal anklicken und wählt den Ordner aus, was Ihr nach dem entpacken vorhin erhalten habt.
### Version
Nach dem importieren kann es vorkommen das Unity euch eine Warnmeldung gibt, das Ihr eine andere Unity Version verwendet. Das ist nicht weiters schlimm, wählt einfach "Choose another Version", danach sollte alles von alleine gehen.

Falls Ihr ein anderes Betriebssystem als Windows verwendet, könnte ein weiterer Warnhinweis auftauchen, der sagt das die Build Settings nicht auf euer Betriebssystem passt. Fahrt einfach hier nochmal fort und Unity erledigt den Rest von alleine
***
# Arbeiten mit der UnityEngine und dem C#-Hamster
In diesem Abschnitt werde ich euch Step-by-Step erklären wie Ihr sachen wie Items, Quests, Quest Conditions erstellen könnt und auf was Ihr achten müsst.
## Items
Um ein neues Item zu erstellen, macht eine rechte Maustaste in Unity im Projekt Ordner (Standard Ordner für Items: Asstes/Objects/Items/)
* Rechte Maustaste --> Create --> HamsterGame --> Items --> Item

Der Standardname des Items ist "New Item", ändert diesen nach belieben. Klickt anschließend auf die neu erstellte Datei, im Inspector solltet Ihr dann folgendes sehen: 
![ItemInspector](https://user-images.githubusercontent.com/103567242/163169299-c046baf7-2a35-488b-99ad-867716cf10f9.png)
Zu beachten:
* Jede Id muss einzigartig sein, also aufpassen das Ihr keine doppelten Id's vergebt
* Nachdem Ihr alles eingestellt habt, müsst Ihr das Item im Manager hinzufügen, dazu mehr in "HamsterGameManager"

Erläuterung zu den einzelnen Punkten:
| Name        | Datentyp           | Beschreibung  |
| ------------- |:-------------:| :-----:|
| **Id**      | int | Einzigartig für jedes Item. |
| **Name**      | string      |   Dieser Name wird ingame dann so angezeigt. Falls man das Item auch auf dem Feld platzieren möchte, muss der Tilename diesem Namen entsprechen. |
| **ItemImage** | sprite      |    Bild für das Item, wird mit diesem Sprite in der Welt und im Inventar dargestellt. Darf nicht null sein! |
| **Description**  |   string             |     (Optional) Beschreibung was das Item macht.             |
|  **Type**            |     enum           |     Equippable oder Usable             |
|  **CanChangeHamsterValues**            |     bool           |      Kann dieses Item die Werte, wie Leben, Ausdauer beeinflussen?            |
|  **HealValue**            |   int             |   Heile die Lebenspunkte des Hamsters um diese Anzahl |
|  **DamageValue**           |   int             |   Schade die Lebenspunkte des Hamsters um diese Anzahl |
|  **EnduranceHealValue**            |     int           |  Heile die Ausdauerpunkte des Hamsters um diese Anzahl|
|  **EnduranceDamageValue**            |    int            |     Schade die Ausdauerpunkte des Hamsters um diese Anzahl              |  
| **IsEquipment** | bool | Kann dieses Item ausgerüstet werden? (Falls Type=Consumable, wird dieser bool ignoriert!) |
| **EquipType** | enum | None, Head, Hands, Foot, Extra 1, Extra 2 (Wo soll das Item ausgerüstet werden?) |
| **BuyPrice** | int | Wie teuer ist dieses Item wenn man es kaufen möchte? |
| **SellPrice** | int | Wie viel erhält man beim Verkauf von diesem Item? |
| **StackAmount** | int | Wieviele Items können im Inventar aufeinandergestapelt werden. |
| **SlotId** | int | NICHT EDITIEREN! Wird automatisch in Laufzeit bestimmt. |
| **HasSpecialEffects** | bool | Besitzt das Item Special Effekte wie schneller laufen etc.? |
| **MoveSpeed** | int | Beeinflusse die Schritte die der Hamster pro bewegung vor geht. |
| **OnEquip()** | UnityEvent | Was soll passieren, wenn der Hamster dieses Item ausrüstet? |
| **OnUnequip()** | UnityEvent | Was soll passieren, wenn der Hamster dieses Item ablegt? |
| **OnUse()** | UnityEvent | Was soll passieren, wenn der Hamster dieses Item verwendet? (Consumable) |