# 커스텀 가능 리스트
## FunChat
- 접속실패 재시도 카운트를 넘어 더이상 재시도하지 않을시 리스너
- 접속시도시 결과 리스너
- 접속 끊김 리스너
- 접속상태 변경 리스너 
- 응답 패킷 에러 발생 리스너

## FunChatUI
### FunChatCustomProfile
- 시스템 프로필 변경
- 시스템 프로필 변경 요청
- 커스텀 프로필 변경
- 유저 프로필 Extra 정보 캐싱

### FunChatCustomProfile
- 채팅 팝업이 열릴 때 Alpha 연출
- 채팅 팝업이 열릴 때 Scale 연출
- 채팅 팝업이 닫힐 때 Alpha 연출
- 채팅 팝업이 닫힐 때 Scale 연출

### FunChatCustomPopup
- 커스텀 메시지 팝업 출력
- 커스텀 예-아니요 팝업 출력
- 채팅 팝업을 게임 자체 팝업 시스템이나, 커스텀 팝업으로 출력
- 채팅 UI 기본 프로필 팝업 내 버튼 클릭 시 게임 프로필 팝업 출력
- 신고 팝업을 열 수 있는 조건 커스텀

### FunChatCustomChannel
- 채팅 방 타이틀 핸들링
- 방 정보 변경을 가능하게 할 것인지 핸들링
- 방 나갈 시 액션 핸들링. 게임 서버를 통해 Leave 를 하고 싶은 경우 사용된다.
- 채팅 방 채널 핸들링
- 신고 팝업을 열 수 있는 조건 핸들링

### FunChatCustomUserInfo
- 채팅 유저 리스트에서 유저 클랜 이름 커스텀
- 채팅 유저 리스트에서 유저 이름 커스텀

### FunChatCustomMessage
- 메시지 전송 시 ExtraDataMap 핸들링
- Layout에 따라 원하는 프리팹 핸들링
- `FunChatMessageData` 생성 시 핸들링
- `SimpleMessageData` 생성 시 핸들링

### FunChatCustomEtc
- 커스텀 로컬라이즈를 사용할 것인지
- 커스텀 로컬라이즈 핸들링
- 커스텀한 아이콘을 GameObject로 반환
- 멘션 시 핸들링
- 네이티브 갤러리 / 카메라 접근 시 에러 핸들링
- 이벤트 알림을 받을 시 핸들링

