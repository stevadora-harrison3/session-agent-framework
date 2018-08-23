# session-agent-framework

A framework for managing user sessions, handling agent interactions, and rendering stateful user interfaces.

This framework provides the necessary architecture for building complex, stateful applications that involve external agent interactions and detailed session management. It focuses on bridging the gap between backend agent processing, session data storage, and dynamic frontend rendering.

## Features

*   **Session Management:** Robust handling and tracking of user sessions.
*   **Agent Interaction Handling:** Dedicated services for managing communication and interactions with AI agents.
*   **Stateful UI Rendering:** Components designed to render dynamic user interfaces based on the current session and agent state.
*   **Plugin Architecture:** Extensible system for adding custom functionalities and agent plugins.
*   **Data Structuring:** Typed definitions for session data and message offsets.

## Installation

### Prerequisites

Ensure you have Node.js and npm installed on your system.

### Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/session-agent-framework.git
    cd session-agent-framework
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Configure TypeScript:**
    Ensure your TypeScript configuration is set up correctly for project compilation.
    ```bash
    npx tsc --init
    ```

## Usage

The framework is designed to be used by integrating core services with UI components.

### Core Components

*   **Session Transcript Service:** Manages the storage and retrieval of conversation transcripts and session data.
*   **Agent RPC Dispatcher:** Handles the remote procedure calls and communication logic necessary for interacting with external agents (e.g., Gemini).
*   **State Management:** Utilizes hydration logic to manage and persist the state of the session across the application.

### Agent Integration

The framework supports the integration of custom logic via plugins. By defining appropriate interfaces, developers can extend agent capabilities and manage complex agent workflows within the session context.

### Frontend Integration

Components like `share_agent_dialog.tsx` and `signup_page.tsx` demonstrate how the framework facilitates rendering stateful user interfaces that reflect the current agent and session status.

## Development Guide

Detailed instructions on extending the framework and developing custom features can be found in the dedicated development guide.

*   [Plugin Development Guide](./plugin_development_guide)