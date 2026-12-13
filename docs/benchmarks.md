<!-- fingerprint:d81f90fbda1b9e6c3888a4f105cdf60a -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-13 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 3.779374e-01 | 100.00% |
| PSO | 500 | 1.553036e-19 | 100.00% |
| GLUE | 500 | 5.210227e-01 | 99.07% |
| Sobol | 500 | 1.074058e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
