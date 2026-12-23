# Performance Analysis of MIMO-Based Outdoor Optical Wireless Communication

### MATLAB Simulation | 4×4 MIMO | QPSK | Gamma-Gamma Fading

## Project Overview

This project investigates the performance of a Multiple-Input Multiple-Output (MIMO) based Outdoor Optical Wireless Communication (OWC) system under different atmospheric channel impairments.

A 4×4 MIMO system employing Quadrature Phase Shift Keying (QPSK) modulation is modeled and analyzed using MATLAB.

The study focuses on the effects of atmospheric turbulence, fading, and Channel State Information (CSI) accuracy on communication performance.

The Gamma-Gamma fading model is used to investigate atmospheric channel behavior under different weather conditions, including clear weather, rain, fog, and snow.

System performance is evaluated through Bit Error Rate (BER), Signal-to-Noise Ratio (SNR), constellation diagrams, and MIMO channel capacity.

## Problem Statement

Outdoor Optical Wireless Communication systems are affected by atmospheric conditions such as turbulence, rain, fog, and snow.

These impairments introduce signal fading, attenuation, and distortion, potentially reducing communication reliability.

Additionally, inaccurate Channel State Information can degrade signal detection and increase transmission errors.

This project investigates the performance of MIMO-based optical wireless communication under these conditions through simulation and comparative analysis.

## Project Objectives

- Design and simulate a 4×4 MIMO communication system.
- Implement QPSK modulation and demodulation.
- Model atmospheric turbulence using Gamma-Gamma fading.
- Analyze communication performance under different weather conditions.
- Evaluate BER across varying SNR levels.
- Compare system performance under perfect and imperfect CSI.
- Investigate the relationship between SNR and MIMO channel capacity.
- Visualize signal behavior through constellation diagrams and performance plots.

## Technologies Used

- **Simulation Software:** MATLAB
- **Toolboxes:** Communications Toolbox, Statistics and Machine Learning Toolbox
- **Communication Technology:** Optical Wireless Communication (OWC)
- **System Architecture:** 4×4 MIMO
- **Modulation:** Quadrature Phase Shift Keying (QPSK)
- **Channel Models:** Gamma-Gamma Fading, Rayleigh Fading, AWGN
- **Signal Processing:** Channel Equalization and Detection
- **Performance Metrics:** BER, SNR, Channel Capacity
- **Channel Estimation Scenarios:** Perfect CSI and Imperfect CSI

## System Architecture

The simulated system consists of the following functional stages:

### 1. Data Generation and Modulation

Random binary data is generated and mapped into QPSK symbols for transmission.

### 2. MIMO Transmission

A 4×4 MIMO configuration is used to model transmission through multiple spatial channels.

### 3. Channel Modeling

The communication channel incorporates noise and fading effects.

The Gamma-Gamma distribution is used to represent atmospheric turbulence under different simulated weather conditions.

### 4. Signal Detection

The received signal undergoes channel equalization and QPSK demodulation to recover the transmitted information.

### 5. Performance Evaluation

The transmitted and recovered data are compared to calculate BER.

Additional analysis includes constellation visualization, channel capacity estimation, and perfect versus imperfect CSI comparison.

## Methodology

The project follows a MATLAB-based simulation approach.

1. Configure a 4×4 MIMO system with QPSK modulation.
2. Generate random binary data and map it into QPSK symbols.
3. Model wireless channel impairments using noise and fading.
4. Apply Gamma-Gamma fading to investigate atmospheric turbulence.
5. Simulate different weather conditions.
6. Perform signal equalization and demodulation.
7. Calculate BER across different SNR values.
8. Compare perfect and imperfect CSI scenarios.
9. Evaluate MIMO channel capacity.
10. Analyze and interpret the simulation results.

## Key Features

- MATLAB-based 4×4 MIMO simulation
- QPSK modulation and demodulation
- Gamma-Gamma atmospheric fading analysis
- Weather-dependent channel modeling
- BER versus SNR performance evaluation
- Perfect and imperfect CSI comparison
- Signal constellation analysis
- MIMO channel capacity evaluation
- Statistical visualization of channel behavior

## Results and Outcomes

The simulation results demonstrate the effects of channel conditions and signal quality on MIMO-based optical wireless communication.

### BER Performance

- BER decreases as SNR increases.
- Higher SNR values improve signal detection performance.
- Low SNR conditions produce higher transmission error rates.
- The simulated 4×4 MIMO system demonstrates improved error performance as signal quality increases.

### Constellation Analysis

- At 0 dB SNR, received QPSK symbols exhibit significant dispersion due to noise.
- At 20 dB SNR, constellation points form more distinct clusters, indicating improved symbol detection.

### Atmospheric Fading Analysis

- Gamma-Gamma fading distributions were evaluated for clear, rainy, foggy, and snowy conditions.
- The simulations demonstrate how different channel parameters influence signal fading and BER.
- The analysis highlights the importance of atmospheric channel modeling in outdoor optical communication.

### Channel State Information Analysis

- Perfect and imperfect CSI scenarios were compared.
- The analysis demonstrates the sensitivity of communication performance to channel estimation accuracy.
- Channel estimation errors were investigated through BER versus SNR comparisons.

### MIMO Capacity Analysis

- Channel capacity increases with SNR in the simulated system.
- The capacity analysis demonstrates the relationship between signal quality and achievable communication capacity.

## My Contributions

- Designed and developed the MATLAB-based MIMO-OWC simulation model.
- Implemented a 4×4 MIMO system using QPSK modulation.
- Modeled atmospheric turbulence using Gamma-Gamma fading.
- Investigated communication performance under different simulated weather conditions.
- Evaluated BER, SNR, and MIMO channel capacity.
- Conducted comparative analysis of perfect and imperfect CSI.
- Analyzed simulation results to identify communication performance limitations.

## Conclusion

This project presents a simulation-based performance analysis of a 4×4 MIMO Outdoor Optical Wireless Communication system under different channel impairments.

The investigation demonstrates the influence of atmospheric fading, signal-to-noise ratio, and channel state information on communication performance.

Through MATLAB-based modeling and analysis, the study provides insights into the challenges of reliable outdoor optical wireless communication and the potential of MIMO technology for future high-capacity wireless networks.
