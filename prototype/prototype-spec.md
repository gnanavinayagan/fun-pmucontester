# PMU Connection Tester - Prototype Specification
## 1-Day Development MVP

---

## 1. Overview

### 1.1 Purpose
A minimal viable prototype for testing PMU (Phasor Measurement Unit) connections and displaying real-time synchrophasor data. This is a stripped-down version focused on core connection testing functionality that can be developed in a single day (8 hours).

### 1.2 Scope - What's Included in Prototype
- ✅ UDP connection to a single PMU device
- ✅ IEEE C37.118-2011 protocol support (basic)
- ✅ Connection management (connect/disconnect)
- ✅ Real-time data reception and parsing
- ✅ Display of phasor values, frequency, and connection status
- ✅ Basic error handling and logging

### 1.3 Scope - What's Excluded from Prototype
- ❌ TCP, Serial, File replay connections (UDP only)
- ❌ Multi-protocol support (IEEE C37.118-2011 only)
- ❌ Advanced visualization (graphs, charts)
- ❌ Data persistence/logging to database
- ❌ Configuration frame parsing (use hardcoded/minimal config)
- ❌ Multiple PMU support (single PMU only)
- ❌ STAT word detailed decoding (basic status only)
- ❌ Frame inspector/hex viewer
- ❌ Authentication and security features

---

## 2. Data Specifications

### 2.1 PMU Data Characteristics (Prototype)
- **Protocol**: IEEE C37.118-2011 (Synchrophasor)
- **Connection Type**: UDP only
- **Sampling Rate**: 30 frames/second (configurable to 50/60)
- **Number of PMUs**: 1 PMU only
- **Data Elements** (MVP):
  - Voltage phasors (magnitude and angle) - up to 3 phasors
  - Current phasors (magnitude and angle) - up to 3 phasors
  - Frequency (Hz)
  - Timestamp
  - Basic data validity flag

### 2.2 Protocol Support
- **Primary**: IEEE C37.118-2011 data frames only
- **Configuration**: Simplified configuration handling (may use hardcoded values)

---

## 3. Functional Requirements

### 3.1 Connection Management

#### 3.1.1 UDP Connection Setup
**Required Fields:**
- PMU IP Address (IPv4)
- PMU UDP Port (default: 4712)
- Local UDP Port (default: 4713)

**Connection Flow:**
1. User enters PMU IP and port
2. Click "Connect" button
3. Backend creates UDP socket and binds to local port
4. Send START command to PMU
5. Display connection status: "Connected" or "Disconnected"

**Disconnect Flow:**
1. Click "Disconnect" button
2. Send STOP command to PMU
3. Close UDP socket
4. Update status to "Disconnected"

#### 3.1.2 Connection States
- **Disconnected** (Initial state) - Gray indicator
- **Connecting** (Attempting connection) - Yellow indicator
- **Connected** (Active data streaming) - Green indicator
- **Error** (Connection failed) - Red indicator

### 3.2 Protocol Commands (Minimal)

#### 3.2.1 Start Data Command
- Send IEEE C37.118 CMD frame with "Turn On" (0x02)
- Triggered automatically on connect
- No manual button in MVP

#### 3.2.2 Stop Data Command
- Send IEEE C37.118 CMD frame with "Turn Off" (0x01)
- Triggered automatically on disconnect
- No manual button in MVP

#### 3.2.3 Configuration Request (Optional for MVP)
- May use simplified/hardcoded configuration
- If time permits: Request CFG-2 frame on connection
- Parse basic configuration (PMU name, phasor count)

### 3.3 Data Display

#### 3.3.1 Connection Status Panel
Display current connection information:
- Status: Connected/Disconnected
- PMU IP Address
- PMU Port
- Frames Received Count
- Last Frame Timestamp

#### 3.3.2 Real-time Data Display
Display latest received values (updates at 30 Hz):

**Frequency Display:**
- Frequency: `60.0000 Hz` (4 decimal places)
- Update color: Green (59.9-60.1), Yellow (59.8-60.2), Red (outside)

**Phasor Display (List Format):**
Display up to 3 voltage and 3 current phasors:
```
Phasor 1 (Voltage):
  Magnitude: 230.45 kV
  Angle: -12.3456°

Phasor 2 (Current):
  Magnitude: 125.67 A
  Angle: 45.1234°
```

