FastGo Logistics Management System
======================================

**FastGo** is a robust logistics simulation and management platform designed to optimize package delivery across a network of cities. Built as a Data Structures and Algorithms (DSA) project, it integrates a high-performance C++ backend with a responsive web-based dashboard to solve complex routing and state management challenges.

Project Overview
-------------------

Efficient logistics requires solving dynamic routing, state persistence, and real-time visibility. Ship Smart addresses these by implementing a custom graph engine and utilizing specific data structures to manage the flow of packages between global network administrators, local city managers, and last-mile delivery riders.

### Key Features

-   **Dynamic Routing Engine**: Uses **Dijkstra's Algorithm** to calculate the shortest path between cities, accounting for traffic or blocked routes in real-time.

-   **Simulation-Based Logic**: Operates on a "tick" based system (Time Steps) where packages move along edges based on priority (e.g., Overnight vs. Normal shipping).

-   **Role-Based Access Control**:

    -   **Admin**: Manage network topology (add cities/routes), toggle blockages, and advance simulation time.

    -   **Manager**: Oversee city-specific hubs, view incoming/outgoing shipments, and assign couriers.

    -   **Rider**: View assigned delivery checklists and mark packages as Delivered or Failed.

-   **Persistent Storage**: Utilizes **SQLite** to ensure shipment data, transaction history, and user credentials survive system restarts.

Tech Stack
-------------

-   **Backend**: C++ (ISO C++17 Standard)

-   **Framework**: Crow (C++ Microframework for Web)

-   **Database**: SQLite3

-   **Frontend**: HTML5, CSS3, Vanilla JavaScript (Single Page Application)

-   **Build System**: Make (MinGW/G++)

Data Structures & Algorithms
-------------------------------

This project implements core data structures from scratch to demonstrate algorithmic efficiency:

| **Component** | **Implementation** | **Complexity** | **Description** |
| --- | --- | --- | --- |
| **City Storage** | `SimpleHash` | $O(1)$ | Custom Hash Table with **Quadratic Probing** for collision resolution. |
| **Route Storage** | `hashroutes` | $O(1)$ | specialized Hash Table for storing Edge metadata (Distance, Block Status). |
| **Pathfinding** | `Graph` / `Dijkstra` | $O(E \log V)$ | Calculates optimal paths using a Binary Heap/Priority Queue. |
| **Tracking** | `Stack` | $O(1)$ | Implements history/future navigation (Undo/Redo) for package visualization. |

Installation & Setup
-----------------------

### Prerequisites

-   G++ Compiler (supporting C++17)

-   SQLite3 Library (`libsqlite3`)

-   Winsock2 (`ws2_32`) and `mswsock` (for Windows networking)

### Build Instructions

The project includes a `Makefile` for automated building.

1.  **Clone the repository:**

    Bash

    ```
    git clone https://github.com/usairamghouri/fastgo.git
    cd fastgo
    ```

2.  **Compile the source code:**

    Bash

    ```
    make
    # Or manually: g++ -std=c++17 -Wall -O2 main.cpp -o ShipSmartServer.exe -lsqlite3 -lws2_32 -lmswsock
    ```

3.  **Run the Server:**

    Bash

    ```
    ./ShipSmartServer.exe
    ```

    The server will start on port `8080`. Access the dashboard at `http://localhost:8080`.

📡 API Documentation
--------------------

The backend exposes a RESTful API. Below are key endpoints:

### Authentication

-   `POST /api/login`: Authenticate Admin, Manager, or Rider.

-   `POST /api/add_rider`: Register a new delivery rider.

### Package Operations

-   `POST /api/add_package`: Create a new shipment (triggers route calculation).

-   `GET /api/track_package?id={id}`: Retrieve package history and future path.

-   `POST /api/assign_packages`: Link pending packages to a rider.

-   `POST /api/rider_action`: Update status to Delivered or Failed/Return.

### Network Simulation (Admin Only)

-   `GET /api/map`: Return all Nodes (Cities) and Edges (Routes).

-   `POST /api/next_shift`: Advance simulation time (physics step).

-   `POST /api/toggle_block`: Block or unblock a specific route.

Contributors
---------------

Department of Computer Science

University of Engineering and Technology (UET) Lahore NC

-   **[Sheharyar Ahmad](https://www.linkedin.com/in/sheharyar-ahmad-927221248/)** (2024-CS-686)

-   **[M Saad](https://github.com/MSaad-10)** (2024-CS-665)

-   **[Hafiz Ali Zohaib](https://github.com/alizohaib67)** (2024-CS-674)

-   **[Usairam Ghouri](https://github.com/UsairamGhouri)** (2024-CS-672)

License
-------

This project is licensed under the terms provided in the [LICENSE](./LICENSE) file.
