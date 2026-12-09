# Unity_Survirus

> 3D PC 생존게임 3인 팀 프로젝트 (클라이언트 3명) <br/>
> 주 사용 기술: Unity, C# (Steamworks API)
>
- 프로젝트 리드 기획, 개발, 출시 및 유지보수
- 플레이어 조작, 인벤토리, 장비, 적 AI, NPC, 생존 상태와 환경 이벤트 등 핵심 시스템 개발
- 2022.05 Steam 출시
- 2026.10 Steam 1.1.0 업데이트: 신규 기능 추가, 성능 최적화 및 기능 개선
- 교내 캡스톤디자인 경진대회 대상 수상

### [>> Steam Store Page <<](https://store.steampowered.com/app/1927040/Survirus/) <br/>

<br/>
<br/>
<br/>

## 버프, 디버프
#### 기능 및 기획 의도

플레이어의 행동과 주변 환경에 따라 다양한 상태 이상이 발생하도록 구성하여, 체력뿐 아니라 여러 생존 상태를 함께 관리하도록 설계.

| 상태 | 효과 및 발생 조건 |
| :--- | :--- |
| 출혈 | 적의 특정 공격에 의해 확률적으로 발생하며 지속 피해. 붕대 및 의료키트로 해제 가능 |
| 감염 | 바이러스 접촉 등에 의해 확률적으로 발생. 잠복기 이후 단계적으로 악화되며 사망에 이를 수 있음 |
| 정신분열 | 스트레스 80 초과 시 발생. 시야 제한, 이동속도 및 일부 아이템 회복량 감소 |
| 중독 | 특정 아이템의 반복 사용으로 발생하며 카메라 흔들림 유발 |
| 오염 | 바이러스 비에 일정량 노출되면 발생. 이후 음식이나 음료 사용 시 50% 확률로 감염. 소독용 알코올로 해제 가능 |
| 각성 | 커피 섭취 시 이동속도 증가 및 스태미너 소모량 감소 |
| 진통 | 진통제 섭취 시 추가 보호막 20 생성 |

```mermaid
flowchart TD
    A["Rain Wave<br/>바이러스 비 노출"] --> B["오염 상태"]
    B --> C["음식 및 음료 섭취"]
    B --> D["소독용 알코올 사용"]
    C -->|50% 확률| E["감염 및 상태 악화"]
    D -->|오염 해제| F["오염 상태 해소"]

    classDef environment fill:#dbeafe,stroke:#2563eb,color:#1e40af
    classDef debuff fill:#fee2e2,stroke:#dc2626,color:#991b1b
    classDef recovery fill:#dcfce7,stroke:#16a34a,color:#166534

    class A environment
    class B,E debuff
    class F recovery
```


<img src="https://user-images.githubusercontent.com/87380790/176413988-ac4343d3-2297-40a3-b379-4bb568273f94.gif" width="80%">

#### 기술적 구현
- `Coroutine`을 활용한 상태별 발생 조건, 지속 시간 및 해제 조건 관리
- 감염 진행 단계에 따른 감염 수치 및 체력 변화 처리
- `Mathf.PingPong()`과 알파값 조절을 활용한 단계별 감염 화면 연출
- `CinemachineFreeLook`과 `CinemachinePOV`의 카메라 축 조절을 통한 중독 연출
- 상태 이상에 따른 플레이어 이동속도, 아이템 효과 및 스태미너 소모량 변경

<br/>
<br/>
<br/>

## Wave
#### 기능 및 기획 의도
- 게임 내 일정 시점에 무작위 종류의 Wave 발생
- **Wind Wave**: 바이러스 확산 범위가 평소보다 크게 증가
- **Rain Wave**: 바이러스 비에 노출될 경우 오염 상태 발생
- Wave 발생 전 하늘과 안개 색상 변화 및 경고음 제공
- 반복되는 생존 과정에 환경적인 위협을 추가하고, 플레이어가 상황에 따라 행동을 결정하도록 구성
<img src="https://user-images.githubusercontent.com/87380790/176414004-a24eb7bb-e3ff-4409-a6b5-baf5eb78f5e7.gif" width="80%">
<img src="https://user-images.githubusercontent.com/87380790/176414023-61ea3087-770f-481c-91d9-d945778bf651.gif" width="80%">

#### 기술적 구현
- 게임 내 시간 및 날짜에 따른 Wave 발생 시점 관리
- 무작위 수를 활용한 Wind Wave와 Rain Wave 결정
- `OnParticleCollision()`을 활용한 바이러스 및 비 노출 판정
- Wind Wave 발생 시 바이러스 영역의 크기를 10배로 확장
- `Color.Lerp()`를 활용한 Wave 시작 및 종료 시 환경 변화 연출
- Object Pooling을 활용한 바이러스 영역 재사용

