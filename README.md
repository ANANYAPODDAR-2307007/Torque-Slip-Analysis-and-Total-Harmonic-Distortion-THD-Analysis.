Dynamic Modeling of 3-PHASE Induction Motor Characteristics--
Objective--
To analyze the electromechanical behavior of a three-phase induction motor by simulating its torque-slip characteristics using both mathematical script modeling and physical block-set simulation (Simulink).
Technical Implementation
Mathematical Modeling: Developed a MATLAB script to calculate torque based on the fundamental induction motor torque equation:
T = {k. s .E_2^2 . R_2}{R_2^2 + (s. X_2)^2}
Variable Parameter Analysis: Implemented a for loop to simulate the effect of varying rotor resistance $R_2 = [0.2, 0.3, 0.4] \Omega$. This demonstrates how increasing rotor resistance shifts the maximum torque point toward higher slip values while maintaining the same peak torque.
Simulink Integration: Created a physical model using the Asynchronous Machine block to validate the mathematical plots against a time-domain simulation.

Key Insights--
Starting Torque: The simulation shows that higher rotor resistance increases starting torque, which is critical for heavy-load industrial applications.
Stability Region: Identified the stable operating region of the motor (low slip) versus the unstable region (high slip).

Power Quality Analysis & Total Harmonic Distortion (THD)
Objective To simulate a complex non-linear signal and quantify its power quality using Fast Fourier Transform (FFT) analysis to calculate the Total Harmonic Distortion (THD).Technical ImplementationSignal Synthesis: Generated a complex waveform by summing multiple harmonic components (Fundamentals + Higher Order Harmonics) to simulate real-world power line distortion.
FFT Analysis: Utilized the MATLAB powergui FFT Analysis tool to decompose the signal into its spectral components.+2Quantification: Calculated a THD of 54.79% for a fundamental frequency of 50Hz, indicating significant signal degradation.
Visualization: Plotted the signal in the time domain and its corresponding harmonic spectrum (bar graph) to visualize the magnitude of each harmonic relative to the fundamental frequency.
Key InsightsHarmonic Identification: The spectral analysis successfully identified the 3rd and 5th harmonics as the primary contributors to the wave distortion.
Industry Standards: This simulation mimics the process used by power engineers to ensure that electrical systems meet IEEE 519 standards for harmonic limits.
