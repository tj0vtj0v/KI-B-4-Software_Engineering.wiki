# Sprint Retrospective DD.MM.YYYY

---

## 1. Iteration Name  
Security Features and Safety Circuits 

---

## 2. Duration  
- **Start Date:** 02.05.2025
- **End Date:** DD.MM.YYYY  

---

## 3. Addressed Issues
- [#<issue-number>](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/<issue-number>)  

---

## 4. Selected Requirements  

**Functional Requirements:**  
- REQ-1.1.1
- REQ-1.1.2
- REQ-1.1.4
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
  ![Magnetron](https://github.com/user-attachments/assets/948be4ef-8cf2-40ca-9422-5e04cf65a213)

### Sensor Reader
- Design pattern: Singleton, Generator
- Diagram:  
  ![SensorReader](https://github.com/user-attachments/assets/7eb9927a-2c0f-4c09-a4c9-f131e96014da)

### Door Controller
- Design pattern: Singleton
- Diagram:  
  ![DoorController](https://github.com/user-attachments/assets/ad485676-70ec-4dd5-8e0f-7987de3ef4c5)

### Alarm Controller
- Design pattern: Singleton
- Diagram:  
  ![AlarmController](https://github.com/user-attachments/assets/574ba3e7-f8fb-43ab-9845-7a760901c8f0)

---

## 6. Definition of Done Checklist

- [ ] Magnetron Modulator correctly calculates and sets target power  
- [ ] Sensor Reader aggregates and provides sensor values from all sources  
- [ ] Sensor Reader follows the Singleton/Generator design correctly  
- [ ] Door Controller locks and unlocks the door as expected based on system state  
- [ ] Unexpected door opening causes entry into emergency state  
- [ ] Alarm Controller correctly activates and deactivates alarms  
- [ ] Magnetron Modulator follows the Singleton design pattern  
- [ ] Sensor Reader follows the Singleton and Generator design patterns  
- [ ] Door Controller follows the Singleton design pattern  
- [ ] Alarm Controller follows the Singleton design pattern  
- [ ] Diagrams for each module are present and accurately reflect implementation  
- [ ] All relevant unit tests achieve minimum 90% coverage  
- [ ] Integration tests confirm interaction between SensorReader and consumers  
- [ ] Static code analysis reveals no critical issues  
- [ ] Documentation is updated with patterns, diagrams, and module responsibilities  
- [ ] No high-severity bugs are open for implemented modules  

---

## 7. Test Objective

### Magnetron Modulator  
- Validate correct computation and setting of target power  
- [ ] System adjusts magnetron power within defined tolerance range  
- [ ] Correct modulation is ensured

### Sensor Reader  
- Confirm singleton instance is used across components  
- [ ] All sensor values are updated and retrievable  
- [ ] Generator logic correctly simulates sensor data  

### Door Controller  
- Test locking/unlocking based on control logic  
- [ ] Door locks when system starts  
- [ ] Door unlocks after defrosting ends  
- [ ] Unexpected door opening triggers emergency state  

### Alarm Controller  
- Check alarm state control  
- [ ] Alarm activates when emergency is triggered  
- [ ] Alarm deactivates on system recovery  

### Integration Tests  
- Ensure module interaction correctness  
- [ ] SensorReader provides consistent data to all requesting modules  
- [ ] Unexpected door open engages Emergency Handler correctly  
- [ ] Emergency Handler activates AlarmController and halts unsafe modules  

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