---
project: PMU Connection Tester
version: "1.0"
last_updated: 2025-01-15
architecture: Web-based (React + FastAPI)
primary_language: Python + TypeScript
key_technologies:
  - React
  - FastAPI
  - uPlot
  - WebSocket
  - Zustand
  - Tailwind CSS
  - Docker Compose
estimated_timeline: 16-22 weeks total (Phases 1-7)
total_decisions: 13
decisions:
  - decision_id: ui-architecture-2025-01
    date: 2025-01-15
    context: PMU Connection Tester requires real-time visualization at 50 Hz with low latency (<50ms). Application needs protocol testing, connection management, and high-frequency data streaming.
    urgency: high
    options:
      - name: Desktop UI Application
        effort: 3-4 weeks
        risk: medium
        pros:
          - native 50 Hz performance
          - direct hardware access
          - GPU acceleration
          - offline capability
          - single executable
        cons:
          - platform-specific builds
          - complex deployment
          - dockerization challenges
      - name: Web-based UI Application
        effort: 2-3 weeks
        risk: medium-high
        pros:
          - cross-platform
          - modern frameworks
          - easier remote access
          - REST API
          - easier dockerization
        cons:
          - browser rendering overhead
          - WebSocket latency
          - no direct serial access
          - larger memory footprint
    decision: Web-based UI Application
    rationale: Faster development timeline is critical. Modern browsers can handle 50 Hz with WebGL/Canvas optimization. Backend can handle serial/network protocols while frontend focuses on visualization.
    success_criteria:
      - Achieve <50ms latency from data reception to visualization
      - Smooth 50 Hz rendering without frame drops
      - Memory usage <500 MB including browser
    rollback_plan: If performance benchmarks fail in Phase 3, migrate to PyQt desktop application using same backend protocol parser
  - decision_id: web-framework-stack-2025-01
    date: 2025-01-15
    context: Web-based UI application selected. Need frontend and backend frameworks for real-time PMU data visualization at 50 Hz with protocol testing capabilities.
    urgency: high
    options:
      - name: React + FastAPI (Python)
        effort: 2-3 weeks
        risk: low
        pros:
          - Python IEEE C37.118 parser libraries
          - excellent WebSocket support
          - mature React ecosystem
          - TypeScript type safety
          - reuse synchrophasor libraries
        cons:
          - Python slower for 50 Hz parsing
          - two-language stack
          - Plotly.js heavyweight
      - name: React + Node.js (Express/Fastify)
        effort: 3-4 weeks
        risk: medium
        pros:
          - single JavaScript language
          - excellent real-time WebSocket
          - lightweight
          - full-stack JS developers
        cons:
          - implement IEEE C37.118 parser from scratch
          - no PMU libraries
          - complex binary parsing
      - name: Electron + React (Self-Contained)
        effort: 2-3 weeks
        risk: medium
        pros:
          - desktop-like experience
          - direct serial port access
          - single packaged app
          - no separate server
        cons:
          - large bundle size (100+ MB)
          - browser rendering limits
          - complex build
          - not web-accessible
    decision: React + FastAPI (Python)
    rationale: Leverage existing Python PMU/synchrophasor libraries for faster development. FastAPI provides modern async WebSocket support. React+TypeScript ensures type-safe frontend. Accept Python performance trade-off for development speed.
    success_criteria:
      - Parse and stream 50 Hz data without drops
      - WebSocket latency <30ms
      - Frontend renders at 50 Hz smoothly
      - Successful integration with synchrophasor library
    rollback_plan: If Python performance is insufficient, migrate parser to Rust/C++ with Python bindings, or switch to Node.js with custom binary parser
  - decision_id: visualization-library-2025-01
    date: 2025-01-15
    context: React frontend needs high-performance charting for 50 Hz real-time data visualization. Must handle frequency monitor (1 line) and phasor angles (up to 5 simultaneous traces) with smooth scrolling.
    urgency: critical
    options:
      - name: Plotly.js
        effort: 1 week
        risk: high
        pros:
          - beautiful charts
          - easy configuration
          - built-in zoom/pan
          - excellent docs
        cons:
          - heavy 3 MB library
          - not optimized for 50 Hz
          - expensive re-renders
          - will drop frames
      - name: Recharts
        effort: 1-2 weeks
        risk: medium-high
        pros:
          - React-friendly API
          - lighter than Plotly
          - good docs
          - composable components
        cons:
          - struggles at 50 Hz
          - limited real-time optimization
          - full re-renders
      - name: uPlot
        effort: 2 weeks
        risk: low
        pros:
          - designed for real-time streaming
          - tiny 45 KB
          - canvas-based rendering
          - handles 50+ Hz smoothly
          - built for time-series
        cons:
          - manual configuration
          - less styling out-of-box
          - smaller community
      - name: Custom Canvas Rendering
        effort: 3-4 weeks
        risk: medium
        pros:
          - complete control
          - absolute best performance
          - no library overhead
        cons:
          - significant dev time
          - implement all features manually
          - more bugs and maintenance
    decision: uPlot
    rationale: uPlot is specifically designed for high-frequency time-series streaming data. Proven performance at 50+ Hz with minimal overhead (45 KB). Canvas-based rendering ensures smooth animation. Accept manual configuration trade-off for guaranteed performance.
    success_criteria:
      - Render 50 Hz data without frame drops
      - Smooth scrolling with 3000 data points
      - Handle 5 simultaneous phasor traces
      - Memory usage <100 MB for charts
    rollback_plan: If uPlot lacks required features, fall back to Custom Canvas implementation using proven patterns from uPlot source code
  - decision_id: backend-communication-protocol-2025-01
    date: 2025-01-15
    context: FastAPI backend needs to stream 50 Hz PMU data frames to React frontend and receive commands (Connect, Request Config, Turn ON/OFF Data). Latency must be <50ms end-to-end.
    urgency: high
    options:
      - name: WebSocket (Full Duplex)
        effort: 1 week
        risk: low
        pros:
          - true real-time bidirectional
          - single persistent connection
          - low overhead
          - native browser support
          - FastAPI excellent support
          - 50 Hz capable
        cons:
          - connection state management
          - reconnection logic needed
          - firewall/proxy issues
      - name: Server-Sent Events (SSE)
        effort: 1 week
        risk: medium
        pros:
          - simple implementation
          - auto-reconnection built-in
          - HTTP compatible
          - EventSource API
        cons:
          - only server-to-client
          - less efficient
          - not bidirectional
          - need separate HTTP for commands
      - name: HTTP Polling (Short/Long)
        effort: 1 week
        risk: high
        pros:
          - simple implementation
          - works everywhere
          - no connection state
        cons:
          - cannot achieve 50 Hz reliably
          - high overhead
          - wastes bandwidth
          - not suitable for real-time
      - name: gRPC with Streaming
        effort: 2-3 weeks
        risk: medium
        pros:
          - very low latency 2-10ms
          - efficient binary protocol
          - built-in streaming
          - type-safe
        cons:
          - complex browser setup
          - overkill
          - steep learning curve
          - more infrastructure
    decision: WebSocket (Full Duplex)
    rationale: Industry standard for real-time bidirectional communication. FastAPI has native async WebSocket support. Proven to handle 50 Hz streaming. Single connection for both data streaming and command sending. Low latency (<20ms typical).
    success_criteria:
      - WebSocket latency <30ms
      - Handle 50 messages/second without buffering
      - Graceful reconnection on disconnect
      - Commands (Request Config, Turn ON/OFF) respond <100ms
    rollback_plan: If WebSocket proves unstable in production, implement SSE for data stream + REST API for commands as fallback
  - decision_id: ieee-c37118-parser-implementation-2025-01
    date: 2025-01-15
    context: FastAPI backend needs to parse IEEE C37.118.2-2011 protocol frames (CFG-1/2/3, data frames, command frames) with CRC-CCITT validation. Must support 50 Hz parsing rate. Future need for multiple protocols (DNP3, Modbus, BPA PDCstream, IEC 61850-90-5).
    urgency: high
    options:
      - name: Use Existing Python Library (synchrophasor/pypmu)
        effort: 1-2 weeks
        risk: low-medium
        pros:
          - implements IEEE C37.118 standard
          - tested and proven
          - handles all frame types
          - CRC validation included
          - active maintenance
          - faster development
        cons:
          - external dependency
          - potential bloat
          - library API learning curve
          - limited to IEEE C37.118
          - limited customization
      - name: Custom Parser Implementation
        effort: 4-6 weeks
        risk: medium-high
        pros:
          - complete control
          - no external dependencies
          - optimized for exact needs
          - easier multi-protocol support
          - deep protocol understanding
        cons:
          - significant development time
          - risk of implementation bugs
          - implement CRC from scratch
          - extensive testing needed
          - reinventing the wheel
      - name: Hybrid Approach (Library + Custom)
        effort: 2-3 weeks
        risk: medium
        pros:
          - fast start with proven library
          - extend for additional protocols
          - best of both worlds
        cons:
          - two code paths to maintain
          - potential inconsistencies
    decision: Custom Parser Implementation
    rationale: Complete control over implementation enables optimization for 50 Hz performance. Easier foundation for adding multiple protocols (DNP3, Modbus, IEC 61850-90-5) with consistent architecture. Deep protocol understanding benefits long-term maintenance and debugging. Accept longer development time for architectural flexibility.
    success_criteria:
      - Parse CFG-2 and data frames correctly per IEEE spec
      - CRC-CCITT validation 100% accurate
      - Handle 100+ frames/second throughput
      - Pass compliance tests against real PMU devices
      - Unit test coverage >80%
    rollback_plan: If custom parser has critical bugs or timeline slips beyond 8 weeks, integrate synchrophasor library as temporary solution while continuing custom parser development in parallel
  - decision_id: frontend-state-management-2025-01
    date: 2025-01-15
    context: React frontend managing real-time 50 Hz data streams, connection state, PMU configuration, STAT flags, graph data buffers (3000+ points), and UI state across 5 panels. Need efficient state management with minimal re-renders.
    urgency: medium
    options:
      - name: React Context + useReducer
        effort: 1 week
        risk: medium-high
        pros:
          - no external dependencies
          - simple for small-medium apps
          - built into React
          - easy to understand
        cons:
          - re-render issues at 50 Hz
          - not optimized for high-frequency
          - context updates re-render all consumers
          - hard to optimize
      - name: Redux Toolkit (RTK)
        effort: 2 weeks
        risk: low
        pros:
          - industry standard
          - predictable state updates
          - excellent DevTools
          - time-travel debugging
          - easy to test
          - RTK Query
        cons:
          - boilerplate even with RTK
          - learning curve
          - may be overkill
          - 50 Hz updates challenging
      - name: Zustand
        effort: 1 week
        risk: low
        pros:
          - minimal boilerplate
          - easy to learn
          - good performance
          - tiny 1 KB bundle
          - selective re-rendering
          - no providers needed
        cons:
          - smaller ecosystem
          - less middleware options
          - newer library
      - name: Jotai/Recoil (Atomic State)
        effort: 1-2 weeks
        risk: medium
        pros:
          - fine-grained reactivity
          - excellent for high-frequency updates
          - minimal re-renders
          - good for derived state
        cons:
          - learning curve
          - complex mental model
          - Recoil is experimental
    decision: Zustand
    rationale: Minimal boilerplate accelerates development. Selective re-rendering critical for 50 Hz performance. 1 KB bundle size keeps frontend lightweight. No provider hell - simpler component tree. Easy to learn for team. Good balance between simplicity and performance.
    success_criteria:
      - State updates don't block 50 Hz rendering
      - Re-renders only affected components
      - State update latency <5ms
      - Easy to debug state changes
    rollback_plan: If Zustand lacks required features or performance issues, migrate to Redux Toolkit with careful batching of high-frequency updates
  - decision_id: graph-data-buffer-strategy-2025-01
    date: 2025-01-15
    context: Frequency and phasor angle graphs display last 30-60 seconds at 50 Hz (1500-3000 points per trace, up to 5 phasor traces = 15,000 points total). Need efficient buffer management for real-time updates.
    urgency: medium
    options:
      - name: Circular Buffer in Frontend (JavaScript)
        effort: 1-2 weeks
        risk: low
        pros:
          - simple implementation
          - no backend storage needed
          - fast access for rendering
          - automatic old data discard
          - low latency
        cons:
          - lost on page refresh
          - all data in browser memory
          - GC pressure from frequent updates
          - no historical data beyond buffer
      - name: Backend Buffer + Frontend Cache
        effort: 2-3 weeks
        risk: medium
        pros:
          - can retrieve historical data
          - backend can optimize storage
          - frontend memory stays low
          - survives page refresh
        cons:
          - more complex architecture
          - network latency for data fetch
          - backend memory usage
          - overkill for real-time only
      - name: Streaming Window (No Buffer)
        effort: 1 week
        risk: medium-high
        pros:
          - minimal memory usage
          - no buffer management
          - simple architecture
        cons:
          - cannot scroll back in time
          - no pause/replay
          - limited debugging capability
          - poor user experience
      - name: IndexedDB Persistent Storage
        effort: 3 weeks
        risk: medium
        pros:
          - survives page refresh
          - large storage capacity
          - can review historical data
        cons:
          - complex implementation
          - async API overhead
          - not needed for real-time only
          - overkill for 30-60 second window
    decision: Circular Buffer in Frontend (JavaScript)
    rationale: Perfect fit for 30-60 second rolling window requirement. Simple implementation with TypedArray for performance. Fast access for uPlot rendering. Automatic old data discard prevents memory growth. No network latency. Meets all requirements without over-engineering.
    success_criteria:
      - Handle 3000 points per trace smoothly
      - Memory usage <50 MB for all buffers
      - No GC pauses >10ms
      - Buffer updates <1ms
    rollback_plan: If memory or GC issues occur, implement Web Workers for buffer management or switch to Backend Buffer approach
  - decision_id: serial-port-communication-2025-01
    date: 2025-01-15
    context: Web application needs to support serial port communication (RS-232/RS-485) for PMU connections. Browsers cannot access serial ports directly.
    urgency: medium
    options:
      - name: Backend Serial Proxy (pyserial)
        effort: 1-2 weeks
        risk: low
        pros:
          - backend handles serial ports
          - browser stays security-sandboxed
          - works on all browsers
          - pyserial mature library
          - consistent with TCP/UDP pattern
        cons:
          - backend must run on same machine as serial device
          - cannot use remote browser only
      - name: Web Serial API (Chrome only)
        effort: 2 weeks
        risk: medium
        pros:
          - direct browser access to serial ports
          - no backend proxy needed
          - modern API
          - good for local use
        cons:
          - Chrome/Edge only (not Firefox/Safari)
          - security prompts required
          - limited browser support
          - different code path from TCP/UDP
      - name: Serial to TCP/IP Converter Hardware
        effort: 1 week
        risk: low
        pros:
          - converts serial to network protocol
          - standard TCP/IP handling
          - hardware-based solution
          - works anywhere
        cons:
          - requires external hardware
          - additional cost
          - deployment complexity
          - not always available
      - name: Electron App (Node.js serialport)
        effort: 3 weeks
        risk: medium
        pros:
          - native serial port access
          - works on all platforms
          - no browser restrictions
        cons:
          - contradicts web-based decision
          - larger deployment
          - need separate Electron build
    decision: Backend Serial Proxy (pyserial)
    rationale: Consistent architecture with TCP/UDP backend handling. FastAPI backend runs pyserial to read serial ports and forward data via WebSocket. Works on all browsers. Mature Python library. Backend already required for protocol parsing, adding serial is minimal effort.
    success_criteria:
      - Serial port communication at 9600-115200 baud
      - Data forwarding latency <20ms
      - Auto-detection of available serial ports
      - Handle serial disconnections gracefully
    rollback_plan: If deployment requires remote-only browser access, document requirement for Serial-to-TCP converter hardware or provide Web Serial API as experimental Chrome-only feature
  - decision_id: deployment-containerization-2025-01
    date: 2025-01-15
    context: Web-based application with React frontend and FastAPI backend. Need deployment strategy for development, testing, and production environments.
    urgency: medium
    options:
      - name: Docker Compose (Frontend + Backend)
        effort: 1 week
        risk: low
        pros:
          - easy local development
          - consistent environments
          - simple orchestration
          - portable deployment
          - industry standard
        cons:
          - requires Docker installed
          - slight overhead
          - networking complexity for serial ports
      - name: Standalone Python + React Build
        effort: 1 week
        risk: low
        pros:
          - no container overhead
          - simple deployment
          - direct serial port access
          - smaller footprint
        cons:
          - environment inconsistencies
          - manual dependency management
          - harder to reproduce issues
      - name: Kubernetes Deployment
        effort: 3-4 weeks
        risk: medium
        pros:
          - production-grade orchestration
          - scaling capabilities
          - health checks
          - service mesh
        cons:
          - overkill for single-user tool
          - complex setup
          - steep learning curve
          - unnecessary for this scale
      - name: Single FastAPI App (Serve React Static)
        effort: 1 week
        risk: low
        pros:
          - single deployment artifact
          - FastAPI serves built React app
          - simple architecture
          - one process to manage
        cons:
          - rebuild frontend on backend changes
          - mixed concerns
          - harder to develop independently
    decision: Docker Compose (Frontend + Backend)
    rationale: Best balance of development convenience and deployment consistency. Frontend (Node dev server) + Backend (FastAPI) as separate services during dev. Production uses nginx for frontend + FastAPI backend. Easy to share dev environments. Standard tool for this architecture.
    success_criteria:
      - docker-compose up works on fresh clone
      - Hot reload for both frontend and backend
      - Production builds <500 MB total
      - Serial port passthrough working in Docker
    rollback_plan: If Docker serial port access is problematic, provide Standalone Python deployment option as alternative with clear setup instructions
  - decision_id: testing-strategy-2025-01
    date: 2025-01-15
    context: Custom IEEE C37.118 parser, real-time WebSocket streaming, 50 Hz visualization. Need comprehensive testing strategy for correctness and performance.
    urgency: high
    options:
      - name: Unit + Integration + E2E Tests
        effort: 3-4 weeks
        risk: low
        pros:
          - comprehensive coverage
          - catches bugs early
          - confidence in refactoring
          - industry best practice
        cons:
          - significant time investment
          - maintenance overhead
          - can slow development initially
      - name: Unit Tests Only (Backend Parser)
        effort: 2 weeks
        risk: medium
        pros:
          - fast to write
          - focuses on critical parser logic
          - good ROI for parser validation
        cons:
          - no integration testing
          - misses system-level bugs
          - no frontend testing
      - name: Manual Testing Only
        effort: 1 week
        risk: high
        pros:
          - fastest initial development
          - flexible exploratory testing
        cons:
          - regression bugs
          - hard to verify performance
          - not repeatable
          - poor long-term quality
      - name: Contract Testing + Performance Tests
        effort: 2-3 weeks
        risk: medium
        pros:
          - validates protocol compliance
          - ensures performance targets
          - focused on critical paths
        cons:
          - gaps in coverage
          - requires test fixtures
          - not comprehensive
    decision: Unit + Integration + E2E Tests
    rationale: Custom parser requires extensive unit tests (IEEE spec compliance). Integration tests validate WebSocket + parser pipeline. E2E tests (Playwright) verify 50 Hz rendering. Performance tests ensure <50ms latency. Accept upfront investment for long-term quality and confidence.
    success_criteria:
      - ">80% code coverage on parser"
      - Integration tests for all WebSocket flows
      - E2E tests for critical user paths
      - Performance tests verify 50 Hz sustained
      - CI/CD pipeline runs all tests
    rollback_plan: If timeline pressure is critical, prioritize Unit Tests for parser + manual E2E testing, add Integration/E2E tests in Phase 7
  - decision_id: error-logging-monitoring-2025-01
    date: 2025-01-15
    context: Real-time system handling network protocols, parsing binary data, WebSocket communication. Need robust error handling and logging for debugging production issues.
    urgency: medium
    options:
      - name: Structured Logging (Python logging + Frontend console)
        effort: 1 week
        risk: low
        pros:
          - built-in Python logging
          - structured JSON logs
          - log levels (DEBUG/INFO/ERROR)
          - easy to implement
          - searchable logs
        cons:
          - local only
          - no centralized aggregation
          - manual log analysis
      - name: Centralized Logging (ELK Stack / Loki)
        effort: 2-3 weeks
        risk: medium
        pros:
          - centralized log aggregation
          - powerful search/analysis
          - dashboards
          - production-grade
        cons:
          - infrastructure overhead
          - overkill for single-user tool
          - complex setup
          - additional services
      - name: Application Performance Monitoring (Sentry/DataDog)
        effort: 1-2 weeks
        risk: low
        pros:
          - automatic error tracking
          - performance monitoring
          - real user monitoring
          - alerts
          - source maps
        cons:
          - external dependency
          - cost for hosted services
          - data privacy concerns
          - may be overkill
      - name: Simple File Logging + Manual Review
        effort: 3 days
        risk: medium
        pros:
          - very simple
          - no dependencies
          - local file logs
          - works offline
        cons:
          - hard to search
          - no real-time monitoring
          - manual correlation
          - basic error tracking
    decision: Structured Logging (Python logging + Frontend console)
    rationale: Right balance for development and initial deployment. Python logging module with JSON formatter for structured logs. Frontend uses browser console with log levels. Messages tab in UI shows protocol events. File rotation for production. No external dependencies. Can upgrade to APM later if needed.
    success_criteria:
      - All errors logged with context
      - DEBUG logs help troubleshoot parser issues
      - Frontend logs WebSocket events
      - Messages tab shows last 1000 protocol events
      - Log rotation prevents disk fill
    rollback_plan: If production debugging is difficult, add Sentry (free tier) for error tracking and performance monitoring
  - decision_id: configuration-management-2025-01
    date: 2025-01-15
    context: Application needs to store connection profiles, PMU configurations, UI preferences, and application settings. Must persist across sessions.
    urgency: low
    options:
      - name: JSON Files (Local Filesystem)
        effort: 3-5 days
        risk: low
        pros:
          - simple implementation
          - human-readable
          - easy to edit manually
          - version control friendly
          - no database needed
        cons:
          - no concurrent access control
          - manual file management
          - no validation
      - name: SQLite Database
        effort: 1-2 weeks
        risk: low
        pros:
          - structured storage
          - ACID transactions
          - query capabilities
          - schema validation
          - single file
        cons:
          - overkill for simple config
          - requires ORM or raw SQL
          - migration complexity
      - name: Browser LocalStorage + Backend JSON
        effort: 1 week
        risk: low
        pros:
          - UI preferences in browser
          - PMU configs on backend
          - separation of concerns
          - fast access
        cons:
          - two storage locations
          - sync complexity
          - LocalStorage 5-10 MB limit
      - name: YAML Files (Local Filesystem)
        effort: 3-5 days
        risk: low
        pros:
          - human-readable
          - comments supported
          - cleaner than JSON
          - easy to edit
        cons:
          - parsing overhead
          - less common in Python ecosystem
          - indentation sensitivity
    decision: JSON Files (Local Filesystem)
    rationale: Simple and sufficient. Store PMU configurations from CFG-2 frames as JSON. Application settings (connection profiles, UI preferences) in separate JSON. FastAPI serves config files. Frontend reads via REST API. Easy to backup, version control, and manually edit. Pydantic for validation.
    success_criteria:
      - PMU config saved on first CFG-2 reception
      - Connection profiles persist across restarts
      - UI preferences (panel collapsed state, graph settings) saved
      - Config files in user home directory or app data folder
    rollback_plan: If file management becomes complex or requires multi-user, migrate to SQLite with Alembic migrations
  - decision_id: css-styling-approach-2025-01
    date: 2025-01-15
    context: React frontend needs styling matching mockups (5-panel layout, specific colors, typography, buttons). Need maintainable CSS approach.
    urgency: low
    options:
      - name: Tailwind CSS
        effort: 1 week
        risk: low
        pros:
          - utility-first rapid development
          - small production bundle
          - no CSS conflicts
          - design system built-in
          - popular ecosystem
        cons:
          - verbose className strings
          - learning curve
          - requires build step
      - name: CSS Modules
        effort: 1 week
        risk: low
        pros:
          - scoped styles
          - familiar CSS syntax
          - no naming conflicts
          - works with any preprocessor
        cons:
          - more files to manage
          - manual design system
          - repetitive code
      - name: Styled Components (CSS-in-JS)
        effort: 1-2 weeks
        risk: low
        pros:
          - dynamic styling
          - component-scoped
          - TypeScript support
          - props-based styling
        cons:
          - runtime overhead
          - larger bundle
          - can slow 50 Hz rendering
          - more complexity
      - name: Plain CSS with BEM
        effort: 1-2 weeks
        risk: low
        pros:
          - no dependencies
          - familiar
          - lightweight
          - fast rendering
        cons:
          - naming discipline required
          - global namespace
          - harder to maintain at scale
    decision: Tailwind CSS
    rationale: Rapid development with utility classes. Mockups specify exact colors, spacing, typography - Tailwind config perfectly matches. PurgeCSS removes unused styles for small bundle. No runtime overhead (important for 50 Hz). Design consistency enforced by limited utility classes.
    success_criteria:
      - Match mockup visual design exactly
      - Production CSS bundle <50 KB
      - No CSS-related performance issues
      - Responsive layout works on 1100px+ screens
    rollback_plan: If Tailwind className verbosity becomes problematic, extract common patterns into custom components with CSS Modules
  - decision_id: development-environment-2025-01
    date: 2025-01-15
    context: Team needs consistent development environment for React + FastAPI + Docker. Need to standardize tools, linters, formatters.
    urgency: low
    options:
      - name: Full Tooling Suite (ESLint, Prettier, Black, MyPy, Pre-commit)
        effort: 1 week
        risk: low
        pros:
          - code quality consistency
          - catches bugs early
          - auto-formatting
          - enforced standards
          - better collaboration
        cons:
          - initial setup time
          - CI/CD integration needed
          - can slow commits with pre-commit hooks
      - name: Minimal Tooling (Prettier + Black only)
        effort: 2 days
        risk: medium
        pros:
          - fast setup
          - handles formatting
          - minimal friction
        cons:
          - no linting
          - misses type errors
          - inconsistent code quality
      - name: IDE-based (No Shared Config)
        effort: 1 day
        risk: high
        pros:
          - zero setup
          - developer freedom
          - fast start
        cons:
          - inconsistent formatting
          - no enforced standards
          - merge conflicts
          - poor collaboration
      - name: Monorepo Tooling (Nx/Turborepo)
        effort: 2 weeks
        risk: medium
        pros:
          - shared tooling
          - incremental builds
          - task orchestration
          - caching
        cons:
          - overkill for 2-component project
          - learning curve
          - complex setup
    decision: Full Tooling Suite (ESLint, Prettier, Black, MyPy, Pre-commit)
    rationale: Enforce code quality from day one. ESLint + Prettier for TypeScript/React. Black + isort + MyPy for Python. Pre-commit hooks run formatters. VSCode settings.json shared in repo. GitHub Actions CI runs linting. Small upfront investment prevents technical debt.
    success_criteria:
      - All code auto-formatted on save
      - Type errors caught before commit
      - CI fails on linting errors
      - Consistent code style across team
    rollback_plan: If pre-commit hooks slow development, make them optional and enforce only in CI
