<!-- fingerprint:cad876189f750ecab9c222ac8de2e7fb -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-09 09:51 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 3.203747e-01 | 99.99% |
| PSO | 500 | 4.404712e-19 | 100.00% |
| GLUE | 500 | 8.090925e-01 | 100.00% |
| Sobol | 500 | 4.158077e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
