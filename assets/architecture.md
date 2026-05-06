```mermaid
flowchart LR
    subgraph Client["React + Vite Frontend"]
        UI[Dashboard / Transactions / Settings]
        Plaid[react-plaid-link]
    end

    subgraph API["Express API"]
        TX[/api/transactions/]
        UP[/api/upload/]
        AL[/api/allocations/]
        PL[/api/plaid/]
    end

    subgraph Cat["Categorization Pipeline"]
        Rules[Rule Engine<br/>regex + thresholds]
        LLM[LLM Categorizer<br/>Gemini or local Qwen]
        Corrections[(category_corrections<br/>learned rules)]
    end

    subgraph Data["SQLite (better-sqlite3)"]
        Users[(users)]
        Accounts[(accounts)]
        Txns[(transactions)]
        Allocations[(allocations)]
        PlaidItems[(plaid_items<br/>encrypted access tokens)]
    end

    subgraph Ext["External"]
        PlaidAPI[Plaid Link / Sync]
        Gemini[Gemini PDF parser]
    end

    UI --> TX
    UI --> AL
    Plaid --> PL
    UP -.PDF.-> Gemini
    PL --> PlaidAPI
    TX --> Rules
    Rules -->|fallback| LLM
    Corrections -.context.-> LLM
    Rules --> Txns
    LLM --> Txns
    PL --> PlaidItems
    Plaid -.public_token.-> PL
```
