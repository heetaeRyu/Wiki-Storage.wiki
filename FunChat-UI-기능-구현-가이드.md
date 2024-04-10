# 소개
FunChat UI의 추가 기능 구현 가이드를 작성합니다.

## 팝업 Undo 기능 가이드
아래 정보를 통해 쉽게 구현할 수 있습니다.
- 마지막 팝업을 닫는 함수: ChatUIPopupManager.Instance.CloseLast()
- 현재 팝업 개수 정보 Getter: ChatUIPopupManager.IsShowingPopup

떠 있는 팝업이 없을 경우`(if)` 펀챗 콘텐츠를 `Close` 해주시면 되고, 아닐 경우`(else)` `CloseLast` 함수를 호출해주시면 됩니다.

## 채팅 UI가 차지하는 가로 비율 변경 가이드
0.1 ~ 1.0 사이의 값으로 설정해서 사용할 수 있습니다. 0.5 이상 0.7 이하를 추천합니다.
샘플 기준 프리팹 위치: Assets\FunKit\ChatUI\Resources\ChatResources\FunChatSample\Prefabs\ChatContainer.prefab
![image](uploads/0134b4a43d148845996d3e828509422c/image.png)

## 이미지 업로드 에러 핸들링 가이드
이미지 업로드 에러 핸들링 안내
이미지 업로드 기능 중 발생되는 에러는 FunChatConnectionData.customImageUtilsErrorHandler 를 통해 핸들링 됩니다.
PermissionError : 필요한 권한이 없는 상태. NativeUtils.OpenSetting 메서드로 앱 설정 화면으로 이동 가능
네이티브 경고창 제공
추가적인 팝업 구현 없이 네이티브 경고창을 활용할 수 있습니다.
### Android


![image](uploads/18b50468efddaa5abbe4e58eaad72cac/image.png)


- NativeAlertInfo.title - (1)
- NativeAlertInfo.message - (2)
- NativeAlertInfo.okButtonMessage - (3)
- NativeAlertInfo.cancelButtonMessage - (4)


### iOS


![image](uploads/4a00dc20c2835e73977ec66eba136c45/image.png)


- NativeAlertInfo.title - (1)
- NativeAlertInfo.message - (2)
- NativeAlertInfo.okButtonMessage - (3)
- NativeAlertInfo.cancelButtonMessage - (4)


사용하지 않을 시 useNativeAlert = false로 설정

## 리액션 이모지 추가/수정 가이드
> - Dev 운영툴 주소: https://funsdk-dev.nmfun.net/admin/ui/angular/app/#/
> - Rc 운영툴 주소: https://funsdk-rc.nmfun.net/admin/ui/angular/app/#/

![image](uploads/02b81a3b6a8482e927cffa8f044dd1f5/image.png)


프로젝트를 선택해주시고, (프로젝트가 있을 경우 만드신 프로젝트의 정보를 수정해주시면 됩니다)


![image](uploads/d80807fa752401d65b0972b92373ab30/image.png)


이모지 카테고리 관리 탭에 들어가줍니다.


![image](uploads/69211360a464d6d1fe3e92af44ceca4f/image.png)


추가 버튼을 누르시면 이모지 카테고리가 추가됩니다.


![image](uploads/2b596a86ed2735de9c1ce20a2cb9eb41/image.png)


추가된 이모지 카테고리의 수정 버튼을 누르시고, 다음과 같이 수정해주세요
- Key: EmojiReactoin
- 이름: EmojiReactoin
- 타입: EMOJI
이제 카테고리가 정상적으로 등록되었습니다. 다음으로 카테고리에 들어있는 이모지를 추가해야 합니다.
 

![image](uploads/adc6e3c2bc296500df36f1da866b3b04/image.png)


이모지 관리 탭에 들어가주세요.


![image](uploads/ac4dc9bbe086da27d4c9d11023cf0666/image.png)


이전에 추가 했던 EmojiRaction 카테고리에 들어가셔서 이모지를 추가/수정 해주시면 됩니다.


![image](uploads/11bcdceb18fd614fcab23e15f850d613/image.png)


Assets\FunKit\ChatUI\Resources\ChatUI\FunChatSample\Sprites\Emoji\EmojiReaction
폴더 안에 있는 리소스와 이름을 맞추어 주시면 됩니다.
- 리소스 명: (Texture 리소스 이름)
- 코드: Reaction_(어떤 리액션인지 설명할 단어)

## 런타임 중 언어 변경 가이드
시스템의 로컬라이즈를 사용하는 경우 SystemLanguage 를 노티.
(예시)
- `AppFacade.Notification(FunChatUIEvent.ChangeLanguage, SystemLanguage.Korean);`

