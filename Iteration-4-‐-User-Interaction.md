# Sprint Retrospective DD.MM.YYYY

---

## 1. Iteration Name  
User Interaction and Interior Lighting

---

## 2. Iteration Deliverable
[release_name (v_1.1)](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/releases/tag/v_1.1)

---

## 3. Duration  
- **Start Date:** 11.06.2025  
- **End Date:** DD.MM.YYYY  

---

## 4. Addressed Issues
- [#24](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/24)  
- [#25](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/25)  
- [#26](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/26)  

---

## 5. Selected Requirements  

**Functional Requirements:**  
- REQ-1.1.3
- REQ-1.2.9
- REQ-1.2.10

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

### Lighting Controller  
- Design pattern: Singleton  
- Diagram: …

### User Input Handler  
- Design pattern: Observer, Event Listener  
- Diagram: …

### User Interface  
- Design pattern: Singleton  
- Diagram: …

---

## 7. Definition of Done Checklist

- [ ] Interior light toggles when program starts/stops or door opens/closes  
- [ ] UI displays real-time button state feedback  
- [ ] UI updates door status correctly  
- [ ] UI module integrates with existing program controller  
- [ ] UI delegates Keyboard inputs correctly  
- [ ] Code adheres to defined style guide and is well-documented  
- [ ] System responds to UI and sensor events with <50 ms latency  
- [ ] Modules decouple hardware logic through abstraction  
- [ ] Components follow modular principles for separation of concerns  
- [ ] All new modules reach 90% test coverage  
- [ ] Code is structured for future extensions with minimal coupling  

---

## 8. Test Objective

### Module: Interior Lighting Controller  
- Verify that lighting toggles with door state and program execution  
- [ ] Light turns **ON** when door is open or program is running  
- [ ] Light turns **OFF** when door is closed and no program is active  

### Module: User Interface Feedback  
- Ensure all buttons reflect their actual logic state  
- [ ] Display gets the correct Program State
- [ ] Key presses are registered correctly

### Module: Door Status Display  
- Confirm door sensor input is correctly visualized in the UI  
- [ ] Door status updates immediately on UI display  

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