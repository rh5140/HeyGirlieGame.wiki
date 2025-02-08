- Create/edit the scene named NameDate# in the character-specific folder in the Scenes folder (e.g. GertieDate1 in Scenes/Gertie)
  - Make sure to add this scene to the BuildProfile!
- Set the LoveInterest in the ScenePrefab
![image](https://github.com/user-attachments/assets/b55d0c27-9052-451a-b81a-2805851b394f)
- Set the correct starting node for the dialogue in Dialogue Runner (attached to Dialogue System __Variant__, *screenshot is outdated*)
![image](https://github.com/user-attachments/assets/d93cb11c-5b5b-4b87-9c20-85520106918b)
- Create a new Yarn file for each date in Yarn Scripts/Routes/Character and make sure it's listed under the **Yarn Project**
  - https://docs.yarnspinner.dev/using-yarnspinner-with-unity/importing-yarn-files/yarn-projects
  - For consistency, name the file in NameDate# format
  - Copy-paste the date from the writers' docs into the Yarn files
    - Make sure the title matches the node the Dialogue Runner will be running!
    - Add the day you uploaded the date (like February 22) as a line in the Yarn script so when playing the game, people know which version is implemented

```csharp
title: Date1
---
February 22 // just add a new line at the start!
// whatever else is in the scene
<<jump Cassandra>>
===
```

![image](https://github.com/user-attachments/assets/a1491b85-8c96-443a-8209-57bf8813e425)
- Add a Cassandra Yarn script to the Yarn project if your character doesn't have one (look at Kipperlilly, Gertie, or Fig for reference and copy what's in their Cassandra file)
- Check that everything runs and that the date can be accessed through the test menu before opening a PR
