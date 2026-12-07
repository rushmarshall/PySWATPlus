<!-- fingerprint:7c02d5a9e6d1ebb224c0020f3bda3fa4 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-07 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 3.305469e-01 | 99.99% |
| PSO | 500 | 1.326026e-18 | 100.00% |
| GLUE | 500 | 1.070179e+00 | 99.90% |
| Sobol | 500 | 1.146548e-02 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
