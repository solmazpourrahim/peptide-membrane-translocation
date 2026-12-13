# Peptide–Membrane Interactions and Translocation: Simulation Input Files

## Overview
This repository contains representative molecular dynamics simulation input files, initial molecular structures, simulation parameters, and scripts associated with the study of peptide interactions and translocation across lipid membranes.
The repository provides input files for all-atom molecular dynamics (AA-MD), coarse-grained molecular dynamics (CG-MD), and steered molecular dynamics (SMD) simulations.
Following the organization of the present study, the repository includes newly generated simulation input files for the plasma membrane and mitochondrial membrane systems. Only representative input files for individual simulation runs are provided to document the simulation setups and facilitate reproducibility.

## Repository Organization
The repository is organized into three main directories:
## 1. AAMD/
Contains representative input files and initial configurations for all-atom molecular dynamics simulations.
The files are organized according to the plasma membrane systems investigated in this study.
## 2. CGMD/
Contains representative input files and initial configurations for coarse-grained molecular dynamics simulations.
The directory includes the input files for the newly generated coarse-grained membrane systems:
- Plasma membrane
- Mitochondrial membrane
## 3. SMD/
Contains representative input files and configurations for steered molecular dynamics simulations.
The SMD simulations are organized according to the pulling velocity:
- `pulling_velocity_2_A_per_ns/`
- `pulling_velocity_1_A_per_ns/`
- `pulling_velocity_0.5_A_per_ns/`
Each directory contains representative input files for the corresponding pulling velocity and plasma membrane system.

## Previously Reported Data
Some simulation data discussed in the present study were previously reported by Nguyen et al. (2024). In that work, the interactions and transport of a bioconjugated Szeto–Schiller (SS) peptide across a mitochondrial membrane were investigated using atomistic molecular dynamics and steered molecular dynamics simulations.
The previously reported work included four distinct peptide orientations along the membrane translocation pathway and investigated their energetics and translocation behavior.
These previously published results are identified in the present manuscript and should be distinguished from the newly generated simulation data.

**Reference:** 
Nguyen, S. V.; Levintov, L.; Planalp, R. P.; Vashisth, H. Interactions and Transport of a Bioconjugated Peptide Targeting the Mitomembrane. Bioconjugate Chemistry 2024, 35 (3), 371–380.
https://doi.org/10.1021/acs.bioconjchem.3c00561

## Software and Computational Tools
The molecular dynamics simulations and data analysis were performed using computational tools described in the manuscript.

## Reproducibility
The representative input files provided in this repository are intended to help researchers understand and reproduce the molecular systems and computational procedures used in this study.
For complete information regarding the molecular structures, force fields, simulation protocols, and analysis methods, please refer to the associated manuscript.
