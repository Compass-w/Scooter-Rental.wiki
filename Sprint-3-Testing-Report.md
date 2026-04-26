Test Case ID | Feature | Status | Defect ID | Note TC-004 | 3D Fleet Preview | ❌ FAIL | BUG-004 | Visual regression. 3D model missing textures/materials.

BUG-004: 3D scooter model rendering as untextured "white model"

Severity: Medium (Visual/UI Polish)

Description: In the "3D Modals" modal of the Index, the 3D scooter model is rendered as a plain white mesh. It lacks all intended textures, materials (such as metal, rubber, or plastic finishes), and brand coloring.

Steps to Reproduce:

Launch the ScooterGo web application (localhost:3000).

Navigate to the "3D Modals" module of the Index.

Click the first "open the 3D" button in the module.

Observe the 3D model displayed in the preview window.

Expected Result: The 3D model should be fully rendered with high-fidelity textures, realistic material shaders, and correct color schemes.

Actual Result: The model appears as a flat, untextured white object ("white model"). Although rotation and zoom controls are functional, the visual identity of the product is missing.

evidence:
<img width="1000" alt="8776ed957f0357a6581d0f076e5fb9e0" src="https://github.com/user-attachments/assets/d3df8e43-cb2e-45f4-9e94-63a657d98fdd" />

TC-004 | 3D Fleet Preview | ✅ PASS | BUG-004 | Fixed. High-fidelity textures and material shaders successfully integrated.
