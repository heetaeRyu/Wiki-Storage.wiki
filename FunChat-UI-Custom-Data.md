## FunChat
| Name | type | Description |
| --- | --- | --- |
| port | `int` | 접속 포트 |
| clientKey | `string` | 발급 받은 클라이언트 키 |
| projectKey | `string` | 발급 받은 프로젝트 키 |
| serverHost | `string` | 사용하지 않음 |
| socketHost | `string` | 접속 서버 |
| extID | `string` | 유저 식별 아이디 |
| password| `string` | 유저 비밀번호 |
| timeOut | `float` | 접속 대기 시간 |
| enableReconnect | `bool` | Disconnect Force를 제외하고는 접속 재시도 실시 |
| reconnectDelay | `float` | 접속실패시 재시도 대기시간(sec) |
| responseTimeout | `float` | 응답대기 시간, 초과시 Disconnect & Try reconnect |
| heartbeatAllowFailCount | `int` | Heartbeat 체크를 몇번 실패시 Disconnect 할지 |
| heartbeatCheckInterval | `float` | Heartbeat 체크 인터벌(sec), 보낸후 이시간 이상 응답이 없을경우 Disconnect |
| connectionRetryCount | `int` | 접속실패시 재시도 카운트, -1일경우 무한 재시도 |
| defaultRoomPagingSize | `int` | 요청 한번에 갖고 올 참여중인 방 갯수의 기본값 FunChat.GetJoinedRoomListWithPaging 호출 시 기본값(-1)로 설정 시 사용됨 |
| defaultUserListSize | `int` | FunChat.GetJoinedRoomListWithPaging 로 가져온 방안 페이징 유저 수의 기본값 |
| translationRequestLang | `string` | 번역할 언어 설정 |
| translationTimeout | `int` | 번역요청 타임아웃(기본값 10초) |
| resource | `string` | (optional) 로그인 리소스(ex : PC, MOBILE 등). 중복 로그인의 단위로 사용됨. 미입력시 DEFAULT 리소스로 할당 |
| userGrade | `string` | (optional) 유저 권한 이름. 미입력시 갑 으로 할당 |
| useReportOptionOnError | `bool` | 펀챗 서버 에러 발생 시 로그 저장 여부 |
| allowSendToBlockUser | `bool` | 차단된 대상이 메시지를 보낼 수 있도록 할지 |
| dateFormat | `string` | 날자를 표현하는 문자열의 포맷 https://docs.microsoft.com/ko-kr/dotnet/standard/base-types/custom-date-and-time-format-strings |
| timeFormat | `string` | 시간을 표현하는 문자열의 포맷 https://docs.microsoft.com/ko-kr/dotnet/standard/base-types/custom-date-and-time-format-strings |

## FunChatUI
| Name | type | Description |
| --- | --- | --- |
| language | `SystemLanguage` | 채팅 UI 언어. (System Enum) |
| unreadBadgeType | `UnreadBadgeType` | 언리드 뱃지를 어떻게 표현할지 (None, RedDot, RedDotAndCount,) |
| isLandscape | `bool?` | Default Orientation, 세팅안할시 ProjectSettings에서 가져옴 |
| enableRotate | `bool` | 디바이스 회전 가능 여부 |
| cameraDepth | `int` | 채팅 컨테이너가 보여지는 카메라의 Depth / 캔버스의 sorting layer |
| returnAspectOnExit | `bool` | 채팅 UI를 닫을 때 기존의 Aspect로 돌아갈지 여부 |
| uiRenderType | `UIRenderType` | UI Render 방식 (WorldSpace, ScreenOverlay) |
| fontData| `FontData` | 폰트 설정 데이터 |
| useTranslation | `bool` | 메세지 번역 사용 여부 |
| imageUtilsInitializeInfo | `ImageUtilsInitializeInfo` | 이미지 유틸리티 설정 데이터 |
| nonDeletableGroupChatNameList | `List<string>` | 삭제할 수 없는 그룹 챗 리스트 |
| optimizeMainChatTypeList| `List<string>` | 최적화된 디폴트 접속 방 리스트 |
| useMention | `bool` | 멘션 사용 여부 |
| mentionTagString | `string` | 멘션 태그 스트링 |
| mainChatTypeKey | `string` | 프리뷰에 보여줄 채팅방 타입. 처음 MainRoom 이 될 채널을 의미한다. |
| uploadChannelChatTypeKeys | `string` | 이미지 업로드가 가능한 채널 |
| mainChatTypeKey | `IList<string>` | 프리뷰에 보여줄 채팅방 타입. 처음 MainRoom 이 될 채널을 의미한다. |
| defaultPrivateChatTypeKey | `string` | 채팅 UI에서 기본으로 사용할 PRIVATE 카테고리 채팅방 타입키 |
| gmLayoutKey | `string` | GM 메시지에서 사용되는 레이아웃 키 |
| isSelectByPreviewChannelWhenOpenChatUI | `bool` | 채팅 UI를 열 때 프리뷰에 포커스되어 있는 채널을 열리도록 할 것인지 |

```csharp
public class FontData
{
    public float fontUISizeOffset = 1f;
    public float fontMessageSizeOffset = 1f;
}

public class ImageUtilsInitializeInfo
{
    public int maxImageSize = 1024; // image file max size, KB
    public int thumbnailWidth = 200; // thumbnail max width
    public int thumbnailHeight = 200; // thumbnail max height
    public int thumbnailSizePolicy = (int)ResizePolicy.KEEP_RATIO_AND_MATCH_AREA; // check Enum ResizePoicy

#if UNITY_ANDROID
    public string applicationIdentifier;
#endif
}
```