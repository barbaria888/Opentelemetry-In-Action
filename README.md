# Hands-on-Lab: Automated Instrumentation with OpenTelemetry

This repository contains the code and instructions for the hands-on lab on automated instrumentation using OpenTelemetry with a Flask application.

## Learning Objectives

- Create a Python virtual environment.
- Instrument a Python Flask application automatically using OpenTelemetry libraries.
- View and understand automatically generated trace logs, spans, and attributes.

---

## Getting Started & Setup

Follow the steps below to run this application locally and observe OpenTelemetry traces.

### 1. Create a Python Virtual Environment

A virtual environment keeps the project dependencies isolated.

```bash
# Install virtualenv package (if not already installed)
pip install virtualenv

# Create the virtual environment named 'telemetryenv'
virtualenv telemetryenv

# Activate the virtual environment
# On macOS/Linux:
source telemetryenv/bin/activate
# On Windows (Command Prompt):
telemetryenv\Scripts\activate.bat
# On Windows (PowerShell):
.\telemetryenv\Scripts\Activate.ps1
```

### 2. Install Project Dependencies

Install Flask and OpenTelemetry packages:

```bash
pip install -r requirements.txt
```

Ensure the OpenTelemetry auto-instrumentation distro is configured:

```bash
opentelemetry-bootstrap -a install
```

### 3. Run the Instrumented Flask Application

Start the Flask application using the `opentelemetry-instrument` wrapper, specifying that traces should be exported directly to the console:

```bash
opentelemetry-instrument --traces_exporter console flask run
```

*Note: By default, the Flask server starts on `http://127.0.0.1:5000/`.*

### 4. Send Requests to the Application

Open a new terminal session (or split terminal) and send a GET request using `curl` or open the URL in your web browser:

```bash
curl -X GET "http://localhost:5000/roll?sides=6&rolls=3"
```

### 5. Observe Tracing Output

<img src="https://github.com/barbaria888/Opentelemetry-In-Action/blob/main/otel-collector-works.png" >

Go back to the terminal running the Flask application. You will see JSON telemetry output printed directly to your console, including details such as:
- **Trace ID** and **Span ID**
- **Attributes**: HTTP method, target endpoint, status code, user agent, etc.
- **Events**: Custom logs representing each dice roll outcome.
