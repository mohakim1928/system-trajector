# system-trajector

A comprehensive framework for managing the state, execution flow, and lifecycle of virtual system components through rigorous protocol testing and resource tracking.

`system-trajector` is a system designed to provide robust control and tracking over complex virtual system operations. It acts as a central state management engine, linking protocol testing, execution flow, dependency management, and detailed resource monitoring. The framework enables precise management of component lifecycles, tracking execution goals, and handling interactions via defined protocols and resource queues.

## Features

*   **Virtual System State Tracking:** Centralized framework for tracking the workspace state and lifecycle events of virtual components via `workspace_state_tracker` and `vm_lifecycle_checklist`.
*   **Execution Flow Management:** Orchestrates the execution bridge, managing the sequence and goal dependencies for complex system tasks via `thread_goal`.
*   **Protocol Rigor:** Implements tracking and verification using defined `protocol_pattern` checking and signal mapping (`trap_signal_numbers`) for reliable component interaction.
*   **Resource and Dependency Management:** Manages component dependencies, resource allocation, and cleanup procedures through the dependency manager and dedicated cleanup queues.
*   **API Exposure:** Provides defined interfaces for external interaction, including HTTP handlers for querying, goal setting, and external dialing.
*   **Observability and Debugging:** Includes internal tooling for diagnosing operations, such as a debug console handler and a dashboard for metrics and gauge widgets.
*   **State Persistence:** Allows for state tracking persistence and snapshot handling of system states.

## Setup

`system-trajector` is a foundational system framework often implemented in a language like Rust, emphasizing performance and safe concurrency.

### Prerequisites

*   Rust toolchain
*   Appropriate build system (e.g., Cargo)

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/mohakim1928/system-trajector.git
    cd system-trajector
    ```

2.  Compile the project using Cargo:
    ```bash
    cargo build
    ```

3.  Run the compiled executable or tests:
    ```bash
    cargo run
    cargo test
    ```

## Core Components Overview

The system is logically segmented into core modules:

### Core Management
*   **Execution Bridge (`execution_bridge`):** The central mechanism for initiating and managing the execution flow of virtual components.
*   **State Tracking (`workspace_state_tracker`):** Maintains the detailed state and progress of all virtual system components.
*   **Dependency Manager (`dependency_manager`):** Handles the resolution and management of dependencies required for execution.
*   **Authentication and Errors:** Dedicated modules for handling authentication protocols and structured error reporting (`auth_errors`).

### API and Protocol
*   **HTTP Handlers (`http_handler`, `query_handler`, `dialer`):** Exposed methods for external communication and protocol-based interaction.
*   **Protocol Mapping (`protocol_pattern`, `trap_signal_numbers`):** Tools for defining and tracking expected message sequences and signals within the system.

### Persistence and I/O
*   **Database Handling:** Mechanisms for managing historical snapshots and enforcing cleanup queues for resource state persistence (`snapshot_handle`, `l2_cleanup_queue`).
*   **I/O Utilities (`disk_io`, `gauge_widget`):** Utilities for monitoring disk resource usage and visualizing system metrics in real-time.

## Getting Started

For detailed configuration of system interactions and protocols, consult the configuration files:

*   `launch_settings.json`: Defines launch parameters and initial settings.
*   `auction_schema.json`: Describes the structure for transaction and result schemas.
*   `spec_repository_port.json`: Specifies networking ports related to repository execution.

To understand the full interaction flow, refer to the source code structure defined in the `src/` directory.