---

# PMU Connection Tester - Decision Architecture Document

## Overview

This document captures all critical architectural decisions for the PMU Connection Tester project. Each decision is documented with context, options considered, rationale, success criteria, and rollback plans.

## Tech Stack Summary

### Frontend
- **Framework**: React with TypeScript
- **State Management**: Zustand
- **Visualization**: uPlot (45 KB, 50+ Hz capable)
- **Styling**: Tailwind CSS
- **Build Tool**: Vite

### Backend
- **Framework**: FastAPI (Python)
- **Parser**: Custom IEEE C37.118.2-2011 implementation
- **Serial Communication**: pyserial
- **WebSocket**: FastAPI native async support

### Communication
- **Protocol**: WebSocket (full duplex)
- **Latency Target**: <30ms
- **Data Rate**: 50 Hz streaming

### Deployment
- **Containerization**: Docker Compose
- **Development**: Hot reload for frontend and backend
- **Production**: nginx (frontend) + FastAPI (backend)

### Testing
- **Backend**: pytest (unit + integration)
- **Frontend**: Vitest (unit) + Playwright (E2E)
- **Parser**: >80% code coverage target
- **Performance**: Automated 50 Hz sustained tests

### Development Tools
- **Linting**: ESLint (TS/React), Black (Python)
- **Type Checking**: TypeScript, MyPy
- **Formatting**: Prettier, Black, isort
- **Git Hooks**: pre-commit

