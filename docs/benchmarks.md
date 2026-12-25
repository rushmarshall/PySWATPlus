<!-- fingerprint:19517aed6fa9964f2c83612c1f17b6c1 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-25 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.301793e+00 | 100.00% |
| PSO | 500 | 4.533505e-22 | 100.00% |
| GLUE | 500 | 3.847635e-01 | 99.99% |
| Sobol | 500 | 4.098253e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
