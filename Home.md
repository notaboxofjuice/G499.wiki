# Welcome to the G499 wiki!
This project is part of an independent study I'm doing as an undergrad at the University of Baltimore, where I'm making a multi-user XR application for the HoloLens 2 using MRTK3. My goal is to make a functioning application and hopefully synthesize a digestible knowledgebase for future XR developers.

To skip to the tutorials, see [Starting Up](https://github.com/notaboxofjuice/G499/wiki/Starting-Up).
For more details on this project, read on.

<details>
<summary>What I'm making</summary>

- XR application, specifically targeting the Microsoft HoloLens 2
- Multi-user capabilities using Unity Relay and Netcode for Game Objects (NGO), allowing multiple users to play in the same augmented space at once
- It’s an augmented reality TTRPG app that will allow users to play with virtual minis, battle environments, and dice.
</details>

<details>
<summary>Primary Objectives</summary>

_💡 Most important things to accomplish. On completion, the app manages minis, environments, and dice. Users manage campaigns, rulebooks, and encounters._

- XR application that runs on HoloLens 2
- Multiple users connect to the same instance of the application through Relay
- Players, objects, and interactions are synced through NGO
- Players can roll dice
    - d4, d6, d8, d10, d12, d20
    - Rolling with Advantage and Disadvantage
    - Roll results are displayed for all players
- Starter models packaged as AssetBundles
    - 4 player minis
    - 2 enemy minis
    - 2 battle environments
    - 2 dice sets
</details>

<details>
<summary>Secondary Objectives</summary>

_💡 Only to be worked on once every above objective is complete. On completion, the app now optionally manages the basics of D&D 5e combat systems. Users manage campaigns and non-combat encounters._

- Initiative
    - Players can roll initiative
    - Monsters roll initiative
    - Turn order handling
        - Automatic sorting
        - Display turn order
- Hit Points (HP)
    - Tracking health
    - Methods for adding and decreasing HP
    - Visual indicators of HP
- Armor Class (AC)
    - Store AC for each combatant
- Attack Rolls
    - Option to roll a d20 with automatic modifier addition (Strength/Dexterity based on weapon, proficiency bonus).
    - Indicate whether it resulted in a hit or miss based on AC
- Damage Rolls
    - Provide options for standard weapon damage dice (d4, d6, d8, etc.) with modifier addition.
</details>
<details>
<summary>Tertiary Objectives</summary>

_💡 Highly unlikely to be accomplished this semester._

- Mod support that allows users to load custom minis, environments, and dice sets via AssetBundles.
</details>