## All Decisions

### Decision 1: UI Architecture
**ID**: `ui-architecture-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🔴 High

**Context**: PMU Connection Tester requires real-time visualization at 50 Hz with low latency (<50ms). Application needs protocol testing, connection management, and high-frequency data streaming.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Desktop UI Application** | 3-4 weeks | Medium | native 50 Hz performance, direct hardware access, GPU acceleration, offline capability, single executable | platform-specific builds, complex deployment, dockerization challenges |
| **Web-based UI Application** ✅ | 2-3 weeks | Medium-High | cross-platform, modern frameworks, easier remote access, REST API, easier dockerization | browser rendering overhead, WebSocket latency, no direct serial access, larger memory footprint |

**Decision**: ✅ **Web-based UI Application**

**Rationale**: Faster development timeline is critical. Modern browsers can handle 50 Hz with WebGL/Canvas optimization. Backend can handle serial/network protocols while frontend focuses on visualization.

**Success Criteria**:
- Achieve <50ms latency from data reception to visualization
- Smooth 50 Hz rendering without frame drops
- Memory usage <500 MB including browser

**Rollback Plan**: If performance benchmarks fail in Phase 3, migrate to PyQt desktop application using same backend protocol parser

---

### Decision 2: Web Framework Stack
**ID**: `web-framework-stack-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🔴 High

