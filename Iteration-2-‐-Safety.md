# Sprint Retrospective 04.06.2025

---

## 1. Iteration Name  
Security Features and Safety Circuits 

---

## 2. Iteration Deliverable
[Iteration 2 finished (v_0.2)](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/releases/tag/v_0.2)

---

## 3. Duration  
- **Start Date:** 02.05.2025
- **End Date:** 04.05.2025

---

## 4. Addressed Issues
- [#16](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/16)  
- [#17](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/17)  
- [#18](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/18)  

---

## 5. Selected Requirements  

**Functional Requirements:**  
- REQ-1.1.1
- REQ-1.1.2
- REQ-1.1.4
- REQ-1.1.5
- REQ-1.2.3
- REQ-1.2.4
- REQ-1.2.6
- REQ-1.2.12

**Non-functional Requirements:**  
- REQ-2.1.1
- REQ-2.1.2
- REQ-2.2.1
- REQ-2.2.2
- REQ-2.2.3
- REQ-2.2.4
- REQ-2.2.5

---

## 6. Detailed Design Notes  

### Magnetron Modulator
- Design pattern: Singleton
- Diagram:  
  ![Magnetron](https://github.com/user-attachments/assets/e0d1e44b-ed8a-408b-8499-6bc35b16ae2a)

### Sensor Manager
- Design pattern: Singleton / Proxy
- Diagram:  
  ![SensorReader](https://github.com/user-attachments/assets/f09308ac-9f8e-43c8-abe1-2a000d0ca2ea)

### Door Controller
- Design pattern: Singleton
- Diagram:  
  ![DoorController](https://github.com/user-attachments/assets/d9fd9ed0-439b-4f15-b92a-5f805a5d7467)

### Alarm Controller
- Design pattern: Singleton
- Diagram:  
  ![AlarmController](https://github.com/user-attachments/assets/7793ab6d-4666-4274-a638-f05ff53ee762)

---

## 7. Definition of Done Checklist

- [X] Magnetron Modulator correctly calculates and sets target power  
- [X] Sensor Reader aggregates and provides sensor values from all sources  
- [X] Sensor Reader follows the Singleton design correctly   
- [X] Unexpected door opening causes entry into emergency state  
- [X] Alarm Controller correctly activates and deactivates alarms  
- [X] Magnetron Modulator follows the Singleton design pattern  
- [X] Door Controller follows the Singleton design pattern  
- [X] Alarm Controller follows the Singleton design pattern  
- [X] Diagrams for each module are present and accurately reflect implementation  
- [X] All relevant unit tests achieve minimum 90% coverage  
- [X] Integration tests confirm interaction between SensorReader and consumers  
- [X] Static code analysis reveals no critical issues  
- [X] Documentation is updated with patterns, diagrams, and module responsibilities  
- [X] No high-severity bugs are open for implemented modules  

---

## 8. Test Objective

### Magnetron Modulator  
- Validate correct computation and setting of target power  
- [X] System adjusts magnetron power within defined tolerance range  
- [X] Correct modulation is ensured

### Sensor Reader  
- Confirm singleton instance is used across components  
- [X] All sensor values are updated and retrievable  

### Door Controller  
- Test locking/unlocking based on control logic  
- [X] Door locks when system starts  
- [X] Unexpected door opening triggers emergency state  

### Alarm Controller  
- Check alarm state control  
- [X] Alarm activates when emergency is triggered  
- [X] Alarm deactivates on system recovery  

### Integration Tests  
- Ensure module interaction correctness  
- [X] SensorReader provides consistent data to all requesting modules  
- [X] Unexpected door open engages Emergency Handler correctly  
- [X] Emergency Handler activates AlarmController

---

## 9. Implementation Summary  

- Commit `3f5a0f4`: [Refactor: Update directory structure for clarity and modularity](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/3f5a0f4c916aace217098b396cb2e75ad1d886d5)  
- Commit `75e139a`: [Add initial test stubs for planned component implementations](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/75e139a0a111571eab375264e55b2993610986b1)  
- Commit `b79bac8`: [Implement SensorManager and associated simulation sensors](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/b79bac8efe984be8ead43dcd8c78397599816cdc)  
- Commit `67e6cc6`: [Add core logic for newly introduced components](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/67e6cc62c52553b2192fef0d1a6c11b1a42d7887)  
- Commit `e239516`: [Refactor: Align legacy components with updated architecture](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/e2395164606c167216b420c93b80f236bc8fae61)  
- Commit `69494a7`: [Update legacy tests to match refactored components](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/69494a777b830ca2faf09e91090f4cc2e4c3c6c8)  
- Commit `e3a46da`, `ce7f5cd`, `44bdd97`, `5c6b5ad`: Minor improvements and documentation updates

- Pull Request #19: [Merge Safety features into main](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/pull/19)  

---

## 10. Lessons Learned  

### Successes  
- Significant portion of functionality implemented successfully  
- Remaining components designed for seamless integration  
- Comprehensive test coverage achieved  

### Challenges  
- Initial misalignment in prioritizing safety features versus program control affected planning  
- Underestimation of effort and time required to complete the iteration  

---

## 11. Improvement Plan  

### Prioritization Alignment  

**Cause:**  
- Conflicting interpretations of requirement priorities between safety and program control  

**Prevention:**  
- Clarify and document priority hierarchy at project outset  
- Base planning primarily on the Traceability Matrix priorities  

**Likelihood of Recurrence:**  
- Moderate  

**Contingency:**  
- Schedule priority review checkpoints with peers during iteration planning  

### Iteration Estimation  

**Cause:**  
- Inaccurate estimation of workload and time needed for tasks  

**Prevention:**  
- Implement more detailed task breakdowns and continuous time tracking  
- Plan shorter, more manageable iterations  

**Likelihood of Recurrence:**  
- Moderate  

**Contingency:**  
- Proactively reassess iteration scope and reduce it if necessary  
