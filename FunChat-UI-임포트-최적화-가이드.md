# 소개
패키지를 임포팅하고 마이그레이션 하는 과정과 관련된 내용을 작성합니다.

## Package ExcludeList
게임사가 사용하는 ThridParty 가 FunChat UI 에서 사용하는 ThirdParty 가 중복될 수 있습니다. 이 경우 Package를 Import할 때 덮어씌워지면 안됩니다.

방법으로는 매번 임포트할 때마다 수동으로 중복되는 ThirdParty의 체크를 해제해서 덮어씌우지 않게 하는 방법이 있지만, 이건 반복 노동이고 스마트하지 못합니다.

이를 해결하기 위해 저희는 게임사 별 .Package를 따로 배포하고 개별 Exclude List를 제공합니다.

ex)
![image](uploads/2c16d9a475453935cc9dbbebf7fed31b/image.png)

첫 배포 시 임포팅 테스트를 통해 필요한 Exclude 요소를 넣어서 배포를 제공합니다.

추후 추가나 제외가 필요한 경우 문의를 통해 개선이 가능합니다.

## FunChatLinkerDiffWindow
FunChat 에서 기본 제공되고 있는 UI와 각각의 프로젝트마다 사용되고 있는 FunChatResources를 비교해주는 툴이 있습니다.
이는 FunChat 이 기능이 추가되거나 업데이트 되었을 때 각 프로젝트에 마이그레이션 시키는 과정을 쉽고 빠르게 도와줍니다.

개념 설명:
- Confirmed: 사용자가 현재의 Diff 를 확인했다는 것을 의미합니다. 이후부터 확인된 Diff 는 다른점으로 처리되지 않습니다.
- Diff: 제공되는 샘플의 프리팹과 다른점을 의미합니다.

아래 메뉴를 통해 사용하실 수 있습니다.

![image](uploads/51459f2406f0d1e652ca70fd7ce18150/image.png)

에디터창을 띄우게 되면 자동으로 왼쪽에는 기본 제공되는 FunChatLinker 가 들어가게 되고, 오른쪽에는 현재 프로젝트에서 사용하고 있는 Linker 가 등록됩니다.

아래 Calculate Diff (F5) 버튼을 누르시면 두 Linker에서 관리되고 있는 프리팹들의 차이점을 계산해서 보여줍니다.

![image](uploads/eb783c05795176fa703f9169bfc30a2b/image.png)

계산된 결과(차이점)를 아래에 리스트로 쭉 보여주도록 되어있고, 두개의 버튼이 등장합니다. 

Check Diff 를 통해 두 프리팹의 차이점을 자세하게 확인할 수 있는 에디터 창이 뜨도록 되어있습니다.

확인된 Diff 가 의도된 사항이라면 Confirm 버튼을 눌러서 다음부터는 Diff 로 처리되지 않고 Confirm 으로 처리되도록 로컬에 기록해둘 수 있습니다.

![image](uploads/2a4721c4082e9af15ffd68e7e42903c1/image.png)

위와 같이 두 프리팹의 계층 구조 차이점을 비교할 수도 있습니다. 
유니티의 하이어락키 기능을 참고해서 제작되어서 부모 자식 관계를 그룹처럼 접고 펼 수 있습니다.

![image](uploads/2fac82dd89b93883bf1dd868cd6cabc1/image.png)

![image](uploads/6d830fe473012aa22b0bf0c1a98ca915/image.png)

아래로 내리면 컴포넌트 내부의 값이 다른것이 있거나, 한쪽에는 없는 컴포넌트가 있을 시 감지해서 보여줍니다.

이를 통해 빠르게 업데이트된 부분을 체크해서 적용할 수 있습니다.
