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

---

## Magnetron Modulator

The **Magnetron Modulator** is implemented as a Singleton to ensure only one instance controls the magnetron, maintaining consistent power modulation.

- **MagnetronModulator:** Central control for activation cycles based on target power share. Manages modulation, calculates power share, evaluates hazards, stores states in `MagnetronRingbuffer`, and controls hardware.
- **MagnetronRingbuffer:** Specialized circular buffer storing on/off states, calculating current power share.
- **Ringbuffer:** Generic fixed-size queue for managing entries.
- **Magnetron:** Hardware abstraction with methods to turn magnetron on/off.

This class diagram for the Magnetron Modulator illustrates the structure.

![Magnetron](https://github.com/user-attachments/assets/76ce9988-2fe9-4ec3-8be3-7bdef23a2488)

---

## Sensor Manager

The **Sensor Manager** (or Sensor Reader) is a Singleton providing unified access to all sensor data.

- Aggregates multiple sensor types (`SimulationSensor<Type>` subclasses).
- Provides methods: `reset()`, `update()`, `get()`.
- Ensures consistent sensor data across the system.

The Sensor Manager diagram highlights the Singleton `SensorManager` aggregating data from multiple sensors.

![SensorReader](https://github.com/user-attachments/assets/51e73c37-5060-4a4e-ada5-3b46720f86ef)

---

## Door Controller

The **Door Controller** uses the Singleton pattern for centralized door and lock management.

- **DoorController:** Logic unit receiving commands, deciding lock/unlock, monitoring unauthorized changes, triggering emergencies.
- **Door:** Hardware abstraction for door state changes and status reporting.

The diagram shows the `DoorController` Singleton managing door state and commands while interfacing with the `Door` hardware abstraction.

![DoorController](https://github.com/user-attachments/assets/9f45b6b4-5f49-47c0-899b-a9368ece8d31)

---

## Alarm Controller

The **Alarm Controller** is designed similarly to the Door Controller, using Singleton for centralized alarm management and clear hardware abstraction.

- **AlarmController:** Logic unit controlling alarm state. It activates alarms upon emergency triggers, silences/reset alarms when cleared, and monitors alarm status. It receives commands from the Emergency Handler and sends status updates to the Logger.
- **Alarm:** Hardware abstraction class representing the physical alarm device. It exposes methods to activate, silence, and reset the alarm, reporting its status back to the `AlarmController`.

This separation supports simulation, testing, and hardware abstraction, ensuring consistent, traceable alarm management.

The Alarm Controller class diagram models the Singleton `AlarmController` managing alarm logic, linked to the `Alarm` hardware abstraction.

![AlarmController](https://github.com/user-attachments/assets/45e32126-9854-4cdd-bebe-62bba3dee79b)

---

## Program Controller

The Program Controller orchestrates the execution of cooking programs, handling commands such as start, pause, stop, and abort.
It is designed using the Strategy pattern, enabling dynamic selection and switching between various execution algorithms. This modular architecture improves flexibility and makes it easy to introduce new programs without altering the controller itself.

The core class ProgramController delegates behavior to a Program interface. Concrete implementations, such as DefrostingProgram, encapsulate logic like temperature profiles, timing, and component coordination.
Program transitions follow defined states to ensure synchronized control of execution components, including the magnetron, fan, turntable, and reflector.

![ProgramController](https://github.com/user-attachments/assets/6ff01d9e-7f61-4e86-afaa-7ade9856951f)

---

## Cooling Fan

The Cooling Fan Controller manages thermal regulation by adjusting fan operation based on system temperature and magnetron status.
Implemented as a Singleton, it activates the fan when the temperature exceeds 50 °C or the magnetron is running.

The controller features a dedicated control loop that autonomously regulates fan speed using real-time temperature feedback.
This loop ensures active cooling during operation and automatically reduces speed after magnetron shutdown—only stopping when safe temperature levels are reached, maintaining thermal safety without external commands.

![CoolingFan](https://github.com/user-attachments/assets/9c8d1bdf-7387-4d60-aec3-618497f7269b)

---

## Reflector

The Reflector Controller controls the reflector arm to ensure even microwave distribution throughout the oven cavity.
Using the Singleton pattern, it provides a centralized control mechanism that executes oscillation at a fixed frequency, as dictated by the active cooking program.
This consistent movement improves heating uniformity and overall cooking quality.

![Reflector](https://github.com/user-attachments/assets/884f6ae5-35f6-4682-8e95-a6faeeac26cd)

---

## Turntable

The Turntable Controller adjusts the rotation speed of the turntable, ranging from 0 to 5 rpm, based on the program’s needs.
Also implemented as a Singleton, it ensures stable, smooth rotation to promote uniform heating and reduce component wear.
It interfaces directly with motor control logic to apply program-specific rotation profiles reliably.

![Turntable](https://github.com/user-attachments/assets/dda5a027-944f-433a-bcff-dad72e58f477)

---

## Light

The Light Controller manages the oven's internal light, turning it on or off based on program states or user actions. It maintains a reference to the Light hardware abstraction, which exposes a simple on state.

This controller is designed for clear separation of concerns—allowing for testing and simulation while ensuring that user visibility inside the oven is synchronized with actual operation. The interface supports modular use, enabling integration with other components like door sensors or program states.

![LightController](https://github.com/user-attachments/assets/47b198c5-d1a6-4075-85ff-91091b1c77b1)

---

## User Interaction

The User Interaction Handler collects and processes input from the user during program execution. It monitors key events using the pynput.keyboard.Listener and exposes user actions in a structured form.

This handler provides essential methods for interaction polling (get_interactions()), display updates, and state queries (get_latest_action()), enabling real-time command handling. It supports simulation as well as deployment scenarios and ensures decoupled, responsive UI behavior across input devices.

![UserInteractionHandler](https://github.com/user-attachments/assets/7b3e4c0e-1184-4bea-b6cd-9be18ff8d0ca)
