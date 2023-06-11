# 인벤토리 시스템

## 1. DragSlot Class

DragSlot 클래스는 유저가 인벤토리 UI에서 아이템을 드래그 하는 행동을 관리하는 클래스입니다. 이 클래스는 게임 오브젝트가 스크린 위에서 움직이는 아이템의 이미지를 보여주고 관리합니다.

- `Start()`: 클래스가 인스턴스화 될 때 호출됩니다. `DragSlot`의 인스턴스를 설정합니다.
- `DragSetImage(Image _image)`: 드래그하는 아이템의 이미지를 설정합니다.
- `SetColor(float _alpha)`: 드래그하는 아이템 이미지의 투명도를 설정합니다.

## 2. InputNumber Class

`InputNumber` 클래스는 유저가 아이템의 개수를 입력할 때 호출되는 UI를 관리합니다.

- `Call()`: 아이템 개수 입력 UI를 호출합니다.
- `Cancel()`: 아이템 개수 입력을 취소합니다.
- `OK()`: 아이템 개수 입력을 확인하고, 입력된 개수 만큼 아이템을 드롭합니다.
- `DropItems(int _num)`: 입력된 개수(_num) 만큼 아이템을 드롭합니다.
- `CheckNumber(string _argString)`: 입력된 문자열이 정수로 변환 가능한지 확인합니다.

## 3. Inventory Class

`Inventory` 클래스는 유저의 아이템 인벤토리를 관리합니다. 인벤토리 내부의 슬롯들, 아이템의 추가와 제거 등의 행동을 관리합니다.

- `Start()`: 슬롯들을 초기화합니다.
- `Update()`: 인벤토리를 여는 키(I)가 눌리면 인벤토리의 상태를 토글합니다.
- `SetSelectedSlot(Slot _slot)`: 선택된 슬롯을 설정합니다.
- `DiscardItem()`: 선택된 아이템을 버립니다.
- `TryOpenInventory()`: 인벤토리를 여는 키(I)가 눌리면 인벤토리를 여는 동작을 수행합니다.

`CloseInventory()`: 인벤토리를 닫습니다.

- `AcquireItem(Item _item, int _count = 1)`: 아이템을 인벤토리에 추가합니다. 아이템과 추가될 개수를 인자로 받습니다.

## 4. Slot Class

`Slot` 클래스는 인벤토리의 각 슬롯을 나타냅니다. 각 슬롯은 특정 아이템과 그 아이템의 개수를 포함합니다.

- `AddItem(Item _item, int _count)`: 슬롯에 아이템을 추가합니다. 아이템과 개수를 인자로 받습니다.
- `ClearSlot()`: 슬롯의 아이템을 제거합니다.
- `UseItem()`: 슬롯의 아이템을 사용합니다. 사용후 아이템의 개수를 감소시킵니다.
- `ShowToolTip()`: 슬롯의 아이템에 대한 툴팁을 표시합니다.
- `HideToolTip()`: 툴팁을 숨깁니다.