**Context**: Web-based UI application selected. Need frontend and backend frameworks for real-time PMU data visualization at 50 Hz with protocol testing capabilities.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **React + FastAPI (Python)** ✅ | 2-3 weeks | Low | Python IEEE C37.118 parser libraries, excellent WebSocket support, mature React ecosystem, TypeScript type safety, reuse synchrophasor libraries | Python slower for 50 Hz parsing, two-language stack, Plotly.js heavyweight |
| **React + Node.js (Express/Fastify)** | 3-4 weeks | Medium | single JavaScript language, excellent real-time WebSocket, lightweight, full-stack JS developers | implement IEEE C37.118 parser from scratch, no PMU libraries, complex binary parsing |
| **Electron + React (Self-Contained)** | 2-3 weeks | Medium | desktop-like experience, direct serial port access, single packaged app, no separate server | large bundle size (100+ MB), browser rendering limits, complex build, not web-accessible |

**Decision**: ✅ **React + FastAPI (Python)**

**Rationale**: Leverage existing Python PMU/synchrophasor libraries for faster development. FastAPI provides modern async WebSocket support. React+TypeScript ensures type-safe frontend. Accept Python performance trade-off for development speed.

**Success Criteria**:
- Parse and stream 50 Hz data without drops
- WebSocket latency <30ms
- Frontend renders at 50 Hz smoothly
- Successful integration with synchrophasor library

