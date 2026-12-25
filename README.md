# 🚀 Rocket Multi-Agent AI System

An intelligent multi-agent AI system built using n8n, LangChain and Google Gemini to monitor simulated rocket sensor data, detect abnormalities, analyse potential mission risks and generate satellite deployment review recommendations.

## Project Objective

To demonstrate how Agentic AI and collaborative multi-agent architectures can support rocket mission monitoring, anomaly detection and intelligent decision-making in an educational simulation.

## Key Features

- Automated rocket sensor data ingestion
- Input validation using guardrails
- Rule-based sensor anomaly detection
- Collaborative multi-agent architecture
- AI-powered fault analysis
- Mission condition assessment
- ReAct-based decision-making
- Short-term memory using mission IDs
- Conditional workflow routing
- Calculator tool integration
- Human review notifications through Gmail
- Structured mission report generation

## Technologies Used

- n8n
- Google Gemini
- LangChain
- JavaScript
- JSON
- REST API
- Webhooks
- Gmail
- Hoppscotch

## Multi-Agent AI Architecture

| Agent | Responsibility |
|---|---|
| Sensor Monitoring Agent | Monitors sensor readings and evaluates data quality |
| Fault Detection Agent | Analyses abnormalities and identifies possible fault categories |
| Mission Analysis Agent | Evaluates simulated mission conditions and potential risks |
| ReAct Decision Planner | Uses memory and tools to generate review recommendations |
| Orchestrator Agent | Coordinates agent findings and generates the final mission report |

## Workflow Architecture

The system consists of 21 interconnected nodes, including five specialized AI agents.

1. Rocket sensor data ingestion through Webhook
2. Input validation using guardrails
3. Sensor monitoring and anomaly detection
4. Conditional routing based on abnormalities
5. Fault detection or normal sensor reporting
6. Mission analysis
7. ReAct decision planning
8. Multi-agent report orchestration
9. Human review notification
10. Final mission report generation

## Agentic AI Concepts Implemented

| Concept | Implementation |
|---|---|
| Multi-Agent Collaboration | Specialized AI agents sharing reports |
| Guardrails | JavaScript-based input validation |
| ReAct Architecture | Tool-assisted decision planner |
| Short-Term Memory | Mission-based session memory |
| Tool Selection | Calculator integration |
| Conditional Routing | IF nodes |
| Human Review | Gmail notification |
| Orchestration | n8n workflow and Orchestrator Agent |

## Sensor Parameters

The system processes the following simulated sensor parameters:

- Temperature
- Pressure
- Vibration
- Fuel level
- Altitude

## Testing Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Normal sensor readings | Generate normal sensor report |
| Single sensor abnormality | Trigger fault analysis |
| Multiple sensor abnormalities | Generate mission risk review |
| Invalid sensor data | Reject request using guardrails |
| Repeated mission ID | Use available short-term memory |

## How to Run

1. Download the workflow JSON file from this repository.
2. Import the JSON file into n8n.
3. Configure Google Gemini API credentials.
4. Configure Gmail credentials and recipient email.
5. Open the Webhook node and copy the test URL.
6. Send simulated sensor data using Hoppscotch.
7. Observe agent execution and the generated mission report.

## Expected Outcome

The system demonstrates how specialized AI agents can collaborate to identify simulated sensor abnormalities, evaluate potential risks and generate actionable human review recommendations.

## Screenshots

![Complete Workflow](screenshots/workflow1.png)

![Sensor Monitoring Agent](screenshots/Sensor-monitoring-agent.png)

![Fault Detection Agent](screenshots/Fault-detection-agent.png)

![Mission Analysis Agent](screenshots/Mission-analysis-agent.png)

![ReAct Decision Planner](screenshots/Decision-planner.png)

## Future Enhancements

- Native LangGraph integration
- Continuous simulated telemetry monitoring
- Interactive mission control dashboard
- Historical sensor data analysis
- Human approval workflow
- Persistent mission memory

## Disclaimer

This project is an educational AI simulation. Sensor thresholds are fictional and are not intended for real-world aerospace operations. The system does not control rockets or authorize satellite separation.

## Author

**Darshan R**

Artificial Intelligence and Machine Learning Student

Interested in Agentic AI, Multi-Agent Systems, AI Automation and Intelligent Workflow Development.
