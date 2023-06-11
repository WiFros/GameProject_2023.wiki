# Character System

## 1. ItemDetecter

This class is responsible for detecting and acquiring items. The key variables and methods are as follows:

- **`pickupRange`**: The maximum distance at which the player can acquire an item.
- **`itemLayer`**: The layer that the Raycast can detect items in.
- **`actionText`**: The UI text notifying that an item can be acquired.
- **`inventory`**: The player's inventory.
- **`currentItem`**: The item that the player can currently acquire.
- **`CheckForItem()`**: A method for detecting items in front of the player. Using Raycast, it detects items from the player's position forward, saves the detected item in currentItem, and notifies the user via actionText. If the item is out of detection range, it initializes currentItem and deactivates actionText.
- **`PickupItem()`**: When the user presses the E key, it adds currentItem to the inventory and removes the item from the game.

## 2. NPCDetecter

This class is responsible for detecting and interacting with NPCs. Key variables and methods are as follows:

- **`interactionRange`**: The maximum distance at which the player can interact with an NPC.
- **`npcLayer`**: The layer that the Raycast can detect NPCs in.
- **`InteractWithNPC()`**: A method for detecting NPCs in front of the player and interacting with the NPC when the user presses the E key. Using Raycast, it detects NPCs from the player's position forward, and if an NPC is detected, it calls the NPC's **`TriggerDialogue`** method to start a conversation.

## 3. SimpleCharacterMovement

This class is responsible for character movement. Key variables and methods are as follows:

- **`moveSpeed`**: The character's movement speed.
- **`jumpForce`**: The force applied when the character jumps.
- **`smoothTime`**: The time for smooth movement when the character rotates.
- **`isGrounded`**: A Boolean variable indicating whether the character is touching the ground.
- **`mainCamera`**: The Transform of the main camera.
- **`Start()`**: A method to get the character's Rigidbody and Animator components and set the main camera at the start of the game.
- **`Update()`**: A method to handle the character's movement and jumping every frame. It receives user input to move or jump the character and changes the character's animation state.
- **`OnCollisionStay()`**, **`OnCollisionExit()`**: Methods to check whether the character is touching the ground. If the character collides with an object tagged "Ground", it sets isGrounded to true, and when the collision ends, it sets isGrounded to false.