<br/>
<br/>
<br/>

## NPC 상호작용
#### 기능 및 기획 의도
- NPC와 대화, 아이템 거래, 퀘스트 및 이벤트 진행
- 게임 내 경과 날짜와 NPC를 만난 시점에 따라 변화하는 대사
- 매일 변경되는 상인의 거래 아이템
- 특정 NPC와의 상호작용을 통한 이벤트 진행
- 시간의 흐름과 플레이어의 행동에 따라 변화하는 NPC 제공
<img src="https://user-images.githubusercontent.com/87380790/176413977-a92bbcf7-3f76-4f9f-8b0c-a4190efe1564.gif" width="80%">
<img src="https://user-images.githubusercontent.com/87380790/176413982-9d0e9360-300b-4bdc-8d7b-8fd6790c59b6.gif" width="80%">
<img width="80%" src="https://github.com/user-attachments/assets/5d75e131-5d1c-4124-9a14-fb70335653c6" />

#### 기술적 구현
- NPC 식별 정보와 게임 내 날짜를 기반으로 대화 분기 처리
- NPC별 대화 진행 상태 및 이벤트 조건 관리
- `Coroutine`을 활용한 대화 진행과 종료 처리
- 게임 내 날짜 변경에 따른 상인 아이템 갱신

<br/>
<br/>
<br/>

## 1인칭 시점 전환
#### 기능 및 기획 의도
- V키를 통한 실시간 1인칭 및 3인칭 시점 전환
- 플레이어의 취향과 상황에 따라 원하는 시점으로 플레이 가능
- 시점 전환 전후에도 바라보던 방향을 유지하여 조작의 연속성 확보
- 1인칭 시점에서 캐릭터 및 장비에 의한 시야 가림 방지
<img width="80%" src="https://github.com/user-attachments/assets/43f142ee-a891-4240-a699-f7b7bd8e8f20" />
<img width="80%" src="https://github.com/user-attachments/assets/d8e128a3-0819-4b39-a889-73932e976eaf" />

#### 기술적 구현
- `CinemachineFreeLook`과 `CinemachineVirtualCamera`, `CinemachinePOV`를 활용한 시점별 카메라 구성
- 3인칭으로 복귀할 때 `FreeLook`의 카메라 축 값을 샘플링하고 이분 탐색하여 기존 시선 방향에 맞게 보정
- 시점 전환 프레임의 입력 차단 및 기존 카메라 관성 초기화
- 1인칭 시점에서 캐릭터와 장비 렌더링을 제어하고 3인칭 전환 시 기존 상태 복원

<br/>
<br/>
<br/>

## 적 AI
#### 기능 및 기획 의도
- 서로 다른 공격 패턴을 가진 3종의 적 구현
- 플레이어의 위치와 상황에 따른 대기, 추격, 공격, 복귀 행동
- 돌진, 근접 공격, 총기 공격 등 적별 전투 패턴 제공
- 일부 적의 체력 감소에 따른 슈퍼아머 및 공격 패턴 변화
- 적 종류에 따라 대응 방식과 전투 전략이 달라지도록 구성

```mermaid
stateDiagram-v2
    state "대기 (Idle)" as Idle
    state "추격 (Chase)" as Chase
    state "공격 (Attack)" as Attack
    state "복귀 (Return)" as Return

    [*] --> Idle
    Idle --> Chase : 플레이어 탐지
    Idle --> Attack : 공격 범위 내 탐지
    Chase --> Attack : 공격 조건 충족
    Attack --> Chase : 추격 재개
    Chase --> Return : 추격 범위 초과
    Attack --> Return : 복귀 조건 충족
    Return --> Idle : 복귀 완료
```

<img src="https://user-images.githubusercontent.com/87380790/176473318-ef6374d0-96e9-4649-ac59-1e989e9f915a.gif" width="80%">
<img src="https://user-images.githubusercontent.com/87380790/176473329-f004e516-1fd1-4efc-90b2-932c9b4f42bc.gif" width="80%">
<img src="https://user-images.githubusercontent.com/87380790/176473341-9dbbe58d-a002-4fa6-883a-b20f0af99bdf.gif" width="80%">