**Timestamp Display:**
- Format: `2025-10-10 14:23:45.123`
- Update with each frame

#### 3.3.3 Error Display
- Display error messages in a dedicated error box
- Show last 5 errors with timestamps
- Clear errors button

---

## 4. Technical Architecture

### 4.1 Technology Stack (Prototype)

#### 4.1.1 Backend
- **Language**: Python 3.8+
- **Web Framework**: Flask or FastAPI
- **UDP Handling**: Python `socket` library with `asyncio`
- **Protocol Parsing**: `synchrophasor` library (if available) or minimal custom parser
- **WebSocket**: Flask-SocketIO or FastAPI WebSocket

#### 4.1.2 Frontend
- **Framework**: React 18+ (Create React App for speed)
- **HTTP Client**: Fetch API (native)
- **WebSocket**: Native WebSocket API
- **Styling**: Basic CSS (no UI framework for MVP)
- **State Management**: React hooks (useState, useEffect)

### 4.2 System Architecture

```
┌─────────────┐         ┌──────────────────┐         ┌─────────────┐
│  PMU Device │ ◄─────► │  Python Backend  │ ◄─────► │ React UI    │
│             │   UDP   │  - UDP Listener  │  WS/    │ - Controls  │
│  Port 4712  │         │  - Frame Parser  │  HTTP   │ - Display   │
└─────────────┘         │  - WebSocket     │         └─────────────┘
                        │  - REST API      │
                        └──────────────────┘
```

### 4.3 Component Architecture

#### 4.3.1 Backend Components

**1. UDP Listener Module** (`udp_listener.py`)
- Create and bind UDP socket
- Listen for incoming frames asynchronously
- Pass raw frames to parser
- Handle socket errors

**2. Frame Parser Module** (`frame_parser.py`)
- Validate frame sync byte (0xAA)
- Parse frame header (type, size, ID)
- Extract data frame content:
  - Timestamp (SOC + FRACSEC)
  - Phasor data (magnitude/angle)
  - Frequency and ROCOF
- Basic CRC validation (if time permits)

**3. Data Manager Module** (`data_manager.py`)
- Store latest frame data in memory
- Provide data to WebSocket clients
- Track connection state
- Count frames received

**4. WebSocket Server** (`websocket_server.py`)
- Broadcast new frame data to connected clients
- JSON format for data transmission
- Handle client connections/disconnections

**5. REST API** (`api.py`)
- `POST /api/connect` - Initiate UDP connection
- `POST /api/disconnect` - Close UDP connection
- `GET /api/status` - Get connection status

#### 4.3.2 Frontend Components

**1. App Component** (`App.jsx`)
- Main application container
- Manage global state (connection status, latest data)
- Coordinate child components

**2. ConnectionControl Component** (`ConnectionControl.jsx`)
- Input fields for IP and port
- Connect/Disconnect buttons
- Display connection status indicator

**3. DataDisplay Component** (`DataDisplay.jsx`)
- Display frequency, phasors, timestamp
- Update in real-time from WebSocket
- Color-coded frequency display

**4. StatusPanel Component** (`StatusPanel.jsx`)
- Show frames received count
- Show last update time
- Display connection info

**5. ErrorLog Component** (`ErrorLog.jsx`)
- Display error messages
- Timestamp each error
- Clear button

**6. WebSocket Service** (`websocketService.js`)
- Establish WebSocket connection
- Handle incoming messages
- Reconnection logic

**7. API Service** (`apiService.js`)
- HTTP requests to backend REST API
- Connect/disconnect operations

### 4.4 Data Flow

#### 4.4.1 Connection Flow
```
User Input (IP/Port) → POST /api/connect → UDP Socket Create
                                         → Bind to local port
                                         → Send START command
                                         ↓
                                    PMU responds with data
                                         ↓
                                    Update status: Connected
                                         ↓
                                    Open WebSocket connection
```

#### 4.4.2 Data Streaming Flow (30 Hz)
```
PMU → UDP Frame → Parse Frame → Extract Data → Store in Memory
                                                      ↓
                                             Broadcast via WebSocket
                                                      ↓
                                              React UI receives data
                                                      ↓
                                              Update component state
                                                      ↓
                                              Re-render display
```

