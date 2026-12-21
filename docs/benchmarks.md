<!-- fingerprint:25842b5b21e5a7da985dc4863916effe -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-21 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.071331e-01 | 100.00% |
| PSO | 500 | 3.082436e-21 | 100.00% |
| GLUE | 500 | 3.714627e+00 | 100.00% |
| Sobol | 500 | 2.242276e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
