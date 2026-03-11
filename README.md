# logic-weaver

A comprehensive framework for compiling, testing, and routing complex asynchronous logic across integrated services.

Logic Weaver provides a unified architecture designed to manage the complexity of distributed systems, focusing on robust handling of Promises, asynchronous I/O, service integration, and detailed unit/integration testing methodologies. It serves as the backbone for structuring sophisticated real-time operations, service-to-service communication, and deployment orchestration.

## Features

*   **Asynchronous Logic Handling:** Advanced utilities and logic for managing promise flows, observable data streams, and concurrent operations (`src/core/promise_logic.js`, `src/core/lazy_observable_value.js`).
*   **Service Routing & API Management:** Implements frameworks for routing requests, managing API endpoints, and structuring network interactions (`src/api/router.js`, `src/api/tls_server.js`, `src/request_chart.jsx`).
*   **Modular Service Implementation:** Class-based architecture for organizing core functionality, encapsulating business rules, and defining service objects (`src/core/class.js`, `src/core/class_example.js`, `src/core/class_c.js`).
*   **Network Abstraction:** Components for simulating lower-level system interactions, including network injection and scripting capabilities (`src/network/ublock_injection.js`, `src/network/ublock_origin_lite_script.js`).
*   **Data & State Management:** Utilities for data serialization, report generation, batch processing, and reporting tools (`src/utils/serializer.js`, `src/utils/local_batch_renderer.js`, `src/utils/report_preview_generator.js`).
*   **Extensive Testing Suite:** Comprehensive test suites for operational integrity, error handling, dependency resolution, and visual state verification across all integrated services.

## Setup

To set up and run the Logic Weaver framework, you will require a typical development environment compatible with Node.js, a testing framework, and an understanding of Infrastructure as Code principles used for deployment configuration.

1.  **Prerequisites:**
    *   Node.js (v16+)
    *   npm or Yarn
    *   Terraform (for infrastructure management)

2.  **Installation:**
    Clone the repository:
    ```bash
    git clone https://github.com/joshyzhangy198/logic-weaver.git
    cd logic-weaver
    npm install
    ```

3.  **Infrastructure Setup (Optional):**
    The repository contains Terraform configuration files (`infrastructure.tf` and `terraform_module_documentation`). Setup of the required infrastructure (if deployed to a cloud environment) must be initiated using standard Terraform workflows. Review `terraform_plan` before applying changes.

4.  **Execution:**
    Execute specific command line utilities provided within the structure (e.g., `cli_test.js`) or internal test modules to ensure functional correctness across the core asynchronous and routing layers.

## Structure Overview

The framework is divided into core logic, API layer, service utilities, and extensive testing coverage.

*   `src/`: Contains all business logic, service definitions, core utilities, and integration code.
    *   `src/core/`: Fundamental class and promise management implementations.
    *   `src/api/`: Components handling routing and external communication.
    *   `src/network/`: Utilities for network-level injection and scripting.
    *   `src/utils/`: Reusable functional components for serialization, reporting, batch rendering, and file interaction.
*   `tests/`: Dedicated directory for unit, integration, and end-to-end testing suite to validate all asynchronous logic and service interactions.
*   `terraform_...`: Configuration files governing infrastructure deployment.