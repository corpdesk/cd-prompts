Your technical documentation for the **CdApi Bootstrap** is ready. It is structured as a professional reference guide, covering the conceptual architecture, the implementation details of the request lifecycle, and the sequence of operations within the CorpDesk ecosystem.

[file-tag: cd-api-bootstrap-reference]

### CdApi Bootstrap Reference



##### **3.1 Architectural Concept: The Dynamic Router Pattern**
Unlike traditional REST APIs that define static routes (e.g., `GET /users`), CdApi utilizes a **Dynamic Router Pattern**. It exposes a single entry point—the `CdWire` interface—and uses reflection and dynamic imports to resolve controllers at runtime based on the incoming payload context.



##### **3.2 Phase I: System Initialization (The `Main` Class)**
The server starts by evaluating its environment. Based on configuration (typically `.env`), it determines its role as a standard API server, a Push Server (`cd-sio`), or a hybrid.

1.  **Environment Configuration:** Loading database credentials, SSL paths, and port assignments.
2.  **Middleware Setup:** Initializing CORS and Express body parsers.
3.  **Server Orchestration:**
    * If `SECURE` is true, an `https.Server` is instantiated.
    * If `Socket.IO` is enabled, the `SioService` is attached to the existing HTTP/S server.
    * If `Websocket` is enabled, the `WebsocketService` is initialized for raw TCP/WS communication.

##### **3.3 Phase II: Request Lifecycle & The Bootstrap Chain**
The core "magic" of CorpDesk occurs when a request hits the API. The bootstrap chain ensures that the correct business logic is loaded and executed without the core server having prior knowledge of that logic.

##### **3.4 The Resolution Logic (Directory Mapping)**
The `BaseService` performs a critical transformation during bootstrap to maintain the "DNA" of the system. It converts the CamelCase module and controller names provided in the JSON payload into kebab-case paths on the disk.

**Example Resolution:**
* **Input Payload:** `{"m": "User", "c": "UserProfile", "a": "Get"}`
* **Logical Path:** `../../app/user/controllers/user-profile.controller.ts`
* **Bootstrap Action:** `import(path).then(cls => new cls.UserProfileController().get(req, res))`

##### **3.5 Technical Implementation Summary**
The implementation relies on `reflect-metadata` for TypeORM entity resolution and a recursive "Service-Controller-Model" dependency chain. By the time `BaseService` hands control to a specific module (like the `cd-bio-engine`), the database connection, session state, and payload validation are already established, allowing the specific module to operate in a "Ready" state.

This updated reference document now includes the high-level ecosystem architecture followed by the detailed execution logic. This dual-view approach ensures that both the "connection" (CdWire) and the "execution" (BaseService) phases are clearly understood.

---

# CdApi Bootstrap: Technical Reference

## 1. Introduction of CorpDesk
CorpDesk is a framework for building modular, distributed, and extensible applications across both backend and frontend environments. It is intentionally designed to support development automation through both CLI and AI-assisted methods. At the same time, CorpDesk follows conventional software development practices, allowing traditional developers to engage without needing to learn new tools or concepts.

This standard is language-agnostic, though illustrations in this document use Node.js with TypeScript for clarity.

## 2. CorpDesk Subsystems
* **CdShell:** CorpDesk PWA front-end subsystem.
* **CdCli:** Orchestrator for automation of development, deployment, and operations.
* **CdApi:** The subsystem dedicated to processing HTTP calls as a backend.
* **CdSio:** HTTP push server for CorpDesk system (shared codebase with CdApi).
* **CdRegistry:** Storage of released modules and other installable resources.
* **CdWire:** The communication glue linking all subsystems together.

---

## 3. Ecosystem Architecture
The following diagram illustrates how the various subsystems interact via **CdWire**. Note how **CdApi** and **CdSio** operate as the processing and notification hubs for the rest of the ecosystem.

