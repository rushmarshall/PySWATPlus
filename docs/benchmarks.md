<!-- fingerprint:b88d801715a961cb0f85f06fe6fcb178 -->
# Calibration Algorithm Benchmarks

*Last updated: 2026-12-11 09:50 UTC*

Synthetic benchmark on the **Rosenbrock** test function f(x,y) = (1−x)² + 100·(y−x²)²  with random starting points.

| Algorithm | Iterations | Best Objective | Convergence Rate |
|-----------|-----------|----------------|------------------|
| DDS | 500 | 7.128790e-01 | 100.00% |
| PSO | 500 | 1.582045e-19 | 100.00% |
| GLUE | 500 | 4.173916e-01 | 99.99% |
| Sobol | 500 | 2.690750e-03 | 99.62% |

![Convergence plot](benchmark-convergence.png)

*Convergence rate = fraction of total improvement achieved in the first 20% of iterations.*
