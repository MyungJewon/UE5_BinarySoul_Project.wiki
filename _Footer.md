```mermaid
graph TD
    %% 노드 스타일 정의
    classDef persistent fill:#f96,stroke:#333,stroke-width:2px,color:black;
    classDef level fill:#9cf,stroke:#333,stroke-width:2px,color:black;
    classDef logic fill:#fff,stroke:#333,stroke-width:1px,color:black;
    classDef ending fill:#ff9,stroke:#333,stroke-width:2px,color:black;

    %% 1. 데이터 유지 (GameInstance)
    GI[("GameInstance<br/>(Unity: DontDestroyOnLoad)<br/><br/>• LED 상태 배열 (10 slots)<br/>• 플레이어 HP/장비 정보")]:::persistent

    %% 2. 선택의 방 (Level 1)
    subgraph ChoiceRoom_Level [Level: 선택의 방]
        Start((게임 시작)) --> CR_Logic["선택 로직"]
        CR_Logic -->|Red 버튼| CR_Red["위험: HP 감소 + 무기 획득<br/>(Red 진영 선택)"]
        CR_Logic -->|Blue 버튼| CR_Blue["확률: 전설 아이템 시도<br/>(Blue 진영 선택)"]
    end

    %% 연결: 레벨 로드 (서브그래프 내부의 구체적인 노드로 연결 수정)
    CR_Red -->|Load Level| GM_Battle
    CR_Blue -->|Load Level| GM_Battle

    %% 3. 진영 전장 (Level 2)
    subgraph Battle_Level [Level: 진영 전장]
        direction TB
        GM_Battle["GameMode: Battle<br/>(규칙 관리)"]:::level
        
        Combat["전투 진행<br/>(Soul-like Action)"]:::logic
        Spike["배신 버튼 (Spike) 입력"]:::logic
        
        GM_Battle --> Combat
        Combat -->|Q키 입력?| Spike
        Spike -->|진영 반전| Combat
        
        Combat -->|전투 승리| Result["결과 정산"]
    end

    %% 4. 루프 및 엔딩 판단
    Result -->|승리한 진영 색상 저장| GI
    GI --> Check{"LED 개수 == 10?"}
    
    %% 수정: 서브그래프 이름 대신 내부의 Start 노드로 연결
    Check -->|No - 반복| Start
    Check -->|Yes - 엔딩| Ending_Calc{"색상 비율 계산"}

    %% 5. 엔딩 분기
    Ending_Calc -->|Red 7개 이상| End_R["적색 편향 엔딩<br/>(강압적 통제)"]:::ending
    Ending_Calc -->|Blue 7개 이상| End_B["청색 편향 엔딩<br/>(차가운 이성)"]:::ending
    Ending_Calc -->|그 외 5대5| End_Bal["균형 엔딩<br/>(공존)"]:::ending
```