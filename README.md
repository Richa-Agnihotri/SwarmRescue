# SwarmRescue

### Drone-Assisted Search and Rescue Simulation

**Navigate the Unknown. Detect the Unseen. Coordinate the Rescue.**



![SwarmRescue Banner](docs/swarmrescue-banner.png)

[![Search and Rescue](https://img.shields.io/badge/Project-Search%20%26%20Rescue-0D6EFD?style=for-the-badge)](https://github.com/Richa-Agnihotri/SwarmRescue)

[![Domain](https://img.shields.io/badge/Domain-Robotics%20%7C%20AI%20%7C%20ML-6A5ACD?style=for-the-badge)](https://github.com/Richa-Agnihotri/SwarmRescue)



SwarmRescue is a drone-assisted search and rescue project designed to support exploration, telemetry collection, and mission monitoring in challenging and GNSS-denied environments.

The project aims to combine drone-based environmental exploration, spatial data processing, AI-powered detection, and real-time mission coordination to assist rescue teams in locating survivors and identifying potential hazards.

The current implementation establishes the core backend communication pipeline, simulated drone telemetry, data validation, database storage, and real-time data broadcasting. Advanced AI, spatial processing, and interactive mission-control capabilities form part of the future development roadmap.

---

## Problem Statement

Search and rescue operations in hazardous or GPS-denied environments can be challenging because of:

- Limited visibility and accessibility in disaster-affected areas.
- Difficulty tracking the movement and location of exploration units.
- Delays in identifying survivors and potential hazards.
- Lack of a unified system for collecting and monitoring mission data.
- Challenges in coordinating information from multiple exploration units.

## Proposed Solution

SwarmRescue aims to provide a coordinated drone-assisted rescue framework that can:

- Collect spatial telemetry from drone units.
- Maintain historical movement and position records.
- Support survivor and fire detection information.
- Share incoming telemetry with connected mission-monitoring clients.
- Process spatial information to support coordinated rescue operations.

## Key Features

### Implemented Features

| Feature                  | Description                                                            |
| ------------------------ | ---------------------------------------------------------------------- |
| FastAPI Gateway          | Receives drone telemetry through REST APIs.                            |
| Simulated Drone Client   | Generates simulated drone movement and sends telemetry to the backend. |
| 3D Coordinate Validation | Validates incoming X, Y, Z coordinate values.                          |
| SQLite Database          | Stores drone telemetry and detection information.                      |
| Telemetry History API    | Retrieves historical records, with optional drone-based filtering.     |
| WebSocket Communication  | Broadcasts newly received telemetry to connected clients.              |
| Database Error Handling  | Uses transaction commits and rollbacks to handle database operations.  |
| Logging                  | Records backend activity and database operations.                      |
| Test Client              | Sends sample telemetry payloads to verify backend communication.       |

### Future Implementation

- Edge AI-based human and fire detection.
- Spatial graph generation and graph-merging algorithms.
- Interactive 3D mission-control dashboard.
- Real-time visualization of drone positions and movement.
- Intelligent path planning and obstacle avoidance.
- Multi-drone coordination.
- Physical drone integration.
- Advanced indoor navigation for GNSS-denied environments.

---

## System Architecture

### Current Implementation Architecture

The current system uses a simulated drone client connected to a FastAPI gateway.

```mermaid
flowchart TD
    A["Simulated Drone Client"] -->|"HTTP POST"| B["FastAPI Gateway"]
    B --> C["Pydantic Validation"]
    C --> D["Coordinate Validation"]
    D --> E["SQLite Database"]
    E --> F["Telemetry Storage"]
    F --> G["WebSocket Manager"]
    G --> H["Connected Clients"]
    E --> I["Telemetry History API"]
    I --> H
```

### Planned Overall Architecture

The broader project vision extends the current backend pipeline with intelligent detection, spatial processing, and mission visualization.

```mermaid
flowchart TD
    A["Drone Units"] --> B["Sensor and Camera Data"]
    B --> C["Edge AI Detection"]
    B --> D["Navigation and Spatial Data"]
    C --> E["Communication Gateway"]
    D --> E
    E --> F["Telemetry and Data Management"]
    F --> G["Spatial Graph Processing"]
    G --> H["Mission Control Dashboard"]
    H --> I["Rescue Team"]
```

---

## Working Methodology

### Phase 1: Drone Telemetry Simulation — Implemented

- A simulated drone client generates random spatial coordinates.
- Each telemetry record contains a drone ID, timestamp, 3D coordinates, and detection flags.
- The client sends the generated data to the backend using HTTP POST requests.

### Phase 2: Backend Data Ingestion — Implemented

- The FastAPI gateway receives incoming telemetry.
- Pydantic validates the request structure.
- Additional validation checks ensure that the coordinate array contains exactly three numerical values.
- Invalid coordinate data is rejected.

### Phase 3: Database Storage — Implemented

- Validated telemetry is stored in an SQLite database.
- SQLAlchemy manages database operations.
- Each record stores the drone ID, timestamp, coordinates, human detection flag, and fire detection flag.
- Transaction handling supports commit and rollback operations.

### Phase 4: Real-Time Communication — Implemented

- The backend provides a WebSocket endpoint for connected clients.
- After a successful database commit, newly received telemetry is broadcast to active WebSocket connections.
- A historical API allows clients to retrieve previously stored telemetry.

### Phase 5: Intelligent Detection and Spatial Processing — Future Implementation

- Integrate AI models for human and fire detection.
- Process spatial information to construct and merge exploration graphs.
- Improve coordination between multiple drone units.
- Support intelligent interpretation of detected objects and environmental information.

### Phase 6: Interactive Mission Control — Future Implementation

- Develop an interactive 3D dashboard.
- Display drone positions and movement.
- Visualize detected survivors and hazards.
- Provide real-time mission monitoring and coordination tools.

---

## Technology Stack

The following technologies are used in the current implementation.


<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy"/>
  <img src="https://img.shields.io/badge/Requests-2CA5E0?style=for-the-badge&logo=python&logoColor=white" alt="Requests"/>
  <img src="https://img.shields.io/badge/WebSocket-Real--Time-4353FF?style=for-the-badge" alt="WebSocket"/>
</p>


| Technology | Purpose                                            |
| ---------- | -------------------------------------------------- |
| Python     | Backend and simulation development                 |
| FastAPI    | REST API and WebSocket gateway                     |
| Pydantic   | Request data validation                            |
| SQLAlchemy | Database operations and ORM                        |
| SQLite     | Telemetry data storage                             |
| Requests   | HTTP communication from the simulated drone client |
| WebSockets | Real-time telemetry broadcasting                   |

---

## API Endpoints

| Method | Endpoint                    | Purpose                                   |
| ------ | --------------------------- | ----------------------------------------- |
| GET    | `/`                         | Backend health check                      |
| POST   | `/api/v1/telemetry`         | Receive and store drone telemetry         |
| GET    | `/api/v1/telemetry/history` | Retrieve historical telemetry             |
| WS     | `/ws/mission-control`       | Connect to the real-time telemetry stream |

### Sample Telemetry Payload

```json
{
  "drone_id": 1,
  "timestamp": 1715163400.0,
  "coords": [4.25, 1.50, 2.30],
  "human_detected": false,
  "fire_detected": false
}
```

**Coordinate format:** `[X, Y, Z]`

**Timestamp format:** Unix epoch timestamp represented as a numerical value.

---

## Project Structure

```text
SwarmRescue/
│
├── analytics/
│   └── graph_processor.py
│
├── central_server/
│   ├── app/
│   │   ├── main.py
│   │   ├── database.py
│   │   ├── models.py
│   │   ├── schemas.py
│   │   └── websocket_manager.py
│   │
│   └── swarm_rescue.db
│
├── drone_client/
│   └── mock_drone.py
│
├── docs/
│   └── swarmrescue-banner.png
│
├── API_SPEC.md
├── INTEGRATION_GUIDE.md
├── test_client.py
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.10 or later.
- pip package manager.

### 1. Clone the Repository

```bash
git clone https://github.com/Richa-Agnihotri/SwarmRescue.git
cd SwarmRescue
```

### 2. Install Dependencies

```bash
pip install fastapi uvicorn sqlalchemy pydantic requests
```

### 3. Start the Backend Server

Navigate to the central server directory:

```bash
cd central_server
```

Start the FastAPI application:

```bash
uvicorn app.main:app --reload
```

The backend will be available at:

`http://127.0.0.1:8000`

API documentation:

`http://127.0.0.1:8000/docs`

### 4. Run the Simulated Drone Client

Open another terminal at the project root and run:

```bash
python drone_client/mock_drone.py
```

The simulated drone will generate and send telemetry records to the running backend.

### 5. Test Telemetry Ingestion

You can also test the API using:

```bash
python test_client.py
```

---

## Implementation Status

| Component                            | Status                |
| ------------------------------------ | --------------------- |
| FastAPI Backend Gateway              | Implemented           |
| Simulated Drone Client               | Implemented           |
| Telemetry Ingestion API              | Implemented           |
| Coordinate Validation                | Implemented           |
| SQLite Database Integration          | Implemented           |
| Telemetry History API                | Implemented           |
| WebSocket Broadcasting               | Implemented           |
| Backend Logging and Error Handling   | Implemented           |
| Human/Fire Detection Data Fields     | Implemented           |
| AI-Based Detection Models            | Future Implementation |
| Spatial Graph Processing and Merging | Future Implementation |
| Interactive 3D Mission Dashboard     | Future Implementation |
| Autonomous Indoor Navigation         | Future Implementation |
| Physical Drone Integration           | Future Implementation |
| Multi-Drone Coordination             | Future Implementation |

---

## Future Scope

The project can be extended through the following developments:

1. **Edge AI Integration:** Deploy intelligent vision models for survivor and fire detection.
2. **Spatial Graph Processing:** Generate and merge spatial maps collected by different drone units.
3. **Advanced Navigation:** Introduce autonomous navigation and obstacle avoidance for indoor environments.
4. **3D Mission Visualization:** Develop an interactive dashboard for monitoring drone movement and detected hazards.
5. **Multi-Drone Coordination:** Enable multiple drones to share spatial information and coordinate exploration.
6. **Physical Deployment:** Integrate the simulation and backend pipeline with real drone hardware.

---

## Project Vision

SwarmRescue aims to evolve into an intelligent, coordinated search and rescue framework that combines autonomous exploration, spatial intelligence, AI-powered detection, and real-time mission monitoring.

By connecting drone-based data collection with telemetry management and future intelligent processing capabilities, the project seeks to support faster, more informed, and better-coordinated rescue operations.
