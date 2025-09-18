# CFD Simulation of Fluid Flow Around a Cylinder/Foil (ANSYS Fluent Project)  

## 📌 Project Overview  
This project investigates the simulation of airflow around a cylinder/airfoil using Computational Fluid Dynamics (CFD) with ANSYS Fluent.  
The study covers the complete CFD workflow, including geometry modeling, meshing, solver setup, turbulence modeling, and post-processing.  

The report demonstrates:  
1. Geometry and mesh generation for external flow domains.  
2. Numerical simulation in ANSYS Fluent with pressure-based solvers.  
3. Analysis of steady-state vs. transient vortex shedding phenomena.  
4. Comparison of turbulence models and their applicability.  
5. Evaluation of mesh quality and independence tests.  

---

## 🎯 Objectives  
- Perform CFD simulation of airflow around a cylinder/foil geometry.  
- Study pressure distribution on the surface.  
- Evaluate velocity field and wake region formation.  
- Compare solver types (pressure-based vs. density-based).  
- Analyze steady-state vs. transient simulations.  
- Investigate turbulence models (k–ε, k–ω, SST, LES, DNS, etc.).  
- Assess mesh quality metrics (aspect ratio, skewness, orthogonality).  

---

## 🛠 Tools & Software  
- ANSYS DesignModeler – Geometry creation.  
- ANSYS ICEM CFD – Mesh generation and refinement (structured/unstructured).  
- ANSYS Fluent – CFD solver.  
- TecPlot / CFD Post – Post-processing and visualization.  

---

## 📐 Methodology  

### 1. Geometry Modeling  
- Created 2D/3D flow domain with a cylinder/airfoil obstacle in DesignModeler.  
- Defined inlet velocity profile and outlet pressure boundary condition.  
- Applied symmetry conditions for reducing computational cost (if applicable).  

### 2. Mesh Generation  
- Used ICEM CFD for mesh generation (fine boundary layer mesh + far-field refinement).  
- Conducted grid independence study with different element counts (e.g., coarse, medium, fine meshes).  

### 3. Solver Setup (Fluent)  
- Pressure-based solver selected for incompressible airflow.  
- Reynolds number controlled by inlet velocity (~156 m/s for test case).  
- Energy equation turned off (air assumed isothermal).  
- Used SIMPLE / coupled schemes for pressure-velocity coupling.  

### 4. Turbulence Modeling  
- Compared models:  
  - Laminar (low Re flows).  
  - k–ε family (Standard, RNG, Realizable).  
  - k–ω family (Standard, SST).  
  - LES / DNS (for vortex shedding and detailed turbulence).  
  - DES & SAS (hybrid RANS-LES).  

### 5. Post-Processing  
- Extracted pressure coefficient (Cp) distribution on cylinder/foil.  
- Obtained velocity contours and streamline plots to capture wake region.  
- Monitored lift and drag coefficients.  
- Compared steady-state vs. transient vortex shedding (von Kármán vortex street).  

---

## 📊 Results  

- Grid independence achieved with ~fine mesh resolution near the body.  
- Pressure coefficient distribution matched theoretical predictions (Bernoulli + potential flow theory).  
- Velocity field captured boundary layer separation and wake formation.  
- Vorticity and streamline plots showed vortex shedding behind the cylinder/foil.  
- Solver comparison:  
  - Pressure-based → efficient for incompressible flow.  
  - Density-based → useful for compressible/high-speed cases.  
- Steady-state vs. transient:  
  - Steady-state → approximate average forces.  
  - Transient → necessary to resolve vortex shedding and fluctuating lift/drag.  
- Turbulence models:  
  - k–ε suitable for general industrial flows.  
  - SST k–ω better for separation prediction.  
  - LES/DNS highly accurate for vortex dynamics but computationally expensive.  

### Simulation Outputs  
- ![Static Pressure Contours](images/static_pressure.png)  
- ![Dynamic Pressure Contours](images/dynamic_pressure.png)  
- ![Velocity Streamlines](images/velocity.png)  
- ![Vorticity Plot](images/vorticity.png)  

---

## 📂 Repository Structure

├── ansys_model/ # ANSYS Workbench and Fluent case files  

├── images/ # Simulation plots (pressure, velocity, vorticity, forces)  

└── README.md # This file  

---

## 🔬 Applications  
- Educational use in fluid mechanics and aerodynamics courses.  
- Demonstration of CFD workflow for external flow problems.  
- Industrial relevance: aerodynamics of vehicles, aircraft wings, bluff body flows.  
- Benchmarking turbulence models for wake flow predictions.  

---

## 👨‍🎓 Authors  
- Mohammad Mahdi Khademi  
- Negar Naghavian  
- Supervised by: Dr. Mahdi Moghimi    

Course: Fluid Mechanics  

---

## 📖 References  
- ANSYS Fluent documentation.  
- Standard CFD textbooks (Versteeg & Malalasekera, Anderson, etc.).  
- Course lecture notes on turbulence modeling and CFD methods.  
