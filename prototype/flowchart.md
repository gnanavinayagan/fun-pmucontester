# PMU Connection Tester - System Flowcharts

## 1. High-Level System Architecture

```mermaid
flowchart TB
    subgraph PMU["PMU Device"]
        PMU_DATA[Synchrophasor Data<br/>IEEE C37.118]
    end

    subgraph Backend["Python Backend"]
        UDP[UDP Listener<br/>Port 4712]
        PARSER[Frame Parser<br/>synchrophasor lib]
        BUFFER[Data Buffer<br/>Last 100 frames]
        REST[REST API<br/>Flask/FastAPI]
        WS[WebSocket Server]
    end

    subgraph Frontend["React Frontend"]
        UI[User Interface]
        CONTROLS[Connection Controls]
        DISPLAY[Data Display]
        WS_CLIENT[WebSocket Client]
    end

    PMU_DATA -->|UDP Stream| UDP
    UDP --> PARSER
    PARSER --> BUFFER
    BUFFER --> WS
    WS <-->|Real-time Data| WS_CLIENT
    REST <-->|HTTP Commands| CONTROLS
    WS_CLIENT --> DISPLAY
    CONTROLS --> UI
    DISPLAY --> UI

    style PMU fill:#e1f5ff
    style Backend fill:#fff4e1
    style Frontend fill:#e8f5e9
```

---

## 2. Connection Establishment Flow

```mermaid
sequenceDiagram
    participant User
    participant React UI
    participant REST API
    participant UDP Handler
    participant PMU Device

    User->>React UI: Click "Connect"
    React UI->>React UI: Input PMU IP & Port
    React UI->>REST API: POST /connect<br/>{ip, port}
    REST API->>UDP Handler: Create UDP Socket
    UDP Handler->>UDP Handler: Bind to local port
    UDP Handler->>PMU Device: Send CMD frame<br/>(Start Data)

    alt Connection Success
        PMU Device-->>UDP Handler: ACK + Config Frame
        UDP Handler-->>REST API: Connection OK
        REST API-->>React UI: {status: "connected"}
        React UI->>REST UI: Open WebSocket
        React UI->>React UI: Update UI Status
        React UI-->>User: Show "Connected"
    else Connection Failure
        UDP Handler-->>REST API: Timeout/Error
        REST API-->>React UI: {status: "error", message}
        React UI-->>User: Show Error Message
    end
```

---

## 3. Real-Time Data Streaming Flow

```mermaid
flowchart LR
    subgraph PMU["PMU Device"]
        STREAM[Data Stream<br/>30-60 fps]
    end

    subgraph Backend["Python Backend"]
        direction TB
        UDP_RX[UDP Receive]
        VALIDATE[Validate Frame]
        PARSE[Parse Data Frame]
        EXTRACT[Extract Phasors]
        BUFFER[Update Buffer]
        BROADCAST[Broadcast to WS]
    end

    subgraph Frontend["React"]
        WS_RX[WebSocket Receive]
        UPDATE[Update State]
        RENDER[Re-render UI]
    end

    STREAM -->|UDP Packets| UDP_RX
    UDP_RX --> VALIDATE
    VALIDATE -->|Valid| PARSE
    VALIDATE -->|Invalid| DROP[Drop & Log]
    PARSE --> EXTRACT
    EXTRACT --> BUFFER
    BUFFER --> BROADCAST
    BROADCAST -->|JSON Data| WS_RX
    WS_RX --> UPDATE
    UPDATE --> RENDER

    style PMU fill:#e1f5ff
    style Backend fill:#fff4e1
    style Frontend fill:#e8f5e9
```

---

## 4. Backend Data Processing Flow

