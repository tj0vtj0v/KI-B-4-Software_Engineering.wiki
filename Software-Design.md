The program is implemented using a top-down methodology. Development starts with the System Control module, which defines the high-level behavior and coordinates all subsystems. Modules not yet implemented are replaced with mock objects to enable incremental development and testing.

This approach allows early validation of system flow and timing characteristics, even before all low-level components are completed.

The complete program can be viewed in the [Software Architecture](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/wiki/Software-Architecture). Below is the concrete implementation of each module.

## System Control

The System Control functions as a finite-state machine (FSM), managing transitions between states such as Idle, Running and Error (Emergency). Each transition is event-driven and validated against current system conditions.

To illustrate the execution logic and inter-component flow, the following diagram shows the System Control state transitions:

![ControlLoop](https://github.com/user-attachments/assets/d4c1af81-739e-431e-b98b-2d9f6022bb8f)

## Emergency Handler

The Emergency Handler uses the Decorator pattern to enhance existing system components with emergency features without modifying their original code. By “wrapping” these components, it can monitor for issues and respond to emergencies only when necessary.

This approach was chosen because it allows the emergency handling capabilities to scale smoothly while keeping the system well-organized. It also simplifies testing and supports incremental development, aligning perfectly with the top-down methodology.

![EmergenyControl](https://github.com/user-attachments/assets/aede0f65-1168-4ffb-a461-6ea8cade4875)

## Logger

The Logger system consists of four main classes that interact to provide flexible, service-specific logging:

1. **LogLevel**  
Defines logging levels mapped to Python’s logging constants, supporting case-insensitive string inputs. This simple enum centralizes log level management.

2. **LoggerInterface**  
An abstract base class defining the `log()` and `set_level()` methods. It enforces a consistent interface for all logger implementations, supporting flexibility and future extensions.

3. **LoggerFacade**  
Acts as a **Facade** to Python’s logging module, simplifying logger setup, formatting, and level control. It wraps complex logging details behind a clean interface, making usage easier and consistent.

4. **Logger**  
Implements a **Singleton** pattern per service by managing one shared LoggerFacade instance per service name. It ensures a single, consistent logger instance per service throughout the application, avoiding duplicate loggers and conflicting configurations.

---

**Interaction:**  
- The client requests a Logger instance for a specific service via the `Logger` class.  
- `Logger` checks if a LoggerFacade exists for that service; if not, it creates one.  
- The LoggerFacade handles the actual logging logic, formatting messages and managing log levels.  
- LoggerInterface defines the expected behavior for both Logger and LoggerFacade, ensuring interchangeable components if needed.

This structure combines the Facade and Singleton patterns to provide modular, consistent logging that is easy to maintain and extend within the application.

Below is the UML diagram illustrating the Logger modules and their relationships.

![Logger](https://github.com/user-attachments/assets/0d24ed55-8290-448e-924b-8ed212e3a2d2)