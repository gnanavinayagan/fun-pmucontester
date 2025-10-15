# PMU Connection Tester - Architecture Flowchart

## High-Level Architecture

```mermaid
graph TB
    PMU[PMU/PDC Device] -->|TCP/UDP/Serial| CONN[Connection Manager]
    FILE[File Replay] -->|Simulated Stream| CONN

    CONN -->|Raw Bytes| PARSER[IEEE C37.118 Parser]
    PARSER -->|Parsed Frames| BUFFER[Circular Buffer]
    BUFFER -->|50 Hz Stream| WS[WebSocket Server]

    WS -->|Real-time Data| FRONTEND[React Frontend]
    FRONTEND -->|Commands| WS
    WS -->|Protocol Commands| PROTO[Protocol Handler]
    PROTO -->|CMD Frames| PMU

    FRONTEND --> VIZ[uPlot Visualization]
    FRONTEND --> STATE[Zustand State]
    FRONTEND --> UI[5-Panel UI]

    VIZ -->|Frequency Graph| GRAPH1[Graph: Frequency]
    VIZ -->|Phasor Graph| GRAPH2[Graph: Angles]
```

## Detailed Data Flow

```mermaid
graph LR
    subgraph "Data Sources"
        A1[TCP Connection]
        A2[UDP Connection]
        A3[Serial Port]
        A4[File Replay]
    end

    subgraph "Backend - FastAPI"
        B1[Connection Manager]
        B2[Custom Parser]
        B3[Frame Validator]
        B4[Circular Buffer]
        B5[WebSocket Server]
        B6[Protocol Handler]
    end

    subgraph "Frontend - React"
        C1[WebSocket Client]
        C2[Zustand Store]
        C3[Data Processor]
        C4[uPlot Renderer]
        C5[UI Components]
    end

    A1 -->|Bytes| B1
    A2 -->|Bytes| B1
    A3 -->|Bytes| B1
    A4 -->|Bytes| B1

    B1 -->|Raw Stream| B2
    B2 -->|Parsed Frames| B3
    B3 -->|Valid Frames| B4
    B4 -->|50 Hz Data| B5

    B5 -->|JSON via WS| C1
    C1 -->|Update State| C2
    C2 -->|Processed Data| C3
    C3 -->|Plot Data| C4
    C2 -->|UI State| C5

    C5 -->|User Commands| C1
    C1 -->|Protocol Commands| B6
    B6 -->|CMD Frames| B1
```

## Command Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as React UI
    participant WS as WebSocket
    participant Backend as FastAPI
    participant PMU as PMU Device

    User->>UI: Click "Connect"
    UI->>WS: Send Connect Command
    WS->>Backend: Connection Request
    Backend->>PMU: Establish Connection
    PMU-->>Backend: Connection ACK
    Backend-->>WS: Connected Status
    WS-->>UI: Update UI State

    User->>UI: Click "Request Config"
    UI->>WS: CMD: Request CFG-2
    WS->>Backend: Protocol Command
    Backend->>PMU: 0xAA41 0x05 (CFG-2)
    PMU-->>Backend: CFG-2 Frame
    Backend-->>WS: Parsed Config
    WS-->>UI: Display Config

    User->>UI: Click "Turn ON Data"
    UI->>WS: CMD: Turn ON Data
    WS->>Backend: Protocol Command
    Backend->>PMU: 0xAA41 0x02 (DATA ON)
    PMU-->>Backend: Data Frames @50Hz
    Backend-->>WS: Stream Data @50Hz
    WS-->>UI: Real-time Update
```

## Component Architecture

```mermaid
graph TB
    subgraph "Panel 1 - Connection Parameters"
        P1A[Connection Type Tabs]
        P1B[Connection Fields]
        P1C[Connect/Disconnect]
    end

    subgraph "Panel 2 - Protocol Config"
        P2A[Device ID Input]
        P2B[Request Config Button]
        P2C[Turn ON/OFF Data]
    end

    subgraph "Panel 3 - PMU Config"
        P3A[PMU Selector]
        P3B[Phasor Checkboxes]
        P3C[STAT Word Display]
    end

    subgraph "Panel 4 - Visualization"
        P4A[Frequency Graph]
        P4B[Phasor Angle Graph]
        P4C[Settings/Messages/Protocol Tabs]
    end

    subgraph "Panel 5 - Frame Detail"
        P5A[Frame Info Header]
        P5B[Hex/Decimal/Binary/ASCII Display]
        P5C[Collapsible Toggle]
    end

    subgraph "Backend Services"
        SVC1[Connection Service]
        SVC2[Parser Service]
        SVC3[WebSocket Service]
        SVC4[Protocol Service]
    end

    P1C -->|Connect Command| SVC1
    P2B -->|Request CFG| SVC4
    P2C -->|Data ON/OFF| SVC4

    SVC1 -->|Raw Bytes| SVC2
    SVC2 -->|Parsed Frames| SVC3
    SVC3 -->|Real-time Data| P4A
    SVC3 -->|Real-time Data| P4B
    SVC3 -->|Frame Detail| P5B
    SVC3 -->|Config Data| P3A
