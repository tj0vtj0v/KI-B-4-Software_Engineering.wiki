# Sprint Retrospective DD.MM.YYYY

---

## 1. Iteration Name  
Program and Executing components

---

## 2. Iteration Deliverable
[release_name (tag)](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/releases/tag/tag)

---

## 3. Duration  
- **Start Date:** 07.06.2025
- **End Date:** DD.MM.YYYY  

---

## 4. Addressed Issues
- [#13](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/13)  
- [#14](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/14)  
- [#20](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/20)  

---

## 5. Selected Requirements  

**Functional Requirements:**  
- REQ-1.2.5
- REQ-1.2.7
- REQ-1.2.8
- REQ-1.2.11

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

### Program Handler
- Design pattern: Strategy  
- Diagram:  
  ![ProgramHandler](https://github.com/user-attachments/assets/861cec88-dd27-4090-a0b6-2f6c7775f3b2)

### Cooling Fan Controller
- Design pattern: Singleton  
- Diagram:  
  ![CoolingFan](https://github.com/user-attachments/assets/ca7521a2-41de-4417-bbb3-ddedbf069e52)

### Turntable Controller
- Design pattern: Singleton  
- Diagram:  
  ![Turntable](https://github.com/user-attachments/assets/a75abfd8-c11b-460b-848d-f16a33a44def)

### Reflector Controller
- Design pattern: Singleton  
- Diagram:  
  ![Reflector](https://github.com/user-attachments/assets/7d693781-91fc-42d6-bf85-3db17f7a890e)

---
## 7. Definition of Done Checklist  

- [ ] Program Handler correctly initiates, pauses, and stops cooking programs  
- [ ] Program Handler uses Strategy pattern to select program execution logic  
- [ ] Cooling Fan Controller activates based on magnetron state or temperature > 50 °C  
- [ ] Cooling Fan speed adjusts dynamically according to temperature input  
- [ ] Turntable Controller sets rotation speed between 0 and 5 rpm based on program  
- [ ] Reflector Controller oscillates reflector arm at fixed frequency  
- [ ] All controllers follow Singleton design pattern  
- [ ] Diagrams reflect actual implementation details and module structure  
- [ ] Unit tests achieve at least 90% code coverage for all modules  
- [ ] Integration tests confirm coordination between Program Handler and motion components  
- [ ] Static code analysis reveals no critical or high-severity issues  
- [ ] Documentation includes updated diagrams, design notes, and responsibilities  
- [ ] No open high-severity bugs exist for implemented modules  

---

## 8. Test Objective  

### Program Handler  
- Validate correct program execution flow (start, pause, stop, abort)  
- [ ] Programs transition through states according to REQ-1.2.11  

### Cooling Fan Controller  
- Confirm fan activates when temperature > 50 °C or magnetron is on  
- [ ] Fan adjusts speed based on real-time temperature input  

### Turntable Controller  
- Ensure turntable rotates between 0 and 5 rpm according to program logic  
- [ ] Rotation is within specified range and stable under variable loads  

### Reflector Controller  
- Test fixed-frequency oscillation under all operational conditions  
- [ ] Reflector oscillates consistently and synchronizes with cooking program  

---


## 9. Implementation Summary  

- Commit `short_hash`: [What was done](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/long_hash)  
- Pull Request #pr_number: [What was done](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/pull/pr_number)  

---

## 10. Lessons Learned  

### Successes  
-

### Challenges  
-

---

## 11. Improvement Plan  

### Challenge

**Cause:**  
- 

**Prevention:**  
- 

**Likelihood of Recurrence:**  
- 

**Contingency:**  
- 