#### 4.4.3 Disconnect Flow
```
User Click Disconnect → POST /api/disconnect → Send STOP command
                                              → Close UDP socket
                                              → Close WebSocket
                                              → Update status: Disconnected
```

---

## 5. User Interface Requirements

### 5.1 UI Layout (Simple Single-Page Design)

**Window/Browser Layout:**
- Minimum width: 800px
- Minimum height: 600px
- Responsive design (optional for MVP)

**Layout Structure:**
```
┌───────────────────────────────────────────────────┐
│ PMU Connection Tester - Prototype                │
├───────────────────────────────────────────────────┤
│                                                   │
│  Connection Setup                                 │
│  ┌─────────────────────────────────────────────┐ │
│  │ PMU IP: [________________] Port: [____]     │ │
│  │ Local Port: [____]                          │ │
│  │ [Connect]  [Disconnect]  ● Connected        │ │
│  └─────────────────────────────────────────────┘ │
│                                                   │
│  Real-time Data                                   │
│  ┌─────────────────────────────────────────────┐ │
│  │ Frequency: 60.0234 Hz        ✓ Good         │ │
│  │ Timestamp: 2025-10-10 14:23:45.123          │ │
│  │                                              │ │
│  │ Phasors:                                     │ │
│  │   V1: 230.45 kV ∠ -12.34°                   │ │
│  │   V2: 231.12 kV ∠ -132.56°                  │ │
│  │   V3: 229.87 kV ∠ 107.89°                   │ │
│  │   I1: 125.67 A ∠ 45.12°                     │ │
│  │   I2: 126.34 A ∠ -75.43°                    │ │
│  │                                              │ │
│  │ Frames Received: 1,234                       │ │
│  └─────────────────────────────────────────────┘ │
│                                                   │
│  Errors                                           │
│  ┌─────────────────────────────────────────────┐ │
│  │ [14:20:15] Connection timeout                │ │
│  │ [14:19:32] Invalid frame received           │ │
│  │ [Clear Errors]                               │ │
│  └─────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────┘
```

### 5.2 Visual Styling (Minimal MVP)

#### 5.2.1 Color Palette
- **Background**: `#f5f5f5` (light gray)
- **Panel Background**: `#ffffff` (white)
- **Panel Border**: `#cccccc` (gray)
- **Connected**: `#28a745` (green)
- **Disconnected**: `#6c757d` (gray)
- **Error**: `#dc3545` (red)
- **Warning**: `#ffc107` (yellow)
- **Primary Button**: `#007bff` (blue)
- **Text**: `#333333` (dark gray)

#### 5.2.2 Typography
- **Font**: System font (Arial, sans-serif)
- **Heading**: 18px, bold
- **Label**: 14px, regular
- **Value**: 14px, bold
- **Monospace**: Courier New (for data values)

#### 5.2.3 Components
- **Buttons**: 40px height, 4px border radius, padding: 10px 20px
- **Input Fields**: 35px height, 4px border radius, 1px border
- **Panels**: 8px padding, 1px border, 4px border radius
- **Status Indicator**: 12px circle (●) with color

---

## 6. API Specification

### 6.1 REST API Endpoints

#### 6.1.1 POST /api/connect
**Request Body:**
```json
{
  "pmu_ip": "192.168.1.100",
  "pmu_port": 4712,
  "local_port": 4713
}
```

**Response (200 OK):**
```json
{
  "status": "connected",
  "message": "Successfully connected to PMU",
  "timestamp": "2025-10-10T14:23:45.123Z"
}
```

**Response (400 Error):**
```json
{
  "status": "error",
  "message": "Connection failed: timeout",
  "timestamp": "2025-10-10T14:23:45.123Z"
}
```

#### 6.1.2 POST /api/disconnect
**Request Body:** None

**Response (200 OK):**
```json
{
  "status": "disconnected",
  "message": "Successfully disconnected from PMU",
  "timestamp": "2025-10-10T14:23:45.123Z"
}
```

