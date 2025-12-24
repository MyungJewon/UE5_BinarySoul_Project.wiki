### 1. 전체 게임 플로우
```mermaid
flowchart TD
    %% 스타일 정의
    classDef persistent fill:#f96,stroke:#333,stroke-width:2px,color:black;
    classDef level fill:#9cf,stroke:#333,stroke-width:2px,color:black;
    classDef action fill:#fff,stroke:#333,stroke-width:1px,color:black;
    classDef endNode fill:#ff9,stroke:#333,stroke-width:2px,color:black;

    %% 1. 시작 및 데이터 초기화
    Start((Game Start)) --> InitGI[/"GameInstance 초기화<br/>(LED_Array 생성)"/]:::persistent
    InitGI --> Level_Choice

    %% 2. 선택의 방 (Choice Room)
    subgraph Room_Choice [Level: 선택의 방]
        Level_Choice[레벨 로드]:::level --> LoadDT[("DataTable 로드<br/>(무작위 보상/대가)")]
        LoadDT --> PlayerSelect{{플레이어 선택}}
        PlayerSelect -->|"Red 선택"| SetRed[TeamID: Red 할당]
        PlayerSelect -->|"Blue 선택"| SetBlue[TeamID: Blue 할당]
    end

    SetRed --> Level_Battle
    SetBlue --> Level_Battle

    %% 3. 진영 전장 (Battle Field)
    subgraph Room_Battle [Level: 진영 전장]
        Level_Battle[레벨 로드]:::level --> Spawn[플레이어/적 스폰]
        Spawn --> BattleAct[전투 진행]:::action
        BattleAct -->|"배신 버튼"| FlipFaction[진영 반전 & AI 타겟 리셋]:::action
        FlipFaction --> BattleAct
        BattleAct -->|"보스 처치"| Win[승리 판정]
    end

    %% 4. 결과 처리 및 루프
    Win --> UpdateLED[/"LED 점등 (GameInstance)"/]:::persistent
    UpdateLED --> CheckFull{"LED 10개<br/>완료?"}

    CheckFull -->|"No (반복)"| Level_Choice
    CheckFull -->|"Yes (엔딩)"| CalcEnding{비율 계산}

    %% 5. 엔딩
    CalcEnding -->|"Red 우세"| EndRed(적색 편향 엔딩):::endNode
    CalcEnding -->|"Blue 우세"| EndBlue(청색 편향 엔딩):::endNode
    CalcEnding -->|"5:5 균형"| EndBal(균형 엔딩):::endNode
```

***
### 2. 기술적 클래스 아키텍처
```mermaid
classDiagram
    %% 클래스 관계 정의
    note "개발자 A 담당: 시스템/데이터"
    class UBinaryGameInstance {
        +TArray~int32~ LED_Array
        +SaveGame()
        +LoadGame()
    }

    class ABinaryGameState {
        +EFaction CurrentPlayerFaction
        +CheckWinningCondition()
        +UpdateLED()
    }

    class DT_Choice {
        <<DataTable>>
        +FName ID
        +float HealthModifier
        +TSubclassOf~Weapon~ WeaponToGive
    }

    note "개발자 B 담당: 전투/액션"
    class ABinaryCharacterBase {
        +ETeamID TeamID
        +float MaxHealth
        +TakeDamage()
    }

    class UBinaryCombatComponent {
        <<ActorComponent>>
        +Attack()
        +Parry()
        +Dodge()
    }

    class ABinaryPlayer {
        +UInputMappingContext
        +SetupPlayerInputComponent()
    }

    class ABinaryAI {
        +UAIPerceptionComponent
        +OnTargetPerceptionUpdated()
    }

    %% 관계선
    UBinaryGameInstance --o ABinaryGameState : 데이터 전달
    ABinaryGameState ..> DT_Choice : 참조
    
    ABinaryCharacterBase <|-- ABinaryPlayer : 상속
    ABinaryCharacterBase <|-- ABinaryAI : 상속
    ABinaryCharacterBase *-- UBinaryCombatComponent : 컴포넌트 부착
    ABinaryAI ..> ABinaryPlayer : 감지 (Perception)
```

***
### 3. 핵심 로직 시퀀스

```mermaid
sequenceDiagram
    participant P as Player
    participant OBJ as Button_Actor
    participant GS as GameState
    participant AI as AI_Enemy

    %% 선택의 방 로직
    rect rgb(240, 248, 255)
    Note over P, OBJ: [선택의 방] 버튼 상호작용
    P->>OBJ: E키 입력 (Interact)
    OBJ->>P: HP 감소 or 아이템 지급
    OBJ->>GS: Set Faction (Red/Blue)
    OBJ->>GS: 레벨 이동 요청 (Open Level)
    end

    %% 배신 시스템 로직
    rect rgb(255, 240, 245)
    Note over P, AI: [전장] 배신 버튼(Spike) 작동
    P->>OBJ: 배신 버튼 누름
    OBJ->>GS: 진영 반전 요청 (Flip Faction)
    GS->>GS: Player TeamID 변경
    
    Note right of AI: AI가 적을 다시 인식
    GS->>AI: Event Dispatcher: "Teams Changed"
    AI->>AI: Perception Reset (타겟 재설정)
    AI->>P: 공격 시작
    end
```