# cube-solver-ai
An educational, high-polished Rubik's Cube solver via web with manual/scan input and method modes (LBL/CFOP/Roux).

## Project Structure

- 'src/app/' - Application shell and layout (routing, global UI)
- 'src/components/' - Reusable UI pieces (CubeViewer, ColorGridInput)
- 'src/domain/' - **Pure cube logic** (state representation, moves, legality, etc)
- 'src/solver/' - Solver interfaces + adapters (Kociemba)
- 'src/cv/' - Scanning utilities (6-photo pipeline: homography -> HSV sampling -> classification) 
- 'src/state/' - App settings and UI state (mode, metrics, preferences)
- 'src/assets/' - Static assets (icons, images, etc)