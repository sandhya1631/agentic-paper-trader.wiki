```mermaid
  flowchart TD
      A[Market Data & Math] --> B[LLM Tool / Agent]
      B --> C[Hardcoded Code Checks]
      C --> D[Paper Broker]
```
```mermaid
  flowchart TD
      Dashboard[Dashboard]
      MarketData[Market Data]

      subgraph Core["Core Backend Engine and Schedulers"]
          Schedulers[Schedulers]
          ContextAssembler["Context Assembler<br/>Fetch the balance"]
          MathEngine["Math Engine<br/>Calculate RSI, SMA"]
      end

      subgraph Agentic["Agentic Reasoning"]
          SystemPrompt["System Prompt Engine<br/>Strategy rules<br/>JSON context"]
          LLM["LLM Model<br/>Evaluates market context"]
      end

      subgraph RiskLayer["Deterministic Risk and Execution Layer"]
          RiskPipeline["Pre trade risk pipeline<br/>Validations / Policies"]
          Blocked["Blocked<br/>Safety violation logger<br/>Flag risk"]
          PaperTrader["Paper Trader API<br/>Order placement & Status"]
      end

      Database["Database<br/>Full logs : Snapshot,<br/>LLM Results, Order Results"]

      Schedulers --> ContextAssembler
      Dashboard --> ContextAssembler
      ContextAssembler --> MarketData
      MarketData --> ContextAssembler
      ContextAssembler --> MathEngine
      MathEngine --> SystemPrompt
      SystemPrompt --> LLM
      LLM --> RiskPipeline
      RiskPipeline -->|PASS| PaperTrader
      RiskPipeline -->|FAIL| Blocked
      PaperTrader --> Database
      Blocked --> Database
      PaperTrader --> ContextAssembler
```