```mermaid
flowchart TD
    START([UDP Packet Received])
    START --> CHECK_SIZE{Frame Size<br/>Valid?}

    CHECK_SIZE -->|No| LOG_ERROR[Log Error]
    CHECK_SIZE -->|Yes| PARSE_HEADER[Parse Frame Header]

    PARSE_HEADER --> CHECK_TYPE{Frame Type?}

    CHECK_TYPE -->|Config| PARSE_CONFIG[Parse Config Frame<br/>Store Station Info]
    CHECK_TYPE -->|Data| PARSE_DATA[Parse Data Frame]
    CHECK_TYPE -->|Command| HANDLE_CMD[Handle Command]
    CHECK_TYPE -->|Unknown| LOG_ERROR

    PARSE_DATA --> EXTRACT_PHASORS[Extract Phasors<br/>Voltage, Current, Freq]
    EXTRACT_PHASORS --> VALIDATE_DATA{Data Valid?}

    VALIDATE_DATA -->|No| LOG_ERROR
    VALIDATE_DATA -->|Yes| UPDATE_BUFFER[Update Circular Buffer]

    UPDATE_BUFFER --> PREP_JSON[Prepare JSON Payload]
    PREP_JSON --> BROADCAST[Broadcast via WebSocket]

    PARSE_CONFIG --> BROADCAST
    HANDLE_CMD --> BROADCAST
    LOG_ERROR --> END([End])
    BROADCAST --> END

    style START fill:#4caf50,color:#fff
    style END fill:#f44336,color:#fff
    style LOG_ERROR fill:#ff9800
```

---

## 5. Frontend Component Interaction

```mermaid
flowchart TB
    subgraph App["App Component"]
        STATE[Application State<br/>- connection status<br/>- PMU data<br/>- errors]
    end

    subgraph Controls["ConnectionControl Component"]
        INPUT[IP/Port Input]
        BTN_CONNECT[Connect Button]
        BTN_DISCONNECT[Disconnect Button]
    end

    subgraph Display["DataDisplay Component"]
        STATUS[Connection Status]
        PHASORS[Phasor Values<br/>Voltage, Current]
        FREQ[Frequency/ROCOF]
        TIMESTAMP[Timestamp]
    end

    subgraph Services["Services"]
        API[REST API Service]
        WS_SERVICE[WebSocket Service]
    end

    INPUT --> BTN_CONNECT
    BTN_CONNECT -->|onClick| API
    API -->|POST /connect| STATE
    STATE -->|connected| WS_SERVICE
    WS_SERVICE -->|onMessage| STATE
    STATE --> STATUS
    STATE --> PHASORS
    STATE --> FREQ
    STATE --> TIMESTAMP
    BTN_DISCONNECT -->|onClick| API
    API -->|POST /disconnect| STATE

    style App fill:#e3f2fd
    style Controls fill:#fff3e0
    style Display fill:#e8f5e9
    style Services fill:#fce4ec
```

---

## 6. Error Handling Flow

```mermaid
flowchart TD
    ERROR_DETECT[Error Detected]
    ERROR_DETECT --> ERROR_TYPE{Error Type?}

    ERROR_TYPE -->|UDP Socket Error| UDP_ERR[Close Socket<br/>Log Error<br/>Notify Frontend]
    ERROR_TYPE -->|Parse Error| PARSE_ERR[Log Frame Data<br/>Skip Frame<br/>Continue]
    ERROR_TYPE -->|WebSocket Error| WS_ERR[Attempt Reconnect<br/>Max 3 Retries]
    ERROR_TYPE -->|Connection Timeout| TIMEOUT_ERR[Set Status: Disconnected<br/>Clean Up Resources]

    UDP_ERR --> NOTIFY_USER[Update UI Status<br/>Show Error Message]
    PARSE_ERR --> LOG[Log to Console]
    WS_ERR --> CHECK_RETRY{Retry Count<br/>< 3?}
    TIMEOUT_ERR --> NOTIFY_USER

    CHECK_RETRY -->|Yes| RECONNECT[Reconnect WebSocket]
    CHECK_RETRY -->|No| NOTIFY_USER

    RECONNECT --> SUCCESS{Success?}
    SUCCESS -->|Yes| RESUME[Resume Normal Operation]
    SUCCESS -->|No| NOTIFY_USER

    NOTIFY_USER --> END([End])
    LOG --> END
    RESUME --> END

    style ERROR_DETECT fill:#ff9800,color:#fff
    style NOTIFY_USER fill:#f44336,color:#fff
    style RESUME fill:#4caf50,color:#fff
```

---

## 7. Complete User Journey Flow