커스텀 핸들러를 사용하는 경우 커스텀 핸들러를 노티.
(예시)
- ![image](uploads/681227fcc09891b3ad9194313b850d67/image.png)

## Cache Expire 수치 조정 및 캐시 폴더 설정 가이드
> `CacheManager.Instance.Initialize(cacheDirectoryPath:, maxCacheByteLength:, expireTimeDay:);`
- CacheDirectoryPath: 캐시가 저장되는 풀 패스입니다.
- MaxCacheByteLength: 최대로 저장될 수 있는 캐시 바이트 용량입니다.
- ExpireTimeDay: 일 단위로 지정되는 캐싱된 파일의 수명입니다.

## 에셋 번들 가이드
`FunChatResourceLoader.Instance.LinkAssetBundle(assetBundle, "ProjectName");`


위 코드를 Container 생성 이전 단계에서 호출해주시면 됩니다.
```csharp
var bundle = AssetBundle.LoadFromFile(Path.Combine($"{Application.streamingAssetsPath}/AssetBundles/Win", "GrandCrossW Chat UI Bundle"));
FunChatResourceLoader.Instance.LinkAssetBundle(bundle, "GrandCrossW");
```

FunChatUISample.cs 에서 테스트 완료된 샘플 코드 확인이 가능합니다.

## 특정 팝업을 사용하고 싶지 않은 경우 가이드
아래와 같이 팝업 커스텀 핸들러를 구성해주시면 됩니다.
```csharp
_funChatConnectionData.showPopupHandler = (popupType, defaultPopup, position, data, callback) =>
{
	switch(popupType)
	{
		case ChatUIPopupType.MessageMenu:
			// 해당 Type의 팝업을 사용하지 않겠다는 의미
			return true;
		default:
			return false;
	}
};
```

## 커스텀 MessagePopup 핸들러 가이드
아래와 같이 커스텀 핸들러를 구성해주시면 됩니다.
아래와 같이 팝업 커스텀 핸들러를 구성해주시면 됩니다.
```csharp
_funChatConnectionData.showCustomMessagePopupHandler = (type, _, message, button, callb
{
	switch (type)
	{
		case ChatUIMessagePopupType.DeleteCache:
			// 토스트 생성 코드
			return true;
		case ChatUIMessagePopupType.SendReport:
			// 커스텀 메시지 팝업 생성
			string title = Localizer.Get("setting_delete_cache_done_message");
			var chatUIPopupManager = ChatUIPopupManager.Instance;
			chatUIPopupManager.ShowMessagePopup(title, message, button, true, callback);			
			return true;
	}
	return false;
};
```

## 커스텀 Preview 핸들러 처리 가이드
추가된 핸들러는 아래와 같습니다.
- `string MakeCustomPreviewMessage(FunChatMessageData data);`
- `UnityAction MakeCustomPreviewCallBack(FunChatMessageData data);`

MessageData 에 들어있는 Dynamic Data를 통해 원하는 대로 프리뷰 메시지를 커스텀할 수 있습니다. 


CallBack 의 경우 메시지가 Link Message 인 경우 메시지 클릭 시 호출되는 콜백을 커스텀할 수 있습니다.

## 스크린샷 업로드 커스텀 가이드
아래 함수를 호출하면 현재 화면을 스크린 캡쳐하여 CDN으로 전송합니다.
`FunChatUIManager.Instance.UploadScreenShot()`


정상적으로 CDN 업로드가 되면 노티가 오게 되는데, 아래와 같이 노티 이벤트를 커스텀을 구현할 수 있습니다.
```csharp
_funChatCustom.FunChatCustomData.customOnEventNotification = (type, message) =>
{
	Debug.Log($"스크린샷을 처리할 수 있다 {type}, {message}");
	var imageUrlData = JsonProxy.Deserialize<NotificationData>(message);
	// do something
};
```

## 파일 업로드 가능한 채널 세팅 가이드 - 임시(서버로직으로 교체예정)
`FunChatConnectionData` 의 멤버 변수로 `uploadChannelChatTypeKeys`이 추가되었습니다.


아래와 같이 사용할 수 있습니다.
- `uploadChannelChatTypeKeys = new string[] { "private", "clan", "universe" }`


커스텀 프로필 업로드 `FunChatUIManager.AttacheCustomIcon(ImageSource imageSource);` 함수를 호출해주시면 됩니다.
- `ImageSource`의 값으로 `Gallery, Camera`가 존재합니다.

## 폰트 사이즈 조절 팝업 수치 조정 가이드
![image](uploads/27d914129ec091593df7fe7c65cbe993/image.png)


Min Value와 Unit Value 를 통해 최소값과 단계 별 증가 값을 조정할 수 있습니다.


