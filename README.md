# coupled-oscillators
Numerical and analytical analysis of coupled oscillators and thermodynamic properties.

## Overview
Analytical and computational study of coupled harmonic oscillators focusing on normal modes, eigenvalues, and time evolution.

## Stage 1: Analytical Foundations (Completed)

### 1. Two-Mass, Three-Spring System

System:  
Wall — k — m — k — m — k — Wall

Equations of motion:
m ẍ₁ = −2k x₁ + k x₂  
m ẍ₂ = k x₁ − 2k x₂  

Matrix form:
K = [[2, −1],  
     [−1, 2]]

Eigenvalues:
α₁ = 1, α₂ = 3  

Frequencies:
ω₁² = k/m  
ω₂² = 3k/m  

Mode shapes:
- (1, 1)   → symmetric  
- (1, −1)  → antisymmetric  

### 2. Three-Mass System

Matrix:
K = [[2, −1, 0],  
     [−1, 2, −1],  
     [0, −1, 2]]

Eigenvalues:
λ₁ = 2 − √2  
λ₂ = 2  
λ₃ = 2 + √2  

Frequencies:
ω² = (k/m)λ  

Mode shapes:
- (1, √2, 1)  
- (1, 0, −1)  
- (1, −√2, 1)

### 3. General Structure

For N masses:

Tridiagonal matrix:
- Diagonal = 2  
- Off-diagonal = −1  

Represents nearest-neighbor coupling.

## Computational Work

- Eigenvalue verification using `numpy.linalg.eigh`
- Time evolution simulations
- Mode shape plots
- Energy exchange (beats)

## Repository Structure
coupled-oscillators/
├── 01_analytical/
├── report/
└── README.md

## Author

Kuldeep Kumar Choudhary  
Integrated MSc Physics, NISER Bhubaneswar
