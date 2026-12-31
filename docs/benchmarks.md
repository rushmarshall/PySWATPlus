<!-- fingerprint:f17c15c99dd3256a44803903e40d79ed -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-31 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 1.147252e+00 | 99.97% |
| PSO | 500 | 3.563769e-22 | 100.00% |
| GLUE | 500 | 1.420517e+00 | 99.98% |
| Sobol | 500 | 4.433886e-04 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
