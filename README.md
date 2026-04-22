# Monopoly Deal - all UML Diagrams

This is the UML diagrams repository for the Monopoly Deal Software Engineering Project for group 3.

Due to the high resolution and complexity of the system design, these diagrams are hosted here to provide a clear, zoomable, and comprehensive view of the project's architecture, domain models, and dynamic behaviors.

All designs strictly follow to object-oriented principles, utilizing patterns such as **MVC, Observer, Strategy, Facade, Command, and State**.

## Repository Structure

### 1. Use Case Analysis
* **[`Overall Use Case Diagram.pdf`](./Overall%20Use%20Case%20Diagram.pdf)**
  Illustrates the primary interactions between players (Human and AI) and the system, covering match configuration, turn flow, card execution, and game conclusion.

### 2. Static Architecture (Class Diagrams)
* **[`Simplified Overall Class Diagram.pdf`](./Simplified%20Overall%20Class%20Diagram.pdf)**
  Demonstrates the high-level separation of concerns across the UI, Network, Server Logic, and Domain layers.
* **[`Core Domain Model Class Diagram.pdf`](./Core%20Domain%20Model%20Class%20Diagram.pdf)**
  Details fundamental game entities, the `Card` inheritance hierarchy, and player asset zone management.
* **[`Server-side Game Logic Class Diagram.pdf`](./Server-side%20Game%20Logic%20Class%20Diagram.pdf)**
  Showcases the backend engine, highlighting how Commands, Managers (Turn, Action, Rent, Debt), and Validation components enforce game rules.

### 3. Dynamic Behavior (Sequence Diagrams)
#### Network & Lobby
* **[`Room Create, Join, Ready, and Start.pdf`](./Room%20Create,%20Join,%20Ready,%20and%20Start.pdf)**
  Maps out client-server communications during the lobby phase, ensuring synchronized state initialization.

#### Core Turn Flow
* **[`Draw Cards at Turn Start.pdf`](./Draw%20Cards%20at%20Turn%20Start.pdf)**
  Demonstrates the draw phase logic, including handling empty hands and deck reshuffling.
* **[`Handle PlayCardRequest on Server.pdf`](./Handle%20PlayCardRequest%20on%20Server.pdf)**
  Details the rigorous server-side validation for playing cards, ensuring phase and limit constraints are respected.
* **[`AI Turn Flow.pdf`](./AI%20Turn%20Flow.pdf)**
  Explains the autonomous decision-making loop of AI players driven by the Strategy pattern.

#### Complex Interactions & Edge Cases
* **[`Rent Validation and Calculation.pdf`](./Rent%20Validation%20and%20Calculation.pdf)**
  Outlines rent resolution, the application of "Double Rent," and asynchronous "Just Say No" interrupts.
* **[`Debt Payment and Asset Transfer.pdf`](./Debt%20Payment%20and%20Asset%20Transfer.pdf)**
  Illustrates financial settlement mechanics, specifically fallback protocols for insufficient cash using forced property transfers.