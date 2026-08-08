# Automated Sorting & Robotic Packaging Line (Factory I/O & Control I/O)

An industrial automation simulation project featuring material inspection, defect rejection, automated sorting, and multi-axis robotic pick-and-place packaging built using **Factory I/O** and **Control I/O**.

---

## 📌 Overview

This project implements a fully automated, continuous production line simulation. Raw parts (metal, plastic, and defective items) are continuously fed into the system, dynamically inspected via sensors, sorted, and packed into stackable boxes using two 2-DOF pick-and-place robotic arms.

### Key Highlights
- **Defect Rejection System:** Real-time visual and material verification to detect and reject defective parts off the main line via pneumatic actuators.
- **Sorting & Routing:** Dynamic classification and redirection of healthy metallic and plastic parts onto dedicated conveyor tracks.
- **Robotic Packaging:** Sequential pick-and-place operation using 2-DOF (Left/Right & Up/Down) arms to package exactly 2 identical parts per stackable box.
- **Conveyor Indexing:** Automated indexing of box conveyors to route full boxes out of the workstation and replace them with empty boxes.
- **Production Metrics & Counters:** Separate tracking for defective items rejected, healthy metal parts processed, healthy plastic parts processed, and completed packed boxes.

---

## ⚙️ Control Logic Workflow

1. **Part Generation & Transport:** The Emitter continuously dispenses metal, plastic, and defective parts onto the main feeding conveyor.
2. **Inspection Station:** Sensors identify part types (metal vs. plastic) and check structural integrity/quality.
3. **Defect Ejection:** Defective items are pushed off the main conveyor line using a fast-acting pneumatic cylinder.
4. **Sorting:** Validated parts are routed toward the robotic packaging feeder conveyors based on material type.
5. **Pick & Place Packaging:** 
   - The robotic arm picks up the incoming part and positions it inside a target `Stackable Box`.
   - Once a box reaches its capacity of **2 parts of the same material**, the box conveyor indexes forward.
6. **Box Indexing & Continuous Flow:** The filled box advances to the exit station, placing a new empty box at the loading station automatically.

---

## 📂 Project Structure

```text
├── scene.factoryio      # Factory I/O scene layout and sensor configuration
├── logic.controlio      # Control I/O logic controller file
├── report.pdf           # Technical documentation and system design report
└── demo.mp4             # Video demonstration of the working simulation