최대값와 단계의 갯수는 Slider의 MaxValue 를 통해 결정됩니다.

![image](uploads/110e5f4cb8b45511a28f46ec3830289b/image.png)


maxValue를 변경하게 되면 Image - 1.0 오브젝트의 위치가 틀어지므로 조정해주어야 합니다.

## 커스텀 Report Popup 버튼 포커스 효과
버튼이 눌렸을 경우 호출될 함수를 커스텀할 수 있도록 되어 있다.


![image](uploads/76fdd3cd7af54d4b64e1c93da18bd105/image.png)


위 OnClick 에 등록되어 있는 함수를 제거하고, Report Popup 오브젝트에 커스텀 스크립트를 붙인 뒤 원하는 연출 함수를 버튼에 연결해서 사용하면 된다.

## 프리뷰 커스텀 가이드
프리뷰 메시지에서 유저 이름과 유저 메시지의 색상을 변경할 수 있으면서 실시간으로 에디터에서 확인 할 수 있도록 개선되었습니다.
- ChatUIPreview.prefab 에서 확인할 수 있습니다.


![image](uploads/de0daee4fd0248c8e767cd0e2f2531c0/image.png)


## 커스텀 open, close 연출 커스텀 가이드
핸들러는 아래와 같습니다.
- `Tweener CreateCustomAlphaOpenTween(GameObject popup);`
- `Tweener CreateCustomScaleOpenTween(GameObject popup);`
- `Tweener CreateCustomAlphaCloseTween(GameObject popup);`
- `Tweener CreateCustomScaleCloseTween(GameObject popup);`

`Dotween` 의 `Tweener` 를 반환하는 구조를 가지고 있어서 `Dotween` 의 대한 사용법을 숙지해야 합니다.


popup은 CanvasGroup 컴포넌트가 붙어 있어서, `Alpha` 를 컨트롤할 때 `GetComponent<CanvasGroup>()` 으로 컴포넌트를 불러와서 `DoFade` 를 사용하시면 됩니다!

## 로딩 애니메이션 커스텀 가이드
로딩은 아래 컴포넌트의 로직에 의해 동작합니다. 


애니메이션을 커스텀하고 싶은 경우 컴포넌트의 enabled을 끄시고 원하시는 커스텀 컴포넌트를 오브젝트에 추가하셔서 사용하시면 됩니다.


![image](uploads/3a82cdb53a1a01ef0d3385e4a4d86a20/image.png)


## Cropper 조정 가이드
`ImageCropper.prefab` 내부의 오브젝트 인스펙터를 통해 조정할 수 있습니다.
- 딜레이 조정


![image](uploads/43a579976c7f16970767f8bdebb23f7a/image.png)

- 줌 조정, 블러 조정


![image](uploads/dd7e2bedab5e2558aa718383789dec9f/image.png)


## 프로필, 채널 아이콘 교체 가이드
커스텀 과정은 아래와 같습니다.


아이콘  프리팹 확인 (BasicProfileIcon, BasicChannelIcon)


![image](uploads/bc3d779fa6e56d8fe483634504e62ad3/image.png)


`Basic Profile Icon` 컴포넌트를 제거하고 사용자가 만든 커스텀 스크립트를 붙입니다.


이때 커스텀 스크립트에프로필 아이콘의 경우는 `IProfileIcon`채널 아이콘의 경우는 `IChannelIcon` 을 상속받습니다.


프리팹이 실사용되는 곳에서 `Active` 상태가 `True`인지 체크합니다. 

## 버튼 추가 액션 가이드
Button 컴포넌트를 삭제하고 FunChatButton 을 추가합니다. 원하시는 액션을 가진 컴포넌트를 추가하시고 Event에 함수를 연결해서 사용하시면 됩니다.

![image](uploads/111e3300849bf763a32b07aab826b3e8/image.png)


## 강제적으로 Safe Area 를 적용
특정 안드로이드 버전에서 Safe Area 를 인식하지 못하는 버그가 제보되어, 강제적으로 Safe Area 를 적용할 수 있는 함수가 구현되었습니다.

```csharp
/// <summary>
/// 강제적으로 Safe Area를 적용합니다.
/// </summary>
/// <param name="rect">Safe Area 값</param>
/// <param name="isAutoSafeAreaSet">Safe Area가 감지되었을 때 자동으로 새로운 값을 적용할 것인지</param>
FunChatUIManager.Instance.SetSafeArea(Vector2D rect, bool isAutoSafeAreaSet)
```

위 함수를 사용하시면 됩니다. 특별한 경우가 아니라면 호출하실 때는 isAutoSafeAreaSet을 False 로 넣어주세요.
