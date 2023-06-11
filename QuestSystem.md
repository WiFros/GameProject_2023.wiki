# Quest System

## 1. Quest Class

This class represents the basic information and progress of a quest. The main attributes and methods are:

- `id`: Unique ID for each quest, assigned upon creation.
- `name`: Name of the quest.
- `description`: Description of the quest.
- `isNew`: Boolean variable indicating if the quest is new.
- `isCompleted`: Boolean variable indicating if the quest is completed.
- `targetProgress`: Progress required to complete the quest.
- `rewards`: List of rewards available upon quest completion.
- `prerequisiteQuests`: List of quests that must be completed before starting this quest.
- `questDialogue`: Contents of quest-related dialogue.
- `questState`: Current state of the quest.
- `requiredItem`: Item required to complete the quest.
- `OnQuestProgressChanged()`: Event triggered when the progress of the quest has changed.

## 2. QuestGiver Class

This class represents an NPC that gives the player quests. The main attributes and methods are:

- `quest`: The quest that the NPC can give.
- `Interact()`: Method that handles interactions between the player and the NPC. Depending on the quest state, it displays different dialogues and completes the quest if possible.

## 3. QuestItem Class

This class is used to display quests in the UI. The main attributes and methods are:

- `quest`: The quest to display.
- `questUI`: The quest UI.
- `Initialize()`: Method that initializes the quest item. Displays the quest name, description, progress, and a badge if the quest is new.
- `OnPointerClick()`: Method triggered when the player clicks on the quest item. Displays the quest details and hides the badge if the quest is new.

## 4. QuestManager Class

This class manages all quests in the game. The main attributes and methods are:

- `quests`: List of all quests in the game.
- `instance`: The instance of the QuestManager. Using Singleton pattern to ensure only one instance exists.
- `UpdateQuestsOnItemAdded()`, `UpdateQuestsOnItemRemoved()`: Methods triggered when an item is added to or removed from the inventory. Updates the quest progress if necessary item is added, changes the quest state if necessary item is removed.
- `UpdateQuestProgress()`: Method to update the quest progress.
- `CompleteQuest()`: Method to complete the quest. If the quest progress reaches the target, completes the quest and grants the rewards.
- `IsQuestCompleted()`: Method to check if the quest is completed.
- `GrantReward()`: Method to grant the quest rewards.
- `CheckAndUpdateQuest()`: Method to check and update the quest state.
- `AddQuest()`: Method to add a new quest.

## 5. QuestUI Class

This class manages the UI of the quest. The main attributes and methods are:

- `questManager`: The QuestManager.
- `OnEnable()`, `OnDisable()`: Methods called when QuestUI object is enabled or disabled, subscribing or unsubscribing to the progress change events of each quest.
- `UpdateQuestList()`: Method to update the quest list.
- `PopulateQuestList()`: Method to populate the quest list. Fills the active quest list and the completed quest list separately.
- `DisplayQuestDetails()`: Method to display the quest details.
- `OnInProgressTabSelected()`, `OnCompletedTabSelected()`: Methods triggered when in-progress quest tab or completed quest tab is selected.
