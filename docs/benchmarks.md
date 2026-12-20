<!-- fingerprint:5fa0bea719cbecc470eca73e4b31428f -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-20 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.066283e-01 | 99.99% |
| PSO | 500 | 3.077862e-21 | 100.00% |
| GLUE | 500 | 8.974803e-01 | 99.92% |
| Sobol | 500 | 2.832568e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
