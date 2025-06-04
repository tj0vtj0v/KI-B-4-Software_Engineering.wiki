# Sprint Retrospective DD.MM.YYYY

---

## 1. Iteration Name  
Security Features and Safety Circuits 

---

## 2. Duration  
- **Start Date:** 02.05.2025
- **End Date:** 04.05.2025

---

## 3. Addressed Issues
- [#<issue-number>](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/<issue-number>)  

---

## 4. Selected Requirements  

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

## 5. Detailed Design Notes  

### Magnetron Modulator
- Design pattern: Singleton
- Diagram:  
  ![Magnetron](https://github.com/user-attachments/assets/e0d1e44b-ed8a-408b-8499-6bc35b16ae2a)

### Sensor Manager
- Design pattern: Singleton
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

## 6. Definition of Done Checklist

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
- [ ] Static code analysis reveals no critical issues  
- [ ] Documentation is updated with patterns, diagrams, and module responsibilities  
- [ ] No high-severity bugs are open for implemented modules  

---

## 7. Test Objective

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


## 8. Implementation Summary  

- Commit `short_hash`: [What was done](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/long_hash)  
- Pull Request #pr_number: [What was done](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/pull/pr_number)  

---

## 9. Lessons Learned  

### Successes  
-

### Challenges  
- Planning issue if safety features are more important or the program control (first mismatched the traceability priorities)

---

## 10. Improvement Plan  

### Challenge

**Cause:**  
- 

**Prevention:**  
- 

**Likelihood of Recurrence:**  
- 

**Contingency:**  
- 