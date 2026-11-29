<!-- fingerprint:3199dbb9239317e343761f9a38d8d109 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-11-29 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 2.710992e-01 | 99.99% |
| PSO | 500 | 2.172546e-23 | 100.00% |
| GLUE | 500 | 2.175955e-01 | 99.94% |
| Sobol | 500 | 4.343136e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
