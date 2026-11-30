```mermaid
erDiagram
    TEST_RUN ||--o{ TEST_CASE_RESULT : contains
    TEST_RUN ||--|| REPORT : generates

    TEST_RUN {
        int id PK
        string project_path
        datetime started_at
        string status
    }
    TEST_CASE_RESULT {
        int id PK
        int run_id FK
        string test_name
        string status
        float duration
    }
    REPORT {
        int id PK
        int run_id FK
        string file_path
    }
