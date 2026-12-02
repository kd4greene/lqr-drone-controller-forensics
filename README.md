# Drone Controller Forensics: Debugging an LQR Quadcopter

*Scenario:* a startup's new quadcopter prototype isn't flying as smoothly as it should. Using only the design specs and the flight logs, **figure out what went wrong.**

📓 [Notebook](lqr_drone_forensics.ipynb)

## Investigation
1. **Rebuild the intended controller:** solved the infinite-horizon **LQR** problem (Riccati equation) from the A, B, Q, R matrices to get the intended gain matrix K
2. **Replay the flight log:** recomputed the action for every logged state and found a **systematic gap** between intended and actual commands
3. **Reverse-engineer the deployed controller:** estimated the gain matrix actually used, with least squares on the logged states and actions
4. **Recover the true dynamics:** the gains had been altered to compensate for state-prediction errors, so re-estimated **A and B from the logged transitions**

**Skills:** optimal control (LQR) · system identification · least squares · debugging from logs

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