```

## State Management Flow

```mermaid
graph LR
    subgraph "Zustand Store"
        S1[Connection State]
        S2[Config State]
        S3[Data Buffer State]
        S4[UI State]
    end

    WS[WebSocket Events] -->|Connection Status| S1
    WS -->|CFG Frames| S2
    WS -->|Data Frames| S3

    S1 -->|Subscribe| UI1[Connection Panel]
    S2 -->|Subscribe| UI2[Protocol Panel]
    S2 -->|Subscribe| UI3[PMU Config Panel]
    S3 -->|Subscribe| UI4[Visualization Panel]
    S3 -->|Subscribe| UI5[Frame Detail Panel]
    S4 -->|Subscribe| UI6[Status Bar]

    UI1 -->|Action| S1
    UI2 -->|Action| S2
    UI3 -->|Action| S4
```

## Parser Pipeline

```mermaid
graph LR
    A[Raw Byte Stream] -->|Read| B[Sync Byte Check]
    B -->|0xAA| C[Frame Size Parser]
    C -->|Valid Size| D[Frame Type Detection]

    D -->|0x01/0x02/0x03| E1[Data Frame Parser]
    D -->|0x11/0x12/0x13| E2[Config Frame Parser]
    D -->|0x21| E3[Command Frame Parser]
    D -->|0x31| E4[Header Frame Parser]

    E1 -->|Parse Phasors| F1[Phasor Decoder]
    E1 -->|Parse FREQ| F2[Frequency Extractor]
    E1 -->|Parse STAT| F3[STAT Word Decoder]

    E2 -->|Parse STN| G1[Station Name]
    E2 -->|Parse PHASOR_CNT| G2[Phasor Config]
    E2 -->|Parse DATA_RATE| G3[Frame Rate]

    F1 --> H[CRC Validation]
    F2 --> H
    F3 --> H
    G1 --> H
    G2 --> H
    G3 --> H

    H -->|Valid| I[Parsed Frame Object]
    H -->|Invalid| J[Error Handler]
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "Docker Compose"
        subgraph "Backend Container"
            B1[FastAPI App]
            B2[Python 3.11]
            B3[pyserial]
            B4[Custom Parser]
        end

        subgraph "Frontend Container"
            F1[Nginx]
            F2[React Build]
            F3[Static Assets]
        end

        subgraph "Development Only"
            D1[Vite Dev Server]
            D2[Hot Reload]
        end
    end

    EXT[External PMU] -->|TCP/UDP/Serial| B1
    B1 <-->|WebSocket :8000| F1
    F1 -->|HTTP :80| BROWSER[Browser]

    D1 -.->|Dev Mode| BROWSER
```

## Error Handling Flow

```mermaid
graph TD
    A[Operation] -->|Try| B{Success?}

    B -->|Yes| C[Continue]
    B -->|No| D{Error Type?}

    D -->|Connection Error| E1[Retry Logic]
    D -->|Parse Error| E2[Log & Skip Frame]
    D -->|Timeout| E3[Reconnect]
    D -->|Invalid CRC| E4[Discard Frame]

    E1 -->|Max Retries| F[Update UI Status]
    E2 --> F
    E3 --> F
    E4 --> F

    F -->|Notify User| G[Display Error Message]
    G -->|User Action| H[Reset/Reconnect]
```

## Performance Optimization

```mermaid
graph LR
    subgraph "Frontend Optimizations"
        FO1[Circular Buffer<br/>TypedArray]
        FO2[Selective Re-render<br/>Zustand]
        FO3[Canvas Rendering<br/>uPlot]
        FO4[Web Workers<br/>Future]
    end

    subgraph "Backend Optimizations"
        BO1[Async I/O<br/>asyncio]
        BO2[Binary Parsing<br/>struct]
        BO3[Memory Pool<br/>Circular Buffer]
        BO4[Batch Processing<br/>50 frames/sec]
    end

    subgraph "Network Optimizations"
        NO1[WebSocket<br/>Full-Duplex]
        NO2[Binary Protocol<br/>msgpack]
        NO3[Compression<br/>Optional]
    end

    DATA[PMU Data Stream] --> BO1
    BO1 --> BO2
    BO2 --> BO3
    BO3 --> BO4
    BO4 --> NO1
    NO1 --> FO1
    FO1 --> FO2
    FO2 --> FO3
```

## Testing Strategy

```mermaid
graph TB
    subgraph "Unit Tests"
        U1[Parser Tests<br/>pytest]
        U2[Component Tests<br/>Vitest]
        U3[State Tests<br/>Vitest]
    end

    subgraph "Integration Tests"
        I1[WebSocket Tests<br/>pytest-asyncio]
        I2[API Tests<br/>FastAPI TestClient]
        I3[E2E Tests<br/>Playwright]
    end

    subgraph "Performance Tests"
        P1[50 Hz Load Test]
        P2[Memory Leak Test]
        P3[Latency Test]
    end

    CODE[Code Changes] --> U1
    CODE --> U2
    CODE --> U3

    U1 --> I1
    U2 --> I2
    U3 --> I3

    I1 --> P1
    I2 --> P2
    I3 --> P3

    P1 --> DEPLOY[Deployment Decision]
    P2 --> DEPLOY
    P3 --> DEPLOY
```
