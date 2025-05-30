# Sprint Retrospective 30.05.2025

---

## 1. Iteration Name  
Main System Loop with Error Handling

---

## 2. Duration  
- **Start Date:** 30.05.2025  
- **End Date:** DD.MM.YYYY  

---

## 3. Addressed Issue  
- [#9](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/9)  
- [#10](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/10)  

---

## 4. Selected Requirements  

**Functional Requirements:**  
- REQ-1.2.1  
- REQ-1.2.2

**Non-functional Requirements:**  
- REQ-2.2.2  
- REQ-2.2.3  
- REQ-2.2.6

---

## 5. Detailed Design Notes  

### System Control  
- Design pattern: State Machine  
- Diagram:  
  ![ControlLoop](https://github.com/user-attachments/assets/6f9d6ad2-14e5-49c5-9b58-ee8d42e2ac22)

### Emergency Control  

#### Emergency Handler  
- Design pattern: Decorator  
- Diagram:  
  ![EmergenyControl](https://github.com/user-attachments/assets/feff70a1-8092-4757-a51f-1e3f473a0140)

#### Emergency Solver  
- Regular program component that resolves issues

---

## 6. Definition of Done Checklist  

- [ ] The main loop can be executed with mocked submodules to simulate system behavior  
- [ ] The main loop correctly handles mock exceptions without crashing  
- [ ] The main loop supports a factory reset that restores the system to its initial state  
- [ ] The Emergency Handler activates exclusively when errors or exceptions occur  
- [ ] The Emergency Handler properly isolates and manages errors to maintain system stability  
- [ ] All functional and non-functional requirements related to the main loop and error handling are fully implemented and verified  
- [ ] Unit tests cover all critical paths, including error and edge cases, with a minimum code coverage of 90%  
- [ ] Integration tests validate interactions between the main loop and submodules, including emergency control components  
- [ ] Relevant documentation, including design diagrams and usage instructions, is updated and reviewed  
- [ ] Code adheres to the project's style guidelines and passes static analysis/linting checks  
- [ ] No critical or high-severity bugs remain open for the implemented features  
- [ ] Performance benchmarks meet the non-functional requirements specified (e.g., response time, resource usage)  

---

## 7. Test Objective  

### System Control 
- Verify the main loop runs continuously without unexpected termination  
- [ ] Main loop executes correctly with mocked submodules  
- [ ] Main loop handles simulated exceptions gracefully without crashing  
- [ ] Main loop performs factory reset and restores initial system state  

### Emergency Control
- Confirm Emergency Handler activates only on error conditions  
- [ ] Emergency Handler isolates errors and prevents system-wide failure  
- [ ] Emergency Handler triggers appropriate recovery or fallback mechanisms  

### Integration Tests  
- Validate communication between main loop, emergency handler, and submodules  
- [ ] Error injection tests cause Emergency Handler to engage as expected  
- [ ] Normal operation tests confirm no interference from Emergency Handler  

---

## 8. Implementation Summary  

- Commit `<short-hash>`: [What was done](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/<long-hash>)  
- Pull Request #<pr-number>: [What was done](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/pull/<pr-number>)  

---

## 9. Lessons Learned  

- **Successes:** …  
- **Challenges:** …

---

## 10. Improvement Plan  

### Challenge  
#### Why did it happen?  
#### How to prevent it?  
#### Likelihood of recurrence  
#### Action if it happens again
