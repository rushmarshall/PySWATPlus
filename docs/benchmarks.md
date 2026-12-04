<!-- fingerprint:6f37d2df50248dea92ab402f5acf2a8c -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-04 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.931084e+00 | 99.97% |
| PSO | 500 | 1.324259e-24 | 100.00% |
| GLUE | 500 | 8.133527e-01 | 100.00% |
| Sobol | 500 | 4.465498e-05 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
