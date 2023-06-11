# Inventory System

## 1. DragSlot Class

The DragSlot class is responsible for managing the user's drag action in the inventory UI. This class displays and manages the image of the game object moving on the screen.

- `Start()`: Called when the class is instantiated. Sets the instance of `DragSlot`.
- `DragSetImage(Image _image)`: Sets the image of the item being dragged.
- `SetColor(float _alpha)`: Sets the transparency of the image of the item being dragged.

## 2. InputNumber Class

The `InputNumber` class manages the UI called when the user inputs the number of items.

- `Call()`: Calls the item number input UI.
- `Cancel()`: Cancels the item number input.
- `OK()`: Confirms the item number input and drops the item by the inputted number.
- `DropItems(int _num)`: Drops the item by the inputted number (_num).
- `CheckNumber(string _argString)`: Checks if the inputted string can be converted to an integer.

## 3. Inventory Class

The `Inventory` class manages the user's item inventory. It manages the actions such as the slots inside the inventory, addition and removal of items.

- `Start()`: Initializes the slots.
- `Update()`: Toggles the state of the inventory when the inventory opening key (I) is pressed.
- `SetSelectedSlot(Slot _slot)`: Sets the selected slot.
- `DiscardItem()`: Discards the selected item.
- `TryOpenInventory()`: Performs the action to open the inventory when the inventory opening key (I) is pressed.
- `CloseInventory()`: Closes the inventory.
- `AcquireItem(Item _item, int _count = 1)`: Adds an item to the inventory. It takes the item and the number to be added as arguments.

## 4. Slot Class

The `Slot` class represents each slot in the inventory. Each slot contains a specific item and the number of that item.

- `AddItem(Item _item, int _count)`: Adds an item to the slot. It takes the item and the number as arguments.
- `ClearSlot()`: Removes the item in the slot.
- `UseItem()`: Uses the item in the slot. Decreases the number of items after use.
- `ShowToolTip()`: Displays the tooltip for the item in the slot.
- `HideToolTip()`: Hides the tooltip.
