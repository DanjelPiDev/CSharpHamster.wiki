# GDC_CSharpHamster
C#-Hamster für GDC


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
* Id
***
s