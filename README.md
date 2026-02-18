# Nozzle Flow Numerical Solver
This project implements a 1D numerical solver for compressible flow in a convergent–divergent rocket nozzle. 

Key Features:
Methodology: Implements area–Mach relation using iterative root-finding (Newton-Raphson). 
Performance Metrics: Predicts exit Mach (1.85) and mass flow rate (7.48 kg/s). 
Thrust Estimation: Calculated at ≈ 12.6 kN (sea level) and ≈ 14.1 kN (vacuum). 
Validation: Results validated within ~1% of analytical isentropic solutions. 

Tools Used:
Python (NumPy, Matplotlib) 
Developed/Tested in Google Colabmm
