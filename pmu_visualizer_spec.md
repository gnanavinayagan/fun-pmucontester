# PMU Connection Tester - Technical Specification

## 1. Overview

### 1.1 Purpose
A desktop application for testing, monitoring, and visualizing PMU (Phasor Measurement Unit) connections and real-time data streams. The application serves dual purposes:
- **Protocol Testing**: Connection management, protocol configuration, and debugging
- **Data Visualization**: Real-time monitoring of PMU data streams with detailed frame analysis

### 1.2 Core Functionality
- Multi-protocol connection management (TCP, UDP, Serial, File)
- PMU configuration retrieval and management
- Real-time data stream control (start/stop)
- Visualization of frequency and phasor angle data
- Real-time frame detail inspection (hex/decimal/binary/ASCII)
- Protocol-level debugging and testing

---

## 2. Data Specifications

### 2.1 PMU Data Characteristics
- **Data Type**: Time-synchronized voltage and current measurements
- **Sampling Rate**: 50 samples per second (configurable, typically 30 or 60 Hz)
- **Primary Protocol**: IEEE C37.118.2-2011 (Synchrophasor)
- **Number of PMUs**: One PMU at a time (selectable from multiple available PMUs)
- **Data Elements**:
  - Voltage phasors (magnitude and angle)
  - Current phasors (magnitude and angle)
  - Frequency
  - Rate of change of frequency (ROCOF)
  - Analog data (configurable channels)
  - Digital status words
  - Data quality flags (STAT word)
  - Time quality indicators

### 2.2 Supported Protocols
- IEEE C37.118.2-2011 (Synchrophasor)
- IEEE C37.118-2005 (Legacy Synchrophasor)
- IEC 61850-90-5 (GOOSE/Sampled Values)
- DNP3 (Distributed Network Protocol)
- Modbus TCP
- BPA PDCstream
- SEL Fast Message

### 2.3 Data Source
- **Real-time TCP**: Direct TCP connection to PMU or PDC
- **Real-time UDP**: UDP connection to PMU or PDC
- **Serial**: RS-232/RS-485 serial connection
- **File**: Replay from captured data files

---

## 3. Functional Requirements

### 3.1 Connection Management (Panel 1)

#### 3.1.1 Connection Types
**TCP Connection**
- Configurable local port (default: 8800)
- Configurable host IP address (IPv4/IPv6)
- Configurable remote port (default: 5000)
- Protocol selection dropdown
- Connect/Disconnect buttons with status indication

**UDP Connection**
- Similar configuration to TCP
- Multicast support

**Serial Connection**
- Serial port selection
- Baud rate configuration
- Data bits, stop bits, parity settings

**File Replay**
- Load data from capture files
- File format: .pmucapture or protocol-specific formats

#### 3.1.2 Connection State Management
- Visual indication of connection status
- Automatic reconnection on connection loss (optional)
- Connection timeout handling
- Error reporting and logging

### 3.2 Protocol Configuration (Panel 2)

#### 3.2.1 System Information Display
- Default system IP stack (IPv4/IPv6) detection and display
- Protocol-specific configuration parameters

#### 3.2.2 Device Configuration
- Device ID Code setting (0-65535)
- Configurable per PMU/device

#### 3.2.3 Protocol Commands

**Request Configuration Frame**
- Send CFG-2 frame request to PMU
- Retrieve PMU configuration data
- Parse and store configuration
- Populate PMU list in Panel 3
- Display phasor, analog, and digital channel information

**Turn ON Data**
- Send DATA_ON command (CMD-1 with ON flag)
- Start real-time data streaming
- Enable visualization graphs
- Disabled when data is already streaming

**Turn OFF Data**
- Send DATA_OFF command (CMD-1 with OFF flag)
- Stop data streaming
- Disabled when data is already stopped

### 3.3 PMU Configuration Display (Panel 3)

