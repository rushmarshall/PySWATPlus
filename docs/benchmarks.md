<!-- fingerprint:7fd6e9efc282a383fa9e2d4f286bf22d -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-10 09:51 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 6.690187e-01 | 100.00% |
| PSO | 500 | 5.519864e-23 | 100.00% |
| GLUE | 500 | 2.486324e-01 | 99.94% |
| Sobol | 500 | 2.041768e-02 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