#### 6.1.3 GET /api/status
**Response (200 OK):**
```json
{
  "connected": true,
  "pmu_ip": "192.168.1.100",
  "pmu_port": 4712,
  "frames_received": 1234,
  "last_frame_time": "2025-10-10T14:23:45.123Z"
}
```

### 6.2 WebSocket Messages

#### 6.2.1 WebSocket Endpoint
- URL: `ws://localhost:5000/ws/data`
- Protocol: WebSocket (native)

#### 6.2.2 Data Frame Message
**Message Type:** `data_frame`

**Payload:**
```json
{
  "type": "data_frame",
  "timestamp": "2025-10-10T14:23:45.123Z",
  "frequency": 60.0234,
  "rocof": 0.012,
  "phasors": [
    {
      "name": "V1",
      "type": "voltage",
      "magnitude": 230.45,
      "angle": -12.34,
      "unit": "kV"
    },
    {
      "name": "I1",
      "type": "current",
      "magnitude": 125.67,
      "angle": 45.12,
      "unit": "A"
    }
  ],
  "frame_count": 1234
}
```

#### 6.2.3 Error Message
**Message Type:** `error`

**Payload:**
```json
{
  "type": "error",
  "message": "Invalid frame received",
  "timestamp": "2025-10-10T14:23:45.123Z"
}
```

#### 6.2.4 Status Update Message
**Message Type:** `status_update`

**Payload:**
```json
{
  "type": "status_update",
  "status": "connected",
  "message": "Connection established",
  "timestamp": "2025-10-10T14:23:45.123Z"
}
```

---

## 7. IEEE C37.118-2011 Protocol Details (Simplified for MVP)

### 7.1 Frame Types (Prototype Scope)

#### 7.1.1 Command Frame (Outbound)
**Structure:**
- SYNC (2 bytes): `0xAA 0x41`
- FRAMESIZE (2 bytes): Total frame size
- IDCODE (2 bytes): PMU ID (default: 1)
- SOC (4 bytes): Timestamp seconds
- FRACSEC (4 bytes): Fraction of second
- CMD (2 bytes): Command code
- CHK (2 bytes): CRC-CCITT

**Commands for MVP:**
- `0x0002`: Turn on data transmission
- `0x0001`: Turn off data transmission

#### 7.1.2 Data Frame (Inbound)
**Structure:**
- SYNC (2 bytes): `0xAA 0x01`
- FRAMESIZE (2 bytes): Total frame size
- IDCODE (2 bytes): PMU ID
- SOC (4 bytes): Timestamp (seconds since epoch)
- FRACSEC (4 bytes): Fraction of second
- PHASORS (variable): Phasor data (magnitude/angle pairs)
- FREQ (2 or 4 bytes): Frequency deviation
- DFREQ (2 or 4 bytes): Rate of change of frequency
- ANALOG (variable): Analog data (skip for MVP)
- DIGITAL (variable): Digital data (skip for MVP)
- CHK (2 bytes): CRC-CCITT

### 7.2 Phasor Data Format

#### 7.2.1 Floating Point Format (Preferred for MVP)
- **Magnitude**: 4-byte IEEE 754 float
- **Angle**: 4-byte IEEE 754 float (radians, convert to degrees)
- Total: 8 bytes per phasor

#### 7.2.2 Parsing Logic
```python
# Pseudocode for phasor parsing
magnitude = struct.unpack('!f', phasor_bytes[0:4])[0]  # Big-endian float
angle_rad = struct.unpack('!f', phasor_bytes[4:8])[0]
angle_deg = math.degrees(angle_rad)
```

### 7.3 Timestamp Parsing

**SOC (Second of Century):**
- 4-byte unsigned integer
- Seconds since January 1, 1970 (Unix epoch)

**FRACSEC (Fraction of Second):**
- 4-byte value
- Bits 0-23: Fraction of second (divide by time_base from config)
- Bits 24-31: Flags (skip for MVP)

**Conversion:**
```python
# Pseudocode
soc = struct.unpack('!I', soc_bytes)[0]
fracsec_value = struct.unpack('!I', fracsec_bytes)[0] & 0x00FFFFFF
time_base = 1000000  # Microseconds (hardcoded for MVP)
microseconds = (fracsec_value / time_base) * 1000000
timestamp = datetime.fromtimestamp(soc) + timedelta(microseconds=microseconds)
```

