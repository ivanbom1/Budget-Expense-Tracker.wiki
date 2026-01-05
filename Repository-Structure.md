## Root folder diagram

```mermaid
graph TD
    A[Budget-Expense-Tracker]

    A --> B[back_end]
    A --> C[front_end]
    A --> D[README.md]
    A --> E[.gitignore]
    A --> F[requirements.txt]
    A --> G[.env]

    %% Backend
    B --> B1[app.py]
    B --> B2[controllers]
    B --> B4[db]
    B --> B5[models]
    B --> B6[routes]
    B --> B7[services]

    %% Frontend
    C --> C1[templates]
    C --> C2[app.py]