#### 기술적 구현
- `Coroutine` 기반의 FSM 형태로 대기, 추격, 공격, 복귀 상태 관리
- 상태 전환 시 기존 `Coroutine`을 중단하여 행동 중복 및 상태 충돌 방지
- `NavMeshAgent`를 활용한 적 이동 및 경로 탐색
- `Raycast`를 활용한 공격 대상 및 충돌 판정
- 플레이어와의 거리에 따른 AI 연산 활성화 및 비활성화
- 비활성화된 적이 다시 활성화될 때 `Animator.Rebind()`를 통해 AI 상태와 애니메이션 동기화
<br/>
<br/>
<br/>

## 자동 난이도 조절
#### 기능 및 기획 의도
- 플레이어의 전투 성과에 따라 자동으로 난이도가 상승하는 시스템
- 일정 시간 내 적을 다수 처치하면 난이도 상승
- 난이도 상승에 따라 적의 체력과 공격력 증가
- 플레이어의 성장에 따라 전투의 긴장감이 떨어지지 않도록 설계

```mermaid
%%{init: {"flowchart": {"padding": 5, "rankSpacing": 30, "nodeSpacing": 25}}}%%
flowchart TD
    A[적 1명 처치] --> B[60초간 처치 수 추적]
    B --> C{5명 이상<br/>처치?}
    C -->|Yes| D{난이도 상승<br/>가능?}
    C -->|시간 초과| G[난이도 유지]
    D -->|Yes| E[난이도 1 증가]
    D -->|No| G
    E --> F[적 체력 +50 / 공격력 +5]
    F --> H[처치 수 및 추적 상태 초기화]
    G --> H
    H --> A

    style C font-size:12px
    style D font-size:12px
```

#### 기술적 구현
- `Coroutine`을 활용한 적 처치 수 및 경과 시간 추적
- 60초 이내에 적 5명 처치 시 난이도 상승
- 난이도 상승 시 적의 체력 50, 공격력 5 증가

<br/>
<br/>
<br/>

## 아이템 사용
#### 기능 및 기획 의도
- 음식, 음료, 의료용품 등을 사용하여 체력, 허기, 갈증, 스트레스 관리
- 커피의 각성 효과, 진통제의 보호막 등 아이템별 특수 효과 제공
- 일부 아이템의 반복 사용에 따른 중독 위험
- 사용 애니메이션과 취소 가능한 사용 대기 시간을 적용하여 즉각적인 회복 제한
- 상태에 따라 동일한 아이템도 다른 결과를 가져오도록 구성

<img src="https://user-images.githubusercontent.com/87380790/176413960-6ae0a0a0-9275-455a-8b4b-d4ffac4444dd.gif" width="80%">

#### 기술적 구현
- `Coroutine`을 활용한 시간 경과에 따른 생존 수치 변화
- 아이템 종류에 따른 회복 수치 및 상태 이상 처리
- 오염 상태에서 음식이나 음료 사용 시 확률적 감염 처리
- 정신분열 상태에서 허기 및 갈증 회복량 감소

<br/>
<br/>
<br/>

## 인벤토리
#### 기능 및 기획 의도
- 사각형 슬롯 기반의 인벤토리 및 가방 시스템
- 가방 종류에 따른 아이템 수납 공간 확장
- 아이템 종류에 따른 중첩 보관 및 수량 제한
- 드래그 앤 드롭을 통한 인벤토리, 가방, 보관함, 장비 슬롯 간 아이템 이동
- 아이템 정렬, 툴팁, 신규 획득 아이템 표시
- 제한된 수납 공간에서 필요한 생존 물자를 선택하도록 구성

<img src="https://user-images.githubusercontent.com/87380790/176413923-d181ae42-f7f1-4c40-a0b8-b0d4025f9c24.gif" width="80%">

#### 기술적 구현
- `List<Item>` 기반 아이템 데이터 관리 및 슬롯 인덱스에 따른 UI 배치
- `IBeginDragHandler`, `IDragHandler`, `IEndDragHandler`를 활용한 드래그 앤 드롭 구현
- 이동 대상의 수납 공간과 아이템 중첩 가능 여부를 확인한 후 아이템 이동 처리

<br/>
<br/>
<br/>

## 장비 착용
#### 기능 및 기획 의도
- 방독면, 방탄복, 가방, 무기 등 장비 착용 및 교체
- 장비 종류에 따른 생존 능력과 전투 능력 변화
- 착용한 장비를 플레이어 캐릭터 외형에 반영
- 2개의 무기 슬롯과 퀵슬롯을 활용한 빠른 무기 전환
- 무기별 장전 상태 관리

<img src="https://user-images.githubusercontent.com/87380790/176413932-6d113e92-ef75-46ad-b373-aba31583ab0c.gif" width="80%">
#### 기술적 구현
- 장비 종류에 따른 슬롯 구분 및 장착 가능 여부 검증
- 장비 교체 시 기존 장비의 인벤토리 및 가방 이동 처리
- 숫자키 입력에 따른 퀵슬롯 전환 및 무기 상태 갱신