---

## 8. Error Handling

### 8.1 Connection Errors

| Error | Cause | Handling |
|-------|-------|----------|
| Connection timeout | PMU not responding | Display error, enable retry |
| Socket bind error | Port already in use | Display error, suggest different port |
| Invalid IP address | Malformed IP | Input validation, show error |
| Network unreachable | Network issue | Display error, check network |

### 8.2 Protocol Errors

| Error | Cause | Handling |
|-------|-------|----------|
| Invalid SYNC byte | Corrupted frame | Log error, skip frame, continue |
| CRC mismatch | Data corruption | Log error, skip frame, continue |
| Unexpected frame size | Protocol mismatch | Log error, attempt to continue |
| Parse error | Invalid data | Log error, skip frame, continue |

### 8.3 Application Errors

| Error | Cause | Handling |
|-------|-------|----------|
| WebSocket disconnect | Connection lost | Auto-reconnect (max 3 attempts) |
| Backend crash | Unhandled exception | Display error, suggest restart |
| Invalid user input | Bad IP/port | Input validation, clear error message |

---

## 9. Performance Requirements (Prototype)

### 9.1 Data Processing
- Handle 30 frames/second minimum
- Maximum 100ms latency from reception to display
- No dropped frames under normal conditions

### 9.2 UI Responsiveness
- Button clicks: < 200ms response
- WebSocket updates: < 100ms to UI update
- Smooth data display (no flickering)

### 9.3 Memory Usage
- Maximum 200 MB RAM usage
- No memory leaks during 30-minute operation

---

## 10. Development Plan (8-Hour Timeline)

### Phase 1: Backend Setup (2 hours)
**Tasks:**
- Set up Python project structure
- Install dependencies (Flask/FastAPI, socket, asyncio)
- Create UDP listener module
- Implement basic frame parser (data frames only)
- Test with simulated PMU data

**Deliverables:**
- Backend can receive UDP packets
- Can parse basic data frame structure

### Phase 2: Backend API & WebSocket (2 hours)
**Tasks:**
- Implement REST API endpoints (connect, disconnect, status)
- Set up WebSocket server
- Integrate UDP listener with WebSocket broadcaster
- Add connection state management
- Basic error handling

**Deliverables:**
- REST API functional
- WebSocket broadcasts frame data
- Can connect/disconnect via API

### Phase 3: Frontend Setup (2 hours)
**Tasks:**
- Create React app (create-react-app)
- Build ConnectionControl component
- Build DataDisplay component
- Build StatusPanel and ErrorLog components
- Basic CSS styling

**Deliverables:**
- React UI renders all components
- Input fields and buttons functional

### Phase 4: Integration & Testing (1.5 hours)
**Tasks:**
- Connect frontend to backend API
- Implement WebSocket client in React
- Test end-to-end connection flow
- Test real-time data display
- Fix integration bugs

**Deliverables:**
- Full system works end-to-end
- Can connect to PMU and display data

### Phase 5: Polish & Bug Fixes (0.5 hours)
**Tasks:**
- Fix UI styling issues
- Add loading states
- Improve error messages
- Test edge cases
- Final testing

**Deliverables:**
- Polished, working prototype
- Ready for demo

---

## 11. Testing Strategy

### 11.1 Unit Testing (Optional for MVP)
- Parser functions (if time permits)
- Input validation functions

### 11.2 Integration Testing (Required)
- Manual testing of connection flow
- Test with real PMU or simulator
- Verify data display accuracy
- Test error scenarios (disconnect, timeout)

### 11.3 Test Scenarios
1. **Happy Path**: Connect → Receive Data → Display → Disconnect
2. **Connection Timeout**: Enter wrong IP → Verify error display
3. **Invalid Input**: Enter malformed IP → Verify validation
4. **Disconnect During Streaming**: Disconnect while data streaming → Verify clean shutdown
5. **Reconnect**: Connect → Disconnect → Connect again → Verify works

---

## 12. Success Criteria (Prototype)

### 12.1 Functional Requirements
- ✅ User can enter PMU IP and port
- ✅ User can connect to PMU via UDP
- ✅ Backend receives data frames at 30 Hz
- ✅ Frontend displays real-time frequency and phasor values
- ✅ User can disconnect from PMU
- ✅ Connection status displayed correctly
- ✅ Errors displayed to user

