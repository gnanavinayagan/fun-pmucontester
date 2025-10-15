# Decision Architecture Document
## PMU Connection Tester - Prototype (1-Day Development)

### Project Overview
A minimal viable prototype for testing PMU (Phasor Measurement Unit) connections using IEEE C37.118-2011 protocol over UDP streaming, with a React frontend and Python backend.

---

## Key Architectural Decisions

### 1. Technology Stack

#### Backend: Python
**Decision:** Use Python with asyncio for UDP handling
**Rationale:**
- Fast development with rich libraries
- `synchrophasor` library available for IEEE C37.118 parsing
- Asyncio for non-blocking UDP streaming
- Flask/FastAPI for REST API and WebSocket support

**Alternatives Considered:**
- Node.js: Less mature PMU protocol libraries
- Go: Steeper learning curve for 1-day timeline

#### Frontend: React
**Decision:** Use React with WebSocket for real-time updates
**Rationale:**
- Component-based architecture for modular UI
- Rich ecosystem for real-time data visualization
- Fast prototyping with Create React App
- Native WebSocket support

**Alternatives Considered:**
- Vue.js: Similar capabilities, team preference for React
- Plain HTML/JS: Harder to maintain state for real-time data

### 2. Communication Architecture

#### Backend-to-PMU: UDP
**Decision:** Direct UDP socket connection to PMU device
**Rationale:**
- IEEE C37.118 standard uses UDP for streaming
- Low latency for real-time synchrophasor data
- Protocol requirement

#### Frontend-to-Backend: WebSocket + REST
**Decision:**
- REST API for configuration (connect/disconnect)
- WebSocket for real-time data streaming
**Rationale:**
- WebSocket provides bi-directional, low-latency communication
- REST for simple command operations
- Separates control plane from data plane

**Alternatives Considered:**
- HTTP polling: Higher latency, server overhead
- Server-Sent Events: One-way only, WebSocket more flexible

### 3. Data Flow Architecture

#### Three-Layer Architecture
```
[PMU Device] --UDP--> [Python Backend] --WebSocket--> [React Frontend]
                      [UDP Parser]      [REST API]     [UI Components]
                      [Data Buffer]     [WS Server]    [Connection Controls]
```

**Decision:** Decoupled layers with clear responsibilities
**Rationale:**
- Backend handles protocol complexity
- Frontend focuses on visualization
- Easy to test and debug each layer
- Scalable for future enhancements

### 4. MVP Feature Scope (1-Day Development)

#### Core Features Only
**Decision:** Implement minimum testable functionality
**Included:**
- Connection management (connect/disconnect to PMU)
- UDP stream reception
- Basic IEEE C37.118 frame parsing (header + data frame)
- Real-time connection status display
- Display of parsed phasor data (voltage, current, frequency)
- Simple error handling and logging

**Excluded from MVP:**
- Configuration frame parsing (use hardcoded config)
- Data persistence/logging to database
- Historical data visualization
- Multiple PMU support
- Authentication/security
- Advanced error recovery

### 5. State Management

#### Backend State
**Decision:** In-memory state only
**Rationale:**
- No database overhead for 1-day prototype
- Simple connection tracking
- Easy to restart/reset during testing

#### Frontend State
**Decision:** React hooks (useState, useEffect)
**Rationale:**
- Built-in, no external dependencies
- Sufficient for prototype complexity
- Fast development

**Alternatives Considered:**
- Redux: Overkill for simple prototype
- Context API: Not needed for small component tree

### 6. Error Handling Strategy

#### Fail-Fast for Prototype
**Decision:** Basic error logging, graceful degradation
**Implementation:**
- Try-catch blocks for UDP parsing errors
- WebSocket reconnection logic
- Display error messages in UI
- Log all errors to console

**Rationale:**
- Quick debugging during development
- User feedback on connection issues
- Acceptable for prototype testing

### 7. Development Approach

#### Phased Implementation
**Decision:** Build in testable increments
**Phase 1 (2 hours):** Backend UDP listener + basic parser
**Phase 2 (2 hours):** Backend REST API + WebSocket server
**Phase 3 (2 hours):** React UI with connection controls
**Phase 4 (1.5 hours):** Real-time data display integration
**Phase 5 (0.5 hours):** Testing and bug fixes

**Rationale:**
- Each phase is independently testable
- Allows for course correction
- Fits within 8-hour development window

---

## Non-Functional Decisions

### Performance
**Target:** Handle 30-60 frames/second (typical PMU rate)
**Decision:** Buffer last 100 frames in memory, display latest
**Rationale:** Sufficient for connection testing, prevents memory bloat

### Security
**Decision:** No authentication for prototype
**Rationale:** Local network testing only, out of scope for 1-day MVP
**Future:** Add API keys and HTTPS for production

### Scalability
**Decision:** Single PMU connection only
**Rationale:** Sufficient for prototype validation
**Future:** Multi-threaded backend for multiple PMUs

---

## Technology Dependencies

### Backend
- Python 3.8+
- Flask or FastAPI (REST + WebSocket)
- `synchrophasor` library (IEEE C37.118 parsing)
- `asyncio` (async UDP handling)

### Frontend
- Node.js 16+
- React 18+
- WebSocket API (native browser)
- Basic CSS for styling

### Development Tools
- Git for version control
- VSCode or similar IDE
- Postman or curl for API testing
- Browser DevTools for debugging

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| IEEE C37.118 parsing complexity | High | Use `synchrophasor` library, not custom parser |
| UDP packet loss | Medium | Accept for prototype, log missing frames |
| WebSocket connection drops | Medium | Auto-reconnect logic in frontend |
| PMU device unavailable | High | Test with simulated PMU data generator |
| Time constraint overrun | High | Strict MVP scope, cut features if needed |

---

## Success Criteria

1. ✅ Backend receives UDP packets from PMU
2. ✅ Successfully parse IEEE C37.118 data frames
3. ✅ Frontend displays connection status
4. ✅ Real-time phasor data visible in UI
5. ✅ Connect/disconnect functionality works
6. ✅ System runs without crashes for 5-minute test

---

## Future Enhancements (Post-Prototype)
- Configuration frame parsing and display
- Data logging to SQLite/PostgreSQL
- Charting for voltage/frequency trends
- Multiple PMU connections
- Authentication and secure connections
- Docker containerization
- Unit and integration tests
