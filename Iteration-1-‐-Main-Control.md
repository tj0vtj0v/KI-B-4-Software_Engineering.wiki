# Sprint Retrospective 31.05.2025

---

## 1. Iteration Name  
Main System Loop with Error Handling

---

## 2. Iteration Deliverable
[Interation 1 finished (v_0.1)](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/releases/tag/v_0.1)

---

## 3. Duration  
- **Start Date:** 30.05.2025  
- **End Date:** 31.05.2025 

---

## 4. Addressed Issue  
- [#9](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/9)  
- [#10](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/10)  
- [#11](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/11)  

---

## 5. Selected Requirements  

**Functional Requirements:**  
- REQ-1.2.1
- REQ-1.2.2
- REQ-1.2.15

**Non-functional Requirements:**
- REQ-2.1.1
- REQ-2.1.2
- REQ-2.2.2
- REQ-2.2.3
- REQ-2.2.4
- REQ-2.2.5

---

## 6. Detailed Design Notes  

### System Control  
- Design pattern: State Machine  
- Diagram:  
  ![ControlLoop](https://github.com/user-attachments/assets/6f9d6ad2-14e5-49c5-9b58-ee8d42e2ac22)

### Emergency Control  

#### Emergency Handler  
- Design pattern: Decorator  
- Diagram:  
  ![EmergenyControl](https://github.com/user-attachments/assets/feff70a1-8092-4757-a51f-1e3f473a0140)

#### Logger
- Design pattern: Singleton / Proxy
- Diagram:
  ![Logger](https://github.com/user-attachments/assets/a2be4d4a-dcde-4ae2-b093-551281e89dcf)

---

## 7. Definition of Done Checklist  

- [x] The main loop can be executed with mocked submodules to simulate system behavior  
- [x] The main loop correctly handles mock exceptions without crashing  
- [x] The main loop supports a factory reset that restores the system to its initial state  
- [x] The Emergency Handler activates exclusively when errors or exceptions occur  
- [x] The Emergency Handler properly isolates and manages errors to maintain system stability
- [x] Logger ensures singleton behavior per service name and passes associated unit tests
- [x] Logger correctly formats and outputs messages with service name and log level  
- [x] All functional and non-functional requirements related to the main loop and error handling are fully implemented and verified  
- [x] Unit tests cover all critical paths, including error and edge cases, with a minimum code coverage of 90%  
- [x] Integration tests validate interactions between the main loop and emergency handler
- [x] Relevant documentation, including design diagrams, is updated and reviewed  
- [x] Code adheres to the project's style guidelines and passes static analysis/linting checks  
- [x] No critical or high-severity bugs remain open for the implemented features

---

## 8. Test Objective  

### System Control 
- Verify the main loop runs continuously without unexpected termination  
- [x] Main loop executes correctly with mocked submodules  
- [x] Main loop handles simulated exceptions gracefully without crashing  
- [x] Main loop performs factory reset and restores initial system state  

### Emergency Control
- Confirm Emergency Handler activates only on error conditions  
- [x] Emergency Handler isolates errors and prevents system-wide failure  
- [x] Emergency Handler triggers appropriate recovery or fallback mechanisms  

### Logger
- Ensure logger is a singleton per service name  
- [x] Logger returns the same instance for identical service names
- [x] Logger outputs messages with correct format including service name and message  
- [x] Logger allows dynamic change of log level at runtime and reflects it correctly  

### Integration Tests  
- Validate communication between main loop, emergency handler, and submodules  
- [x] Error injection tests cause Emergency Handler to engage as expected  
- [x] Normal operation tests confirm no interference from Emergency Handler  

---

## 8. Implementation Summary  

- Commit `9665833`: [Define Required Tests](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/96658338adc5448e325401f9141ba1e71c94b513)  
- Commit `fd84d3e`: [Set Up Project Directory Structure](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/fd84d3e4eaae2839393318a2054c90174ce1d52d)  
- Commit `b3b96d7`: [Implement Logger and Create Mock Modules](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/b3b96d7f4948ddd489a73c3cb0dfa5d9e932693e)  
- Commit `fc18bb6`: [Develop System Control and Emergency Logic](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/fc18bb6e12949628fa3fdc28c88848c42cca9842)  
- Commit `7f32d97`: [Update Diagrams and Documentation Assets](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/7f32d97046956e5055598537c020709c3b1e5d2c)  
- Commits `2315f2c`, `5177bb3`, `438bedf`, `852134b`: Apply Minor Code and Documentation Updates

- Pull Request `#12`: [Merge Final Main Loop into main](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/pull/12)  

---

## 10. Lessons Learned

### Successes  
- Efficient and rapid implementation of all three modules thanks to thorough upfront planning  
- CI/CD pipeline functioned correctly and supported development as intended  

### Challenges  
- Test cases had to be restructured to support dependency injection, which added overhead  
- Mocking the logging system turned out to be more time-consuming than implementing the actual logger  

---

## 11. Improvement Plan

### Dependency Injection  

**Cause:**  
- Lack of initial dependency injection made testing unnecessarily difficult  

**Prevention:**  
- Adopt dependency injection as a standard practice from the beginning  

**Likelihood of Recurrence:**  
- Low to none  

**Contingency:**  
- Update and enforce development guidelines if the issue reappears  

### Mocking Simple Modules  

**Cause:**  
- Rigid adherence to the original iteration plan, even when changes were clearly beneficial  

**Prevention:**  
- Treat initial iteration plans as flexible outlines  
- Encourage iteration adjustments based on ongoing development needs  

**Likelihood of Recurrence:**  
- Moderate to high  

**Contingency:**  
- Review and revise iteration plans earlier when practical issues arise  

