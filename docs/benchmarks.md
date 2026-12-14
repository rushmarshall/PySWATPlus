<!-- fingerprint:5e7c92f80f87d6199a62f16a0d863d28 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-14 09:51 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.248290e-02 | 99.99% |
| PSO | 500 | 5.685380e-20 | 100.00% |
| GLUE | 500 | 4.410550e-01 | 100.00% |
| Sobol | 500 | 2.352376e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
