# HomeSolarSimulator (HSS)

A repository made of two individual projects designed to simulate and visualize a home solar power system with real-time data streaming.

## Projects

### HSSRA (Home Solar Simulator Rest API)

A microservice that simulates a home relying on an inverter connected with multiple power sources:

- **City Power Grid System**: Connection to the main electrical grid
- **Solar Grid**: Home solar panel array for renewable energy generation
- **Battery Storage**: Energy storage system for excess solar power

#### Features

- **Real-time Data Streaming**: Provides live data through Server-Sent Events (SSE) connection
- **System Simulation**: Accurately models the interaction between solar panels, battery storage, inverter, and grid connection
- **Testing Functionality**: 
  - Modify system parameters on the fly
  - Reset to initial state for consistent testing
  - Configurable initial conditions

#### Technology Stack

- Kotlin
- Spring Boot
- Server-Sent Events (SSE) for real-time data streaming
- RESTful API endpoints

### HSSAC (Home Solar Simulator Android Compose)

*(Description to be added)*

## Getting Started

*(Setup instructions to be added)*

## Architecture

The system simulates the energy flow between:
1. Solar panels generating power
2. Battery storing excess energy
3. Home consuming power
4. Grid providing backup power when needed

## License

*(License information to be added)*
