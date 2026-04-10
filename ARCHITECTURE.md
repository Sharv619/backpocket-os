# BackPocket OS — Architecture

## Data Flow Diagram

```mermaid
flowchart TD
    subgraph "User Layer"
        UI[User Voice Input<br/>Streamlit UI]
    end

    subgraph "Local Whisper"
        WHISPER[Whisper STT<br/>Local Transcription]
    end

    subgraph "Ollama Controller"
        OLLAMA[Ollama Controller<br/>Gemma 4 E4B / Phi-3.5]
    end

    subgraph "Agentic RAG"
        RAG[ChromaDB RAG<br/>Knowledge Retrieval]
    end

    subgraph "Tools"
        PDF[PDF Tool Output<br/>Invoice Generator]
    end

    subgraph "Data Stores"
        CHROMA[ChromaDB<br/>Vector Index]
        INGEST[Source Docs<br/>Fair Work, ATO]
        SQLITE[SQLite<br/>Business Data]
    end

    UI --> WHISPER
    WHISPER --> OLLAMA
    OLLAMA --> RAG
    RAG --> CHROMA
    CHROMA --> INGEST
    RAG --> OLLAMA
    OLLAMA --> PDF
    PDF --> CHROMA
    PDF --> SQLITE

    style UI fill:#ff6b6b,color:#fff
    style WHISPER fill:#4ecdc4,color:#fff
    style OLLAMA fill:#45b7d1,color:#fff
    style RAG fill:#96ceb4,color:#fff
    style CHROMA fill:#ffeaa7,color:#333
    style PDF fill:#dfe6e9,color:#333
    style INGEST fill:#dfe6e9,color:#333
    style SQLITE fill:#dfe6e9,color:#333
```

## Component Overview

| Component | Technology | Role |
|-----------|------------|------|
| **UI** | Streamlit | Voice/text interface for sole traders |
| **Whisper** | Ollama STT | Convert voice to text locally |
| **Controller** | Ollama + Custom | Route prompts, manage agent state |
| **RAG** | Custom + ChromaDB | Agentic retrieval + context assembly |
| **Vector Store** | ChromaDB | Embeddings for compliance docs |
| **PDF Output** | fpdf/reportlab | Generate invoices/reports |
| **Data** | SQLite + filesystem | Business records, never leave machine |

## Agentic RAG Flow

```mermaid
sequenceDiagram
    participant User
    participant Whisper
    participant Ollama
    participant ChromaDB
    participant Tools

    User->>Whisper: Voice input
    Whisper->>Ollama: Text prompt

    Ollama->>ChromaDB: Retrieve context
    ChromaDB->>Ollama: Relevant docs

    Ollama->>Tools: Select tool (Invoice?)
    Tools->>Ollama: Tool output

    Ollama->>User: Final response
```

## Zero-Cloud Guarantees

1. **All network calls bound to localhost:11434** (Ollama)
2. **No external API keys** — everything runs offline-capable
3. **Data at rest in `~/.backpocket/`** — user-owned directory
4. **Verifiable** — run Wireshark/tcpdump, confirm zero outbound

---

*Architecture locked. Privacy native.*