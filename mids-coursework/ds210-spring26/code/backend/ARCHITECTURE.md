# Architecture

> **Note:** This is a copy of this architecture document from the private `court-logic` repository (commit `ad1cd38`, December 24, 2026), shared here because the code itself is private. Files it mentions that are not part of this copy are shown as plain text.

> Detailed architecture diagrams for the SCOTUS Simulation system.
> See the [project README](../README.md) for setup, configuration, and usage.

---

## High-Level System Flow

```mermaid
flowchart TD
    A[/"User Input
    (case_description)"/] --> B["Config (config.py)
    LLM_PROVIDER - RETRIEVAL_MODE"]
    B --> RM{"RETRIEVAL_MODE"}
    RM -->|"faiss (default)"| C["Vector Store Loading
    (vectorstore.py)"]
    RM -->|"graph_rag"| GR["Knowledge Graph Loading
    (graph_rag.py)"]
    C -->|"BUILD=true"| D["Build FAISS
    from Opinions in S3"]
    C -->|"BUILD=false"| E["Load Pre-built
    FAISS from S3"]
    D --> F["Justice Retrievers
    Chief: combined index
    Coalitions: merged per-ideology"]
    E --> F
    GR --> GR2["Load NetworkX Graph from S3
    graph_store/knowledge_graph.pkl"]
    GR2 --> GR3["GraphRAG Retrievers
    Entity matching + graph traversal
    + citation-aware scoring"]
    F --> H
    GR3 --> H
    B --> G

    subgraph G["LLM Factory (llm.py)"]
        G1([SageMaker])
        G2([HuggingFace])
        G3([Bedrock])
    end

    G --> H

    subgraph H["LangGraph Simulation (graph.py)"]
        direction TB
        H1["Round 0: Chief Opens Case
        Frames questions - Queries combined index"]
        H2["Rounds 1-N: Coalition Debate Loop
        Liberal Coalition - Conservative Coalition
        Chief synthesizes each round"]
        H3["Final: Chief Opinion
        Ruling + Vote Tally + Transcript"]
        H1 --> H2 --> H3
    end

    H --> I[/"Output
    opinion (markdown) - transcript (JSON)"/]
    I --> J(["Serving
    Local / SageMaker
    Streaming - Non-streaming"])
```

---

## Component Architecture

```mermaid
flowchart TD
    subgraph AWS["AWS Cloud Services"]
        S3[("S3 Bucket
        opinions/ - vectorstores/")]
        SM["SageMaker Endpoint"]
        ECR["ECR (Docker Images)"]
        BK["Bedrock Runtime"]
    end

    subgraph Local["Local Development Stack"]
        direction TB
        RL["run_local.py
        streaming / non-streaming"]
        CFG["config.py
        .env settings
        RETRIEVAL_MODE"]
        GR_MOD["graph.py
        LangGraph Orchestration"]
        VS["vectorstore.py
        FAISS Build / Load from S3"]
        GRAG["graph_rag.py
        NetworkX Graph RAG"]
        CITE["citation_extractor.py
        Legal Citation Regex"]
        LLM["llm.py
        Provider Factory"]
        JP["justices.py + prompts.py
        9 Profiles - Templates"]
        TL["tools.py
        Wikipedia / Google News"]

        RL --> CFG
        CFG --> GR_MOD
        GR_MOD --> VS
        GR_MOD --> GRAG
        GRAG --> CITE
        GR_MOD --> LLM
        GR_MOD --> TL
        LLM --> JP
    end

    S3 -.-> VS
    SM -.-> LLM
    BK -.-> LLM
    ECR -.-> SM
```

---

## Deployment & Build Pipeline

```mermaid
flowchart LR
    subgraph LD["Local Development"]
        direction TB
        ENV[".env config"]
        RUN["run_local.py"]
        OUT[/"simulation_result.json
        opinion + transcript"/]
        ENV --> RUN --> OUT
    end

    subgraph BP["Build and Push"]
        direction TB
        BPS["build_and_push.py"]
        ECR_C["Check / Create ECR Repository"]
        BUILD["Build Docker Image"]
        AUTH["Authenticate Docker to ECR"]
        PUSH["Push Image to ECR"]
        BPS --> ECR_C --> BUILD --> AUTH --> PUSH
    end

    subgraph SD["SageMaker Deploy"]
        direction TB
        DEP["deploy_sagemaker.py"]
        LOAD["Load ECR Image
        Create Endpoint
        Attach to Instance"]
        SERVE["serve.py Running on Endpoint
        /ping - /invocations"]
        DEP --> LOAD --> SERVE
    end

    PUSH -->|"ECR_IMAGE_URI"| DEP
```