**Rollback Plan**: If Python performance is insufficient, migrate parser to Rust/C++ with Python bindings, or switch to Node.js with custom binary parser

---

### Decision 3: Visualization Library
**ID**: `visualization-library-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🔴 Critical

**Context**: React frontend needs high-performance charting for 50 Hz real-time data visualization. Must handle frequency monitor (1 line) and phasor angles (up to 5 simultaneous traces) with smooth scrolling.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Plotly.js** | 1 week | High | beautiful charts, easy configuration, built-in zoom/pan, excellent docs | heavy 3 MB library, not optimized for 50 Hz, expensive re-renders, will drop frames |
| **Recharts** | 1-2 weeks | Medium-High | React-friendly API, lighter than Plotly, good docs, composable components | struggles at 50 Hz, limited real-time optimization, full re-renders |
| **uPlot** ✅ | 2 weeks | Low | designed for real-time streaming, tiny 45 KB, canvas-based rendering, handles 50+ Hz smoothly, built for time-series | manual configuration, less styling out-of-box, smaller community |
| **Custom Canvas Rendering** | 3-4 weeks | Medium | complete control, absolute best performance, no library overhead | significant dev time, implement all features manually, more bugs and maintenance |

**Decision**: ✅ **uPlot**

**Rationale**: uPlot is specifically designed for high-frequency time-series streaming data. Proven performance at 50+ Hz with minimal overhead (45 KB). Canvas-based rendering ensures smooth animation. Accept manual configuration trade-off for guaranteed performance.

**Success Criteria**:
- Render 50 Hz data without frame drops
- Smooth scrolling with 3000 data points
- Handle 5 simultaneous phasor traces
- Memory usage <100 MB for charts

**Rollback Plan**: If uPlot lacks required features, fall back to Custom Canvas implementation using proven patterns from uPlot source code

---

### Decision 4: Backend Communication Protocol
**ID**: `backend-communication-protocol-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🔴 High

**Context**: FastAPI backend needs to stream 50 Hz PMU data frames to React frontend and receive commands (Connect, Request Config, Turn ON/OFF Data). Latency must be <50ms end-to-end.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **WebSocket (Full Duplex)** ✅ | 1 week | Low | true real-time bidirectional, single persistent connection, low overhead, native browser support, FastAPI excellent support, 50 Hz capable | connection state management, reconnection logic needed, firewall/proxy issues |
| **Server-Sent Events (SSE)** | 1 week | Medium | simple implementation, auto-reconnection built-in, HTTP compatible, EventSource API | only server-to-client, less efficient, not bidirectional, need separate HTTP for commands |
| **HTTP Polling (Short/Long)** | 1 week | High | simple implementation, works everywhere, no connection state | cannot achieve 50 Hz reliably, high overhead, wastes bandwidth, not suitable for real-time |
| **gRPC with Streaming** | 2-3 weeks | Medium | very low latency 2-10ms, efficient binary protocol, built-in streaming, type-safe | complex browser setup, overkill, steep learning curve, more infrastructure |

