graph TB
    subgraph "🎯 TARGET: Agentic AI System"
        A[Frontend<br/>Web/App] --> B[API Gateway<br/>REST/GraphQL]
        B --> C[Data Layer<br/>PostgreSQL/Redis]
        B --> D[AI Agent Layer<br/>LangChain/LLM]
        B --> E[ML Services<br/>Face Rec/TF Serving]
        D --> F[Action Layer<br/>Email/SMS/DB Write]
    end

    subgraph "💥 ATTACK INFRA"
        X[Attacker C2] <--> G[Reverse Shell<br/>Meterpreter]
        X --> H[Adversarial Images]
    end

    %% Attack Flow
    I[Recon<br/>nmap/ffuf] --> J[Entry Points<br/>SQLi/RCE/API]
    J --> K[Layer 1<br/>Data Poison]
    K --> L[Layer 2<br/>Storage Tamper]
    L --> M[Layer 3<br/>Agent Hijack]
    M --> N[Layer 4<br/>Output Flood]
    N --> G[Persistence]
    
    J -.-> A
    K -.-> C
    L -.-> C
    M -.-> D
    N -.-> F
    G -.-> X
