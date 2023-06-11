Quest System

1. Quest Class

This class represents the basic information and progress of a quest, with the following main variables and methods:

- id: The unique ID of each quest. Automatically assigned when the quest is created.
- name: The name of the quest.
- description: The description of the quest.
- isNew: A boolean variable indicating whether the quest is new.
- isCompleted: A boolean variable indicating whether the quest is completed.
- targetProgress: The progress required to complete the quest.
- rewards: A list of rewards that can be received when the quest is completed.
- prerequisiteQuests: A list of quests that must be completed before starting this quest.
- questDialogue: The content of quest-related dialogue.
- questState: The current state of the quest.
- requiredItem: The item required to complete the quest.
- OnQuestProgressChanged: An event called when the progress of the quest has changed.

2. QuestGiver Class

This class represents an NPC from whom the player can receive quests. The main variables and methods are as follows:

- quest: The quest that the NPC can give.
- Interact(): A method that handles interactions between the player and the NPC. Outputs different dialogues depending on the state of the quest, and completes the quest if it is in a completable state.

3. QuestItem Class

This class is used to display quests in the UI. The main variables and methods are as follows:

- quest: The quest to display.
- questUI: The quest UI.
- Initialize(): A method that initializes the quest item. It displays the quest name, description, and progress, and displays a badge if the quest is new.
- OnPointerClick(): A method called when the player clicks on the quest item. It displays the details of the quest and hides the badge if the quest is new.

4. QuestManager Class

This class manages all quests in the game. The main variables and methods are as follows:

- quests: A list of all quests in the game.
- instance: The instance of the QuestManager. It uses the Singleton pattern to ensure that there is only one QuestManager instance.
- UpdateQuestsOnItemAdded(), UpdateQuestsOnItemRemoved(): Methods called when an item is added to or removed from the inventory. If a necessary item is added, it updates the progress of the quest, and if a necessary item is removed, it changes the state of the quest.
- UpdateQuestProgress(): A method that updates the progress of the quest.
- CompleteQuest(): A method that completes the quest. If the progress of the quest reaches the target, it completes the quest and grants the rewards.
- IsQuestCompleted(): A method that checks whether the quest is completed.
- GrantReward(): A method that grants the rewards of the quest.
- CheckAndUpdateQuest(): A method that checks and updates the state of the quest.
- AddQuest(): A method that adds a new quest.

5. QuestUI Class

This class manages the UI of the quest. The main variables and methods are as follows:

- questManager: The quest manager.
- OnEnable(), OnDisable(): These methods are called when the QuestUI object is enabled or disabled, and subscribe or unsubscribe to the progress change events of each quest.
- UpdateQuestList(): A method that updates the quest list.
- PopulateQuestList(): A method that populates the quest list. It populates the active quest list and the completed quest list separately.
- DisplayQuestDetails(): A method that displays the details of the quest.
- OnInProgressTabSelected(), OnCompletedTabSelected(): Methods called when the in-progress quest tab is selected or the completed quest tab is selected.