**Decision**: ✅ **WebSocket (Full Duplex)**

**Rationale**: Industry standard for real-time bidirectional communication. FastAPI has native async WebSocket support. Proven to handle 50 Hz streaming. Single connection for both data streaming and command sending. Low latency (<20ms typical).

**Success Criteria**:
- WebSocket latency <30ms
- Handle 50 messages/second without buffering
- Graceful reconnection on disconnect
- Commands (Request Config, Turn ON/OFF) respond <100ms

**Rollback Plan**: If WebSocket proves unstable in production, implement SSE for data stream + REST API for commands as fallback

---

### Decision 5: IEEE C37.118 Parser Implementation
**ID**: `ieee-c37118-parser-implementation-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🔴 High

**Context**: FastAPI backend needs to parse IEEE C37.118.2-2011 protocol frames (CFG-1/2/3, data frames, command frames) with CRC-CCITT validation. Must support 50 Hz parsing rate. Future need for multiple protocols (DNP3, Modbus, BPA PDCstream, IEC 61850-90-5).

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Use Existing Python Library (synchrophasor/pypmu)** | 1-2 weeks | Low-Medium | implements IEEE C37.118 standard, tested and proven, handles all frame types, CRC validation included, active maintenance, faster development | external dependency, potential bloat, library API learning curve, limited to IEEE C37.118, limited customization |
| **Custom Parser Implementation** ✅ | 4-6 weeks | Medium-High | complete control, no external dependencies, optimized for exact needs, easier multi-protocol support, deep protocol understanding | significant development time, risk of implementation bugs, implement CRC from scratch, extensive testing needed, reinventing the wheel |
| **Hybrid Approach (Library + Custom)** | 2-3 weeks | Medium | fast start with proven library, extend for additional protocols, best of both worlds | two code paths to maintain, potential inconsistencies |

**Decision**: ✅ **Custom Parser Implementation**

**Rationale**: Complete control over implementation enables optimization for 50 Hz performance. Easier foundation for adding multiple protocols (DNP3, Modbus, IEC 61850-90-5) with consistent architecture. Deep protocol understanding benefits long-term maintenance and debugging. Accept longer development time for architectural flexibility.

**Success Criteria**:
- Parse CFG-2 and data frames correctly per IEEE spec
- CRC-CCITT validation 100% accurate
- Handle 100+ frames/second throughput
- Pass compliance tests against real PMU devices
- Unit test coverage >80%

**Rollback Plan**: If custom parser has critical bugs or timeline slips beyond 8 weeks, integrate synchrophasor library as temporary solution while continuing custom parser development in parallel

---

### Decision 6: Frontend State Management
**ID**: `frontend-state-management-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟡 Medium

**Context**: React frontend managing real-time 50 Hz data streams, connection state, PMU configuration, STAT flags, graph data buffers (3000+ points), and UI state across 5 panels. Need efficient state management with minimal re-renders.

**Options Considered**:

| Option                          | Effort    | Risk        | Pros                                                                                                                | Cons                                                                                                                   |
| ------------------------------- | --------- | ----------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **React Context + useReducer**  | 1 week    | Medium-High | no external dependencies, simple for small-medium apps, built into React, easy to understand                        | re-render issues at 50 Hz, not optimized for high-frequency, context updates re-render all consumers, hard to optimize |
| **Redux Toolkit (RTK)**         | 2 weeks   | Low         | industry standard, predictable state updates, excellent DevTools, time-travel debugging, easy to test, RTK Query    | boilerplate even with RTK, learning curve, may be overkill, 50 Hz updates challenging                                  |
| **Zustand** ✅                   | 1 week    | Low         | minimal boilerplate, easy to learn, good performance, tiny 1 KB bundle, selective re-rendering, no providers needed | smaller ecosystem, less middleware options, newer library                                                              |
| **Jotai/Recoil (Atomic State)** | 1-2 weeks | Medium      | fine-grained reactivity, excellent for high-frequency updates, minimal re-renders, good for derived state           | learning curve, complex mental model, Recoil is experimental                                                           |

**Decision**: ✅ **Zustand**

**Rationale**: Minimal boilerplate accelerates development. Selective re-rendering critical for 50 Hz performance. 1 KB bundle size keeps frontend lightweight. No provider hell - simpler component tree. Easy to learn for team. Good balance between simplicity and performance.

**Success Criteria**:
- State updates don't block 50 Hz rendering
- Re-renders only affected components
- State update latency <5ms
- Easy to debug state changes

**Rollback Plan**: If Zustand lacks required features or performance issues, migrate to Redux Toolkit with careful batching of high-frequency updates

---

### Decision 7: Graph Data Buffer Strategy
**ID**: `graph-data-buffer-strategy-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟡 Medium

**Context**: Frequency and phasor angle graphs display last 30-60 seconds at 50 Hz (1500-3000 points per trace, up to 5 phasor traces = 15,000 points total). Need efficient buffer management for real-time updates.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Circular Buffer in Frontend (JavaScript)** ✅ | 1-2 weeks | Low | simple implementation, no backend storage needed, fast access for rendering, automatic old data discard, low latency | lost on page refresh, all data in browser memory, GC pressure from frequent updates, no historical data beyond buffer |
| **Backend Buffer + Frontend Cache** | 2-3 weeks | Medium | can retrieve historical data, backend can optimize storage, frontend memory stays low, survives page refresh | more complex architecture, network latency for data fetch, backend memory usage, overkill for real-time only |
| **Streaming Window (No Buffer)** | 1 week | Medium-High | minimal memory usage, no buffer management, simple architecture | cannot scroll back in time, no pause/replay, limited debugging capability, poor user experience |
| **IndexedDB Persistent Storage** | 3 weeks | Medium | survives page refresh, large storage capacity, can review historical data | complex implementation, async API overhead, not needed for real-time only, overkill for 30-60 second window |

**Decision**: ✅ **Circular Buffer in Frontend (JavaScript)**

**Rationale**: Perfect fit for 30-60 second rolling window requirement. Simple implementation with TypedArray for performance. Fast access for uPlot rendering. Automatic old data discard prevents memory growth. No network latency. Meets all requirements without over-engineering.

**Success Criteria**:
- Handle 3000 points per trace smoothly
- Memory usage <50 MB for all buffers
- No GC pauses >10ms
- Buffer updates <1ms

**Rollback Plan**: If memory or GC issues occur, implement Web Workers for buffer management or switch to Backend Buffer approach

---

### Decision 8: Serial Port Communication
**ID**: `serial-port-communication-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟡 Medium