---

## Data Flow: Vector Store Strategy

```mermaid
flowchart TD
    BSV{"BUILD_VECTORSTORE Setting"}

    BSV -->|"true (Local Dev)"| T_LOAD["Load Opinions from S3
    s3://bucket/opinions/
    justice_id/*.json"]
    BSV -->|"false (SageMaker)"| F_LOAD["Load FAISS from S3
    s3://bucket/vectorstores/
    justice_id/index files"]

    T_LOAD --> T_EMBED["Embed and Split Documents
    (expensive!)"]
    F_LOAD --> F_EMBED["Load Embeddings Model
    (from config)"]

    T_EMBED --> T_BUILD["Build per-justice
    + combined FAISS
    (in memory)"]
    F_EMBED --> F_READY["Retrievers
    Ready to Use"]

    T_BUILD --> RET["Retrieval during Simulation
    Chief: combined index
    Liberal: merged liberal justices
    Conservative: merged conservative justices"]
    F_READY --> RET
```

---

## Data Flow: Graph RAG Strategy

When `RETRIEVAL_MODE=graph_rag`, the system uses a **NetworkX knowledge graph**
instead of FAISS vector stores for opinion retrieval.

```mermaid
flowchart TD
    CSV[("CSV Data
    final_data_enriched.csv
    ~377K rows")] --> BUILD["build_graph.py
    Parse CSV + Extract Citations"]
    JSON[("Summaries JSON
    scotus_cases_2025_
    summaries_outcomes.json")] -.-> BUILD

    BUILD --> KG["NetworkX DiGraph
    Nodes: cases, justices, coalitions
    Edges: authored, member_of, cites"]

    subgraph CE["Citation Extraction (citation_extractor.py)"]
        direction LR
        CE1["Regex: Case Name + Reporter
        e.g. Webster v. Doe, 486 U.S. 592"]
        CE2["Regex: Standalone Reporter
        e.g. 486 U.S. 592"]
        CE3["Fuzzy Matching (rapidfuzz)
        Resolve names → graph nodes"]
        CE1 --> CE3
        CE2 --> CE3
    end

    BUILD --> CE
    CE --> KG

    KG --> S3[("S3
    graph_store/knowledge_graph.pkl")]
    KG --> LOCAL[("Local
    knowledge_graph.pkl")]

    S3 --> LOAD["Load graph at simulation time
    (graph.py)"]
    LOCAL -.-> LOAD

    LOAD --> CHIEF["Chief Retriever
    All cases (unfiltered)"]
    LOAD --> LIB["Liberal Retriever
    Coalition-filtered"]
    LOAD --> CON["Conservative Retriever
    Coalition-filtered"]

    subgraph RET["GraphRAGRetriever.invoke(query)"]
        direction TB
        R1["1. Entity Recognition
        Match justice names + case names in query"]
        R2["2. Subgraph Traversal
        BFS from seed nodes (max 2 hops)"]
        R3["3. Scoring
        hop distance + citation in-degree + recency"]
        R4["4. Document Assembly
        → list[Document] (same shape as FAISS)"]
        R1 --> R2 --> R3 --> R4
    end

    CHIEF --> RET
    LIB --> RET
    CON --> RET
```

```mermaid
flowchart LR
    subgraph Schema["Knowledge Graph Schema"]
        direction TB
        J["🧑‍⚖️ Justice Node
        justice_id, name
        ideology, focus_areas"]
        C["📋 Case Node
        case_name, case_id
        date_filed, vote, outcome"]
        CO["⚖️ Coalition Node
        liberal | conservative"]

        J -->|"authored_majority
        authored_dissent
        authored_concurrence"| C
        J -->|"member_of"| CO
        C -->|"cites"| C
    end
```