<br/>
<br/>
<br/>

## 보관함
#### 기능 및 기획 의도
- 서랍장, 수납장, 상자 등 독립적인 보관함 제공
- 보관함 및 적 종류에 따른 무작위 아이템 생성
- 적 처치 이후 시체를 탐색하여 아이템 획득 가능
- 탐색과 전투를 통해 생존에 필요한 물자를 확보하는 플레이 흐름 구성
<img src="https://user-images.githubusercontent.com/87380790/176413942-1c0c5b69-7ef5-401e-91c4-a9d33320c39e.gif" width="80%">

#### 기술적 구현
- 보관함마다 독립적인 Storage 인스턴스를 통한 아이템 데이터 관리
- 보관함 및 적 종류에 따른 랜덤 아이템 생성 로직
- ES3 에셋을 활용한 보관함별 아이템 데이터 저장 및 복원
- Changed 이벤트를 활용한 아이템 변경 감지

<br/>
<br/>
<br/>

## 실시간 낮과 밤
#### 기능 및 기획 의도
- 게임 내 시간 경과에 따른 아침, 낮, 저녁, 밤 변화
- 시간대별 태양의 위치, 하늘 색상, 조명 및 안개 변화
- 날짜 경과에 따른 NPC 대화, 거래 아이템 및 환경 이벤트 변화
<img src="https://user-images.githubusercontent.com/87380790/176414036-5c083b02-a9d4-47b5-ad5d-ec7245801289.gif" width="80%">

#### 기술적 구현
- `Coroutine`과 시간 누적 처리를 활용한 게임 내 시간 관리
- `Quaternion.Euler()`를 활용한 태양 방향 조절
- `RenderSettings.skybox`의 `AtmosphereThickness`, `SkyTint` 값 조절
- `Color.Lerp()`를 활용한 조명 및 안개 색상 보간

<br/>
<br/>
<br/>

## 총기 장착 시 조준 확대
#### 기능 및 기획 의도
- 총기 장착 상태에서 마우스 우클릭을 통한 조준 확대
- 원거리 적을 보다 정확하게 조준할 수 있도록 시야 제공
- 1인칭과 3인칭 모두 조준 확대 지원
<img width="80%" src="https://github.com/user-attachments/assets/374c2019-54c5-40ce-917d-e746ad5da2e0" />

#### 기술적 구현
- 장착 무기 종류와 플레이어 상태에 따른 조준 가능 여부 확인
- 시점별 기본 FOV 및 조준 확대 FOV 관리
- `Mathf.Clamp()`를 활용한 FOV 범위 제한
- `Mathf.SmoothDamp()`를 활용한 부드러운 확대 및 축소

<br/>
<br/>
<br/>

## 엔딩
#### 기능 및 기획 의도
- 마을에서 탈출하기 위해 필요한 부품 탐색
- 배터리, 테이프, 나침반, 와이어 커터를 수집하여 트럭 수리 완료 후 마을 탈출 및 엔딩
- 생존에 필요한 물자를 모으는 과정에 최종적인 플레이 목표 제공
<img src="https://user-images.githubusercontent.com/87380790/176414043-b6bc5fdb-25cc-4287-9d6c-0d32e6e03b40.gif" width="80%">

#### 기술적 구현
- 인벤토리 및 가방 데이터를 기반으로 엔딩 조건 충족 여부 검증
- Unity `Timeline`을 활용한 엔딩 씬과 크레딧
- Steamworks API를 활용한 엔딩 도전과제 처리


<br/>
<br/>
<br/>

## 상호작용
#### 기능 및 기획 의도
- 화면 중앙에 위치한 물체와 상호작용
- 아이템 획득, 보관함 열기, NPC 대화, 적 시체 약탈 등 지원
- 상호작용 대상에 따라 행동 안내 문구를 표시하여 직관적인 조작 제공
<img src="https://user-images.githubusercontent.com/87380790/176413883-80c67438-98c8-42f5-8a47-3441e9b0cf4e.gif" width="80%">

#### 기술적 구현
- 카메라의 `ViewportPointToRay()`와 `Physics.Raycast()`를 활용한 상호작용 대상 식별
- `UnityEvent`를 활용한 물체별 상호작용 이벤트 실행
- 1인칭과 3인칭에서 공통으로 사용할 수 있는 Raycast 유틸리티 구현

<br/>
<br/>
<br/>

### [>> Steam Store Page <<](https://store.steampowered.com/app/1927040/Survirus/) <br/>



















