# MultiAgent-TripMateAI

A multi-agent travel planner that turns a plain-language trip request into a reviewed, day-by-day travel plan.

A supervisor agent checks the request, extracts the trip constraints, and activates only the specialist agents that are needed. The specialists gather flight, hotel, weather, and budget information, using Model Context Protocol (MCP) servers for external data. The workflow then pauses so that you can approve the draft itinerary or ask for changes before the final plan is written.

Built with LangGraph, LangChain, MCP, FastAPI, Groq, and PostgreSQL.

## Table of Contents

- [Features](#features)
- [How the Project Was Built](#how-the-project-was-built)
- [Architecture](#architecture)
- [Agents](#agents)
- [MCP Servers](#mcp-servers)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Running with Docker](#running-with-docker)
- [API Reference](#api-reference)
- [Error Handling](#error-handling)
- [Current Limitations](#current-limitations)

## Features

- **Supervisor routing:** selects only the specialist agents a request needs, instead of running every agent every time.
- **Input guardrail:** blocks requests that are unrelated to travel, harmful, or illegal before any specialist agent runs.
- **Human-in-the-loop review:** pauses after the draft itinerary and resumes when the user approves it or sends feedback.
- **MCP tool integration:** connects to Tavily, AviationStack, and a custom OpenWeather server through one MCP client.
- **Persistent state:** stores each run in PostgreSQL by thread ID, so a paused plan can be resumed in a later request.
- **Structured prompting:** uses role-specific prompts and strict JSON output for the guardrail and supervisor decisions.
- **Web interface:** shows the supervisor's reasoning, selected agents, guardrail status, and draft, with copy and PDF export.

## How the Project Was Built

The project was developed in three parts. Each part extends the previous one.

| Part | Focus | What was added |
| --- | --- | --- |
| Part 1 | Multi-agent workflow | Sequential LangGraph workflow with flight, hotel, itinerary, and final response agents, direct API tools, and PostgreSQL checkpoints |
| Part 2 | MCP integration | Tools moved to MCP servers, a custom weather MCP server, and a weather agent |
| Part 3 | Control and safety | Supervisor agent, input guardrail, budget agent, dynamic routing, and human-in-the-loop approval |

Parts 1 and 2 are in the [TripMate-AI](https://github.com/kaustubh309/TripMate-AI) repository. This repository contains Part 3, the complete version.

## Architecture

```mermaid
flowchart TD
    U[User request] --> S[Supervisor agent and input guardrail]
    S -->|Blocked| B[Guardrail response]
    S -->|Allowed| R{Selected specialists, in order}
    R -.-> F[Flight agent]
    R -.-> H[Hotel agent]
    R -.-> W[Weather agent]
    R -.-> G[Budget agent]
    F --> I[Itinerary agent]
    H --> I
    W --> I
    G --> I
    I --> P[Human approval: workflow pauses]
    P -->|Approved or feedback sent| N[Final response agent]
    N --> E[Final travel plan]
    B --> X[End]
```

The selected specialists run one after another in a fixed order: flight, hotel, weather, budget, itinerary. Agents that were not selected are skipped. The itinerary agent always runs for an allowed request.

### Request flow

1. The user submits a request through the web interface or the API.
2. The input guardrail decides whether it is a valid travel request.
3. The supervisor extracts the destination, origin, duration, budget, travel style, and preferences, then selects the agents.
4. The selected agents run and write their results to a shared LangGraph state.
5. The itinerary agent combines the results into a draft.
6. The workflow pauses with a LangGraph interrupt, and its state is saved in PostgreSQL.
7. The user approves the draft or sends revision feedback.
8. The final response agent produces the finished plan.

## Agents

| Agent | Responsibility | Data source |
| --- | --- | --- |
| Supervisor | Applies the guardrail, extracts constraints, and selects agents | LLM |
| Flight | Suggests airports, airlines, flight duration, and estimated fares | AviationStack MCP and LLM |
| Hotel | Finds accommodation options | Tavily MCP |
| Weather | Retrieves current conditions and a short-term forecast | Custom weather MCP and LLM |
| Budget | Estimates costs, risks, savings, and overall feasibility | LLM and earlier agent results |
| Itinerary | Creates the draft day-by-day plan | LLM and earlier agent results |
| Final response | Polishes the approved draft or applies the user's feedback | LLM |

## MCP Servers

| Server | Transport | Tools used |
| --- | --- | --- |
| Tavily | Streamable HTTP | `tavily_search` |
| AviationStack | stdio, started with `uvx` | `list_airports`, `list_airlines` |
| Weather (custom) | stdio, `custom_weather_mcp_server.py` | `get_current_weather`, `get_forecast` |

Each server is loaded only when one of its tools is needed, so a failure in one server does not affect requests to another.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Agent orchestration | LangGraph, LangChain |
| Language models | GPT-OSS 20B and Llama 3.3 70B, hosted on Groq |
| Tool integration | Model Context Protocol, FastMCP, langchain-mcp-adapters |
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| Persistence | PostgreSQL, LangGraph PostgresSaver, psycopg |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| External data | Tavily, AviationStack, OpenWeather |
| Containerisation | Docker |

## Project Structure

```text
MultiAgent-TripMateAI/
|-- app.py                         FastAPI application and routes
|-- backend.py                     LangGraph state, agents, routing, and checkpointer
|-- mcp_client.py                  MCP client for the three servers
|-- custom_weather_mcp_server.py   Custom OpenWeather MCP server
|-- demo.excalidraw                Architecture diagram source
|-- requirements.txt               Python dependencies
|-- Dockerfile                     Container definition
|-- static/
|   |-- script.js                  Frontend logic
|   `-- style.css                  Styles
`-- templates/
    `-- index.html                 Main page
```

To view the architecture diagram, open `demo.excalidraw` at [excalidraw.com](https://excalidraw.com).

## Getting Started

### Prerequisites

- Python 3.11
- [uv](https://docs.astral.sh/uv/), which provides the `uvx` command used by the AviationStack MCP server
- A PostgreSQL database
- API keys for [Groq](https://console.groq.com), [Tavily](https://tavily.com), [AviationStack](https://aviationstack.com), and [OpenWeather](https://openweathermap.org/api)

### 1. Clone the repository

```bash
git clone https://github.com/kaustubh309/MultiAgent-TripMateAI.git
cd MultiAgent-TripMateAI
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

Activate it on macOS or Linux:

```bash
source venv/bin/activate
```

### 3. Install the dependencies

```bash
pip install -r requirements.txt
pip install uv
```

### 4. Configure the environment

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATION_STACK_API_KEY=your_aviationstack_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
DATABASE_URL=postgresql://user:password@host:5432/database
```

`sslmode=require` is added to `DATABASE_URL` when no SSL mode is given. For a local PostgreSQL server without SSL, add `?sslmode=disable` to the end of the URL.

To trace agent runs with LangSmith, also add:

```env
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_PROJECT=tripmate-ai
```

Never commit the `.env` file.

### 5. Start the application

```bash
uvicorn app:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). Interactive API documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

The checkpoint tables are created in PostgreSQL the first time the application starts.

### Example requests

- Plan a complete 7-day Japan trip from Pune under 2 lakhs.
- Plan a 5-day Dubai trip from Pune with flights, hotels, and sightseeing.
- What should I pack for Manali this week?

If no starting location is given, the planner uses Pune.

## Running with Docker

Before building, add `.env` to `.dockerignore` so that your API keys are not copied into the image, and add `uv` to `requirements.txt` so that the flight agent can start the AviationStack MCP server inside the container.

```bash
docker build -t tripmate-ai .
docker run --env-file .env -p 8000:8000 tripmate-ai
```

Open [http://localhost:8000](http://localhost:8000).

## API Reference

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/` | Web interface |
| POST | `/api/travel` | Starts a plan and returns a draft for review |
| POST | `/api/travel/approve` | Approves the draft or sends revision feedback |
| GET | `/health` | Health check |

### Start a plan

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message": "Plan a 5-day Dubai trip from Pune"}'
```

Shortened response:

```json
{
  "success": true,
  "thread_id": "user_3f2a...",
  "requires_approval": true,
  "selected_agents": ["flight_agent", "hotel_agent", "itinerary_agent"],
  "guardrail_allowed": true,
  "itinerary": "..."
}
```

### Approve the draft

```bash
curl -X POST http://127.0.0.1:8000/api/travel/approve \
  -H "Content-Type: application/json" \
  -d '{"thread_id": "user_3f2a...", "approved": true}'
```

### Request changes

```bash
curl -X POST http://127.0.0.1:8000/api/travel/approve \
  -H "Content-Type: application/json" \
  -d '{"thread_id": "user_3f2a...", "approved": false, "feedback": "Reduce the hotel cost and add one free day"}'
```

Feedback is required when `approved` is `false`.

## Error Handling

- If the supervisor's output cannot be parsed, all specialist agents run as a fallback.
- If hotel or weather data cannot be retrieved, the agent passes on general guidance instead of stopping the run.
- If flight data cannot be retrieved, the plan continues and the flight section is marked as unavailable.
- Empty messages and rejections without feedback return HTTP 400.

## Current Limitations

- Flight fares are model estimates. The application does not provide live ticket prices or make bookings.
- The forecast covers only the next five three-hour intervals, about 15 hours.
- The guardrail checks input only, and it allows the request if the guardrail check itself fails.
- Each plan supports one review step. Feedback is applied directly to the final plan.
- Specialist agents run sequentially, not in parallel.

Check prices, visa rules, and weather with official sources before you travel.
