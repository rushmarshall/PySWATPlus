<!-- fingerprint:8bb9c519cfa27ca33ab9d7a5818013a0 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-06 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 2.014234e-01 | 100.00% |
| PSO | 500 | 7.416705e-18 | 100.00% |
| GLUE | 500 | 3.701293e-01 | 100.00% |
| Sobol | 500 | 6.227389e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
