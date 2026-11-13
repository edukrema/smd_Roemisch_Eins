# ER-Diagramm

```mermaid
erDiagram
    UserAccounts ||--|| UserProfiles : "gleiche Id (logisch, kein FK)"
    UserProfiles ||--o{ Games : "leitet (GameMasterId, Restrict)"
    UserProfiles ||--o{ Participants : "nimmt teil (UserId, Restrict)"
    Games ||--o{ Participants : "hat (GameId, Cascade)"
    Participants ||--o{ ParticipantAttributes : "hat (ParticipantId, Cascade)"

    UserAccounts {
        uuid Id PK
        varchar(50) Username UK
        varchar(200) PasswordHash
        timestamptz CreatedAt
    }

    UserProfiles {
        uuid Id PK "= UserAccounts.Id"
        varchar(20) Username "nullable"
        varchar(20) UsernameNormalized UK "nullable"
        timestamptz CreatedAt
    }

    Games {
        uuid Id PK
        uuid GameMasterId FK
        int MaxPlayers
        varchar(20) Status "indiziert"
        timestamptz CreatedAt
    }

    Participants {
        uuid Id PK
        uuid GameId FK "UK zusammen mit UserId"
        uuid UserId FK
        timestamptz JoinedAt
    }

    ParticipantAttributes {
        uuid Id PK
        uuid ParticipantId FK "UK zusammen mit Key"
        varchar(50) Key
        varchar(200) Value "nullable"
    }
```

