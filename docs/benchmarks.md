<!-- fingerprint:99391d1b5bdc05503cdad4f66f369a08 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-29 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.026090e+01 | 99.77% |
| PSO | 500 | 2.211019e-15 | 100.00% |
| GLUE | 500 | 1.348260e-01 | 99.87% |
| Sobol | 500 | 3.455970e-05 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
