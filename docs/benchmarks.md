<!-- fingerprint:2560a4a262662930b83cb243d65332dc -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-28 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.720614e-01 | 100.00% |
| PSO | 500 | 2.802652e-19 | 100.00% |
| GLUE | 500 | 4.637084e-01 | 99.98% |
| Sobol | 500 | 8.493421e-05 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
