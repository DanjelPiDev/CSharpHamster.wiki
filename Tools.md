# Tools
 
In this course, we are going to work with three windows, which are part of the engine itself.
 
* Hierarchy (A list of all game objects placed in the world)
* Project (All Assets: Materials, Scripts, Textures, etc.)
* Tile Palette (Draw the world)
 
![UnityEditor](https://user-images.githubusercontent.com/103567242/163669249-fe1c361b-f331-4ce1-b3c6-0ccead9de9f7.png)
 
The Hierarchy and Project Window should already open from the beginning.
 
## Hierarchy
The Hierarchy is located on the left-hand side of the Unity Engine.
 
![Hierarchy](https://user-images.githubusercontent.com/103567242/163669018-1ae5470d-8a0e-4729-8ea0-4fa8acb08be6.png)
 
## Project
The Project Window is located at the bottom of the Unity Engine.
 
![Project](https://user-images.githubusercontent.com/103567242/163669059-11afe37d-79e7-4377-ba3a-d23b0dadd559.png)
 
## Tile Palette
The “Tile Palette” is not there on the startup. Select the menu on the top:
 
Window --> 2D --> Tile Palette
 
 
There should now be a window where you can see some textures. With this window, you can draw new worlds or add new stuff to existing ones.
 
![TilePalette](https://user-images.githubusercontent.com/103567242/163669107-ab360cbe-ae8b-4c17-832a-e662282e74f6.png)
 
### Hint for working with the Tile Palette
 
E.g., If you want to draw an additional/new floor in the world, you should select “Floor” as the “Active Tilemap”. After that, you have to select on the left of “Edit” also “Floor” (Outlined in red).
 
![TilePalette_Tilemap](https://user-images.githubusercontent.com/103567242/163669164-b898957b-c331-4f81-a454-c3a60fe00a19.png)
 
***
#### How to draw what tile:

* **Wall**: Select "Floor" as "Activ Tilemap" and "Wall" left of "Edit". (Only the wall texture)
* **Floor**: Select "Floor" as "Activ Tilemap" and "Floor" left of "Edit".
* **Items**: Select "Items" as "Activ Tilemap" and "Items" left of "Edit".
* **Lights**: Select "Light" as "Activ Tilemap" and "Wall" left of "Edit". (Not the wall texture)