**Context**: Web application needs to support serial port communication (RS-232/RS-485) for PMU connections. Browsers cannot access serial ports directly.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Backend Serial Proxy (pyserial)** ✅ | 1-2 weeks | Low | backend handles serial ports, browser stays security-sandboxed, works on all browsers, pyserial mature library, consistent with TCP/UDP pattern | backend must run on same machine as serial device, cannot use remote browser only |
| **Web Serial API (Chrome only)** | 2 weeks | Medium | direct browser access to serial ports, no backend proxy needed, modern API, good for local use | Chrome/Edge only (not Firefox/Safari), security prompts required, limited browser support, different code path from TCP/UDP |
| **Serial to TCP/IP Converter Hardware** | 1 week | Low | converts serial to network protocol, standard TCP/IP handling, hardware-based solution, works anywhere | requires external hardware, additional cost, deployment complexity, not always available |
| **Electron App (Node.js serialport)** | 3 weeks | Medium | native serial port access, works on all platforms, no browser restrictions | contradicts web-based decision, larger deployment, need separate Electron build |

**Decision**: ✅ **Backend Serial Proxy (pyserial)**

**Rationale**: Consistent architecture with TCP/UDP backend handling. FastAPI backend runs pyserial to read serial ports and forward data via WebSocket. Works on all browsers. Mature Python library. Backend already required for protocol parsing, adding serial is minimal effort.

**Success Criteria**:
- Serial port communication at 9600-115200 baud
- Data forwarding latency <20ms
- Auto-detection of available serial ports
- Handle serial disconnections gracefully

**Rollback Plan**: If deployment requires remote-only browser access, document requirement for Serial-to-TCP converter hardware or provide Web Serial API as experimental Chrome-only feature

---

### Decision 9: Deployment & Containerization
**ID**: `deployment-containerization-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟡 Medium

**Context**: Web-based application with React frontend and FastAPI backend. Need deployment strategy for development, testing, and production environments.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Docker Compose (Frontend + Backend)** ✅ | 1 week | Low | easy local development, consistent environments, simple orchestration, portable deployment, industry standard | requires Docker installed, slight overhead, networking complexity for serial ports |
| **Standalone Python + React Build** | 1 week | Low | no container overhead, simple deployment, direct serial port access, smaller footprint | environment inconsistencies, manual dependency management, harder to reproduce issues |
| **Kubernetes Deployment** | 3-4 weeks | Medium | production-grade orchestration, scaling capabilities, health checks, service mesh | overkill for single-user tool, complex setup, steep learning curve, unnecessary for this scale |
| **Single FastAPI App (Serve React Static)** | 1 week | Low | single deployment artifact, FastAPI serves built React app, simple architecture, one process to manage | rebuild frontend on backend changes, mixed concerns, harder to develop independently |

**Decision**: ✅ **Docker Compose (Frontend + Backend)**

**Rationale**: Best balance of development convenience and deployment consistency. Frontend (Node dev server) + Backend (FastAPI) as separate services during dev. Production uses nginx for frontend + FastAPI backend. Easy to share dev environments. Standard tool for this architecture.

**Success Criteria**:
- docker-compose up works on fresh clone
- Hot reload for both frontend and backend
- Production builds <500 MB total
- Serial port passthrough working in Docker

**Rollback Plan**: If Docker serial port access is problematic, provide Standalone Python deployment option as alternative with clear setup instructions

---

### Decision 10: Testing Strategy
**ID**: `testing-strategy-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🔴 High

**Context**: Custom IEEE C37.118 parser, real-time WebSocket streaming, 50 Hz visualization. Need comprehensive testing strategy for correctness and performance.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Unit + Integration + E2E Tests** ✅ | 3-4 weeks | Low | comprehensive coverage, catches bugs early, confidence in refactoring, industry best practice | significant time investment, maintenance overhead, can slow development initially |
| **Unit Tests Only (Backend Parser)** | 2 weeks | Medium | fast to write, focuses on critical parser logic, good ROI for parser validation | no integration testing, misses system-level bugs, no frontend testing |
| **Manual Testing Only** | 1 week | High | fastest initial development, flexible exploratory testing | regression bugs, hard to verify performance, not repeatable, poor long-term quality |
| **Contract Testing + Performance Tests** | 2-3 weeks | Medium | validates protocol compliance, ensures performance targets, focused on critical paths | gaps in coverage, requires test fixtures, not comprehensive |

**Decision**: ✅ **Unit + Integration + E2E Tests**

**Rationale**: Custom parser requires extensive unit tests (IEEE spec compliance). Integration tests validate WebSocket + parser pipeline. E2E tests (Playwright) verify 50 Hz rendering. Performance tests ensure <50ms latency. Accept upfront investment for long-term quality and confidence.

**Success Criteria**:
- >80% code coverage on parser
- Integration tests for all WebSocket flows
- E2E tests for critical user paths
- Performance tests verify 50 Hz sustained
- CI/CD pipeline runs all tests

**Rollback Plan**: If timeline pressure is critical, prioritize Unit Tests for parser + manual E2E testing, add Integration/E2E tests in Phase 7

---

### Decision 11: Error Logging & Monitoring
**ID**: `error-logging-monitoring-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟡 Medium

**Context**: Real-time system handling network protocols, parsing binary data, WebSocket communication. Need robust error handling and logging for debugging production issues.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Structured Logging (Python logging + Frontend console)** ✅ | 1 week | Low | built-in Python logging, structured JSON logs, log levels (DEBUG/INFO/ERROR), easy to implement, searchable logs | local only, no centralized aggregation, manual log analysis |
| **Centralized Logging (ELK Stack / Loki)** | 2-3 weeks | Medium | centralized log aggregation, powerful search/analysis, dashboards, production-grade | infrastructure overhead, overkill for single-user tool, complex setup, additional services |
| **Application Performance Monitoring (Sentry/DataDog)** | 1-2 weeks | Low | automatic error tracking, performance monitoring, real user monitoring, alerts, source maps | external dependency, cost for hosted services, data privacy concerns, may be overkill |
| **Simple File Logging + Manual Review** | 3 days | Medium | very simple, no dependencies, local file logs, works offline | hard to search, no real-time monitoring, manual correlation, basic error tracking |

**Decision**: ✅ **Structured Logging (Python logging + Frontend console)**

**Rationale**: Right balance for development and initial deployment. Python logging module with JSON formatter for structured logs. Frontend uses browser console with log levels. Messages tab in UI shows protocol events. File rotation for production. No external dependencies. Can upgrade to APM later if needed.

**Success Criteria**:
- All errors logged with context
- DEBUG logs help troubleshoot parser issues
- Frontend logs WebSocket events
- Messages tab shows last 1000 protocol events
- Log rotation prevents disk fill

**Rollback Plan**: If production debugging is difficult, add Sentry (free tier) for error tracking and performance monitoring

---

### Decision 12: Configuration Management
**ID**: `configuration-management-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟢 Low