#### 3.3.1 PMU Selection
- Dropdown populated from configuration frame
- Format: "PMU_NAME (ID: XX)"
- Single PMU selection at a time
- Update STAT display when PMU changed

#### 3.3.2 Phasor Selection
- Dropdown populated from selected PMU configuration
- Format: "Type: Name (Category)"
- Types: V (Voltage), I (Current)
- Multiple phasor display in graphs (up to 5)

#### 3.3.3 PMU Status Display (STAT Word)

**Real-time Status Flags (30-50 Hz update rate)**
- Data Valid: ✓/✗ indicator
- PMU Sync: ✓/✗ indicator (GPS synchronization)
- PMU Error: ✓/✗ indicator
- Time Quality: Good/Fair/Poor with color coding
- Data Sorting: By timestamp, By arrival
- Trigger Detected: Yes/No
- Config Change: Yes/No

**Configuration Information**
- PMU Name and ID
- Number of phasors
- Number of analog channels
- Number of digital channels
- Nominal frequency (50 Hz or 60 Hz)

### 3.4 Data Visualization (Panel 4)

#### 3.4.1 Frame Rate Display
- Show configured frame rate (e.g., "30 frames/second", "50 frames/second")
- Dynamically updated from actual received rate

#### 3.4.2 Frequency Monitor Graph
- Real-time line chart
- Y-axis: Frequency in Hz (dynamic range, typically ±0.1 Hz from nominal)
- X-axis: Time (last 30-60 seconds)
- Update rate: 50 Hz
- Right-to-left scrolling
- Blue line (#2C7BE5)
- Grid lines and axis labels

#### 3.4.3 Phasor Angles Graph
- Multi-line time series chart
- Y-axis: Angle in degrees (-180° to +180°)
- X-axis: Time (last 30-60 seconds)
- Support up to 5 phasor traces simultaneously
- Color-coded lines:
  - Line 1: Green (#5CB85C) - 3px thick
  - Line 2: Red (#D9534F) - 3px thick
  - Line 3: Blue (#5BC0DE) - 2px
  - Line 4: Cyan (#00BCD4) - 2px
  - Line 5: Purple (#9C27B0) - 2px
- Legend box with phasor names
- Right-to-left scrolling
- Update rate: 50 Hz

#### 3.4.4 Tab Navigation
- **Graph Tab**: Display frequency and phasor angle graphs (default)
- **Settings Tab**: Graph configuration (colors, line thickness, time window, Y-axis scale)
- **Messages Tab**: Protocol message log (configuration, command, error messages)
- **Protocol Specific Tab**: Detailed protocol information, frame statistics, flags

### 3.5 Real-time Frame Detail (Panel 5)

#### 3.5.1 Frame Information Display
- Frame Type: DataFrame, ConfigFrame, CommandFrame, HeaderFrame
- Timestamp: YYYY-MM-DD HH:MM:SS.fff format
- Frequency: XX.XXXX Hz (4 decimal places)
- Angle: ±XXX.XXXXXXXXXXXX° (12 decimal places)
- Magnitude: XXX.XXXX (XXX.XXXX) kV or A
- Update rate: 50 Hz

#### 3.5.2 Raw Frame Data Display
- Display format selector: Hexadecimal (default), Decimal, Binary, ASCII
- Monospace font (Consolas, Courier New)
- Light gray background (#F5F5F5)
- Two-digit hex per byte with space separator
- Variable bytes per line (18-20 typical)
- Update rate: 50 Hz

#### 3.5.3 Frame Structure Elements (IEEE C37.118.2-2011)
- Sync Word (2 bytes): Frame synchronization header
- Frame Size (2 bytes): Total frame size
- ID Code (2 bytes): Device ID
- SOC (4 bytes): Second-of-century timestamp
- FRACSEC (4 bytes): Fraction of second
- Phasor Data (variable): Real/imaginary or magnitude/angle
- Frequency (4 bytes): IEEE 754 floating point
- ROCOF (4 bytes): Rate of change of frequency
- Analog Data (variable): Analog measurements
- Digital Data (variable): Digital status words
- CHK (2 bytes): CRC-CCITT checksum

#### 3.5.4 Panel Collapse
- Collapsible panel with ▼/▶ indicator
- Click header to expand/collapse
- Collapsed: Header only (30-35px height)
- Expanded: Full content (200-250px height)

### 3.6 Status Bar

#### 3.6.1 Performance Metrics
- Total Frames: Cumulative count since connection
- Frames/sec: Real-time frame rate (4 decimal places)
- Total Bytes: Cumulative byte count
- Bit Rate: Mbps (4 decimal places)
- Queued Buffers: Processing queue depth

#### 3.6.2 Color Coding
- Frames/sec: Green (good), Yellow (degraded), Red (poor)
- Queued Buffers: Green (0), Yellow (1-10), Red (>10)

#### 3.6.3 Update Rate
- 1-2 Hz refresh rate
- Moving average for frame rate calculation

---

## 4. Technical Architecture

### 4.1 Technology Stack

#### 4.1.1 Recommended Primary Stack
- **Framework**: PyQt5 or PyQt6
- **Visualization Library**: pyqtgraph (high-performance real-time plotting)
- **Language**: Python 3.8+
- **IEEE C37.118 Parsing**: Custom library or existing library (e.g., synchrophasor)

#### 4.1.2 Alternative Stacks
- **Option 1**: C++/Qt with QCustomPlot
- **Option 2**: Electron + React with Plotly or Recharts
- **Option 3**: C# .NET with WPF and OxyPlot

### 4.2 Component Architecture

#### 4.2.1 Threading Model
- **Main UI Thread**: GUI rendering and user interactions
- **Network Thread**: Real-time data reception (TCP/UDP)
- **Serial Thread**: Serial port communication
- **Parser Thread**: Frame parsing and validation
- **Visualization Thread**: Chart updates and rendering (50 Hz)
- **Statistics Thread**: Status bar calculations (1-2 Hz)

#### 4.2.2 Core Components

**1. IEEE C37.118 Parser Library**
- Parse configuration frames (CFG-1, CFG-2, CFG-3)
- Parse data frames
- Parse header frames
- Parse command frames
- Frame type detection and routing
- CRC validation
- Time synchronization handling

**2. Multi-Protocol Network Module**
- TCP socket management (client/server modes)
- UDP socket management (unicast/multicast)
- Serial port communication (RS-232/RS-485)
- File reading and replay
- Connection state management
- Automatic reconnection logic
- Timeout handling

**3. Protocol Command Handler**
- Send REQUEST_CONFIGURATION commands
- Send DATA_ON/DATA_OFF commands
- Handle command responses
- Command queue management
- Protocol-specific command formatting

**4. Configuration Manager**
- Load/save PMU configuration frames
- Detect configuration changes
- Configuration file management (JSON/binary)
- Application settings (timezone, UI preferences)
- Connection profile management

**5. Data Buffer Manager**
- Maintain 30-60 second rolling buffer per graph
- Handle data point insertion (50 Hz rate)
- Circular buffer implementation
- Thread-safe data access (mutex/semaphore)
- Automatic old data discard

**6. Visualization Engine**
- Real-time chart updates (50 Hz)
- Multi-line plotting (up to 5 phasors)
- Time-series scrolling
- Dynamic Y-axis scaling
- Grid and axis rendering
- Legend management

**7. Frame Inspector**
- Raw frame data formatting (hex/decimal/binary/ASCII)
- Frame structure parsing and display
- Byte-level data highlighting
- Copy/export functionality

**8. STAT Word Decoder**
- Parse and interpret STAT flags
- Real-time status display (50 Hz)
- Color-coded status indicators
- Status history tracking

---

## 5. User Interface Requirements

### 5.1 Main Window Layout (5-Panel Design)

**Window Dimensions**: Minimum 1100px × 750px

**Panel 1: Connection Parameters (Top Left, 40% width)**
- Collapsible panel with 🌐 icon
- Tab navigation: TCP, UDP, Serial, File
- Connection parameter fields
- Protocol selection dropdown
- Connect/Disconnect buttons

**Panel 2: Protocol Configuration (Top Right, 60% width)**
- System IP stack display
- Device ID Code field
- Request Configuration Frame button
- Turn ON/OFF Data buttons

**Panel 3: PMU Configuration (Middle Left, 25% width)**
- PMU Name dropdown
- Phasor selection dropdown
- PMU STAT data box with status flags
- Configuration counts display
- Vertical "Configuration/Frame" text

**Panel 4: Data Visualization (Middle Right, 75% width)**
- Configured frame rate header
- Frequency Monitor graph
- Phasor Angles graph
- Tab navigation: Graph, Settings, Messages, Protocol Specific

**Panel 5: Real-time Frame Detail (Bottom, Full Width)**
- Collapsible panel with ⚙️ icon
- Left column: Frame information
- Right column: Raw frame data
- Display format selector

**Status Bar (Bottom)**
- Full window width
- Performance metrics
- Color-coded indicators

### 5.2 Visual Styling

#### 5.2.1 Color Palette
- **Background**: #F0F0F0 (light gray)
- **Panel Background**: #FFFFFF (white)
- **Panel Headers**: #E8F4F8 (light blue)
- **Panel Borders**: #B0B0B0 (medium gray)
- **Success/On**: #5CB85C (green)
- **Error/Off**: #D9534F (red)
- **Action/Primary**: #4A90E2 (blue)
- **Warning**: #F0AD4E (yellow/orange)
- **Text Dark**: #333333 (dark gray)
- **Text Medium**: #666666 (medium gray)

#### 5.2.2 Typography
- **Primary Font**: Segoe UI, Arial, sans-serif
- **Monospace Font**: Consolas, Courier New (for data display)
- **Font Sizes**: 10-14px (context-dependent)
- **Headers**: 12-14px, bold
- **Labels**: 11px, regular
- **Values**: 11px, bold or regular

#### 5.2.3 Buttons
- **Height**: 35-45px
- **Border Radius**: 4px
- **Padding**: 8-12px vertical, 12-16px horizontal
- **Hover State**: Slightly darker gradient
- **Active State**: Inset shadow
- **Disabled State**: Gray (#CCC), reduced opacity (0.6)

#### 5.2.4 Input Fields
- **Border**: 1px solid #999
- **Border Radius**: 3-4px
- **Padding**: 4-6px
- **Focus State**: Blue border (#4A90E2)

### 5.3 Menu Bar
- **File Menu**: Load configuration, Save configuration, Exit
- **Help Menu**: About, Documentation, Version info

---

## 6. Data Flow

### 6.1 Connection and Configuration Flow
```
User Input (Panel 1) → Network/Serial Connection
                     ↓
              IEEE C37.118 Handshake
                     ↓
User Request Config (Panel 2) → CFG-2 Command
                     ↓
              Configuration Frame Response
                     ↓
         Configuration Manager (Parse & Store)
                     ↓
           PMU List Population (Panel 3)
                     ↓
User Select PMU → Update STAT Display
                     ↓
User Turn ON Data → DATA_ON Command
                     ↓
              Data Frames Stream (50 Hz)
```

### 6.2 Real-Time Data Flow (50 Hz)
```
Network/Serial Socket → Frame Buffer → Parser Thread
                                          ↓
                                    Validate CRC
                                          ↓
                               Parse Frame Structure
                                          ↓
                        ┌─────────────────┴─────────────────┐
                        ↓                                   ↓
              Data Buffer Manager                 Frame Inspector
                        ↓                                   ↓
              Visualization Engine                  Hex Display
              (Frequency & Phasor)                  (Panel 5)
                   (Panel 4)
                        ↓
              STAT Word Decoder
                        ↓
            Status Display (Panel 3)
```

### 6.3 Configuration Change Flow
```
Data Frame Reception → STAT Word Check
                            ↓
                   Config Change Flag = 1?
                            ↓ Yes
              Stop Data Streaming (Visual Alert)
                            ↓
              Request New Configuration
                            ↓
              Parse New Config → Save to File
                            ↓
              Update UI (PMU List, Phasor List)
                            ↓
              Resume Data Streaming (User Action)
```

---

## 7. Error Handling and Data Quality

### 7.1 Data Quality Indicators (STAT Word Flags)

**Bit-Level Status Flags**
- Bit 15-14: Data error (00=good, 01-11=errors)
- Bit 13: PMU sync (0=in sync, 1=not in sync)
- Bit 12: Data sorting (0=by timestamp, 1=by arrival)
- Bit 11-10: PMU trigger (00=no trigger)
- Bit 9: Configuration change (0=no change, 1=change detected)
- Bit 8: Data modified (0=not modified)
- Bit 7-6: Time quality (00=locked, 11=failure)
- Bit 5: Unlocked time (0=locked, 1=unlocked)
- Bit 4: Trigger reason (0=manual, 1=digital)
- Bit 3-0: Reserved

**Visual Indicators**
- ✓ Green checkmark: Good/OK status
- ✗ Red X: Error/Invalid status
- Text color coding: Green (good), Yellow (warning), Red (error)

### 7.2 Error Scenarios and Handling

**Network Errors**
- Connection timeout: Display error, attempt reconnect
- Connection lost: Visual alert, stop data streaming, enable reconnect
- Invalid IP/Port: Input validation, error message

**Protocol Errors**
- Invalid frame sync: Discard frame, log error
- CRC checksum failure: Discard frame, increment error counter
- Invalid frame size: Discard frame, log error
- Unknown frame type: Log warning, attempt to continue

**Configuration Errors**
- Configuration mismatch: Alert user, stop streaming
- Missing configuration: Disable data commands until config received
- Configuration timeout: Display error, allow retry

**Data Quality Issues**
- PMU not synchronized: Display warning in STAT box
- Poor time quality: Display warning, color-code yellow/red
- Data invalid flag: Skip visualization point, show gap

### 7.3 User Notifications

**Visual Indicators**
- STAT word display (Panel 3): Real-time status
- Status bar: Color-coded metrics
- Graph annotations: Gaps for missing/invalid data

**Alert Dialogs**
- Critical connection errors
- Configuration change detection
- File loading errors

**Message Log (Panel 4 - Messages Tab)**
- Timestamped event log
- Connection events
- Protocol commands sent/received
- Error messages
- Configuration changes

---

## 8. Performance Requirements

### 8.1 Real-Time Performance

**Data Processing**
- Handle 50 data points per second (50 Hz PMU)
- Maximum 50ms latency from frame reception to visualization update
- Parser throughput: 100+ frames/second capacity

**Visualization**
- Smooth scrolling at 50 Hz update rate
- No frame drops or stuttering
- Graph rendering: < 20ms per update
- Hardware acceleration preferred (GPU)

**UI Responsiveness**
- Button clicks: < 100ms response
- Panel collapse/expand: < 200ms animation
- Tab switching: < 100ms

### 8.2 Memory Management

**Buffer Sizes**
- Frequency graph: 30-60 seconds × 50 Hz = 1500-3000 points
- Phasor graph: 30-60 seconds × 50 Hz × 5 phasors = 7500-15000 points
- Circular buffer with automatic old data discard
- Maximum memory footprint: < 500 MB

**Data Structures**
- Efficient circular buffers (ring buffers)
- Minimal copying (use references where possible)
- Pre-allocated arrays for performance

### 8.3 Threading and Synchronization

**Thread Safety**
- Mutex/semaphore protection for shared buffers
- Lock-free queues for high-frequency data paths
- Minimize lock contention (< 1ms hold times)

**Thread Priorities**
- Network/Serial thread: High priority
- Parser thread: High priority
- Visualization thread: Normal priority
- UI thread: Normal priority
- Statistics thread: Low priority

---

## 9. File Formats and Configuration

### 9.1 Configuration Files

**PMU Configuration File (JSON Format)**
```json
{
  "pmu_id": 235,
  "pmu_name": "SHELBY",
  "time_base": 1000000,
  "num_pmu": 1,
  "data_rate": 50,
  "phasors": [
    {
      "name": "500 kV Bus 1",
      "type": "voltage",
      "unit": "kV",
      "format": "floating_point"
    }
  ],
  "analogs": [
    {
      "name": "Analog 1",
      "unit": "A"
    }
  ],
  "digitals": [
    {
      "name": "Breaker Status"
    }
  ],
  "nominal_frequency": 60,
  "configuration_count": 1
}
```

**Application Configuration File (JSON Format)**
```json
{
  "timezone": "UTC",
  "last_connection": {
    "type": "tcp",
    "local_port": 8800,
    "host_ip": "127.0.0.1",
    "remote_port": 5000,
    "protocol": "IEEE C37.118.2-2011"
  },
  "ui_preferences": {
    "panel5_collapsed": false,
    "time_window_seconds": 30,
    "frequency_graph_auto_scale": true,
    "angle_graph_range": [-180, 180]
  },
  "graph_colors": {
    "frequency_line": "#2C7BE5",
    "phasor_lines": ["#5CB85C", "#D9534F", "#5BC0DE", "#00BCD4", "#9C27B0"]
  }
}
```

### 9.2 Data Capture Files

**Capture File Format (.pmucapture)**
- Binary file containing raw IEEE C37.118 frames
- Sequential frames with timestamps
- Configuration frames included at start
- Optional compression (gzip)

**File Structure**
```
[File Header]
  - Magic number (4 bytes): "PMUC"
  - Version (2 bytes): 0x0001
  - Compression flag (1 byte): 0=none, 1=gzip
  - Reserved (9 bytes)

[Frame Records]
  - Timestamp (8 bytes): Unix epoch microseconds
  - Frame length (2 bytes)
  - Frame data (N bytes): Raw IEEE C37.118 frame
  - [Repeat for all frames]
```

---

## 10. Protocol-Specific Details

### 10.1 IEEE C37.118.2-2011 Frame Types

**Configuration Frame (CFG-2)**
- Frame ID: 0xAA 0x21 to 0xAA 0x2F
- Contains PMU metadata, phasor definitions
- Sent in response to REQUEST_CONFIGURATION command

**Data Frame**
- Frame ID: 0xAA 0x01 to 0xAA 0x0F
- Contains real-time measurements
- Sent at configured data rate (e.g., 50 Hz)

**Command Frame**
- Frame ID: 0xAA 0x41 to 0xAA 0x4F
- Commands: Turn On, Turn Off, Send HDR, Send CFG-1/2/3
- Sent from tester to PMU

**Header Frame**
- Frame ID: 0xAA 0x31 to 0xAA 0x3F
- Human-readable PMU information
- Optional, rarely used

### 10.2 Command Codes

- **0x01**: Turn off transmission
- **0x02**: Turn on transmission
- **0x03**: Send HDR frame
- **0x04**: Send CFG-1 frame
- **0x05**: Send CFG-2 frame
- **0x06**: Send CFG-3 frame (extended)
- **0x08**: Extended frame request

### 10.3 Phasor Data Formats

**Rectangular (Real/Imaginary)**
- 16-bit integer: 2 bytes per component × 2 = 4 bytes
- 32-bit floating point: 4 bytes per component × 2 = 8 bytes

**Polar (Magnitude/Angle)**
- 16-bit integer: 2 bytes per component × 2 = 4 bytes
- 32-bit floating point: 4 bytes per component × 2 = 8 bytes

**Scaling**
- Integer format: Requires scaling factors from configuration
- Floating point: Direct IEEE 754 representation

---

## 11. Testing and Validation

### 11.1 Unit Testing

**Parser Tests**
- Configuration frame parsing accuracy
- Data frame parsing accuracy
- CRC validation correctness
- Invalid frame handling

**Network Tests**
- TCP connection establishment/teardown
- UDP packet handling
- Serial communication
- Timeout and reconnection logic

**Buffer Tests**
- Circular buffer operations
- Thread-safe access
- Memory leak detection

### 11.2 Integration Testing

**End-to-End Flows**
- Connect → Request Config → Turn On Data → Visualize
- Configuration change detection and handling
- Multi-protocol switching

**Performance Tests**
- 50 Hz sustained data rate for 1 hour
- Memory usage stability
- CPU usage optimization
- No frame drops under load

### 11.3 Compliance Testing

**IEEE C37.118.2-2011 Compliance**
- Test against real PMU devices
- Test against PMU simulators
- Verify frame format compliance
- Verify command handling

---

## 12. Development Phases

### Phase 1: Core Infrastructure (4-6 weeks)
- IEEE C37.118.2-2011 parser library
- Network communication module (TCP/UDP)
- Basic GUI framework (5-panel layout)
- Configuration manager
- Data buffer manager

**Deliverables**
- Parser can decode CFG-2 and data frames
- TCP/UDP connections functional
- Basic UI with all 5 panels visible

### Phase 2: Connection Management (2-3 weeks)
- Panel 1: Connection parameters UI
- Panel 2: Protocol configuration UI
- Command handling (Request Config, Turn ON/OFF)
- Connection state management
- Error handling for connection issues

**Deliverables**
- Full connection workflow functional
- Can connect to PMU and request configuration
- Can start/stop data streaming

### Phase 3: Visualization (3-4 weeks)
- Panel 4: Frequency and phasor angle graphs
- Real-time plotting at 50 Hz
- Graph settings tab
- Message log tab
- Auto-scaling and manual scaling

**Deliverables**
- Smooth real-time graphs
- Configurable display options
- No performance degradation

### Phase 4: Status and Diagnostics (2-3 weeks)
- Panel 3: PMU STAT display
- STAT word decoding
- Status indicators (color-coded)
- Configuration counts display
- PMU and phasor selection

**Deliverables**
- Real-time status updates
- All STAT flags decoded and displayed

### Phase 5: Frame Inspector (2 weeks)
- Panel 5: Real-time frame detail
- Hex/decimal/binary/ASCII display
- Frame structure parsing
- Collapsible panel

**Deliverables**
- Frame data visible in multiple formats
- Frame structure annotated

### Phase 6: Status Bar and Polish (1-2 weeks)
- Status bar implementation
- Performance metrics
- Color-coded indicators
- UI refinement and polish

**Deliverables**
- Complete status bar
- Professional UI appearance

### Phase 7: Testing and Optimization (3-4 weeks)
- Unit testing
- Integration testing
- Performance optimization
- Bug fixes
- Documentation

**Deliverables**
- Stable, tested application
- User documentation
- Developer documentation

### Phase 8: Multi-Protocol Support (Optional, 4-6 weeks)
- Serial connection support
- File replay support
- Additional protocol support (DNP3, Modbus, etc.)
- Protocol-specific features

**Deliverables**
- Working serial and file modes
- Multiple protocol support

---

## 13. Success Criteria

### 13.1 Functional Success
- ✓ Successfully connect to PMU via TCP/UDP
- ✓ Request and parse configuration frames
- ✓ Start/stop data streaming via commands
- ✓ Visualize real-time data at 50 Hz with no dropped frames
- ✓ Display accurate STAT word flags
- ✓ Show raw frame data in hex and other formats
- ✓ Handle configuration changes gracefully
- ✓ Display performance metrics in status bar

### 13.2 Performance Success
- ✓ Smooth visualization at 50 Hz (no stuttering)
- ✓ UI response time < 100ms
- ✓ Frame processing latency < 50ms
- ✓ Memory usage < 500 MB
- ✓ Stable operation for 24+ hours continuous monitoring
- ✓ CPU usage < 20% during normal operation (on modern CPU)

### 13.3 Usability Success
- ✓ Intuitive UI requiring minimal training
- ✓ Clear error messages and status indicators
- ✓ Comprehensive message logging
- ✓ Responsive controls and feedback
- ✓ Professional appearance matching mockups

### 13.4 Quality Success
- ✓ No critical bugs in release version
- ✓ Comprehensive error handling
- ✓ Accurate IEEE C37.118.2-2011 compliance
- ✓ Clear documentation for users and developers
- ✓ Code coverage > 70% for core components

---

## 14. Open Questions and Future Enhancements

### 14.1 Open Questions
1. **Serial Protocol**: Which serial protocols should be prioritized? (Modbus, DNP3, proprietary?)
2. **File Replay**: Should replay support variable speed? Frame-by-frame stepping?
3. **Data Export**: Format for exporting graph data? (CSV, JSON, HDF5?)
4. **Multi-PMU**: Future support for simultaneous multi-PMU monitoring?
5. **Timezone Handling**: Should timestamps be displayed in local time, UTC, or configurable?

### 14.2 Future Enhancements (Not in Initial Scope)
- **Advanced Graphing**: Magnitude plots, ROCOF, analog channels, digital status
- **Event Detection**: Automatic detection of disturbances, faults
- **Data Recording**: Capture data to file during real-time monitoring
- **Waveform Snapshots**: Save specific time periods for analysis
- **PMU Comparison**: Side-by-side comparison of multiple PMUs
- **Scripting**: Python scripting interface for automation
- **Remote Monitoring**: Web interface for remote access
- **Alerting**: Email/SMS alerts for specific conditions
- **Database Integration**: Store data in time-series database
- **Advanced Analysis**: FFT, harmonics, power quality metrics
- **Protocol Development**: Create and send custom frames for testing
- **PMU Simulator**: Built-in simulator for testing without hardware

---

## 15. Dependencies and Libraries

### 15.1 Required Libraries

**Python/PyQt Stack**
- PyQt5 or PyQt6 (GUI framework)
- pyqtgraph (real-time plotting)
- numpy (numerical operations)
- pyserial (serial communication)
- struct (binary data packing/unpacking)

**Optional Libraries**
- synchrophasor (IEEE C37.118 parsing, if available)
- matplotlib (alternative plotting)
- pandas (data analysis)
- h5py (HDF5 file support)

### 15.2 External Dependencies
- Qt libraries (5.15+ or 6.x)
- Python 3.8+ runtime
- OpenGL (for hardware-accelerated graphics)

---

## 16. Deployment

### 16.1 Target Platforms
- Windows 10/11 (primary)
- Linux (Ubuntu 20.04+, RHEL 8+)
- macOS 11+ (optional)

### 16.2 Packaging
- **Windows**: PyInstaller or cx_Freeze to create .exe
- **Linux**: AppImage or .deb package
- **macOS**: .app bundle or .dmg

### 16.3 Installation Requirements
- No administrator privileges required
- Bundled runtime (no Python installation needed)
- Configuration files in user directory
- Desktop shortcut creation

---

## 17. Documentation Requirements

### 17.1 User Documentation
- Quick start guide
- Connection setup instructions
- Protocol-specific guides
- Troubleshooting guide
- FAQ

### 17.2 Developer Documentation
- Architecture overview
- API documentation
- Parser library documentation
- Threading model explanation
- Build and deployment instructions

### 17.3 In-App Help
- Tooltip explanations for all UI elements
- Help menu with version info
- Link to online documentation
