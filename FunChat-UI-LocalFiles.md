## FunChatDiffConfirmationData
- diffConfirmationHashDictionary(`Dictionary<string, Dictionary<string, string>>`): 확인 된 프리팹 정보를 기록합니다. Fun Chat Diff Tool 에서 Confrim 버튼을 누르거나 UnConfirm 을 누르면 값이 업데이트 됩니다.
(프리팹 이름, (컴포넌트 이름, 값)) 으로 구성됩니다.

## FunChatUILocalData
- fontSizeScale(`float`): FunChat 에서 사용되는 모든 폰트의 Scale과 연동되어 있는 값을 저장합니다. FontSizeControlPopup 을 통해 해당 값을 수정할 수 있습니다.

## FunChatUIMessageCacheData
- lastMessageSeqDictionary(`Dictionary<string, FunChatMessageData>`): 방마다 마지막 메시지 시퀀스를 저장합니다. 저장된 메시지를 기준으로 처음 접속된 Room들을 판단하고 unread Count를 계산합니다
- lastReadSeqDictionary(`Dictionary<string, int>`): 방마다 마지막으로 읽은 시퀀스 번호를 저장합니다. 저장된 시퀀스에 따라서 unreadCount 를 요청하게 됩니다.

## FunChatUIUserSettingsData
- primaryChannelDic(`Dictionary<string, string>`): 처음 접속 시 조인되는 채널을 저장합니다.
- channelPinDic(`Dictionary<string, bool>`): 채널 핀 여부를 저장합니다.
- channelUseUnreadBadgeDic(`Dictionary<string, bool>`): 언리드 뱃지를 사용하는지 여부를 저장합니다.
- noticePinDic(`Dictionary<string, NoticeState<Show, Hide, Delete>>`): 공지 핀 상태를 저장합니다.

## ImageUtilsLocalData
- fileBrowserStartDirectory(`string`): 이미지 업로드 시에 파일 브라우저의 시작 위치를 캐싱합니다. 파일 브라우저를 통해 이미지를 업로드 하게 되면 값이 업데이트 됩니다.