## FunChat
| Name | type | Description |
| --- | --- | --- |
| connectionRetryFailedListener | `Action` | 접속실패 재시도 카운트를 넘어 더이상 재시도하지 않을시 리스너 |
| connectionResultListener | `Action<ConnectionResult>` | 접속시도시 결과 리스너 |
| disconnectListener | `Action<SocketDisconnectCause, int>` | 접속실패 재시도 카운트를 넘어 더이상 재시도하지 않을시 리스너 |
| stateListener | `Action<State>` | 접속상태 변경 리스너 |
| errorListener | `Action<ResponseType, int, string>` | 응답 패킷 에러 발생시. ResponseType 는 [프로토콜](https://funsdk-dev.nmfun.net/funsdk-netty/static/protodoc/index.html#com.nmfun.funsdk.pb.PChatUserProfilesByRoomOrderByNameReq)을 확인해주세요. |

```csharp
public enum ConnectionResult
{
    Success,
    AuthFailed,
    ConnectFailed,
    UnknownHost,
    Timeout,
    AccessDenied,
    GeneralException
}

public enum SocketDisconnectCause
{
    Unknown, //알수 없음
    Timeout, //접속시간 초과
    ExceptionOccur, //내부 에러 발생
    ConnectFailed, //접속 실패
    AuthFailed, //인증 실패
    LoginFailed, //로그인 실패
    SocketClosed, //서버에 의한 종료(좀비세선으로 판단)
    HeartbeatNotResponse, //하트비트 응답 카운트 초과
    Intended, //User에 의한 Disconnect
    ReconnectTryCountOver, //Reconnection 시도횟수 초과
    DuplicateLogin, //중복 로그인
    Maintenance, //서버점검
    ZombieSession, //좀비세션 상태
    }

public enum State
{
    Disconnected,       //접속끊김
    DisconnectedForce,  //유저가 강제로
    Connecting,     //접속시도중
    Connected,      //접속완료
    TryLogin,       //로그인시도중
    Logined         //로그인완료
}
```

## FunChatUI
### FunChatCustomProfile
```csharp
/// <summary>
/// 커스텀 프로필 변경
/// </summary>
/// <param name="key">프로필 키</param>
/// <returns>결과 텍스트</returns>
[NeedMethodImpl] public virtual void CustomEditProfileIcon(string key) { }

/// <summary>
/// 챗킷->게임으로 프로필 아이콘을 요청
/// </summary>
/// <param name="extID">유저 게임 아이디 구분값</param>
/// <param name="profileType">프로필 이미지 타입</param>
/// <param name="profileKey">프로필 아이콘 키</param>
/// <param name="extraDataMap">메시지 내의 extra data map 스트링</param>
/// <param name="callback">프로필 아이콘 텍스쳐 콜백</param>
/// <returns>프로필 아이콘 텍스쳐</returns>
[NeedMethodImpl] public virtual void GetProfileIconHandler(string extID, ProfileType profileType, string profileKey, string extraDataMap, Action<Sprite> callback) { }

/// <summary>
/// 프로필을 변경이 완료되었을 때 호출되는 함수를 커스터마이즈
/// </summary>
/// <param name="profileUrl">프로필 CDN URL</param>
/// <returns></returns>
[NeedMethodImpl] public virtual void OnEventProfileNotificationCustom(string profileUrl) { }
/// <summary>
/// 유저 프로필 Extra 정보 캐싱
/// </summary>
/// <param name="profileExtraData">유저 프로필 Extra 정보</param>
/// <returns></returns>
[NeedMethodImpl] public virtual ProfileExtraDataBase CustomUserProfileExtraDataBase(string profileExtraData) { return null; }
```

### FunChatCustomTween
```csharp
/// <summary>
/// 채팅 팝업이 열릴 때 커스텀한 연출이 필요할 경우 구현
/// </summary>
/// <param name="popup">팝업 오브젝트</param>
/// <returns>커스텀된 Tween</returns>
[NeedMethodImpl] public virtual Tweener CreateCustomAlphaOpenTween(GameObject popup) { return null; }

/// <summary>
/// 채팅 팝업이 열릴 때 커스텀한 연출이 필요할 경우 구현
/// </summary>
/// <param name="popup">팝업 오브젝트</param>
/// <returns>커스텀된 Tween</returns>
[NeedMethodImpl] public virtual Tweener CreateCustomScaleOpenTween(GameObject popup) { return null; }

/// <summary>
/// 채팅 팝업이 열릴 때 커스텀한 연출이 필요할 경우 구현
/// </summary>
/// <param name="popup">팝업 오브젝트</param>
/// <returns>커스텀된 Tween</returns>
[NeedMethodImpl] public virtual Tweener CreateCustomAlphaCloseTween(GameObject popup) { return null; }

/// <summary>
/// 채팅 팝업이 열릴 때 커스텀한 연출이 필요할 경우 구현
/// </summary>
/// <param name="popup">팝업 오브젝트</param>
/// <returns>커스텀된 Tween</returns>
[NeedMethodImpl] public virtual Tweener CreateCustomScaleCloseTween(GameObject popup) { return null; }
```

### FunChatCustomPreview
```csharp
/// <summary>
/// 프리뷰에서 표시되는 메시지를 커스텀하고 싶은 경우 구현
/// </summary>
/// <param name="data">메시지 데이터</param>
/// <returns>커스텀된 string</returns>
[NeedMethodImpl] public virtual string MakeCustomPreviewMessage(FunChatMessageData data) { return data.message; }

/// <summary>
/// 프리뷰에서 표시되는 메시지를 통해 커스텀 콜백이 실행되게 하고 싶으면 구현
/// </summary>
/// <param name="data">메시지 데이터</param>
/// <returns>커스텀된 콜백</returns>
[NeedMethodImpl] public virtual UnityAction MakeCustomPreviewCallBack(FunChatMessageData data) { return null; }
```

### FunChatCustomPopup
```csharp
/// <summary>
/// 커스텀 메시지 팝업 출력
/// </summary>
/// <param name="chatUIMessagePopupType">메시지 팝업 타입</param>
/// <param name="title">타이틀 텍스트</param>
/// <param name="message">메시지 텍스트</param>
/// <param name="button">확인 버튼 텍스트</param>
/// <param name="callback">팝업을 닫을 때 호출</param>
/// <returns>기본 팝업 대체 여부</returns>
[NeedMethodImpl] public virtual bool ShowCustomMessagePopupHandler(ChatUIMessagePopupType chatUIMessagePopupType, string title, string message, string button, Action callback) { return false; }

/// <summary>
/// 커스텀 예-아니요 팝업 출력
/// </summary>
/// <param name="popupType">팝업 타입</param>
/// <param name="title">제목 텍스트</param>
/// <param name="message">메시지 텍스트</param>
/// <param name="yes">긍정 버튼 텍스트</param>
/// <param name="no">부정 버튼 텍스트</param>
/// <param name="callback">팝업을 닫을 때 유저 선택 결과와 함께 호출</param>
/// <returns>팝업 띄울 때 채팅 UI 닫을지 여부</returns>
[NeedMethodImpl] public virtual bool ShowCustomConfirmPopupHandler(ChatUIPopupType popupType, string title, string message, string yes, string no, Action<bool> callback) { return false; }

/// <summary>
/// 채팅 팝업을 게임 자체 팝업 시스템이나, 커스텀 팝업으로 출력
/// </summary>
/// <param name="popupType">팝업 타입</param>
/// <param name="defaultPopup">기본 UI 팝업</param>
/// <param name="position">팝업 위치</param>
/// <param name="data">해당 팝업에서 사용하는 데이터</param>
/// <param name="callback">커스텀 팝업을 닫을 때 호출</param>
/// <returns>기본 팝업 대체 여부</returns>
[NeedMethodImpl] public virtual bool ShowPopupHandler(ChatUIPopupType popupType, GameObject defaultPopup, Vector3? position, object data, Action callback) { return false; }

/// <summary>
/// 채팅 UI 기본 프로필 팝업 내 버튼 클릭 시 게임 프로필 팝업 출력
/// </summary>
/// <param name="extID">유저 게임 아이디 구분값</param>
/// <param name="extraData">사용자 설정 데이터</param>
/// <returns>채팅 UI 닫을지 여부</returns>
[NeedMethodImpl] public virtual bool ShowProfilePopupHandler(string extID, string extraData) { return false; }

/// <summary>
/// 신고 가능한 조건 커스텀
/// </summary>
/// <param name="funChatMessageData">메시지 데이터</param>
/// <returns>신고 가능한지</returns>
[NeedMethodImpl] public virtual bool IsReportableHandler(FunChatMessageData funChatMessageData) { return false; }
```

### FunChatCustomChannel
```csharp
/// <summary>
/// 채팅 방 제목 커스터마이즈
/// </summary>
/// <param name="chatTypeKey">채팅방 타입키</param>
/// <param name="roomKey">채팅방 룸키</param>
/// <param name="extIDs">채팅방내 유저 게임 아이디 리스트</param>
/// <param name="roomTitle">채팅방 타이틀</param>
/// <returns>커스터마이즈 된 채팅 방 명</returns>
[NeedMethodImpl] public virtual string CustomRoomTitleHandler(string chatTypeKey, string roomKey, IList<String> extIDs, string roomTitle) { return null; }

/// <summary>
/// 방 정보 변경을 가능하게 할 것인지 핸들링
/// </summary>
/// <param name="chatTypeKey">채팅방 타입키</param>
/// <param name="roomKey">채팅방 룸키</param>
[NeedMethodImpl] public virtual bool CheckRoomChangeInfoHandler(string chatTypeKey, string roomKey) { return false; }

/// <summary>
/// 방 나갈 시 액션 핸들링. 게임 서버를 통해 Leave 를 하고 싶은 경우 사용된다.
/// </summary>
/// <param name="chatTypeKey">채팅방 타입키</param>
/// <param name="roomKey">채팅방 룸키</param>
[NeedMethodImpl] public virtual void CustomLeaveRoomHandler(string chatTypeKey, string roomKey)	{ }

/// <summary>
/// 채널 명 커스터마이즈
/// </summary>
/// <param name="chatTypeKey">채팅방 타입키</param>
/// <param name="roomKey">채팅방 룸키</param>
/// <returns>커스터마이즈 된 채널 명</returns>
[NeedMethodImpl] public virtual string CustomChannelNameHandler(string chatTypeKey, string roomKey) { return null; }

/// <summary>
/// 챗킷->게임으로 채팅방 아이콘을 요청
/// </summary>
/// <param name="chatTypeKey">채팅운영툴에 설정된 chatType</param>
/// <returns>채팅방 아이콘 텍스쳐</returns>
[NeedMethodImpl] public virtual Sprite GetChannelIconHandler(string chatTypeKey) { return null; }
```

### FunChatCustomUserInfo
```csharp
/// <summary>
/// 채팅 유저 리스트에서 유저 클랜 이름 커스텀
/// </summary>
/// <param name="clanName">클랜 이름</param>
/// <returns>커스텀된 clanName</returns>
[NeedMethodImpl] public virtual string CustomChatUserListUserClanName(string clanName) { return clanName; }

/// <summary>
/// 채팅 유저 리스트에서 유저 이름 커스텀
/// </summary>
/// <param name="userName">유저 이름</param>
/// <returns>커스텀된 clanName</returns>
[NeedMethodImpl] public virtual string CustomChatUserListUserName(string userName) { return userName; }
```

### FunChatCustomMessage
```csharp
/// <summary>
/// 메시지 전송 시 챗킷->게임으로 extraDataMap string을 요청
/// </summary>
/// <param name="request">전송할 메시지</param>
/// <returns>extraDataMap json 스트링</returns>
[NeedMethodImpl] public virtual string SetExtraDataMapHandler(RequestMessage request) { return null; }

/// <summary>
/// 커스텀 메세지를 처리할 GameObject를 반환
/// </summary>
/// <param name="layoutKey">운영툴에서 설정된 LayoutKey</param>
/// <returns>IMessagePart를 구현한 클래스가 컴포넌트로 추가된 GameObject</returns>
[NeedMethodImpl] public virtual GameObject CustomMessageCallback(string layoutKey) { return null; }

/// <summary>
/// 메시지 생성 시 핸들링
/// </summary>
/// <param name="data">커스텀한 데이터</param>
[NeedMethodImpl] public virtual FunChatMessageData CustomFunChatMessageDataHandler(FunChatMessageData data) { return data; }

/// <summary>
/// 번역된 메시지 생성 시 핸들링
/// </summary>
/// <param name="data">커스텀한 데이터</param>
[NeedMethodImpl] public virtual SimpleMessageData CustomSimpleMessageDataHandler(SimpleMessageData data) { return data; }
```

### FunChatCustomEtc
```csharp
/// <summary>
/// 커스텀 로컬라이즈를 사용할 것인지
/// </summary>
[NeedMethodImpl] public virtual bool UseCustomLocalize => false;

/// <summary>
/// 커스텀 로컬라이즈
/// </summary>
/// <param name="key">스트링 키</param>
/// <param name="dynamicParameter">대치할 문자열</param>
/// <returns>결과 텍스트</returns>
[NeedMethodImpl] public virtual string CustomLocalizeHandler(string key, KeyValuePair<string, string>[] dynamicParameter) { return null; }

/// <summary>
/// 커스텀한 아이콘 GameObject 반환
/// </summary>
/// <param name="customType">커스텀하고자 하는 아이콘 종류</param>
/// <returns>커스텀한 아이콘 GameObject</returns>
[NeedMethodImpl] public virtual GameObject CustomIconCallback(CustomType customType) { return null; }

/// <summary>
/// 멘션시 핸들링
/// </summary>
/// <param name="userList">멘션 대상 유저 리스트</param>
/// <param name="callback">멘션한 유저가 선택되었을 시 호출</param>
[NeedMethodImpl] public virtual void CustomMentionHandler(List<ResponseChatUser> userList, Action<ResponseChatUser> callback) { }

/// <summary>
/// 네이티브 갤러리/ 카메라 접근시 에러 핸들링
/// </summary>
/// <param name="errorCode">네이티브 이미지 유틸리티 에러 코드</param>
/// <param name="detailCode">네이티브 이미지 유틸리티 상세 코드</param>
/// <param name="description">네이티브 이미지 유틸리티 에러 설명</param>
[NeedMethodImpl] public virtual void CustomImageUtilsErrorHandler(ImageUtilsErrorCode errorCode, ImageUtilsDetailCode detailCode, string description)
{
	if (errorCode == ImageUtilsErrorCode.PermissionError)
	{
		ImageUtils.Instance.OpenSetting(false, null);
	}
}

/// <summary>
/// 이벤트 알림을 받을 시 핸들링
/// </summary>
/// <param name="type">이벤트 종류</param>
/// <param name="message">이벤트 내용</param>
[NeedMethodImpl] public virtual void OnEventNotification(string type, string message) { }
```