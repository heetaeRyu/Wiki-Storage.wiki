# 소개
FunChat UI 에서 사용하는 리소스에서 최적화가 필요한 부분에 대해 안내합니다.

## Sprite Atlas
SDK에서 제공되는 모든 텍스처 리소스는 Atlas로 묶여 있지 않습니다. 실 서비스에서 텍스처를 사용할 경우 Atlas 로 묶어서 사용해주세요 😀

- Assets\FunKit\ChatUI\Resources\ChatResources\FunChatSample\Sprites
- Assets\FunKit\ChatUI\Resources\ChatResources\Sprites

Unity Document: [Link](https://docs.unity3d.com/kr/current/Manual/class-SpriteAtlas.html)

## Resources 폴더 미사용
에셋 번들을 사용하는 팀에 경우 Resources 폴더를 사용하지 않기 때문에 Resources 폴더를 사용하지 않고도 Chat SDK를 사용할 수 있는 방법에 대해 안내합니다.


방법은 매우 간단합니다. 우선 Scripting Define Symbols 에 `DONT_USE_CHAT_RESOURCES_FOLDER` 을 추가합니다.

![image](uploads/43b97a1e2a33ad790d570fc9e45d0ff4/image.png)

마지막으로 `ChatResources` 상단에 있는 `Resources` 폴더의 이름을 `DontUseResourcesFolder`로 변경합니다.

![image](uploads/7d0cf77f1c176822daaad6075283f1f7/image.png)

두가지 모두 수행했다면 정상 작동을 확인하면 됩니다