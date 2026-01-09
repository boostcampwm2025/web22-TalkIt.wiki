```mermaid
erDiagram
    %% 1. 사용자 및 인증 (User & Auth)
    USERS {
        bigint id PK
        string email "Nullable (OAuth)"
        string nickname
        string bio
        string profile_image_url
        datetime created_at
        datetime updated_at
    }

    USER_OAUTH {
        bigint id PK
        bigint user_id FK
        string provider "local, google, kakao"
        string provider_user_id "OAuth ID / Email"
        string password_hash "Nullable"
        datetime created_at
    }

    USER_CREDITS {
        bigint id PK
        bigint user_id FK
        int amount "-1, +5"
        string reason "ANSWER, REWARD"
        datetime created_at
    }
  
    USER_STATS {
        bigint user_id PK,FK "1:1 매핑"
        int level
        int current_xp
        int streak_days
        int total_study_time_sec "누적 학습시간"
        int total_solved_questions "누적 문제수"
        datetime updated_at
    }

    %% 2. 학습 콘텐츠 (Content)
    QUESTIONS {
        bigint id PK
        text content
        text guide
        string category "OS, NETWORK..."
        string difficulty "EASY, MEDIUM, HARD"
        int time_limit_sec
        datetime created_at
    }

    QUESTION_RUBRIC_ITEMS {
        bigint id PK
        bigint question_id FK
        text keywords_text
        float weight
    }

    %% 3. 학습 기록 (Activity)
    USER_ANSWERS {
        bigint answer_id PK
        bigint user_id FK
        bigint question_id FK
        text answer_text "STT 결과 + 수정본"
        int time_spent_sec
        int overall_score
        json feedback_json "강점/약점/키워드"
        datetime created_at
    }

    %% 4. 게이미피케이션 (Gamification)
    BADGES {
        bigint id PK
        string name
        string description
        string condition
        int reward_xp
        string icon_url
        string color
    }

    USER_BADGES {
        bigint id PK
        bigint user_id FK
        bigint badge_id FK
        datetime created_at
    }

    XP {
        int level PK
        int required_xp
    }

    %% 관계 정의
    USERS ||--o{ USER_OAUTH : "has_accounts"
    USERS ||--o{ USER_CREDITS : "has_history"
    USERS ||--|| USER_STATS : "has_summary"
    
    USERS ||--o{ USER_ANSWERS : "submits"
    QUESTIONS ||--o{ USER_ANSWERS : "answered_in"
    
    QUESTIONS ||--o{ QUESTION_RUBRIC_ITEMS : "evaluated_by"
    
    USERS ||--o{ USER_BADGES : "earns"
    BADGES ||--o{ USER_BADGES : "awarded_to"
```