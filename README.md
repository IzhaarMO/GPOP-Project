# Population Genetics Simulations – Wright–Fisher Models

This repository contains a complete simulation-based study of classical models in **population genetics**, developed as part of my **Master 2 (M2) course in Population Genetics**.

The project explores how **genetic drift, mutation, bottlenecks, coalescence, and selection** shape allele frequencies and genetic diversity over time, using the Wright–Fisher framework.  
All simulations are implemented in **Python** with a focus on clarity, reproducibility, and theoretical interpretation.

---

## 📚 Scientific Context

Population genetics aims to understand how evolutionary forces act on genetic variation in populations.  
In this project, I investigate:

- Neutral genetic drift
- Fixation and loss of alleles
- Genetic diversity (heterozygosity)
- Mutation models (infinite alleles, two-alleles)
- Site Frequency Spectrum (SFS)
- Population bottlenecks
- Coalescent theory
- Natural selection

The results are systematically compared with **theoretical predictions** seen in class.

---

## 🧠 Models Implemented

### 1. Genetic Drift (Neutral Two-Alleles Model)
- Wright–Fisher model without mutation or selection
- Simulation of allele frequency trajectories
- Probability of fixation as a function of initial frequency
- Mean fixation time, loss time, and segregation time
- Comparison with analytical formulas

### 2. Genetic Diversity
- Diversity defined as  
  \[
  H = P(\text{two randomly sampled individuals carry different alleles})
  \]
- Analytical decay:
  \[
  H(t) = H_0 (1 - 1/N)^t
  \]

### 3. Infinite Alleles Model (Mutation)
- Each mutation creates a new, unique allele
- Evolution of diversity over time
- Effect of population size \(N\) and mutation rate \(\mu\)
- Equilibrium diversity:
  \[
  H_{eq} = \frac{2N\mu}{1 + 2N\mu}
  \]

### 4. Two-Alleles Model with Mutation
- Symmetric mutations between alleles {0, 1}
- Long-term equilibrium
- Measurement of the **Site Frequency Spectrum (SFS)**
- Comparison with the theoretical Beta distribution:
  \[
  P(x) \propto x^{\theta-1}(1-x)^{\theta-1}, \quad \theta = 2N\mu
  \]

### 5. Population Bottleneck
- Time-dependent population size:
  - \(N=1000\) for 25 generations
  - \(N=50\) for 5 generations
  - repeated periodically
- Same measurements as in the genetic drift case
- Demonstrates accelerated drift and loss of diversity

### 6. Coalescent Theory
- Simulation until all alleles are identical by descent
- Measurement of time to the MRCA
- Comparison with coalescent theory predictions

### 7. Selection
- Two-alleles model with fitness:
  - allele 0: fitness = 1
  - allele 1: fitness = \(1+s\)
- Dynamics of beneficial alleles
- Fixation probability of a new mutation (\(x_0 = 1/N\))
- Effect of selection strength \(s\)

---

## 🧪 Implementation Details

- Language: **Python 3**
- Libraries:
  - `numpy`
  - `matplotlib`
  - `math`
- Random sampling using binomial distributions
- Reproducible simulations via fixed random seeds
- Beginner-friendly, explicit code (no vectorized shortcuts)

---

## 📊 Example Outputs

- Allele frequency trajectories
- Diversity decay curves
- Fixation probability vs initial frequency
- Fixation and segregation times
- Site Frequency Spectrum histograms
- Comparison between simulation and theory
- Effect of population bottlenecks
- Selection vs drift regimes


