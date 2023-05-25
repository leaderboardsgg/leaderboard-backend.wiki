# DB Design

```mermaid
erDiagram
    Leaderboard ||--|{ Category : contains
    Leaderboard {
        string Name
        string Slug
        text Info
    }
    Category ||--|{ Scored Run : contains
    Category {
        string Name
        string Name
        string Name
        string Name
    }
```