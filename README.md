# PX4-MCP

![PX4-MCP Logo](assets/px4-mcp.svg)

**Model Context Protocol for PX4 Autopilot**

A powerful integration that enables Large Language Models (LLMs) to control and interact with PX4-powered drones for high-level autonomous missions.

## Overview

PX4-MCP bridges the gap between AI language models and autonomous flight systems by providing a standardized Model Context Protocol (MCP) interface for PX4 autopilot. This allows LLMs to understand drone capabilities, plan missions, and execute complex aerial tasks through natural language commands.

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│                 │    │                 │    │                 │
│      LLM        │◄──►│    PX4-MCP      │◄──►│   PX4 Autopilot │
│   (Claude/GPT)  │    │   Server        │    │                 │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │                 │
                    │   ROS2 Bridge   │
                    │   MAVLink       │
                    │                 │
                    └─────────────────┘
```

## Features

- **Natural Language Mission Planning**: Describe missions in plain English and have them translated to PX4 commands
- **Real-time Telemetry**: Access drone status, position, battery, and sensor data through MCP
- **Safety-First Design**: Built-in safety checks and fail-safes for autonomous operations
- **ROS2 Integration**: Seamless integration with ROS2 ecosystem for advanced robotics workflows
- **MAVLink Communication**: Direct communication with PX4 autopilot using industry-standard MAVLink protocol
- **Mission Execution**: Execute complex multi-waypoint missions with adaptive planning
- **Sensor Data Access**: Real-time access to camera feeds, LIDAR, GPS, and other sensor data

## Supported Operations

### Flight Control

- Takeoff and landing sequences
- Waypoint navigation
- Orbit and loiter patterns
- Return-to-launch (RTL)
- Emergency stop and failsafe activation

### Mission Planning

- Dynamic waypoint generation
- Area mapping and coverage patterns
- Search and rescue operations
- Inspection missions
- Delivery and transport tasks

### Data Collection

- Real-time telemetry streaming
- Sensor data logging
- Image and video capture
- Environmental monitoring

## Prerequisites

- **PX4 Autopilot**: Latest stable release
- **ROS2**: Humble Hawksbill or later
- **Python**: 3.8 or later
- **MAVLink**: Latest version
- **MCP SDK**: Model Context Protocol implementation

## Installation

```bash
# Clone the repository
git clone https://github.com/GrooveWJH/px4-mcp.git
cd px4-mcp

# Install dependencies
pip install -r requirements.txt

# Install ROS2 dependencies
rosdep install --from-paths src --ignore-src -r -y

# Build the project
colcon build

# Source the workspace
source install/setup.bash
```

## Quick Start

### 1. Start PX4 SITL (Software-in-the-Loop)

```bash
cd ~/PX4-Autopilot
make px4_sitl gazebo-classic
```

### 2. Launch the MCP Server

```bash
python src/px4_mcp_server.py --config config/default.yaml
```

### 3. Connect Your LLM Client

```python
from mcp import Client

# Initialize MCP client
client = Client("px4-mcp://localhost:8080")

# Send a mission command
response = client.call("plan_mission", {
    "description": "Take off, fly to GPS coordinate (47.6062, -122.3321), take photos, and return home",
    "altitude": 50,
    "speed": 10
})
```

## Configuration

Create a configuration file `config/drone.yaml`:

```yaml
drone:
  connection: "udp://:14540"
  frame_id: "map"
  safety:
    max_altitude: 100  # meters
    max_distance: 1000  # meters from home
    low_battery_threshold: 20  # percent

ros2:
  namespace: "/px4"
  topics:
    telemetry: "/fmu/out/vehicle_status"
    position: "/fmu/out/vehicle_local_position"

mcp:
  server:
    host: "localhost"
    port: 8080
  tools:
    - flight_control
    - mission_planning
    - data_collection
```

## Safety Considerations

⚠️ **Important Safety Notes**:

- Always test in simulation first (PX4 SITL)
- Ensure proper failsafe configurations
- Monitor battery levels and weather conditions
- Follow local aviation regulations
- Never fly beyond visual line of sight without proper authorization
- Always have manual override capabilities ready

## Example Use Cases

### Autonomous Inspection

```python
mission = {
    "type": "inspection",
    "target": "building_facade",
    "coordinates": [(lat1, lon1), (lat2, lon2)],
    "altitude": 30,
    "camera_settings": {
        "resolution": "4K",
        "overlap": 80
    }
}
```

### Search and Rescue

```python
mission = {
    "type": "search_pattern",
    "area": "polygon_coordinates",
    "pattern": "lawnmower",
    "sensors": ["camera", "thermal"],
    "emergency_frequency": 121.5
}
```

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Run linting
flake8 src/
black src/
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [PX4 Autopilot](https://px4.io/) - The open-source flight control software
- [Model Context Protocol](https://modelcontextprotocol.io/) - Standardized AI-application integration
- [ROS2](https://ros.org/) - Robot Operating System
- [MAVLink](https://mavlink.io/) - Micro Air Vehicle Communication Protocol

## Support

- 📖 [Documentation](docs/)
- 🐛 [Report Issues](https://github.com/GrooveWJH/px4-mcp/issues)
- 💬 [Discussions](https://github.com/GrooveWJH/px4-mcp/discussions)
- 📧 [Contact](mailto:your-email@example.com)

## Roadmap

- [ ]  Advanced computer vision integration
- [ ]  Multi-drone swarm coordination
- [ ]  Integration with cloud-based LLMs
- [ ]  Real-time path planning optimization
- [ ]  Integration with AirMap/UTM systems
- [ ]  Support for additional autopilot systems

---

**Disclaimer**: This software is for research and educational purposes. Users are responsible for compliance with local aviation regulations and safety protocols.
