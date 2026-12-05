<!-- fingerprint:ae1548982d33564d487b7fb41984838a -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-05 09:49 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 5.515189e-01 | 100.00% |
| PSO | 500 | 1.236604e-20 | 100.00% |
| GLUE | 500 | 1.602383e-02 | 100.00% |
| Sobol | 500 | 1.145385e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