```mermaid
flowchart TD
    START([User Opens App])
    START --> LOAD_UI[Load React UI]
    LOAD_UI --> DISPLAY_FORM[Display Connection Form]

    DISPLAY_FORM --> USER_INPUT[User Enters PMU IP/Port]
    USER_INPUT --> CLICK_CONNECT[User Clicks Connect]

    CLICK_CONNECT --> SEND_CONNECT[Send POST /connect]
    SEND_CONNECT --> BACKEND_INIT[Backend Initializes UDP]
    BACKEND_INIT --> PMU_CMD[Send Start Command to PMU]

    PMU_CMD --> WAIT_RESPONSE{Response<br/>Received?}

    WAIT_RESPONSE -->|No Timeout| SHOW_ERROR[Show Connection Error]
    WAIT_RESPONSE -->|Yes| ESTABLISH_WS[Establish WebSocket]

    ESTABLISH_WS --> STREAMING{Streaming<br/>Active?}

    STREAMING -->|Yes| RECEIVE_DATA[Receive Real-time Data]
    RECEIVE_DATA --> UPDATE_UI[Update UI Components]
    UPDATE_UI --> STREAMING

    STREAMING -->|User Clicks Disconnect| DISCONNECT[Send POST /disconnect]
    DISCONNECT --> CLEANUP[Backend Cleanup<br/>Close Sockets]
    CLEANUP --> CLOSE_WS[Close WebSocket]
    CLOSE_WS --> RESET_UI[Reset UI to Initial State]

    SHOW_ERROR --> RETRY{User Wants<br/>to Retry?}
    RETRY -->|Yes| USER_INPUT
    RETRY -->|No| END([End Session])

    RESET_UI --> END

    style START fill:#4caf50,color:#fff
    style RECEIVE_DATA fill:#2196f3,color:#fff
    style SHOW_ERROR fill:#f44336,color:#fff
    style END fill:#9e9e9e,color:#fff
```

---

## 8. Development Phase Flow (1-Day Timeline)

```mermaid
gantt
    title One-Day Development Schedule
    dateFormat HH:mm
    axisFormat %H:%M

    section Backend
    UDP Listener & Parser       :done, backend1, 09:00, 2h
    REST API & WebSocket       :done, backend2, 11:00, 2h

    section Frontend
    React Setup & Components   :frontend1, 13:00, 2h
    Real-time Integration      :frontend2, 15:00, 1.5h

    section Testing
    Integration Testing        :testing, 16:30, 1h
    Bug Fixes & Polish        :fixes, 17:30, 0.5h
```

---

## 9. Data Model Flow

```mermaid
classDiagram
    class PMUConnection {
        +string ip_address
        +int port
        +bool is_connected
        +datetime connected_at
        +connect()
        +disconnect()
        +get_status()
    }

    class DataFrame {
        +int frame_id
        +datetime timestamp
        +List~Phasor~ phasors
        +float frequency
        +float rocof
        +parse_from_bytes()
        +to_json()
    }

    class Phasor {
        +string name
        +complex voltage
        +complex current
        +float angle
        +get_magnitude()
        +get_angle()
    }

    class DataBuffer {
        +int max_size
        +List~DataFrame~ frames
        +add_frame()
        +get_latest()
        +clear()
    }

    PMUConnection "1" --> "1" DataBuffer
    DataBuffer "1" --> "*" DataFrame
    DataFrame "1" --> "*" Phasor
```

---

## 10. API Endpoint Flow

```mermaid
flowchart LR
    subgraph REST_API["REST API Endpoints"]
        CONNECT[POST /api/connect<br/>Body: {ip, port}]
        DISCONNECT[POST /api/disconnect]
        STATUS[GET /api/status]
    end

    subgraph WS_API["WebSocket Endpoint"]
        WS[WS /ws/data<br/>Real-time stream]
    end

    subgraph Responses["Response Formats"]
        CONN_RESP["{status: 'connected',<br/>timestamp: ISO}"]
        DISC_RESP["{status: 'disconnected'}"]
        STATUS_RESP["{connected: bool,<br/>frames_received: int}"]
        DATA_MSG["{type: 'data',<br/>frame: {...}}"]
    end

    CONNECT -->|200 OK| CONN_RESP
    DISCONNECT -->|200 OK| DISC_RESP
    STATUS -->|200 OK| STATUS_RESP
    WS -->|Stream| DATA_MSG

    style REST_API fill:#e3f2fd
    style WS_API fill:#f3e5f5
    style Responses fill:#e8f5e9
```

---

## Notes
- All flowcharts use Mermaid syntax for easy rendering in GitHub/VSCode
- Flowcharts cover complete system from user interaction to data display
- Timeline designed for 8-hour development day
- Error handling and recovery paths included
- Can be extended post-prototype with additional flows for multi-PMU support
