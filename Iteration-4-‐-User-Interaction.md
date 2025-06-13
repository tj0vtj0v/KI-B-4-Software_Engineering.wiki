# Sprint Retrospective 13.06.2025

---

## 1. Iteration Name  
User Interaction and Interior Lighting

---

## 2. Iteration Deliverable
[finished Iteration 4 (v_1.1)](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/releases/tag/v_1.1)

---

## 3. Duration  
- **Start Date:** 11.06.2025  
- **End Date:** 13.06.2025  

---

## 4. Addressed Issues
- [#24](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/24)  
- [#25](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/25)  
- [#26](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/issues/26)  

---

## 5. Selected Requirements  

**Functional Requirements:**  
- REQ-1.1.3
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
- Diagram:  
  ![LightController](https://github.com/user-attachments/assets/3d1e95f6-db4e-4801-bc40-65afb0495648)

### User Input Handler  
- Design pattern: Observer, Event Listener  
- Diagram:  
  ![UserInteractionHandler](https://github.com/user-attachments/assets/4c5ae3ab-8cf1-44d9-a117-cbbb5fc12968)

---

## 7. Definition of Done Checklist

- [x] Interior light toggles when program starts/stops or door opens/closes  
- [x] UI updates door status correctly  
- [x] UI module integrates with existing program controller  
- [x] UI delegates Keyboard inputs correctly  
- [x] Code adheres to defined style guide and is well-documented  
- [x] System responds to UI and sensor events with <50 ms latency  
- [x] Modules decouple hardware logic through abstraction  
- [x] Components follow modular principles for separation of concerns  
- [x] All new modules reach 90% test coverage  
- [x] Code is structured for future extensions with minimal coupling  

---

## 8. Test Objective

### Module: Interior Lighting Controller  
- Verify that lighting toggles with door state and program execution  
- [x] Light turns **ON** when door is open or program is running  
- [x] Light turns **OFF** when door is closed and no program is active  

### Module: User Interface Feedback  
- Ensure all buttons reflect their actual logic state  
- [x] Key presses are registered correctly 

---

## 9. Implementation Summary  
## 9. Implementation Summary  

- Commits `6ef73e2`, `ffd9163`: [Added interior light control functionality](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/6ef73e234951feb37845c5dcaf35eae774efe977)  
- Commits `eb35284`, `763612e`: [Implemented user interaction handling](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/eb35284532ea2d10f12298c4cc66170f8044b99f)  
- Commits `5fcc910`, `3c5ca21`, `722e1b9`: [Enabled test execution in CI pipeline](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/722e1b924f9210cccbc73cc338ac0189c798a437)  
- Commits `3e06d90`, `3714c95`, `a65c8d1`: [Prepared project for submission](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/a65c8d1883bbe7891c09a2568bf732a3d56c8449)  
- Commit `8ed08d2`: [Included final submission files](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/commit/8ed08d2977bac6f2fc2cd73928baf4da5f38a522)  

- Pull Request #27: [Merged finished product features into main](https://github.com/tj0vtj0v/KI-B-4-Software_Engineering/pull/27)

---

## 10. Lessons Learned  

### Successes  
- The program is now fully controllable, allowing precise user input management.  
- Significantly fewer bugs were encountered than expected when using the free control system.  

### Challenges  
- An annoying bug was discovered within the state machine, causing unexpected and inconsistent state transitions under certain conditions.  

---

## 11. Improvement Plan  

### State Machine Bug  

**Cause:**  
- The bug originated from incomplete state cleanup / transition after a thrown exception.  

**Prevention:**  
- Introduce comprehensive code reviews specifically targeting the state machine logic.  

**Likelihood of Recurrence:**  
- Moderate, unless testing is expanded and continuous monitoring is implemented.  

**Contingency:**  
- Implement fallback states or safe-mode defaults to maintain system stability during unexpected behavior.  
