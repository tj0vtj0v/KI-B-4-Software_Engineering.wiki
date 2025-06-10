# Sprint Retrospective 10.06.2025

---

## 1. Iteration Name  
Program Execution and Component Integration

---

## 2. Iteration Deliverable
[Iteration 3 finished (v_1.0)](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/releases/tag/v_1.0)

---

## 3. Duration  
- **Start Date:** 07.06.2025
- **End Date:** 10.06.2025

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
  ![ProgramHandler](https://github.com/user-attachments/assets/6ff01d9e-7f61-4e86-afaa-7ade9856951f)

### Cooling Fan Controller
- Design pattern: Singleton  
- Diagram:  
  ![CoolingFan](https://github.com/user-attachments/assets/9c8d1bdf-7387-4d60-aec3-618497f7269b)

### Turntable Controller
- Design pattern: Singleton  
- Diagram:  
  ![Turntable](https://github.com/user-attachments/assets/dda5a027-944f-433a-bcff-dad72e58f477)

### Reflector Controller
- Design pattern: Singleton  
- Diagram:  
  ![Reflector](https://github.com/user-attachments/assets/884f6ae5-35f6-4682-8e95-a6faeeac26cd)

---
## 7. Definition of Done Checklist  

- [X] Program Handler correctly initiates, pauses, and stops cooking programs  
- [X] Program Handler uses Strategy pattern to select program execution logic  
- [X] Cooling Fan Controller activates based on magnetron state or temperature > 50 °C  
- [X] Cooling Fan speed adjusts dynamically according to temperature input  
- [X] Turntable Controller sets rotation speed between 0 and 5 rpm based on program  
- [ ] Reflector Controller oscillates reflector arm at fixed frequency  
- [X] All controllers follow Singleton design pattern  
- [X] Diagrams reflect actual implementation details and module structure  
- [X] Unit tests achieve at least 90% code coverage for all modules  
- [X] Integration tests confirm coordination between Program Handler and motion components  
- [X] Static code analysis reveals no critical or high-severity issues  
- [X] Documentation includes updated diagrams, design notes, and responsibilities  
- [X] No open high-severity bugs exist for implemented modules  

---

## 8. Test Objective  

### Program Handler  
- Validate correct program execution flow (start, pause, stop, abort)  
- [X] Programs transition through states according to REQ-1.2.11  

### Cooling Fan Controller  
- Confirm fan activates when temperature > 50 °C or magnetron is on  
- [X] Fan adjusts speed based on real-time temperature input  

### Turntable Controller  
- Ensure turntable rotates between 0 and 5 rpm according to program logic  
- [X] Rotation is within specified range and stable under variable loads  

---

## 9. Implementation Summary  

- Commits `0ae569f`, `eb57c0d`, ``: Initial project structure and codebase cleanup
- Commit `96f357d`: [Added cooling system functionality](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/96f357dced0fbbd1ad28a2f2ff0396e8b758ed4e)  
- Commits `a122996`, `a4c2395`: [Created turntable control module](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/a12299628eda17ada44da9298dbee1ae18441e40)  
- Commit `4018870`: [Implemented reflector control](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/4018870246a4034cabe38ebfa56972b877b10700)  
- Commit `9aee254`: [Expanded and improved tests](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/9aee2543525e0d83c9c02c1da68f7c95a5e84487)  
- Commit `f989895`: [Built program controller logic](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/f989895b259f8091d729a338ff7af9baf8260c2d)  
- Commit `d2c50ee`: [Updated classes for new features](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/d2c50ee057489a45b21f74deb978f12cd115064b)  
- Commit `cb413dd`: [Consolidated and enhanced tests](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/cb413ddaab45415788bdac5dd0cd6be445d47947)  
- Commits `57fd36e`, `11d892a`: Improved internal documentation and fine-tuned AI integration settings
- Pull Request #21: [Integrated running program into main branch](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/pull/21)  

---

## 10. Lessons Learned  

### Successes  
- Program execution validated using simulated user input
- All modules interact as expected without integration issues

### Challenges  
- AI-generated test rewrites conflicted with ongoing development practices
- A dedicated control loop was required to ensure reliable fan state updates

---

## 11. Improvement Plan

### Integration of AI-Generated Test Rewrite

**Cause:**  
- Updated Prompt always rewrote tests which conflicted with the existing workflow.

**Prevention:**  
- Set clearer boundaries for AI-assisted code changes.  
- Limit prompt changes mid-iteration to maintain stability in generated output.

**Likelihood of Recurrence:**  
- Low, particularly with continued use of AI-generated output, and in aspect to the process of the Project

**Contingency:**  
- Integrate incrementally with code reviews.

---

### Autonomous Cooling Fan Loop

**Cause:**  
- Initially, fan control depended on external program signals, which led to unreliable temperature regulation.

**Prevention:**  
- Define autonomous behavior early for critical safety components.

**Likelihood of Recurrence:**  
- Unlikely, provided component responsibilities remain clearly scoped.

**Contingency:**  
- Favor self-regulating control loops in safety-relevant subsystems.  
- Validate control logic through early simulation and test-driven development.