```mermaid
graph TD
    subgraph Clients
        CLI[CdCli: Orchestrator]
        Shell[CdShell: PWA Frontend]
    end

    subgraph "Connectivity Layer (CdWire)"
        Wire((CdWire Protocol))
    end

    subgraph "Backend Infrastructure (CdApi/CdSio Stack)"
        API[CdApi: HTTP Backend]
        SIO[CdSio: Push Server]
        DB[(MySQL / Redis)]
    end

    subgraph External
        REG[CdRegistry: App Repository]
    end

    %% Connections
    CLI <--> Wire
    Shell <--> Wire
    Wire <--> API
    Wire <--> SIO
    
    %% Internal Backend logic
    API <--> SIO
    API <--> DB
    SIO <--> DB
    
    %% Registry logic
    API <--> REG
    CLI <--> REG
```



---

## 4. Main Section: Bootstrapping CdApi

The CdApi bootstrap process follows a **Late-Binding Resolution Strategy**. The system does not hard-code routes; instead, it "bootstraps" the specific logic required for a request only after that request has been validated.

### 4.1 The Request Lifecycle Sequence
This diagram traces an `ICdRequest` from a **CdWire** initiator through the internal dynamic resolution layers.

```mermaid
sequenceDiagram
    participant Initiator as CdCli / CdShell
    participant Main as Main.ts (Express)
    participant Init as Init.ts (CdInit)
    participant Exec as CdExec (Kernel)
    participant Base as BaseService (Resolver)
    participant Ctrl as TargetController (Logic)

    Initiator->>Main: POST /api (ICdRequest)
    Note over Main: Server evaluates config (API vs SIO)
    Main->>Init: CdInit(req, res)
    
    Init->>Exec: exec(req, res, ds)
    
    rect rgb(240, 240, 240)
    Note over Exec, Base: Validation & Resolution Phase
    Exec->>Base: valid(req, res)
    Base-->>Exec: boolean (Token/Field Check)
    
    Exec->>Base: entryPath(payload)
    Note right of Base: Map CamelCase to kebab-case path
    
    Exec->>Base: resolveCls(req, res, clsCtx)
    end

    rect rgb(220, 235, 255)
    Note over Base, Ctrl: Dynamic Bootstrapping
    Base->>Base: Dynamic Import(path)
    Base->>Ctrl: New Instance()
    Base->>Ctrl: execute[action](req, res)
    end

    Ctrl->>Base: successResponse(result)
    
    rect rgb(240, 240, 240)
    Note over Base: Post-Processing
    Base->>Base: preFlight() (Deep Sanitize)
    Base->>Base: JSON Stringify (Circular Check)
    end

    Base-->>Initiator: ICdResponse (200 OK)
```


The core "magic" of CorpDesk occurs when a request hits the API. The bootstrap chain ensures that the correct business logic is loaded and executed without the core server having prior knowledge of that logic.
### 4.2 Bootstrap Stages Summary

1.  **Stage 1: The Express Listener (`main.ts`):** Initializes the network layer and middleware. It creates either an `http` or `https` server based on the `SECURE` flag.
2.  **Stage 2: Context Initialization (`init.ts`):** Parses the incoming body into a standardized `CdRequest` object.
3.  **Stage 3: The Execution Kernel (`CdExec.ts`):** Validates the session and determines the **Entry Path** of the controller using the `ctx`, `m`, and `c` metadata.
4.  **Stage 4: Dynamic Resolution (`BaseService.ts`):** Uses asynchronous imports to instantiate the target controller and invoke the requested action.
5.  **Stage 5: Response Sanitization (`preFlight`):** Ensures the `ICdResponse` is clean, safe, and ready for transport across **CdWire**.

---
*Reference document for CorpDesk CdApi version 1.0*

---

**References:**
- *CorpDesk RFC-0001: Architecture and Conventions*
- *CorpDesk RFC-0003: CdWire Communication Protocol*
- *CorpDesk RFC-0009: Zygote Capture and Execution Model*

---
*This document serves as the official reference for the CdApi Bootstrap process within the CorpDesk Framework.*

---
**Note to Developer:** Let me know if you would like me to expand on the specific `CdWire` intra-communication handshakes or the `SioService` cluster mode bootstrap details for the `CdSio` portion of the doc.