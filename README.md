# workflow-orchestrator

This system is a comprehensive platform designed for managing complex workflow execution, internal data registry, robust API interaction testing, and dynamic configuration management for intricate platform operations.

## Description

`workflow-orchestrator` serves as the central backbone for handling, tracking, and managing sophisticated system workflows. It provides features for complete workflow execution history, internal data persistence (via PostgreSQL repositories), safe API interaction, customizable operational settings, and core system controls. The orchestrator abstracts complex asynchronous operations into manageable, orchestrated flows, enabling reliable and auditable platform management.

## Features

*   **Workflow Execution History:** Detailed tracking and auditing of all initiated workflow runs.
*   **Internal Data Registry:** Centralized system for storing and managing critical internal application data.
*   **API Interaction Testing:** Framework built for forging, logging, and testing interactions with diverse APIs.
*   **Dynamic Configuration:** Ability to manage and adapt workflow behaviors through dynamic settings.
*   **Secure API Client:** Dedicated mechanisms for interacting with external services securely.
*   **System Observability:** Core modules facilitating runtime context tracking and background summarization.
*   **Robust Configuration:** Administration interfaces allow dynamic setup of system parameters.

## Setup Instructions

This project is built using TypeScript and incorporates components for both backend operational logic and frontend UI integration.

### Prerequisites

*   Node.js (LTS version recommended)
*   npm or yarn
*   A running database environment (e.g., PostgreSQL setup is referenced by the persistence files).

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/benman1928/workflow-orchestrator.git
    cd workflow-orchestrator
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Environment Setup:** Review the configuration files (`playwright_config.ts`) and environment variables to ensure your platform services (e.g., database connections, API keys) are properly configured before running workflows.

## Architecture Focus

The system is organized around several key functional layers:

*   **Core System (`src/core/`):** Contains the heart of the orchestration logic, including data definitions (`context_types.ts`), singleton registries (`singleton_registry.ts`), workflow state management (`workflow_execution_history.ts`), runtime compatibility checks, and controlled tooling (`governed_tool.ts`).
*   **API Layer (`src/api/`):** Manages all external and internal API interactions, supporting secure clients, swarm API services, and targeted search functions (e.g., `fda_search`, `swarm_api`, `api_forge`).
*   **Data Persistence (`src/db/`):** Structures how runtime metrics and sequence statistics are stored in relation to the workflow execution history.
*   **Testing Framework (`tests/`):** Comprehensive suite ensuring the stability and correctness of all API endpoints, data handling, and runtime logic.

## Usage

The `workflow-orchestrator` is initiated by defining and triggering workflows managed by the `workflow_execution_history` and driven by the state maintained in the core services.

Engineers interact with the system primarily through managed API pathways to initiate, monitor, and inject configurations into complex multi-step workflows. Configuration and administrative controls are accessible via dedicated pages (`admin_settings_page.tsx`).