**Context**: Application needs to store connection profiles, PMU configurations, UI preferences, and application settings. Must persist across sessions.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **JSON Files (Local Filesystem)** ✅ | 3-5 days | Low | simple implementation, human-readable, easy to edit manually, version control friendly, no database needed | no concurrent access control, manual file management, no validation |
| **SQLite Database** | 1-2 weeks | Low | structured storage, ACID transactions, query capabilities, schema validation, single file | overkill for simple config, requires ORM or raw SQL, migration complexity |
| **Browser LocalStorage + Backend JSON** | 1 week | Low | UI preferences in browser, PMU configs on backend, separation of concerns, fast access | two storage locations, sync complexity, LocalStorage 5-10 MB limit |
| **YAML Files (Local Filesystem)** | 3-5 days | Low | human-readable, comments supported, cleaner than JSON, easy to edit | parsing overhead, less common in Python ecosystem, indentation sensitivity |

**Decision**: ✅ **JSON Files (Local Filesystem)**

**Rationale**: Simple and sufficient. Store PMU configurations from CFG-2 frames as JSON. Application settings (connection profiles, UI preferences) in separate JSON. FastAPI serves config files. Frontend reads via REST API. Easy to backup, version control, and manually edit. Pydantic for validation.

**Success Criteria**:
- PMU config saved on first CFG-2 reception
- Connection profiles persist across restarts
- UI preferences (panel collapsed state, graph settings) saved
- Config files in user home directory or app data folder

**Rollback Plan**: If file management becomes complex or requires multi-user, migrate to SQLite with Alembic migrations

---

### Decision 13: CSS Styling Approach
**ID**: `css-styling-approach-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟢 Low

**Context**: React frontend needs styling matching mockups (5-panel layout, specific colors, typography, buttons). Need maintainable CSS approach.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Tailwind CSS** ✅ | 1 week | Low | utility-first rapid development, small production bundle, no CSS conflicts, design system built-in, popular ecosystem | verbose className strings, learning curve, requires build step |
| **CSS Modules** | 1 week | Low | scoped styles, familiar CSS syntax, no naming conflicts, works with any preprocessor | more files to manage, manual design system, repetitive code |
| **Styled Components (CSS-in-JS)** | 1-2 weeks | Low | dynamic styling, component-scoped, TypeScript support, props-based styling | runtime overhead, larger bundle, can slow 50 Hz rendering, more complexity |
| **Plain CSS with BEM** | 1-2 weeks | Low | no dependencies, familiar, lightweight, fast rendering | naming discipline required, global namespace, harder to maintain at scale |

**Decision**: ✅ **Tailwind CSS**

**Rationale**: Rapid development with utility classes. Mockups specify exact colors, spacing, typography - Tailwind config perfectly matches. PurgeCSS removes unused styles for small bundle. No runtime overhead (important for 50 Hz). Design consistency enforced by limited utility classes.

**Success Criteria**:
- Match mockup visual design exactly
- Production CSS bundle <50 KB
- No CSS-related performance issues
- Responsive layout works on 1100px+ screens

**Rollback Plan**: If Tailwind className verbosity becomes problematic, extract common patterns into custom components with CSS Modules

---

### Decision 14: Development Environment
**ID**: `development-environment-2025-01` | **Date**: 2025-01-15 | **Urgency**: 🟢 Low

**Context**: Team needs consistent development environment for React + FastAPI + Docker. Need to standardize tools, linters, formatters.

**Options Considered**:

| Option | Effort | Risk | Pros | Cons |
|--------|--------|------|------|------|
| **Full Tooling Suite (ESLint, Prettier, Black, MyPy, Pre-commit)** ✅ | 1 week | Low | code quality consistency, catches bugs early, auto-formatting, enforced standards, better collaboration | initial setup time, CI/CD integration needed, can slow commits with pre-commit hooks |
| **Minimal Tooling (Prettier + Black only)** | 2 days | Medium | fast setup, handles formatting, minimal friction | no linting, misses type errors, inconsistent code quality |
| **IDE-based (No Shared Config)** | 1 day | High | zero setup, developer freedom, fast start | inconsistent formatting, no enforced standards, merge conflicts, poor collaboration |
| **Monorepo Tooling (Nx/Turborepo)** | 2 weeks | Medium | shared tooling, incremental builds, task orchestration, caching | overkill for 2-component project, learning curve, complex setup |

**Decision**: ✅ **Full Tooling Suite (ESLint, Prettier, Black, MyPy, Pre-commit)**

**Rationale**: Enforce code quality from day one. ESLint + Prettier for TypeScript/React. Black + isort + MyPy for Python. Pre-commit hooks run formatters. VSCode settings.json shared in repo. GitHub Actions CI runs linting. Small upfront investment prevents technical debt.

**Success Criteria**:
- All code auto-formatted on save
- Type errors caught before commit
- CI fails on linting errors
- Consistent code style across team

**Rollback Plan**: If pre-commit hooks slow development, make them optional and enforce only in CI

---

## Project Timeline

**Total Estimated Duration**: 16-22 weeks

### Phase Breakdown
1. **Core Infrastructure** (4-6 weeks): Parser, networking, GUI framework
2. **Connection Management** (2-3 weeks): Panel 1 & 2 UI, commands
3. **Visualization** (3-4 weeks): Panel 4 graphs, 50 Hz rendering
4. **Status & Diagnostics** (2-3 weeks): Panel 3 STAT display
5. **Frame Inspector** (2 weeks): Panel 5 hex/binary display
6. **Status Bar & Polish** (1-2 weeks): Performance metrics, UI refinement
7. **Testing & Optimization** (3-4 weeks): Comprehensive testing, bug fixes
8. **Multi-Protocol Support** (Optional, 4-6 weeks): Serial, file replay, additional protocols

## Key Performance Targets

- **Latency**: <50ms end-to-end (data reception to visualization)
- **Frame Rate**: Smooth 50 Hz rendering without drops
- **Memory Usage**: <500 MB total (including browser)
- **WebSocket Latency**: <30ms
- **Parser Throughput**: 100+ frames/second
- **Graph Memory**: <100 MB for all chart buffers
- **UI Responsiveness**: Button clicks <100ms

## Risk Mitigation

### High-Risk Decisions
1. **Custom Parser** (Decision #5): Rollback to synchrophasor library if bugs/delays
2. **Web-based 50 Hz** (Decision #1): Rollback to PyQt if performance fails
3. **uPlot** (Decision #3): Rollback to custom Canvas if features lacking

### Medium-Risk Decisions
- Serial port Docker passthrough (Decision #9)
- GC pauses with circular buffer (Decision #7)
- Python parser performance (Decision #2)

## Next Steps

1. Set up development environment (Decision #13)
2. Initialize project structure (React + FastAPI)
3. Configure Docker Compose (Decision #9)
4. Begin Phase 1: Core Infrastructure
   - IEEE C37.118 parser skeleton
   - FastAPI WebSocket endpoint
   - React + uPlot basic integration

## Document Maintenance

- **Last Updated**: 2025-01-15
- **Review Frequency**: After each phase completion
- **Owner**: Project Lead
- **Status**: Active Development

---

*This is a living document. Decisions may be revised based on implementation experience and new requirements.*