### 12.2 Performance Requirements
- ✅ No frame drops during 5-minute test
- ✅ UI remains responsive during data streaming
- ✅ Data updates visible within 100ms of reception

### 12.3 Quality Requirements
- ✅ No crashes during normal operation
- ✅ Clean error messages for common issues
- ✅ System recovers from connection loss

---

## 13. Known Limitations (Prototype)

### 13.1 Feature Limitations
- Single PMU only (no multi-PMU support)
- UDP only (no TCP, serial, file)
- No configuration frame parsing (hardcoded assumptions)
- No data persistence
- No historical data or graphs
- Basic error handling only

### 13.2 Technical Limitations
- No authentication or security
- No CRC validation (may be skipped)
- Limited STAT word decoding
- No analog or digital channel support
- Hardcoded time base and configuration values

### 13.3 UI Limitations
- No graphs or visualizations
- Basic styling only
- No responsive design
- No settings or preferences

---

## 14. Future Enhancements (Post-Prototype)

### 14.1 Immediate Next Steps
1. Add real-time frequency graph
2. Implement configuration frame parsing
3. Add CRC validation
4. Improve error recovery

### 14.2 Near-term Features
- TCP connection support
- Data logging to file
- STAT word full decoding
- Multiple phasor selection

### 14.3 Long-term Features
- Full spec implementation (see pmu_visualizer_spec.md)
- Multi-protocol support
- Advanced visualization
- Database integration

---

## 15. Dependencies

### 15.1 Backend Dependencies
```
Flask==2.3.0 or FastAPI==0.104.0
Flask-SocketIO==5.3.0 (if using Flask)
python-socketio==5.10.0
asyncio (built-in)
struct (built-in)
socket (built-in)
```

### 15.2 Frontend Dependencies
```
react@18.2.0
react-dom@18.2.0
create-react-app (for scaffolding)
```

### 15.3 Development Tools
- Python 3.8+
- Node.js 16+
- npm or yarn
- Code editor (VSCode recommended)
- PMU simulator or real PMU device for testing

---

## 16. Deployment (Prototype)

### 16.1 Backend
- Run locally: `python app.py`
- Default port: 5000
- No packaging required for prototype

### 16.2 Frontend
- Run locally: `npm start`
- Development server: http://localhost:3000
- No build/deployment for prototype

### 16.3 Testing Setup
- Both frontend and backend running on same machine
- PMU simulator or real device on local network
- Firewall open for UDP ports

---

## 17. Documentation (Prototype)

### 17.1 Required Documentation
- README.md with setup instructions
- API endpoint documentation (in code comments)
- Known issues and limitations

### 17.2 Code Documentation
- Function docstrings for key functions
- Inline comments for complex logic
- README in each directory

---

## 18. Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| IEEE C37.118 parsing too complex | High | Use existing library (synchrophasor) |
| Time constraint overrun | High | Strict scope, cut features if needed |
| PMU unavailable for testing | High | Use simulator or mock data |
| WebSocket issues | Medium | Fallback to HTTP polling if needed |
| Unknown protocol details | Medium | Focus on data frames only, skip edge cases |

---

## Appendix A: Quick Reference

### A.1 Default Values
- PMU UDP Port: 4712
- Local UDP Port: 4713
- Backend Server Port: 5000
- Frontend Dev Server: 3000
- Frame Rate: 30 Hz
- Time Base: 1,000,000 (microseconds)

### A.2 IEEE C37.118 Quick Reference
- Data Frame SYNC: `0xAA 0x01`
- CMD Frame SYNC: `0xAA 0x41`
- Turn ON Data: `0x0002`
- Turn OFF Data: `0x0001`

### A.3 Color Codes
- Connected: `#28a745` (green)
- Disconnected: `#6c757d` (gray)
- Error: `#dc3545` (red)
- Good Frequency: `#28a745` (green)
- Warning Frequency: `#ffc107` (yellow)
- Bad Frequency: `#dc3545` (red)

---

**Document Version:** 1.0
**Last Updated:** 2025-10-10
**Target Completion:** 1 day (8 hours)
**Status:** Ready for Development
