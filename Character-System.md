# 캐릭터 시스템

## 1. ItemDetecter

이 클래스는 아이템을 감지하고 획득하는 역할을 담당합니다. 주요 변수와 메서드는 다음과 같습니다.

- **`pickupRange`**: 플레이어가 아이템을 획득할 수 있는 최대 거리입니다.
- **`itemLayer`**: Raycast가 아이템을 감지할 수 있는 레이어입니다.
- **`actionText`**: 아이템을 획득할 수 있음을 알리는 UI 텍스트입니다.
- **`inventory`**: 플레이어의 인벤토리입니다.
- **`currentItem`**: 현재 플레이어가 획득할 수 있는 아이템입니다.
- **`CheckForItem()`**: 플레이어 앞에서 아이템을 감지하는 메서드입니다. Raycast를 사용하여 플레이어 위치에서 정면으로 아이템을 감지하고, 감지된 아이템을 currentItem에 저장하고, actionText를 통해 사용자에게 알립니다. 아이템이 감지 범위 밖에 있는 경우, currentItem을 초기화하고 actionText를 비활성화합니다.
- **`PickupItem()`**: 사용자가 E 키를 눌렀을 때, currentItem을 인벤토리에 추가하고, 게임에서 아이템을 제거하는 메서드입니다.

## 2. NPCDetecter

이 클래스는 NPC를 감지하고 상호작용하는 역할을 담당합니다. 주요 변수와 메서드는 다음과 같습니다.

- **`interactionRange`**: 플레이어가 NPC와 상호작용할 수 있는 최대 거리입니다.
- **`npcLayer`**: Raycast가 NPC를 감지할 수 있는 레이어입니다.
- **`InteractWithNPC()`**: 플레이어 앞에서 NPC를 감지하고, 사용자가 E 키를 눌렀을 때 NPC와 상호작용하는 메서드입니다. Raycast를 사용하여 플레이어 위치에서 정면으로 NPC를 감지하고, 감지된 NPC의 **`TriggerDialogue`** 메서드를 호출하여 대화를 시작합니다.

## 3. SimpleCharacterMovement

이 클래스는 캐릭터의 움직임을 담당합니다. 주요 변수와 메서드는 다음과 같습니다.

- **`moveSpeed`**: 캐릭터의 이동 속도입니다.
- **`jumpForce`**: 캐릭터가 점프할 때 가하는 힘입니다.
- **`smoothTime`**: 캐릭터가 회전할 때 부드러운 이동을 위한 시간입니다.
- **`isGrounded`**: 캐릭터가 땅에 닿아 있는지를 나타내는 부울 변수입니다.
- **`mainCamera`**: 메인 카메라의 Transform입니다.
- **`Start()`**: 게임 시작 시 캐릭터의 Rigidbody와 Animator 컴포넌트를 가져오고, 메인 카메라를 설정하는 메서드입니다.
- **`Update()`**: 매 프레임마다 캐릭터의 이동과 점프를 처리하는 메서드입니다. 사용자의 입력을 받아 캐릭터를 움직이거나 점프시키며, 캐릭터의 애니메이션 상태를 변경합니다.
- **`OnCollisionStay()`**, **`OnCollisionExit()`**: 캐릭터가 땅에 닿아 있는지를 확인하는 메서드입니다. 캐릭터가 "Ground" 태그를 가진 오브젝트와 충돌하면 isGrounded를 true로, 충돌이 끝나면 isGrounded를 false로 변경합니다.